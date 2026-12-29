# Selected code and methodology

These are **partial, non-standalone excerpts** from the final December 2026 pipeline, not the complete implementation. The November synthetic demonstration used an earlier version. I set the matching rules, identified oddities in the data, suggested fixes, let AI make the changes, and reviewed them. SQL excerpts remove only the wrapper lines from the Databricks source export. Context, registrations, input/setup code, some rules and dashboard queries are intentionally omitted. The `# ...` markers show where lines were left out. The snippets are for inspection, not execution. No new matching logic has been introduced.

## 1. Normalization: whitespace, address components and business names
This area prepares both sources the same way before any comparison. The fields labeled raw retain the values as cleaned at load, before the other normalization steps.

### Whitespace cleanup at load
At load, spaces at the ends are trimmed and repeated internal spaces are collapsed. Name, legal name and address are shown here; most other columns get the same treatment. ZIP is passed through at load and trimmed during normalization:

```sql
  TRIM(REGEXP_REPLACE(name, ' +', ' '))    AS name,
  TRIM(REGEXP_REPLACE(legalname, ' +', ' ')) AS legal_name,
  TRIM(REGEXP_REPLACE(address, ' +', ' ')) AS address,
```

### Business names and legal names
Stop words remove selected whole tokens, including common filler words, business suffixes and venue terms. Much of the list is omitted here:

```python
_STOP_WORDS = frozenset([
    'A', 'LE', 'LA', 'DE', 'THE', 'AND', 'OF', 'FOR', 'INC', 'LLC', 'CORP', 'CO', 'LTD', '&', 
# ...
    'SQUARE', 'PLAZA', 'SUPER', 'SUPERCENTER', 'SUPERMARKET',
# ...
])

def _remove_stop_words(text):
    if text is None:
        return None
    words = text.upper().strip().split()
    filtered = [w for w in words if w not in _STOP_WORDS]
    result = ' '.join(filtered) if filtered else ' '.join(words)
    return result if result else None
```

If removing every token would leave nothing, the function retains the original uppercased tokens. Stop words should be chosen for the industry and purpose: removing a meaningful name word can create a false match.

Legal names, when provided, get the same normalization as trade names. A missing or blank legal name stays unavailable:

```sql
  name                                          AS name_raw_a,
# ...
  legal_name                                    AS legal_name_raw_a,
  -- Legal name normalization (same rules as name; NULL when absent/blank)
  CASE WHEN legal_name IS NOT NULL AND TRIM(legal_name) != ''
    THEN remove_stop_words(legal_name)
  END                                           AS legal_name_norm_a,
  CASE WHEN legal_name IS NOT NULL AND TRIM(legal_name) != ''
    THEN soundex(remove_stop_words(legal_name))
  END                                           AS legal_name_soundex_a,
# ...
  remove_stop_words(name)                       AS name_norm_a,
  soundex(remove_stop_words(name))              AS name_soundex_a,
# ...
  TRIM(zip)                                     AS zip_a,
```

### Address indicators and street extraction
Street types and unit indicators are expanded before comparison (for example ST → STREET and STE → SUITE). Most entries in the mapping are omitted here:

```python
_STREET_SUFFIX_MAP = {
    'ST': 'STREET', 'STR': 'STREET',
# ...
    'STE': 'SUITE',
    'DEPT': 'DEPARTMENT',
}

def _normalize_street_suffix(text):
    if text is None:
        return None
    text = text.upper().strip()
    for abbrev, full in _STREET_SUFFIX_MAP.items():
        text = re.sub(r'\b' + abbrev + r'\b', full, text)
    text = re.sub(r'\s+', ' ', text).strip()
    return text if text else None
```

Separate helpers extract the street number and the street text, so the two can be compared independently:

```python
def _extract_street_number(text):
    if text is None:
        return None
    m = re.match(r'\s*(\d+)', text)
    return m.group(1) if m else None

# --- 4. extract_street_name: address without the leading number ---
def _extract_street_name(text):
    if text is None:
        return None
    text = re.sub(r'^\s*\d+\s+', '', text.upper().strip())
    text = re.sub(r'\s+', ' ', text).strip()
    return text if text else None
```

The notebook also extracts suite or unit identifiers as separate evidence. Suite extraction does not remove the suite from street text. This is not a full postal-address parser, and it does not generally remove punctuation from source data.

## 2. Segmentation: parsed components, tokens and candidate groups
Here **segmentation means decomposing text and narrowing comparison groups**, not market segmentation, learned clusters or an implemented business-policy selector. One helper splits a name into words of three or more characters:

```python
def _name_words_3plus(text):
    if text is None:
        return []
    return [w for w in text.upper().split() if len(w) >= 3]
```

The main block groups pairs that share a ZIP or a city and state. A record with neither city nor ZIP would be invisible to that block, so a fallback lets it through when the street number and street name agree, or when the name is an exact or sound-alike match:

```sql
  FROM norm_a a
  JOIN norm_b b
    ON a.zip_a = b.zip_b
    OR (a.city_a = b.city_b AND a.state_a = b.state_b)
    -- Fallback block: records with NO city AND NO zip are invisible
    -- to zip / city+state blocking.  Let them through when the street
    -- number + street name agree, or the name is an exact or
    -- sound-alike match (flagged no_location_pair below).
    OR (
      (
        ((a.zip_a IS NULL OR a.zip_a = '') AND (a.city_a IS NULL OR a.city_a = ''))
        OR ((b.zip_b IS NULL OR b.zip_b = '') AND (b.city_b IS NULL OR b.city_b = ''))
      )
      AND (
        (a.street_num_a IS NOT NULL AND a.street_num_a != ''
          AND a.street_num_a = b.street_num_b
          AND jaro_winkler_similarity(a.street_name_norm_a, b.street_name_norm_b) >= 0.85)
        OR a.name_soundex_a = b.name_soundex_b
        OR a.name_norm_a = b.name_norm_b
      )
    )
```

Additional pre-filters keep only pairs with at least one inexpensive signal:

```sql
WHERE
  -- Signal 1: SOUNDEX match
  name_soundex_a = name_soundex_b
# ...
  -- Signal 8: Legal-name cross-match (SOUNDEX): legal name of one
  --           source vs name or legal name of the other source
  OR legal_name_soundex_a = name_soundex_b
  OR legal_name_soundex_b = name_soundex_a
  OR legal_name_soundex_a = legal_name_soundex_b;
```

Other pre-filter signals include prefixes, phone, name containment, shared words, street numbers and acronyms. These signals narrow the candidates; they do not guarantee that every true match survives blocking.

## 3. Individual component scoring: different evidence answers different questions
Each component below compares a different kind of evidence. Name scoring includes both trade names and legal names:

```sql
  jaro_winkler_similarity(name_norm_a, name_norm_b) AS biz_name_score,
# ...
  CASE WHEN legal_name_norm_a IS NULL AND legal_name_norm_b IS NULL
    THEN NULL
    ELSE GREATEST(
      jaro_winkler_similarity(name_norm_a, legal_name_norm_b),
      jaro_winkler_similarity(legal_name_norm_a, name_norm_b),
      jaro_winkler_similarity(legal_name_norm_a, legal_name_norm_b)
    )
  END AS legal_name_score,
```

The tier rules use an effective name score, built from the higher of the trade-name and legal-name scores, so a legal-name match cannot lower a pair's name score. If one whole name is contained in the other, such as "Casa Rosa" in "Miranda Lambert's Casa Rosa", and the addresses strongly agree, the effective name score is raised to at least 0.80:

```sql
    GREATEST(
      COALESCE(biz_name_score, 0.0),
      COALESCE(legal_name_score, 0.0),
      CASE WHEN name_containment = 1 AND address_score >= 0.85
        THEN 0.80 ELSE 0.0 END
    ) AS eff_name_score,
```

The main address score requires the same street number. A separate signal marks nearby street numbers on the same street, which can support a PROBABLE tier:

```sql
  CASE WHEN street_num_a IS NOT NULL AND street_num_b IS NOT NULL
    AND street_num_a != '' AND street_num_b != ''
    AND street_num_a != street_num_b
    AND ABS(CAST(street_num_a AS INT) - CAST(street_num_b AS INT)) <= 10
    AND jaro_winkler_similarity(street_name_norm_a, street_name_norm_b) >= 0.85
    THEN 1 ELSE 0
  END AS nearby_street_match,
# ...
  CASE WHEN street_num_a IS NOT NULL AND street_num_b IS NOT NULL
    AND street_num_a = street_num_b AND street_num_a != ''
    THEN jaro_winkler_similarity(street_name_norm_a, street_name_norm_b)
    ELSE 0.0
  END AS address_score,
```

Two more flags record whether both records have an address and whether their street numbers differ:

```sql
  CASE WHEN address_raw_a IS NOT NULL AND TRIM(address_raw_a) != ''
     AND address_raw_b IS NOT NULL AND TRIM(address_raw_b) != ''
    THEN 1 ELSE 0
  END AS both_addresses_present,
# ...
  CASE WHEN street_num_a IS NOT NULL AND street_num_b IS NOT NULL
    AND street_num_a != '' AND street_num_b != ''
    AND street_num_a != street_num_b
    THEN 1 ELSE 0
  END AS street_num_conflict,
```

These are separate SELECT-list fragments, not a complete query. Other evidence includes city agreement, standardized-phone agreement, suite conflict and shared distinctive words. Missing phone information is treated as unavailable rather than a confirmed disagreement. In the December public-data run, the Metro Nashville source had no phone numbers, so no pair in that run was confirmed by phone.

## 4. Final scoring: composite plus ordered tier rules
Missing inputs are given a default value before the composite is calculated. Missing name components default to 0.0, and a missing city is neutral at 0.5, like a missing phone:

```sql
    GREATEST(
      COALESCE(biz_name_score, 0.0),
      COALESCE(legal_name_score, 0.0),
      COALESCE(name_no_city_score, 0.0),
      COALESCE(after_at_score, 0.0)
    ) AS name_component,
# ...
    COALESCE(
      CASE WHEN city_match = 1 THEN 1.0
        ELSE jaro_winkler_similarity(city_a, city_b)
      END, 0.5
    ) AS city_component,

    -- Phone component: 1=match, 0=mismatch, 0.5=unavailable
    CASE
      WHEN phone_match = 1   THEN 1.0
      WHEN phone_match = 0   THEN 0.0
      WHEN phone_match IS NULL THEN 0.5
    END AS phone_component,
# ...
    ROUND(
        name_component  * 0.30
      + COALESCE(address_score, 0.0) * 0.35
      + city_component * 0.15
      + phone_component * 0.20
      - CASE WHEN phone_mismatch  = 1 THEN 0.10 ELSE 0 END
      - CASE WHEN suite_conflict = 1 THEN 0.15 ELSE 0 END,
      4
    ) AS composite_score
```

The composite helps inspect and rank pairs; it is not a calibrated probability and does not alone determine the tier.

Selected branches from the ordered tier CASE expression:

```sql
    CASE
# ...
      WHEN address_score  >= 0.85
       AND (phone_match IS NULL OR phone_match = 1)
       AND eff_name_score  >= 0.65
       AND (distinctive_word_overlap = 1 OR name_containment = 1)
        THEN 'DEFINITE'
# ...
      WHEN eff_name_score >= 0.80
       AND (address_score >= 0.70 OR phone_match = 1
            OR (nearby_street_match = 1
                AND (city_match = 1 OR no_location_pair = 1)))
        THEN 'PROBABLE'
# ...
      WHEN both_addresses_present = 0
       AND address_score < 0.50
       AND phone_match IS NULL
       AND (city_match = 1 OR no_location_pair = 1)
       AND eff_name_score >= 0.70
       AND (name_containment = 1
            OR (distinctive_word_overlap = 1
                AND COALESCE(name_no_city_score, 0) >= 0.75))
        THEN 'NAME_LOCATION'
# ...
      WHEN both_addresses_present = 1
       AND (street_num_conflict = 1 OR address_score < 0.50)
       AND (name_containment = 1 OR eff_name_score >= 0.90)
        THEN 'DIFFERENT_LOCATION'
# ...
      WHEN composite_score < 0.60
        OR eff_name_score < 0.65
        THEN 'NO_MATCH'
# ...
      ELSE 'POSSIBLE'
    END AS tier
```

Tiers are assigned by the first matching rule. Every remaining pair is tiered POSSIBLE, which means it has a composite score of at least 0.60 and an effective name score of at least 0.65. Some branches, including several DEFINITE rules and BUSINESS_CHANGE, are omitted. Rules include DEFINITE, LIKELY, PROBABLE, NAME_LOCATION, DIFFERENT_LOCATION, BUSINESS_CHANGE, POSSIBLE and NO_MATCH, and each result carries a readable reason. **Tiers are not composite-score bands.**

### Best-match ranks
When one record has several candidates, its pairs are ranked by composite score. Rank 1 is that record's strongest candidate:

```sql
  ROW_NUMBER() OVER (PARTITION BY id_a ORDER BY composite_score DESC, eff_name_score DESC, id_b) AS best_match_rank_a,
  ROW_NUMBER() OVER (PARTITION BY id_b ORDER BY composite_score DESC, eff_name_score DESC, id_a) AS best_match_rank_b,
```

The ranks are labels for review; they do not remove rows. Pair deduplication separately retains the best composite per ID pair.

For example, The Basement and THE BASEMENT EAST are tiered DIFFERENT_LOCATION because the related names have different addresses. Tiers are rule outputs, not verified real-world identity judgments.

## Context and limits
The underlying example ran in Databricks. These extracted fragments have not been executed independently. Their Python helpers require omitted context such as `re`; SQL requires prepared views, registered helper functions and the `jaro_winkler_similarity` built-in. No model training, production readiness or accuracy claim is made.

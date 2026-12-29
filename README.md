# AI-assisted B2B business matching with Python and SQL: methods and selected excerpts

## Why this example exists
A concrete portfolio example of **using AI alongside SQL and business-matching skills**. I defined the initial prompt/specification and set the matching rules. I identified oddities in the data, suggested fixes, let AI make the changes, and reviewed them. AI generated most of the code and the synthetic sample data. This small collection presents selected code, actual synthetic output and actual output from public data. This is not a full implementation, product launch, trained machine-learning model or validated matching service.

## Four areas to inspect
1. **Normalization:** make business names, legal names, addresses and phone formats more comparable.
2. **Segmentation:** parse names/addresses into useful parts and group plausible candidate pairs through location blocking. This is text decomposition and candidate grouping, not implemented market segmentation or learned clustering.
3. **Individual component scoring:** compare trade names, legal names and street names while retaining separate phone, city, containment/shared-word and conflict evidence.
4. **Final scoring and interpretation:** combine components for a diagnostic composite, then apply priority-ordered evidence rules to produce tiers and readable reasons. **No single method or score tells the whole story.**

Start with [selected code and methodology](code_snippets.md). The excerpts reflect the final December 2026 pipeline and cover all four areas, but deliberately omit setup, most decision branches and the end-to-end implementation. They are partial and not runnable as supplied. Human judgment and business context remain important; no manual-review application or configurable policy engine is claimed.

## December 2026: real public data, final run
After the synthetic demonstration, I tested the same approach on real, public Nashville venue records: 100 records from OpenStreetMap (ODbL, © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright)) and 100 from Metro Nashville's Beer Permit Locations open dataset. The two sources are messy in different ways: different name styles, missing addresses, legal names on only one side, and no phone numbers in the Metro file.

The pipeline was refined over several shorter review rounds, each tweaking a gap found in the results rather than rebuilding.

**Final run results:**
- Blocking cut 10,000 possible pairs to 156 candidate pairs (98.4% reduction) before scoring.
- Against a hand-reviewed list of 84 venues that appear in both sources, the run found 80.
- Tiers: Definite 56, Name + location 16, Different location 6, Probable 5, Likely 4, Possible 1, No match 68.
- Misses: one true match landed at Possible (Urban Cowboy), and three venues with no address on one side never became candidates.
- One extra pair (a second Red Door Saloon location) is resolved by a best-match rank: keeping only each record's top-ranked candidate removes it.

**Real examples from the data:**
| Record 1 | Record 2 | Result |
| --- | --- | --- |
| Miranda Lambert's Casa Rosa, 308 Broadway | CASA ROSA, 308 BROADWAY | Same customer |
| Santa's Pub, 2225 Bransford Avenue | THE LEGENDARY SANTA'S PUB, 2225 BRANSFORD AVE | Same customer |
| The Basement, 1604 8th Avenue South | THE BASEMENT EAST, 917 WOODLAND ST | Different customers |

The hand-reviewed list is my own local judgment, not a verified ground truth, so these figures show how the method behaves on real data rather than a formal accuracy benchmark.

The [final output](sample_output_final.csv) retains all 156 rows in their original order but only **14 of that run's original 61 columns**: `id_a`, `id_b`, `name_raw_a`, `name_raw_b`, `biz_name_score`, `legal_name_score`, `eff_name_score`, `address_score`, `city_match`, `composite_score`, `best_match_rank_a`, `best_match_rank_b`, `tier`, `tier_reason`. No retained values were recalculated or changed. Address and phone values are omitted. Literal `null` denotes unavailable values; it is not zero.

## November 2026 synthetic demonstration, not an accuracy benchmark
On November 8, 2026 (America/Chicago, CST), I manually ran an earlier version of the underlying Databricks demonstration with **20 embedded synthetic records per source**. The exported results contained **20 pairs: 19 DEFINITE and one BUSINESS_CHANGE**, with no duplicate ID pairs. This supports a working example of the methods, not measured accuracy, recall, speed or reduction rates.

[The labeled synthetic output](sample_output_synthetic.csv) retains all 20 rows from the November synthetic run in their original order but only **11 of that run's original 49 columns**: `id_a`, `id_b`, `name_raw_a`, `name_raw_b`, `biz_name_score`, `address_score`, `phone_match`, `city_match`, `composite_score`, `tier`, `tier_reason`. No retained values were recalculated or changed. Address/phone values and other diagnostic fields are omitted to keep the example focused.

The synthetic fixture has identical normalized address scores, no observed phone/suite conflicts and only two tiers. It is not held-out evaluation data. Scores are not calibrated probabilities. Office Depot / Office Max being labeled DEFINITE is a useful edge case, not verified identity; BUSINESS_CHANGE is likewise a rule interpretation rather than a verified event.

## Scope and safety
Only this README, selected excerpts and two reduced CSV files are included. No complete notebook, credentials, live workspace links, connections, automation or hosting are included or needed to inspect the example. I performed the underlying runs; the excerpts and data were subsequently reviewed statically. No license file has been added. The OpenStreetMap data in the final output remains subject to the [Open Database License (ODbL) 1.0](https://opendatacommons.org/licenses/odbl/1-0/).

---
name: census-research
description: Answer demographic questions with U.S. Census Bureau data done right — ACS 1-year vs 5-year, correct variables and geographies (state/county/place/tract/ZCTA), margins of error, and honest comparisons. Use for journalism, legal/policy research, genealogy context, and fact-checking demographic claims.
license: MIT
metadata:
  author: Hunter Christian Smith
  version: "1.0.0"
---

# Census Research

Most wrong census stats come from three errors: wrong dataset
(1-year vs 5-year ACS), wrong geography, and ignoring margins of error.

## Dataset rules
- **ACS 5-year**: all geographies incl. tracts/block groups; pooled
  60 months — label it "2019–2023 ACS 5-year," never "2023."
- **ACS 1-year**: only areas ≥65,000 population; more current.
- **Decennial census**: exact counts every 10 years (2020, 2010…);
  no income/education detail (that's ACS now).
- Never mix 1-year and 5-year in one comparison.

## Workflow
1. Pin the claim: population, geography, time period, subgroup.
2. Resolve geography to FIPS (state 2-digit, county 5, place 7,
   tract 11). ZIP codes ≠ ZCTAs; say which you used.
3. Pick variables from the ACS variable catalog; prefer subject/detail
   table concepts you can name (e.g. B19013 median household income,
   B17001 poverty, B01001 age/sex, B25003 housing tenure).
4. Pull estimate **and margin of error** (the `M` companion variable).
   If MOE > ~30% of estimate, flag it as unreliable.
5. Compare like with like: same dataset, same vintage, same geography
   level. Report % difference and whether MOEs overlap.
6. Cite: dataset, vintage, table/variable, geography, access date.

## Companion tools
- `census-explorer`: ACS profile/compare/variable-search tools.
- `public-records-mcp` `census_data` for raw variable pulls.

## Guardrails
- ACS numbers are estimates, not counts — say "estimated."
- Small subgroups in small geographies: check MOE before publishing.
- Historical census (pre-1940 schedules) is genealogy, different
  sources (NARA/FamilySearch), not the Census API.
- Race/ethnicity: Hispanic origin is separate from race in ACS tables;
  don't double-count.

## Examples
- "Median income in Allegheny County vs Philadelphia" → ACS 5-year
  B19013_001E + MOE, county FIPS 42003 vs 42101, same vintage.
- "How poor is this tract?" → ACS 5-year B17001, tract geography,
  MOE check, compare to county baseline.
- "Is the city growing?" → decennial counts for exact change +
  ACS 1-year for recent estimate, labeled separately.

## Worked examples
See `references/examples.md` for worked examples and reference tables.

# Worked examples — Census Research

## 1. County income comparison
**You ask:** "Median income in Allegheny County vs Philadelphia."
**Skill does:** ACS 5-year B19013_001E + margin of error, FIPS 42003 vs 42101, same vintage.
**You get:** Both estimates with MOEs, % difference, and whether the gap is real or within noise.

## 2. Neighborhood poverty
**You ask:** "How poor is this tract?"
**Skill does:** ACS 5-year B17001 at tract level, MOE check (>30% of estimate = unreliable), county baseline for context.
**You get:** A defensible tract stat, labeled "2019–2023 ACS 5-year," never just "2023."

## 3. Is the city growing?
**You ask:** "Is Pittsburgh growing?"
**Skill does:** Decennial counts for exact change + ACS 1-year for the recent estimate, labeled separately, never mixed.
**You get:** Growth claim with the right dataset behind each number.

## Reference
| Dataset | Use | Watch out |
|---|---|---|
| ACS 5-year | Tracts/small areas | Pooled 60 months |
| ACS 1-year | Areas ≥65k, current | Not for small places |
| Decennial | Exact counts | No income detail |
ZIP ≠ ZCTA. Hispanic origin is separate from race — don't double-count.

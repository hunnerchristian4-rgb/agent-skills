---
name: genealogy-brick-wall
description: Break genealogy brick walls with candidate scoring — age/sex cluster, proximity, surname, Freedmen's Bureau, probate evidence. Use for pre-1870 enslaver-household candidates, unknown parents, and conflicting records. Confidence labels, negative evidence, never claim proven matches.
license: MIT
metadata:
  author: Hunter Christian Smith
  version: "1.0.0"
---

# Genealogy Brick Wall

## Rules
- Living people stay private. No contacting relatives/DNA matches without explicit permission.
- Candidate parents stay unlinked until documented. Probable is not proven.
- Record negative searches with scope (repository, years, indexes) — absence is evidence only within scope.

## Candidate scoring (0-100)
- Age/sex cluster match vs target household: 30
- Geographic proximity (same county/district): 20
- Surname match/variant: 15
- Freedmen's Bureau labor contracts/registers: 15
- Probate/will naming enslaved people matching cluster: 20
Penalize: age mismatch >5y, distance >50mi, surname-only matches.

## Output
Ranked table: candidate, score, evidence for, evidence against, next record to pull. Confidence: documented / probable / candidate / ruled out.

## Worked examples
See `references/examples.md` for worked examples and reference tables.

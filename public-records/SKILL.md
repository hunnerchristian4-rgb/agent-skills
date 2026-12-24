---
name: public-records
description: Research public records with free APIs — Library of Congress, DPLA, CourtListener, Census, FRED, Europeana, Congress.gov. Use for genealogy, legal research, history, journalism, and fact-checking with primary sources.
license: MIT
metadata:
  author: Hunter Christian Smith
  version: "1.0.0"
---

# Public Records Research

Use free public-data APIs before web search when a primary source exists. Keys come from env vars (DPLA_API_KEY, COURTLISTENER_TOKEN, CENSUS_API_KEY, FRED_API_KEY, EUROPEANA_API_KEY, CONGRESS_API_KEY); LOC needs no key. Never print key values.

## Source routing
- Newspapers/photos/maps/manuscripts: LOC (loc.gov JSON API, Chronicling America)
- Library/museum aggregation: DPLA, Europeana
- Court opinions/dockets: CourtListener
- Demographics: Census API (ACS/decennial)
- Economic series: FRED
- Legislation: Congress.gov

## Workflow
1. State the exact fact needed and date range.
2. Query the authoritative source first; record URL, collection, and access date.
3. Corroborate with a second independent source for identity claims.
4. Label confidence: documented / probable / candidate / negative evidence. Never present a candidate match as proven.
5. Cite every claim; quote sparingly.

## Examples
- "Find 1870 newspaper coverage of Chester County SC" -> LOC Chronicling America, date-filtered.
- "Federal opinions citing X" -> CourtListener search, type=o.
- "Median income by tract, Allegheny County" -> Census ACS variables + geography.

## Worked examples
See `references/examples.md` for worked examples and reference tables.

---
name: foia-request
description: Draft, file, and track FOIA and state public-records requests that agencies actually answer — find the right agency/component, search MuckRock for prior releases, write narrow requests with fee-waiver and expedited-processing language, and calendar statutory deadlines. Use for journalism, legal research, genealogy, and government accountability.
license: MIT
metadata:
  author: Hunter Christian Smith
  version: "1.0.0"
---

# FOIA Request

A good FOIA request is narrow, addressed to the right component, and
impossible to misunderstand. Vague requests get delayed, fee-estimated
into oblivion, or denied as "not reasonably described."

## Workflow
1. **Check if it's already public.** Search MuckRock (muckrock.com/api_v1)
   and the agency FOIA library / reading room first. Prior releases are
   free and instant; cite them to narrow your ask.
2. **Find the right component.** FOIA.gov agency/component directory
   (api.foia.gov, `FOIA_API_KEY` env var, free api.data.gov key). The
   wrong component = months of referral ping-pong.
3. **Describe records, not questions.** Agencies produce records, they
   don't answer questions. Specify: record types (emails, memos,
   contracts, logs), custodians/offices, date range, search terms.
   Example shape: "All emails between [office] and [office] containing
   [terms], Jan 1 2023–Dec 31 2024."
4. **Fee category + waiver.** State your category (news media /
   educational / commercial / other). Request a fee waiver with the
   statutory test: disclosure is in the public interest because it
   contributes significantly to public understanding of government
   operations, and is not primarily in your commercial interest.
   Students: claim educational use and say so plainly.
5. **Expedited processing** only if true: imminent threat to life/safety,
   or urgent public need (news media). Don't bluff; it poisons credibility.
6. **Format.** Ask for electronic copies in native/searchable format.
7. **Track.** Log: agency, component, date sent, tracking number,
   statutory deadline (20 business days federal; state laws vary —
   check the state clock), fee estimate, appeals. Calendar the deadline
   the day you file.
8. **Appeal** denials/redactions administratively before suing; cite the
   exemption claimed and why it doesn't fit. Vaughn index for withholdings.

## Companion tools
- `foia-mcp` MCP server: agency/component lookup, MuckRock search,
  deterministic request drafting.
- `public-records-mcp`: CourtListener for FOIA litigation precedent,
  Federal Register for agency rulemaking context.

## Guardrails
- Never fabricate a tracking number, deadline, or agency response.
- Living private individuals: FOIA Exemption 6/7(C) privacy applies;
  don't draft requests aimed at doxxing private people.
- State sunshine laws differ from federal FOIA — name the correct statute.

## Examples
- "FOIA the Pitt police incident logs" → state RTKL (Pennsylvania),
  not federal FOIA; narrow by date/type; educational fee claim.
- "What did the agency know about X?" → reframe as records: briefings,
  emails, meeting notes mentioning X in a date range.
- "Has anyone FOIA'd this before?" → MuckRock search first, cite releases.

## Worked examples
See `references/examples.md` for worked examples and reference tables.

# Agent Skills by Hunter Christian Smith

[![skills.sh](https://skills.sh/b/hunnerchristian4-rgb/agent-skills)](https://skills.sh/hunnerchristian4-rgb/agent-skills)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Node.js >= 22.20](https://img.shields.io/badge/node-%3E%3D22.20-brightgreen.svg)](https://nodejs.org)
[![Skills: 6](https://img.shields.io/badge/skills-6-blue.svg)](#skills)

Open [Agent Skills](https://agentskills.io/specification) for Claude Code, Codex, Cursor, and other coding agents — primary-source research, genealogy candidate scoring, and launching filmable web tools. MIT licensed.

```text
"Find 1870 newspaper coverage of Chester County, SC"
  → public-records: LOC Chronicling America first, date-filtered, cited, confidence-labeled

"Who were this 1870 household's likely enslavers?"
  → genealogy-brick-wall: ranked candidates with scores, evidence for/against, next record to pull

"Ship this side project so people actually see it"
  → viral-launch: live-link gate, 15-second demo hook, launch pack, reply automation
```

## Install

Requires Node.js 22.20+.

Install all six skills (interactive — pick skills and agents):

```bash
npx skills add hunnerchristian4-rgb/agent-skills
git clone https://github.com/hunnerchristian4-rgb/agent-skills   # or just read the SKILL.md files
```

Install one skill, for Claude Code, globally (available in every project):

```bash
npx skills add hunnerchristian4-rgb/agent-skills --skill public-records -a claude-code -g -y
npx skills add hunnerchristian4-rgb/agent-skills --skill genealogy-brick-wall -a claude-code -g -y
npx skills add hunnerchristian4-rgb/agent-skills --skill viral-launch -a claude-code -g -y
npx skills add hunnerchristian4-rgb/agent-skills --skill foia-request -a claude-code -g -y
npx skills add hunnerchristian4-rgb/agent-skills --skill census-research -a claude-code -g -y
npx skills add hunnerchristian4-rgb/agent-skills --skill profrank -a claude-code -g -y
```

See what is in the repo without installing:

```bash
npx skills add hunnerchristian4-rgb/agent-skills --list
```

Update installed skills later:

```bash
npx skills update -g
```

## Skills

| Skill | What it does |
| --- | --- |
| [`public-records`](skills/public-records/SKILL.md) | Research public records with free APIs — Library of Congress, DPLA, CourtListener, Census, FRED, Europeana, Congress.gov. For genealogy, legal research, history, journalism, and fact-checking with primary sources. |
| [`genealogy-brick-wall`](skills/genealogy-brick-wall/SKILL.md) | Break genealogy brick walls with candidate scoring — age/sex cluster, proximity, surname, Freedmen's Bureau, probate evidence. Confidence labels and negative evidence; never claims proven matches. |
| [`foia-request`](skills/foia-request/SKILL.md) | Draft FOIA/state public-records requests agencies answer — right component, MuckRock prior releases, fee waivers, deadline tracking. |
| [`census-research`](skills/census-research/SKILL.md) | Demographic answers done right — ACS 1-yr vs 5-yr, FIPS geographies, margins of error, honest comparisons. |
| [`profrank`](skills/profrank/SKILL.md) | Rank professors at any college by weighted RateMyProfessors score (PittRank formula) — honest rating counts, thin-evidence flags, no invented scores. |
| [`viral-launch`](skills/viral-launch/SKILL.md) | Launch a filmable web tool for virality — live public link first, 15-second demo hook, launch pack (LinkedIn, Reels, Shorts), SEO captions, comment-reply automation. |

## Layout

```text
skills/
  public-records/SKILL.md
  genealogy-brick-wall/SKILL.md
  foia-request/SKILL.md
  census-research/SKILL.md
  profrank/SKILL.md
  viral-launch/SKILL.md
skills.sh.json
LICENSE
```

Each `SKILL.md` follows the Agent Skills specification: YAML frontmatter with `name` (matching its folder) and `description`, then Markdown instructions for the agent.

## Topics

`agent-skills` `claude-code` `codex` `cursor` `skills` `public-records` `genealogy` `family-history` `primary-sources` `viral-launch` `ai-tools`

## License

MIT — see [LICENSE](LICENSE).

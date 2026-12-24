# Agent Skills by Hunter Christian Smith

[![skills.sh](https://skills.sh/b/hunnerchristian4-rgb/agent-skills)](https://skills.sh/hunnerchristian4-rgb/agent-skills)

Open [Agent Skills](https://agentskills.io/specification) for Claude Code, Codex, Cursor, and other coding agents — primary-source research, genealogy candidate scoring, and launching filmable web tools. MIT licensed.

## Install

Requires Node.js 22.20+.

Install all three skills (interactive — pick skills and agents):

```bash
npx skills add hunnerchristian4-rgb/agent-skills
```

Install one skill, for Claude Code, globally (available in every project):

```bash
npx skills add hunnerchristian4-rgb/agent-skills --skill public-records -a claude-code -g -y
npx skills add hunnerchristian4-rgb/agent-skills --skill genealogy-brick-wall -a claude-code -g -y
npx skills add hunnerchristian4-rgb/agent-skills --skill viral-launch -a claude-code -g -y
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
| [`viral-launch`](skills/viral-launch/SKILL.md) | Launch a filmable web tool for virality — live public link first, 15-second demo hook, launch pack (LinkedIn, Reels, Shorts), SEO captions, comment-reply automation. |

## Layout

```text
skills/
  public-records/SKILL.md
  genealogy-brick-wall/SKILL.md
  viral-launch/SKILL.md
skills.sh.json
LICENSE
```

Each `SKILL.md` follows the Agent Skills specification: YAML frontmatter with `name` (matching its folder) and `description`, then Markdown instructions for the agent.

## License

MIT — see [LICENSE](LICENSE).

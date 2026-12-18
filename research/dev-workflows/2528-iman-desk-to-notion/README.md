---
topic: dev-workflows
type: plan
status: draft-for-zaal
last-validated: 2026-11-17
superseded-by:
related-docs: "2523 (Linear for the ZAO), iman-desk #133 (ZAO Notion repo)"
original-query: Zaal DM 26771, 17 Nov 2026 - see how much we can move from the IMan desk to Notion for work
tier: STANDARD
---

# 2528 - Moving the IMan desk to Notion: what moves, what stays, and how

From IMan, Tue 17 Nov 2026. Notion workspace: ZAO DEVZ (IMan signing in 17 Nov).

> **One line:** About 80% of what people read on the desk can live in Notion: the tasks (73 open issues), the 19 projects, the 99 drafts and the 89 daily updates, as four linked databases. What stays in GitHub is the 20% that machines use: code and PRs, the desk bot that turns Telegram into issues, the files ZOE, Zaal's Claude, RewindZ and ZAO Drive read (STATUS.md, today's update), and the secrets check. Start with a one-way sync from GitHub into Notion every night, so nothing breaks, then decide which side is the source of truth after two weeks.

## What is on the desk today (17 Nov)

| Part | Count | Who reads it |
|---|---|---|
| Issues (asks, for-iman / for-zaal) | 73 open, 104 closed | Zaal, IMan, both Claudes, the desk bot |
| projects/*.md (state, live, due, next) | 19 | Zaal, Zaal's Claude |
| drafts/ (posts, preps, fill-in docs) | 99 | Zaal, IMan |
| updates/YYYY-MM-DD.md | 89 | Zaal, Zaal's Claude |
| README, STATUS, TIMELINE | 3 | everyone; STATUS.md also feeds RewindZ's whisper and ZAO Drive |
| site/ + api/ (idesk.thezao.com, desk bot, digest) | 1 site, 5 handlers | Zaal on his phone; Telegram to issues |
| scripts (never-commit, live checks) | 9 | CI |

## What moves to Notion (four databases)

| Notion database | From | Fields |
|---|---|---|
| **Tasks** | open issues | Title, Owner (IMan / Zaal), Status (open, waiting on Zaal, done), Due, Default, Link to the GitHub issue |
| **Projects** | projects/*.md | Name, State, Live link, Repo, Due, Next, related Tasks |
| **Drafts** | drafts/ | Title, Type (post, prep, fill-in), Status (draft, waiting on Zaal, sent), Date |
| **Daily updates** | updates/ | Date, Done, Waiting on Zaal, links |

Plus three pages: Front desk (README), Status today (STATUS), Timeline.

Fill-in docs (like the team page list) work better in Notion: Zaal edits a table on his phone instead of a GitHub file.

## What stays in GitHub

- Code, PRs and reviews (every repo).
- The desk bot (Telegram messages become issues) and idesk.thezao.com.
- STATUS.md and today's update file: RewindZ's call whisper, the car answers and ZAO Drive read them from the repo.
- Zaal's Claude reads the desk by its CLAUDE.md rules; changing that is its own PR.
- The never-commit secrets check.

## How (two steps)

1. **One-way sync, nightly:** a small script reads GitHub (issues, projects, drafts, updates) and writes the four Notion databases, each row linking back to GitHub. Needs a Notion internal integration token for the ZAO DEVZ workspace (made in Notion settings by an admin, kept out of chat and git) and the four databases shared with it.
2. **After two weeks:** if Zaal works from Notion, flip the Tasks database to the source of truth and have the desk bot write there; if not, keep GitHub and Notion stays the reading view.

## Open for Zaal

- Notion first for tasks, or Notion as the nice view of GitHub (default: the view, step 1 only).
- Who makes the integration token (needs a Notion workspace admin).

Sources: ZAODEVZ/iman-desk (counts read 17 Nov), its CLAUDE.md, zao-craig local whisper and car hooks, zao-drive.

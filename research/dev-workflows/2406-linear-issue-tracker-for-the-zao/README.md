---
topic: linear-issue-tracker-for-the-zao
type: research
status: draft
last-validated: 2026-11-14
related-docs: [2405]
original-query: "Zaal DM 23843-23844 (3 Nov 2026): what is linear. research linear and how we can use it for the ZAO to log issues as well"; update for Zaal 13 Nov via iman-desk #134: "have iman research what linear does and how we can use it"
tier: standard
---
# 2406 - Linear: what it is, and whether the ZAO should log issues there (TEST on one team, keep GitHub Issues as the record)
**Verdict:** TEST, not a move. Linear is a fast issue tracker with boards, cycles and a GitHub sync. The free plan caps at 250 issues and 2 teams, and the ZAO already has more than that open across GitHub (iman-desk alone has 57). GitHub Issues stays the record because ZOE, the desk site and the for-iman / for-zaal labels all read it. If Zaal wants Linear's view, run one team (ZAO DEVZ) synced with GitHub for two weeks, then decide.
From IMan, 4 Nov 2026

## What it is
- Linear (linear.app): an issue tracker for software teams. Issues, projects, cycles (one or two week sprints), roadmaps, a triage inbox, keyboard first, very fast.
- Integrations: GitHub (links PRs and commits to issues, moves status when a PR opens or merges), Slack, Figma, Sentry, Zapier, an API and an MCP server, so Claude Code can read and write issues.
- Agents can be assigned Linear issues (Codex, Cursor, Devin, Claude through MCP). Orca (doc 2405) also opens Linear issues as worktrees.

## Price (third party sources, 2026; check linear.app/pricing before paying)
| Plan | Price | Limits |
|---|---|---|
| Free | $0 | 250 issues, 2 teams, 10 MB uploads; one tracker says GitHub and Slack moved off Free in April 2026, unconfirmed |
| Basic | $10 per user per month | no issue cap |
| Business | $16 per user per month | more teams, insights, guests |

## Checked on linear.app, 14 Nov 2026
- **Prices (linear.app/pricing):** Free $0; Basic $10 per user a month and Business $16 per user a month, both billed yearly; Enterprise custom.
- **Free plan:** 250 issues, 2 teams, unlimited members, 10 MB uploads. "Integrations", "API and webhook access", "MCP access", "Agent platform" and "Linear Agent" are all marked Included on Free. "Slack intake" is not. The pricing page does not name GitHub separately, so whether the GitHub sync is on Free is still unconfirmed.
- **MCP server:** https://mcp.linear.app/mcp (read and write) or /mcp/readonly. OAuth 2.1, or a Linear API key as a Bearer token; a read-only key gives read-only access. Lets Claude Code find, create and update issues, projects and comments.

## What each piece would do for us
| Piece | What it would do | We already have |
|---|---|---|
| GitHub sync | A Linear issue moves when its PR opens and merges | GitHub Issues + PRs do this natively |
| MCP | Claude Code logs and closes issues from the terminal | gh CLI on iman-desk does the same |
| Agents on issues | Assign an issue to an agent, it opens a PR | Desk issues are already worked by our Claude terminals |
| Cycles | Two-week sprint view with carry-over | Nothing: the real gap |

## Compared with what we use now
- **iman-desk issues:** the record Zaal reads (desk site, ZOE's daily file, Telegram desk bot all read GitHub). Moving them breaks three readers.
- **Cowork board (thezao.xyz/todo):** Zaal's own task board with Telegram nudges. Linear would be a third board.
- **GitHub PRs:** Linear only links to them, it does not replace them.
- **Count:** iman-desk alone has about 45 open issues; the Free cap of 250 fills fast across the estate.

## Recommendation (14 Nov)
**SKIP as the record, keep GitHub.** Linear's only real win for us is cycles, and three of our tools read GitHub. If Zaal wants sprints, a GitHub Project with an iteration field over the same issues gives a two-week view free. Revisit Linear only if a team outside the ZAO already lives there.

## The ZAO today
- Issues live in GitHub: ZAODEVZ/iman-desk (57 open; labels for-iman, for-zaal, hold, live-check), ZAOOS, sparkz, ZAOresearch, zao-fractal-bot.
- ZOE builds Zaal's daily file from GitHub and the vault; the desk site renders GitHub issues. Moving issues to Linear breaks both unless synced.
- A free board view already exists: GitHub Projects (kanban, roadmap, custom fields) over the same issues, no cap.

## How the ZAO could use it
| Use | Fit |
|---|---|
| Log every ZAO bug and ask in one place | GitHub Projects does it free over the issues we have; Linear free fills at 250 |
| Zaal logs issues from Telegram | already works: "tell Zaal" via ZOE and for-zaal issues; Linear would need a new bot |
| Members report bugs | Linear has an intake form; GitHub has issue templates, free |
| Sprint view for the DEVZ | Linear cycles beat GitHub's; this is the real gain |

## Next step
1. Zaal: yes or no to a two week test.
2. Yes: one free workspace, one team (ZAO DEVZ), GitHub sync on iman-desk only, IMan logs there for two weeks.
3. No: one GitHub Project "ZAO issues" across the repos, same view, no new tool.

Sources: https://linear.app/pricing (checked 14 Nov), https://linear.app/docs/mcp, https://linear.app, https://costbench.com/software/developer-tools/linear/free-plan, https://pricingsaas.com/companies/linear/diffs/2026W17, https://saascrmreview.com/linear-review/

---
topic: dev-workflows
type: research
status: research-complete
last-validated: 2026-11-17
superseded-by:
related-docs: "iman-desk #134 (research backlog)"
original-query: Zaal, 3 Nov 2026 13:58 ET (iman-desk #134) - Linear: what it is and how the ZAO can log issues in it
tier: QUICK
---

# 2523 - Linear for the ZAO: what it is, and whether we should log issues there

From IMan, Tue 17 Nov 2026. From the research backlog (iman-desk #134).

> **One line:** Linear is a fast issue tracker for software teams (keyboard-first, cycles, projects, triage, AI agents that pick up tickets). Its free plan is permanent but capped at **2 teams and 250 issues**. The ZAO already logs work in three places that cost nothing and already have our history: GitHub issues (iman-desk and each repo), the Co-Work board (thezao.xyz/todo) and ZOE. Verdict: **don't move.** If a dev team wants Linear later, try it for Sparkz only, synced to GitHub.

## What Linear is (Nov 2026)

| | |
|---|---|
| What | Issue and project tracker for product and engineering teams: issues, cycles (sprints), projects, roadmaps, triage inbox |
| AI | Linear Agent and an agent platform: coding agents (Cursor, GitHub Copilot, Sentry) can be assigned tickets like teammates and report back. Reports say the agent platform reached the free plan in 2026 |
| Free plan | Unlimited members, **2 teams, 250 issues**, 10 MB uploads; permanent, not a trial |
| Integrations | GitHub, Slack, email intake; sources disagree on whether GitHub sync is still on the free tier after an April 2026 change, so check the pricing page before relying on it |
| Telegram | No Telegram intake found |

## How the ZAO logs work today

| Where | What lands there |
|---|---|
| GitHub issues (iman-desk, every repo) | Zaal's asks to IMan, decisions, PR work; public history |
| Co-Work board (thezao.xyz/todo) | Team todos with owners, nudges from the cowork bot |
| ZOE (Telegram) | Zaal's captures and daily file |

## Verdict

1. **Keep GitHub as the source of truth.** 60 open desk issues already; 250 would fill Linear's free plan within weeks across all ZAO projects.
2. **No Telegram path** in Linear; our asks start in Telegram (ZOE, the desk bot), which already write to GitHub.
3. **If we try it:** one Linear team for Sparkz, GitHub sync on, so coding agents can take Sparkz tickets. Measure for a month, then decide.

Sources: [Linear changelog](https://www.linear.app/changelog), [Linear free plan 2026 (Costbench)](https://costbench.com/software/developer-tools/linear/free-plan/), [Linear pricing changes, week 17 2026 (PricingSaaS)](https://pricingsaas.com/companies/linear/diffs/2026W17), [Linear AI in 2026 (Sentra)](https://www.sentra.app/articles/linear-ai), [Linear review 2026](https://saascrmreview.com/linear-review/).

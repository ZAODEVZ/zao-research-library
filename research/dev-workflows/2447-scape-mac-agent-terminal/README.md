---
topic: dev-workflows
type: research
status: research-complete
last-validated: 2026-11-09
related-docs: 2442
original-query: scape.work (Zaal DM 25091, 25089 "Deep research")
tier: QUICK
---

# 2447 - Scape: a Mac app for running many coding agents

> **One line:** Scape is a paid macOS app that wraps a real terminal so you can run many Claude Code / Codex sessions side by side, with a manager agent, watchdogs, playbooks and tables. It overlaps almost entirely with Orca, which zorca runs on and which is free. Verdict: SKIP for The ZAO; Zaal can try the free 14 days on his Mac to compare with Orca.

## What it is

| Item | Detail |
|---|---|
| Maker | Scape Labs, Inc., founder Elliot Nash, bootstrapped, remote US team |
| What | "A wrapper around a real terminal" for CLI coding agents. Bring your own agent subscription; Scape is not an AI provider |
| Agents it runs | Claude Code, Codex, OpenCode, pi, omp, GitHub Copilot, Cursor, Kimi Code |
| Parallel work | Sessions in separate git worktrees, with worktree hooks |
| Argus | A manager agent that starts and watches child agents |
| Watchdogs | A supervisor per session for stuck agents and permission prompts |
| Playbooks | Multi-step automations: shell, AI prompts, HTTP, Scape tools. Triggers by webhook, integration change or calendar, each "armed by a human" first |
| Also | Code editor, browser, dev servers, SSH, tables (table / kanban / gantt), notes, on-device voice transcription, encrypted team chat |
| Integrations | GitHub, Jira, Slack, Notion, Linear, ServiceNow, Bugsnag, Datadog, custom HTTP |
| Data | Stored on your Mac, synced to iCloud |
| Platform | **macOS only.** Windows and Linux planned for 2027 |

## Pricing

| Plan | Price |
|---|---|
| Trial | Free 14 days, no account, no card, one per Mac |
| Pro | $99 a year ($8.25 a month) |
| Command | $199 a year; adds hosted webhook triggers, early access, a line to the founders |

## Scape vs what we run

| Need | Scape | Us today |
|---|---|---|
| Many agents in parallel, each in a worktree | Yes | Orca (free, MIT), zorca on top |
| Manager agent watching the others | Argus | Zaal's orchestrator lanes |
| Stuck-agent and permission watch | Watchdogs | Hooks and the bot observer |
| Automations and triggers | Playbooks | Hooks, Task Scheduler, GitHub Actions |
| Windows | No | IMan's desk is Windows |

## Verdict

| # | Do | Owner |
|---|---|---|
| 1 | **SKIP** as a ZAO tool: it does what Orca and zorca already do, costs money, and does not run on Windows | - |
| 2 | **TRY (optional):** Zaal runs the 14-day trial on his Mac for a week of real work. If Argus or Watchdogs beat zorca, take that idea into zorca, not the app | Zaal |
| 3 | **ADD** a row for Scape to the zao-harness "Pick a harness" table, so people can see the option | IMan |

## Sources

- [scape.work](https://www.scape.work/) (homepage with pricing), [what is Scape](https://www.scape.work/what-is-scape), [docs index](https://www.scape.work/docs)

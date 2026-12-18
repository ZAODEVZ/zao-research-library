---
topic: dev-workflows
type: research
status: research-complete
last-validated: 2026-11-09
related-docs: 528, 928, 2423, 2448, 2451
original-query: Zaal in OhnahjiU #tech-squad (9 Nov): "can u research a bit more about deepseek and pi" (after EyeSeeThru said coders use pi and DeepSeek's harness), plus Zaal DM 25157 (Shepherd, the "Git for agent runs" post)
tier: STANDARD
---

# 2452 - pi, DeepSeek Harness and Shepherd: what a good harness looks like, for zao-harness

> **One line:** pi and DeepSeek Harness (dsh) are the two "bare, plug-in" coding harnesses EyeSeeThru pointed to. Both are MIT and huge (about 121K and 277K GitHub stars). pi is the mature one: tiny core, extensions, no permission system (you sandbox it). dsh is two months old and in developer preview with breaking changes. Shepherd is different: a supervisor layer that makes agent runs reversible, early alpha, no Windows. For ZAO: keep Claude Code as the default, **TEST pi with a cheap model as the low-cost lane for members**, and build zao-harness guards as plain scripts any harness can use.

Checked on GitHub 9 Nov 2026 (stars, licence, last push) and from each README. Ownership history and benchmark numbers come from secondary sources and are marked.

## The three at a glance

| | pi | DeepSeek Harness (`dsh`) | Shepherd |
|---|---|---|---|
| Repo | earendil-works/pi (was badlogic/pi-mono) | deepseek-ai/deepseek-harness | shepherd-agents/shepherd |
| Licence | MIT | MIT | MIT |
| Stars (9 Nov) | ~121K | ~277K | ~2.5K |
| Age | since Aug 2025 | since 13 Aug 2026 | since Jun 2026 |
| Status | stable, v1 releases, daily pushes | **developer preview, breaking changes promised** | **early alpha** |
| What it is | Minimal coding agent you extend | Agent runtime where everything is a plugin (on Cordis) | Runtime that records an agent run as a Git-like trace you can fork, replay, revert |
| Runs on | Node 22.19+, Windows/macOS/Linux installers, Nix | Node, `npx @deepseek-ai/dsh web` (local web UI on port 3080) | Python 3.11+, macOS and Linux; **Windows unsupported (WSL)** |
| Models | Many providers, `/login` with a subscription or key | DeepSeek key, or any OpenAI-compatible endpoint (local models reported) | Wraps an agent, e.g. the `claude` CLI |

## pi

- **Small on purpose.** Default tools plus system prompt are reported under 1,000 tokens. No sub-agents or plan mode built in: "ask Pi to build what you want, or install a package".
- **Extend it four ways:** extensions (TypeScript), skills, prompt templates, packages. Thousands of community packages are listed on pi.dev.
- **Automate it:** interactive, print or JSON mode, RPC, or as a library (unified LLM API, agent core, TUI are separate packages).
- **No permission system.** It runs with your user's full rights. Their own docs give three sandboxes: a micro-VM extension (Gondolin), plain Docker, or OpenShell.
- New contributors' issues and PRs are auto-closed by default (reviewed daily).
- Ownership moved to Earendil (Armin Ronacher's company) in April 2026, with Mario Zechner still leading it (secondary sources). Doc 528 rated it earlier as pi.dev.

## DeepSeek Harness (dsh)

- **Everything is a plugin:** the model adapter, the tools and the agent loop can all be swapped (README, The New Stack).
- **Presets** (reported, not in the README): Standard (files, shell, web search, sub-agents, plan mode) down to Minimal (only bash and a file editor).
- **Local web UI** by default; read SAFETY.md before running.
- **Developer preview:** "THERE WILL BE COMPATIBILITY-BREAKING CHANGES." Anything built on it now may need rework.

## Shepherd

- Treats each agent step like a Git commit of the **live** run (files and process state, copy-on-write), so you can jump back to step 8 and carry on instead of restarting.
- A supervisor agent can watch the trace and revert a bad step before it lands. The work comes back as a **proposal you accept**; nothing touches your files until then.
- Not everything undoes itself: a database write needs an undo step set up in advance; a sent email or real payment can only be caught before it fires.
- Claimed result (from the X post, not checked): two agents on one codebase went from 28.8% to 54.7% pass rate with a live supervisor.
- Python, macOS and Linux only. IMan's PC is Windows, so it would run in WSL or on the VPS.

## What this means for zao-harness

EyeSeeThru's point (doc 2451) holds: coders want a small core and to add only what they need. zao-harness already has that shape: separate guards and skills you opt into.

| # | Do | Why |
|---|---|---|
| 1 | **Keep guards harness-neutral.** Ship each check as a plain script plus a git hook or CI step (as claims-paths and guard-wiring already are), not only as a Claude Code hook | Then a member on pi, dsh or Codex gets the same protection |
| 2 | **TEST a low-cost lane:** pi + a cheap model (DeepSeek or MiniMax) in Docker, on one real ZAO 101 task | Members cannot all pay for Claude. The tech-squad group runs on $100/yr plans (doc 2451) |
| 3 | **Write the sandbox rule into the onboarding:** pi has no permissions, so new members run it in Docker or a VM | Same lesson as Orca's skip-permissions default (doc 2423) |
| 4 | **WATCH dsh** until it leaves developer preview | Breaking changes promised |
| 5 | **WATCH Shepherd**; copy the idea now: work comes back as a proposal (a PR) a human accepts, never straight to main | That is already our PR rule; Shepherd adds rewind inside a run, useful later for long VPS loops (doc 928) |

## Verdict

**pi: TEST** as the cheap, extensible lane for members (sandboxed). **dsh: WATCH** (preview). **Shepherd: WATCH** (alpha, no Windows); its "proposal you accept" idea is already how we ship. Claude Code stays the default for ZAO builders.

## Sources

- github.com/earendil-works/pi README; github.com/deepseek-ai/deepseek-harness README; github.com/shepherd-agents/shepherd README (all read 9 Nov 2026; stars and dates from the GitHub API)
- The New Stack, "DeepSeek open sources an agent harness where everything is a plugin"; deepseek.com/en/harness; implicator.ai and taoofmac.com on pi (secondary)
- X post by @akshay_pachaar on Shepherd (via fxtwitter, 9 Nov 2026)
- OhnahjiU #tech-squad, 9 Nov 2026 (EyeSeeThru on harnesses; doc 2451)

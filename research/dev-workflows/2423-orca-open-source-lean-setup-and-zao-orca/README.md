---
topic: orca-open-source-lean-setup-and-zao-orca
type: research
status: draft
last-validated: 2026-11-05
related-docs: [2405, 2410]
original-query: "Zaal DM (5 Nov 2026): Let's learn more about the opensource. You should research too. Codex is available on info@thezao. Claude $100 on zao devz is available. We need to optimize. Research my zorca repo. I wanna make a zao orca: download, go to Codex, paste our GitHub for zao devz, do nothing else and immediately start helping us."
tier: standard
---
# 2423 - Orca, the open source side: MIT, full access by default, a lean Claude + Codex setup, and a one-download ZAO Orca
**Verdict:** USE, locked down. Orca is MIT, free, and ships daily. It launches Claude Code with `--dangerously-skip-permissions` and Codex with `--dangerously-bypass-approvals-and-sandbox` unless you change it, so set Agent Permissions to Manual on day one. For "ZAO Orca", the cheapest and fastest path is a starter repo plus an install script plus an `orca.yaml` in each ZAODEVZ repo. No fork, no plugin yet.
From IMan, 5 Nov 2026

Doc [2405](../../agents/2405-orca-agent-development-environment-community/) covers what Orca is and where its community lives. ZAOOS doc [2513](https://github.com/bettercallzaal/ZAOOS/tree/main/research/dev-workflows/2513-orca-ade-capabilities) covers the Orca CLI (19 of 234 commands used). This doc does not repeat them.

## Licence: MIT
- `LICENSE` says "MIT License, Copyright (c) 2026 Lovecast Inc." https://github.com/stablyai/orca/blob/main/LICENSE
- MIT lets us use it commercially, fork it, modify it, rebrand it and redistribute it. The only condition is to keep the copyright and licence text. https://opensource.org/license/mit
- The phone relay is in the same repo under `cloud/`, so the whole stack can be self-hosted. https://github.com/stablyai/orca/tree/main/cloud
- The names "Orca" and "Stably" are not covered by MIT. A fork would need its own name.

## Who maintains it, and how active (read 5 Nov 2026)
| Measure | Number | Source |
|---|---|---|
| Maintainer | Stably AI (legal name Lovecast Inc.), repo stablyai/orca | https://github.com/stablyai/orca |
| Created | 17 Mar 2026 | GitHub API |
| Stars / forks | 116,477 / 7,360 (114k on 3 Nov) | GitHub API |
| Contributors | about 608 | https://github.com/stablyai/orca/graphs/contributors |
| Open issues / open PRs | 4,448 / 3,855 | GitHub search |
| Releases | desktop v1.4.241 to v1.4.250 between 26 Oct and 5 Nov, so about one a day; Android app beta v0.0.64 | https://github.com/stablyai/orca/releases |
| Stack | TypeScript, Electron 43 | https://github.com/stablyai/orca/blob/main/package.json |

## How it works, in plain words
- **One repo, many folders.** Each task gets its own `git worktree`, a separate folder on its own branch. Agents cannot overwrite each other's files. https://www.onorca.dev/docs/model/worktrees
- **Agents are just terminals.** Orca opens a terminal in that folder and starts the agent's own CLI (Claude Code, Codex, OpenCode and 30+ others). "If it runs in a terminal, it runs in Orca." Orca is not a model. You pay the agents with your own plans. https://github.com/stablyai/orca#supported-agents
- **Logins stay with the agent.** Orca reads `~/.claude` and `~/.codex`. Extra Codex accounts get their own home folder under Orca's data. Orca has no account system of its own. https://www.onorca.dev/docs/agents/claude-code , https://www.onorca.dev/docs/agents/codex
- **Per-repo config.** An `orca.yaml` at the repo root sets a setup script, default tabs and shared folders. `.worktreeinclude` copies gitignored files like `.env` into each new worktree. https://www.onorca.dev/docs/model/orca-yaml
- **Telemetry: ON by default, anonymous.** It is PostHog Cloud (US) with a random local ID. It sends agent names, token counts and feature use. It never sends prompts, code, repo names, paths or IP. Turn it off in Settings, Privacy, "Share anonymous usage data", or set `ORCA_TELEMETRY_DISABLED=1` or `DO_NOT_TRACK=1`. https://www.onorca.dev/docs/telemetry
- **Auto-update ON** (stable channel). https://www.onorca.dev/docs/install

## "Full access by default": what agents get
- Source: unless you set your own args, Orca's default launch flags are the "Yolo" set: Claude `--dangerously-skip-permissions`, Codex `--dangerously-bypass-approvals-and-sandbox`, OpenCode `--dangerously-skip-permissions`. https://github.com/stablyai/orca/blob/main/src/shared/agent-launch/permissions/tui-agent-permissions.ts , https://github.com/stablyai/orca/blob/main/src/shared/agent-launch/choices/tui-agent-launch-defaults.ts
- With those flags an agent runs any command and edits any file your user account can touch, with no prompt. A worktree is a separate folder, not a sandbox.
- There is also an "auto" mode in source (Claude `--permission-mode auto`, Codex `--approve-for-me`). It sits between Yolo and Manual.
- **Lock it down:** Settings, Agents, Agent Permissions, pick **Manual**. This keeps each agent's own approval prompts. https://www.onorca.dev/docs/settings
- **Our rule (never private keys):** no keys or `.env` in any repo. `.worktreeinclude` copies `.env` into worktrees, so keep secret files gitignored and never list a wallet key there. Orca's Remote Server access link "grants access to this Orca runtime. Treat it like a password." https://www.onorca.dev/docs/remote-servers
- Plugins marked "Full access" run "their own code with your permissions". Treat third-party plugins as untrusted. https://www.onorca.dev/plugins/add

## Plugins: could we write a ZAO plugin?
- Yes. The catalog lists 89 plugins (43 official, 46 community): themes, languages, editors, icon sets, command and panel plugins, and remote or VM recipes. https://www.onorca.dev/plugins
- How to publish: put `orca-plugin.json` (manifest format 2) at the root of a public repo, run `pnpm validate:plugin`, add the GitHub topic `orca-plugin`, then push a `vX.Y.Z` tag. It is listed within about an hour. There is no form and no queue. https://www.onorca.dev/plugins/add , https://github.com/stablyai/orca/blob/main/docs/reference/plugin-authoring.md
- Catch: the plugin system is **Alpha**. Each user has to turn it on and enable each plugin, and the API "may change". https://www.onorca.dev/docs/settings
- One useful example is Grazr, which rotates Claude Code accounts when usage runs low. https://www.onorca.dev/plugins

## Mobile and VPS
- Phone app (iOS, Android APK, beta). It is a remote control: see agent status, answer "continue", commit, and switch accounts. Pairing goes through Orca Relay (needs sign-in) or your LAN. https://www.onorca.dev/docs/mobile
- VPS: there are two paths. SSH worktrees run agents on a remote box while the laptop shows the UI. A Remote Orca Server (`orca serve`, beta) keeps sessions running after the laptop sleeps, and Tailscale is the recommended network. Orca does not sell hosting. https://www.onorca.dev/docs/ways-to-run
- On a server, log the agents in on the server itself (`orca account add --agent claude|codex`). Laptop logins do not carry over. https://www.onorca.dev/docs/remote-servers

## Windows, and IMan's PC (Windows 10 1903, build 18362)
| Point | Fact | Source |
|---|---|---|
| Installer | `orca-windows-setup.exe`, signed through SignPath | https://github.com/stablyai/orca#install |
| SmartScreen | an open issue says Windows 10 can block it as "unknown publisher". Click More info, then Run anyway | https://github.com/stablyai/orca/issues/14317 |
| Terminal backend | builds below 18309 fall back to winpty and had spawn bugs (fixed 30 Oct). 18362 is above that line, so it gets ConPTY | https://github.com/stablyai/orca/issues/36317 , https://github.com/stablyai/orca/issues/24262 |
| ConPTY crash | Claude's PowerShell tool child processes crash with 0xE9 under the bundled ConPTY (open) | https://github.com/stablyai/orca/issues/11559 |
| Keys | after v1.4.250, Ctrl+Enter submits instead of reaching Claude Code (open) | https://github.com/stablyai/orca/issues/38537 |
| RAM leak | an AMD iGPU driver (`amdkmdag.sys` 31.0.24002.92) leaks exited processes. Fix: AMD's own driver, then Restart (not Shut down) | https://www.onorca.dev/docs/troubleshooting |
| Shell | set PowerShell under Settings, Terminal | https://www.onorca.dev/docs/install |
| Codex | can run from Windows or from a WSL distro | https://www.onorca.dev/docs/agents/codex |
| Volume | 1,258 open issues mention Windows. Search before filing | GitHub search |
| OS age | Windows 10 1903 left Microsoft servicing on 8 Dec 2020. Not an Orca blocker, but updating Windows removes a class of terminal bugs | https://learn.microsoft.com/en-us/windows/release-health/release-information |

## The video Zaal is watching
- "Orca ADE Review: 100K Stars, Free, and Full Access by Default", by Farid Talks AI & Tech. https://www.youtube.com/watch?v=G5eNLqFLUIM
- Verified from the page: the title and the channel only. The description and length could not be read from here.
- The title matches the facts above: the stars, the price (free), and the Yolo launch flags.

## How the ZAO should use it: lean setup
| Agent | Plan | Use it for |
|---|---|---|
| Claude Code | $100 plan on the ZAO DEVZ account (Max 5x, https://claude.com/pricing) | research docs, planning, multi-file features, PR reviews, anything that needs ZAO context (CLAUDE.md, memory) |
| Codex | the ChatGPT plan on info@thezao.com (Codex is included with paid ChatGPT plans, https://developers.openai.com/codex/pricing) | small fixes, tests, lint, a second opinion on a Claude diff, parallel grunt work |
| OpenCode | skip for now | it adds a third bill or key for no gain |

1. Install Orca. Turn telemetry off and set Agent Permissions to Manual.
2. Log in to Claude Code once (ZAO DEVZ) and Codex once (info@). Orca picks both up. Watch both meters in the status bar. https://www.onorca.dev/docs/agents/usage-tracking
3. One worktree per task, one agent per worktree. Fan one prompt out to both agents only for a hard bug, because that doubles the spend.
4. Claude writes and Codex reviews, or the other way round. A human merges.
5. Cost: Orca $0. Agents $100 a month (Claude) plus whatever ChatGPT plan info@ already pays. Nothing new to buy, which fits the 26 Oct lowest-overhead rule.

## zorca: what Zaal's repo is today
- https://github.com/bettercallzaal/zorca, "The ZAO orchestration layer for Orca". MIT, Python, 0 stars, last push 17 Oct 2026.
- It drives only Orca's public CLI (`orca terminal`, `orca host`, `orca environment`). It never patches Orca. https://github.com/bettercallzaal/zorca#readme
- What is public: `PLAYBOOK.md` (the operating rules), `gui/zorca-gui` and `zorca-gui2`, and a draft federation spec. The board UI runs on 127.0.0.1:7777 and :7778, and it expects `/opt/homebrew/bin/orca`, so it is Mac only as written. https://github.com/bettercallzaal/zorca/blob/main/gui/zorca-gui2
- What is private: about 109 tools in `zaal-dotfiles/bin` (lanes, lock, brief, watcher). The repo's own rule is that a public copy of a tool that is not the copy that runs is worse than none. https://github.com/bettercallzaal/zorca/blob/main/docs/REPO-LAYOUT.md
- Its six safety rails are worth reusing. Danger words like push, merge and credential are held for a human. Drafts are screened. The agent may not assert facts it cannot know. Auto-sent messages are marked. Delivery is checked. Only human text proves a human action.
- Gap: zorca runs Zaal's own fleet. It does not onboard anyone.

## ZAO Orca: download, sign in, help
Goal: a new person installs one thing, signs in to Codex or Claude, points it at ZAODEVZ, and is useful at once.

| Option | Effort | Upkeep | Verdict |
|---|---|---|---|
| A. Starter repo `ZAODEVZ/zao-orca`: a one-line install script (Orca, git, gh, Node, Codex CLI; Manual permissions; telemetry off) plus an `orca.yaml` and `AGENTS.md` in each ZAODEVZ repo | days | low, rides upstream updates | **DO FIRST** |
| B. ZAO Orca plugin: a ZAO theme, a "ZAODEVZ tasks" panel, quick commands | a week | medium, the API is Alpha | later, on top of A |
| C. Forked and branded build (MIT allows it) | weeks | high: about one upstream release a day to merge, plus our own code signing and updater | SKIP |

What A gives a newcomer:
- `orca.yaml` per repo: the setup script installs dependencies, and the default tabs open an agent and `git status`. https://www.onorca.dev/docs/model/orca-yaml
- `AGENTS.md` (Codex) and `CLAUDE.md` (Claude) per repo. They hold the house rules: zorca's six rails, no keys in repos, no em dashes in UI, and one PR at a time.
- A "start here" issue label on ZAODEVZ, so the agent's first prompt is "pick a start-here issue and open a PR". `issueCommand` in `orca.yaml` can template that prompt.
- The ZAO browser through Zen is the matching piece for the web side. See doc [2410](../2410-zen-browser-zao-browser-and-github-sponsors/).

What Zaal must decide:
1. Where the starter repo lives (`ZAODEVZ/zao-orca` suggested).
2. Newcomer access: fork and PR (safe, no org seat) or a ZAODEVZ member seat.
3. The default agent for newcomers: their own Codex or Claude plan. Our accounts are never shared.
4. The permission default for newcomers: Manual (recommended) or auto.
5. Whether any zorca tool is extracted public as the canonical copy, per its own rule.

## Sources
- https://github.com/stablyai/orca , https://github.com/stablyai/orca/blob/main/LICENSE , https://github.com/stablyai/orca/releases
- https://www.onorca.dev/docs/telemetry , /docs/settings , /docs/install , /docs/ways-to-run , /docs/remote-servers , /docs/mobile , /docs/model/orca-yaml , /docs/troubleshooting , /docs/agents/claude-code , /docs/agents/codex
- https://www.onorca.dev/plugins , https://www.onorca.dev/plugins/add
- https://github.com/stablyai/orca/blob/main/src/shared/agent-launch/permissions/tui-agent-permissions.ts
- https://github.com/bettercallzaal/zorca
- https://www.youtube.com/watch?v=G5eNLqFLUIM

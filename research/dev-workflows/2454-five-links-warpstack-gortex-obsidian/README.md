---
topic: dev-workflows
type: research
status: research-complete
last-validated: 2026-11-10
related-docs: 420, 2447, 2448, 2452
original-query: 5 links (Zaal DM 25239, 25251, 25253, 25258, 25259, 10 Nov overnight)
tier: STANDARD
---

# 2454 - Five links: Warpstack, Gortex, Obsidian skills, an agent-made trailer, an AI IDE

> **One line:** Two are worth a test this week. Warpstack is a day-old MIT kit for building our own Farcaster client where users keep their keys on their phone (fits the no-private-keys rule). Gortex is a local code map that lets agents read far less of a repo per question (cheaper ZAOOS sessions). The Obsidian repos are a COPY for the vault. The trailer post is a pattern we can repeat for MixZ. The AI IDE is a SKIP, we already run Orca.

## The five at a glance

| # | Link | What it is | Verdict |
|---|---|---|---|
| 1 | github.com/daemons404/warpstack | Building blocks for a Farcaster client, MIT, v0.1.0 | **TRY** |
| 2 | r/BestGitHubRepos: Gortex | zzet/gortex, code map for AI agents, Apache-2.0, 2.0K stars | **TRY** |
| 3 | r/SATNA_PROJECT: 5 repos so Claude already knows Obsidian | Ready-made Obsidian skills for agents | **COPY** |
| 4 | r/ClaudeGameDev: Fable 5.2 filmed and edited a game trailer by itself | An agent records the app, then cuts the video | **TRY** on MixZ |
| 5 | r/BestGitHubRepos: "AI native IDE for real 10x developers" | Another AI code editor | **SKIP** |

Note on sources: Reddit does not load on the desk PC. Items 3, 4 and 5 are read from the post titles and from the repos those titles point to, checked on GitHub on 10 Nov 2026.

## 1. Warpstack (TRY)

- daemons404/warpstack. MIT. TypeScript, with a Rust key vault. First commit 9 Nov 2026 ("Warpstack 0.1.0"), 5 stars, one contributor. The README credits the original design to horsefacts.
- What it is: seven packages, one app and a generator. `pnpm create warpstack-app my-app` gives a full Farcaster client plus its server in one folder.
- What works today: the phone app reads feeds, channels, profiles, threads and notifications, and posts, replies, likes, recasts and follows. iPhone and web. The web app is read-only for now.
- How it runs: Snapchain (Farcaster's own network) is the database. The server is a Cloudflare Worker, or runs locally with no Cloudflare account. No Neynar needed.
- Keys: the recovery phrase is typed into a native screen, used once and wiped. A separate posting key lives in the phone's Keychain. The server holds no key that can act as the user.
- Built for agents: a fast offline `pnpm check`, an AGENTS.md, and a "sealed core" (signing and wallet code) that only a human may change.

Why it matters for ZAO:
- Matches the rule from 4 Nov: users sign with their own wallet, we never hold keys.
- A "single-channel community client" is named as a use case. That is a ZAO app: the /zao channel, members, nothing else.
- Removes the Neynar bill and dependency from a ZAO client.

Risks: one day old, not audited, the README says to expect breaking changes before 1.0. No Android, no mini apps, no push notifications yet. iPhone build needs a Mac with Xcode and Rust.

Next step (about 1 hour, no Mac needed): run `pnpm create warpstack-app zao-client` on the desk PC, run `pnpm dev`, and see the web client read the /zao channel locally. Report what works. Do not ship anything on it before an audit or a 1.0.

## 2. Gortex (TRY)

- zzet/gortex. Apache-2.0. Go. 2,059 stars, pushed today. One binary for Windows, Mac and Linux. Runs fully local, telemetry off by default. Releases are signed.
- What it does: reads a repo (or several) into a graph of functions, classes, call chains and routes, then serves it to agents over MCP. The agent asks "what calls this" or "what breaks if I change this" and gets only that, instead of reading whole files.
- Claim: up to 50 times fewer tokens per answer. Their benchmark is public, we have not run it.
- `gortex init` wires up every coding agent it finds on the machine (Claude Code, Codex, Cursor and 16 more).
- Also has PR review tools (blast radius per PR, merge-order conflicts).

Why it matters for ZAO: ZAOOS is large and our agents spend most of a session reading files. Several repos in one graph also fits ZAOOS plus Sparkz plus MixZ.

Risks: 100+ MCP tools is a lot of tool text in the context window, so switch on only the few we need. The 50 times figure is the maker's number.

Next step: install on the desk PC, index ZAOOS, run the same three questions with and without it, and compare tokens used and whether the answers are right. If it holds, add it to zao-harness as an optional tool.

## 3. Obsidian repos for Claude (COPY)

The repos that this kind of list points to, all MIT unless noted:

| Repo | Stars | What it gives |
|---|---|---|
| kepano/obsidian-skills | 51K | From Obsidian's CEO. Skills that teach an agent the Obsidian CLI, Markdown, Bases and JSON Canvas |
| AgriciDaniel/claude-obsidian | 16K | Drop in a source, Claude reads it, links it and files it into the vault |
| eugeniughelbur/obsidian-second-brain | 5K | Agent memory kept as plain Markdown in the vault, shared across Claude Code, Codex and others |
| iansinnott/obsidian-claude-code-mcp | 360 | 0BSD. Connects Claude Code to open notes over MCP. Last push June 2025 |

COPY: install kepano/obsidian-skills for any agent that writes into the vault. It is the official one, small, and stops the agent from guessing the file formats. The other three are WATCH: they overlap with what ZOE already does with the vault.

## 4. Agent films and edits its own trailer (TRY on MixZ)

The post: Fable 5.2 made a game trailer alone, from recording to final cut. The pattern is simple and we already own most of it:

1. The agent drives the app in a real browser and records the screen (Playwright records video out of the box).
2. It reads its own footage as frames and picks the good moments.
3. It cuts and titles with ffmpeg, Remotion or HyperFrames (doc 420).

We have the pieces: the MixZ headless Chrome test already drives the desk, and the BetterCallZaal movie used Remotion.

Next step: a 30 second MixZ trailer made this way. Record a real mix on the desk, cut it, post it in ZAO DEVZ for review. Real use beats feature clips (doc 2453).

## 5. "AI native IDE for real 10x developers" (SKIP)

Another AI code editor posted in a repo-sharing subreddit. We run Orca with zorca on top (doc 2447), and Zaal named zorca the main harness on 5 Nov. A new editor would need to beat that, and nothing in the title says it does. SKIP unless a specific feature comes up.

## Actions

| # | Action | Owner |
|---|---|---|
| 1 | Warpstack: local web client reading /zao, report | IMan |
| 2 | Gortex: index ZAOOS, 3-question token test | IMan |
| 3 | kepano/obsidian-skills into the vault agents | Zaal (his vault) |
| 4 | MixZ 30 s trailer made by the agent | IMan |

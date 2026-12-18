---
topic: dev-workflows
type: research
status: research-complete
last-validated: 2026-11-09
related-docs: 420, 1057, 2440, 2447
original-query: 7 Reddit links (Zaal DM 25104-25110, 9 Nov overnight)
tier: STANDARD
---

# 2448 - Seven Reddit links: agent overwrites, HyperFrames, a 600-model studio, and more

> **One line:** Seven posts from AI and dev subreddits. One matters for our setup: two agents can both "save" and one silently wipes the other (COPY a check-before-write rule). One is a free tool we already rated (HyperFrames, now 81K stars). One goes on the ZAO 101 Learn page (90 days of cybersecurity). The rest are SKIP.

## The seven at a glance

| # | Post | What it is | Verdict |
|---|---|---|---|
| 1 | r/AgentsOfAI: one agent overwrites another's work even when both saves succeed | The "lost update" problem | **COPY** |
| 2 | r/BuildWithClaude: first motion graphics video made with Claude, no Remotion, HyperFrames | HeyGen's HTML-to-video tool, see doc 420 | **TRY** |
| 3 | r/tech_x: 90-day cybersecurity study plan | farhanashrafdev/90DaysOfCyberSecurity, MIT, 21K stars | **ADD** to /learn |
| 4 | r/BestGitHubRepos: Open Generative AI, 600+ models, 33K stars | Anil-matcha/Open-Generative-AI, MIT, runs on the paid MuAPI | **SKIP** |
| 5 | r/claudeskills: swarm-build | A 15-agent Claude Code skill, 1 star | **SKIP** |
| 6 | r/ClaudeCode: forklift driver now runs his own vibe-coded startup with Claude Code | A story post | **SKIP** (inspiration only) |
| 7 | r/vibecoding: "a tool to kill vibe-coded UI for good" | A maker teasing an unnamed UI tool | **WATCH** |

## 1. One agent overwrites another, and both saves "succeed"

Agent A reads a file. Agent B reads the same file. A saves its change. B saves its change on top of the old copy it read, and A's work is gone. Neither save fails, so nobody is warned.

This is the same family as two ZAOOS issues: #4113 (two lanes build the same fix in parallel) and #3338 (lane agents commit into a branch another lane is writing to).

What already protects us:
- Separate git worktrees per lane (Orca / zorca).
- The GitHub contents API needs the file's current `sha` to update it, so a stale write is refused. Our research pushes (zr-push) go through the Git Data API from a fresh branch.

What to COPY:
- **Check before write:** an agent that edits a shared file (a desk list, a board, a changelog) re-reads it right before saving and stops if it changed since it first read it. Same rule for a database row: update `where version = the one I read`.
- **Never two agents on one branch.** One branch, one writer.

## 2. HyperFrames (motion graphics from HTML)

- heygen-com/hyperframes: Apache-2.0, **81K stars**, started March 2026, very active.
- Write HTML and CSS, get a deterministic MP4. Has a Claude Code plugin (`npx hyperframes skills update`) and a free desktop Studio app for Mac, Windows and Linux. The Studio's Pro plan adds HeyGen's paid models; the framework is free.
- First covered in doc 420. We used Remotion for the BetterCallZaal movie.
- **TRY:** one short ZAO 101 or newsletter promo in HyperFrames next time we need a motion graphic, and compare it with Remotion on time and result.

## 3. 90 days of cybersecurity

- farhanashrafdev/90DaysOfCyberSecurity: MIT, 21K stars. A day-by-day plan with free resources, from networking basics to security tools.
- **ADD** it to the "Understand onchain" group on the ZAO 101 Learn page next to Web Security, after PR 29 is merged (one PR per topic).

## 4. Open Generative AI (600+ models)

- Anil-matcha/Open-Generative-AI: MIT, 33K stars. An image and video studio that sends every job through **MuAPI**, a paid API (white label from $49/month). The code is free, but the models are not.
- It sells itself as having "no content filters".
- **SKIP:** it is a front end for a paid service, and the unfiltered selling point is a risk for a community brand.

## 5. swarm-build

- Joona-t/swarm-builder-claude-cli-skill: 15 agents (6 Opus leads, 7 Sonnet specialists, 2 utility). 1 star, no licence.
- **SKIP:** 15 agents per build is the cost and collision problem from item 1, multiplied. Our rule is one agent per job unless the job splits cleanly (doc 1057).

## 6. The forklift driver

- A story post: someone with no dev background ships a startup with Claude Code.
- **SKIP** as research. It is the same message as ZAO 101's Learn page: you do not need to be a developer to build.

## 7. "A tool to kill vibe-coded UI"

- A maker teasing a design tool that makes AI-built sites look less generic. Only the title was available; no name or link to the tool.
- **WATCH:** if it ships with a name, check it against our UI rules (no em dashes, real copy, our own theme).

## Sources

- The 7 Reddit links in Zaal's DM (titles and summaries from the link previews)
- [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes), [farhanashrafdev/90DaysOfCyberSecurity](https://github.com/farhanashrafdev/90DaysOfCyberSecurity), [Anil-matcha/Open-Generative-AI](https://github.com/Anil-matcha/Open-Generative-AI), [Joona-t/swarm-builder-claude-cli-skill](https://github.com/Joona-t/swarm-builder-claude-cli-skill) (read through the GitHub API)

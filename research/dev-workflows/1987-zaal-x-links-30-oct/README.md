---
topic: dev-workflows
type: research
status: research-complete
last-validated: 2026-10-31
superseded-by:
related-docs: ""
original-query: "Zaal DM 23036, 23045, 23047, 23057-23059 (30-31 Oct 2026): six X links, 'Deep research'"
tier: STANDARD
---
# 1987 - Zaal's X links, 30-31 Oct: agent tooling, plus the X feed code

**Verdict: Act on the X algorithm (link 3): its live weights say replies, quotes and copy-link shares move a post, and mutes or "not interested" sink it, so write ZAO posts for that. Steal the error-discovery method from evals-skills (link 1) to check RewindZ, PlugZ and ZOE output. The rest: skip or watch.**

From IMan, Sat 31 Oct 2026. Sources: [ryrenz](https://x.com/ryrenz/status/2116094008917127541), [awe0_io 1](https://x.com/awe0_io/status/2116145533782040973), [xopensource](https://x.com/xopensource/status/2094938072706400286), [awe0_io 2](https://x.com/awe0_io/status/2116051591266697610), [roundtablespace 1](https://x.com/roundtablespace/status/2116119169431195713), [roundtablespace 2](https://x.com/roundtablespace/status/2116239965541769467). All six read through api.fxtwitter.com. Repo numbers from the GitHub API on 31 Oct.

Theme: four of the six (1, 2, 4, 5) are the same thing: add-ons that make Claude Code or Codex do more. Link 3 is about reach on X. Link 6 is a tutor app.

## Summary table

| # | Link | What it is | For ZAO |
|---|---|---|---|
| 1 | ryrenz | evals-skills: agent skills for testing your own AI output | **Steal** the error-discovery method |
| 2 | awe0_io (Deep research) | openai/codex: Codex CLI and its harness, Apache-2.0 | **Skip install** (already have Codex). Steal the memory design |
| 3 | xopensource (Deep research) | xai-org/x-algorithm: the real For You feed code, with live weights | **Use** the weights for every ZAO post |
| 4 | awe0_io | List of 6 agent repos | Skip all six for now; codebase-memory-mcp is the only one worth a later look |
| 5 | roundtablespace | editonny: talk-to-edit video skill | **Watch.** Needs Python, this PC has none |
| 6 | roundtablespace | DeepTutor: open-source AI tutor app | Skip; steal the course ideas for the FL Studio app |

## 1. evals-skills (ryrenz)

**Post:** Chinese-language post. Says evals-skills lets your coding agent help you build tests that fit your product, instead of running generic benchmarks or trusting an AI judge blindly. Start with evals-start; error-discovery samples your logs and builds a one-file labeling page; validate-evaluator checks an AI judge against human labels.

**What it is:** [ai-evals-course/evals-skills](https://github.com/ai-evals-course/evals-skills). 9 skills. Built by the team behind the Maven "AI Evals" course (Hamel Husain and Shreya Shankar, Parlance Labs). Apache-2.0, 1,676 stars, created 23 Jun 2026, last push 24 Oct. Free. The skills promote the paid course.

**How it works:** point the agent at a JSONL/CSV of bot outputs. error-discovery clusters them, picks a mixed sample, builds a single HTML review page (served by a Python stdlib server), you write free notes, the agent sorts notes into failure types. Only then do you write checks (write-code-eval) or an AI judge (write-judge-prompt), and calibrate it (validate-evaluator).

**For ZAO: steal.** The method fits our bots: dump a week of RewindZ / PlugZ / ZOE replies, read 30, name the failure types, then write checks. The review server needs Python, which this PC lacks, so copy the method (sample, note, group, then test), not the install.

## 2. openai/codex (awe0_io, "Deep research")

**Post:** "OpenAI open-sourced the whole Codex Harness! Not just the CLI, also Skills and the runtime." Links github.com/openai/codex. 2,871 likes, 215k views.

**What is true:** the repo is not new. Codex CLI has been open (Apache-2.0) since April 2025. 132k stars, 20.9k forks, Rust, pushed daily (last 31 Oct). What is new is that more of the harness now ships in it:
- **Standalone executor** (`codex-exec-server`): a small JSON-RPC server that runs commands in a sandbox. Added Sept 2026, shipped in release 0.166.0 on 29 Oct. This is most likely what the post is about.
- **app-server / app-server-daemon**: the backend the Codex desktop app and IDE plugins talk to. Has human-approval checkpoints for risky commands.
- **skills**, **plugins**, **hooks**, **agent-roles**: same idea as Claude Code skills and hooks.
- **memories**: two-phase memory. Phase 1 extracts notes from each finished session, phase 2 consolidates them. Skipped for sub-agents and throwaway sessions. Prompt templates are in the repo (`codex-rs/memories/write/templates`).
- **message-board** (new 21 Oct): channels where agents post to each other.
- Windows, Linux and macOS sandboxes, MCP client, Python and TypeScript SDKs.

**Cost:** code is free. Running it uses a ChatGPT plan (Plus, Pro, Business) or an OpenAI API key.

**How it works:** one Rust core (`codex-core`) runs the agent loop; the TUI, `codex exec`, the desktop app and the cloud all talk to it through app-server. Tools run through exec-server inside the sandbox.

**For ZAO: no new install. Steal two ideas.**
1. The memory pipeline: extract per session, then consolidate, and skip sub-agents. Our MEMORY.md is hand-kept and getting long. Their consolidation prompt is a model for trimming it.
2. The message board: one channel where agents post status. That is what ZOE link and the autopilot already do over Telegram; worth reading if we build agent-to-agent handoff.
Under Zaal's lowest-overhead rule, Codex stays the second tool next to Claude Code. Nothing here changes that.

## 3. xai-org/x-algorithm (xopensource, "Deep research")

**Post:** dated 1 Sept 2026 (older than the others). "2+ weeks of daily updates to the open-source X algorithm. We integrated a first public contribution, based on PR #55." 5.4M views.

**What it is:** [xai-org/x-algorithm](https://github.com/xai-org/x-algorithm). The code behind X's For You feed. Apache-2.0, 33,971 stars, Rust and Python, created 19 Jan 2026, a sync commit every day (last 31 Oct). Run by X/xAI. Production default values are copied into the repo by a cron job, so the numbers below are the live ones.

**PR #55:** by Pitchfork-and-Torch. Bug: when a reply and its parent landed in the same batch, the parent (from someone you follow) got the stricter out-of-network safety check and could be dropped. X did not merge the PR; they wrote their own fix (commit 6384ca7) and credited it. One merged PR out of the last 100.

**How the feed works:**
1. Candidates come from people you follow (Thunder) and from people you do not (Phoenix retrieval, SimClusters).
2. Filters remove posts older than 48 hours, already seen, muted words, blocked authors, and more.
3. A transformer (Phoenix) predicts how likely *you* are to do each action on each post.
4. Score = sum of (weight x predicted chance). Then: repeat posts from one author decay, out-of-network posts get a discount, and small new authors get a boost toward a target position.
5. Safety filtering can drop a post or show it behind a warning. Stricter rules apply when you do not follow the author.

**Live weights (home-mixer/params/param.rs, 31 Oct):**

| Action | Weight |
|---|---|
| Share via copy link | 20.0 |
| Reply | 5.0 (plus 15.0 boost when both follow each other) |
| Quote | 5.0 |
| Share via DM | 5.0 |
| Follow author | 4.0 |
| Share | 2.0 |
| Repost | 1.0 |
| Like | 0.66 |
| Link click | 0.2 |
| Report | -234 |
| Mute author | -58.8 |
| Not interested | -52.3 |
| Block author | -31.2 |

The repo warns: weights multiply the *predicted chance*, not counts, so "1 report = 468 likes" is wrong.

Other updates: 13 Oct, retrieval now favors posts people read to the end; 8 Oct, the ranker predicts time spent better. X also has an [Under the Hood](https://x.com/i/jf/under_the_hood) page that shows if your account or posts carry reach-limiting labels.

**For ZAO: use.**
- Write posts that get replies and quotes (questions, takes), and that people copy the link of (useful lineups, links worth saving). Likes count least.
- Mutual follows with artists matter: replies between mutuals get a large extra boost (15.0 on top of 5.0).
- Do not spam: repeat posts from one account decay, and a rising chance of mute or "not interested" weighs heavily against a post (weights -58.8 and -52.3, vs +0.66 for a like).
- Posts live about 48 hours in For You. Time posts to when the audience is on.
- Check ZAO and BetterCallZaal accounts on Under the Hood once.

## 4. Six agent repos (awe0_io)

**Post:** "6 AI Agent projects that went viral on GitHub, upgrade one agent to a fleet." Checked each:

| Repo | Stars | License, last push | What it is | For ZAO |
|---|---|---|---|---|
| [trailhq/Trail-Code](https://github.com/trailhq/Trail-Code) (was Graft) | 10,971 | MIT, 30 Oct | Code map plus team "learnings" for coding agents. Claims 46% fewer tool calls, 60% less time. Anonymous telemetry, opt-out | Skip. Claims are their own benchmark; our repos are small |
| [msitarzewski/agency-agents](https://github.com/msitarzewski/agency-agents) | 165,571 | MIT, 25 Oct | 230+ sub-agent prompt files by role | Skip. Prompt library; read one if we need a role |
| [DeusData/codebase-memory-mcp](https://github.com/DeusData/codebase-memory-mcp) | 47,881 | MIT, 31 Oct | Local MCP server, code as a knowledge graph, 17 tools, Windows build, no Docker | Later look, if ZAOOS gets too big to grep |
| [calesthio/OpenMontage](https://github.com/calesthio/OpenMontage) | 73,655 | **AGPL-3.0**, 28 Oct | Agent video production, 12 pipelines | Skip. AGPL and overlaps our Remotion setup |
| [Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach) | 106,979 | MIT, 25 Oct | One CLI to read X, Reddit, YouTube, Bilibili | Skip. Copies your Chrome logins into its own browser; our fxtwitter route works |
| [stablyai/orca](https://github.com/stablyai/orca) | 111,337 | MIT, 31 Oct | Desktop app to run many coding agents at once | Skip. 7,822 open issues; we run sessions fine already |

## 5. editonny (roundtablespace)

**Post:** "editonny is a free video editing skill for Claude Code and Codex. Cut pauses and mistakes, add captions, fix audio, reframe vertical, turn speech into animated scenes. Runs on your computer."

**What it is:** [soumatheusgomes/editonny](https://github.com/soumatheusgomes/editonny), by Matheus Gomes (Brazil). MIT for his code, third-party models keep their own licenses. 426 stars, created 19 Oct 2026, last push 21 Oct. Very new.

**How it works:** the skill transcribes with faster-whisper (local), finds pauses against the waveform, proposes settings and waits for your OK, renders with HyperFrames, and exports a checked MP4. 145 motion scenes bundled. No API key needed for local work.

**Needs:** Python 3.9+, uv, FFmpeg, Node 22.13+, Tesseract on Windows.

**For ZAO: watch.** Good fit for IMan's reels and Zaal's talking clips, but this PC has no Python and the project is 12 days old. Look again in a month. Our whisper.cpp plus Remotion route covers captions today.

## 6. DeepTutor (roundtablespace)

**Post:** "A personal AI tutor that can teach almost anything for free. Clone, set up your AI model, ask questions."

**What it is:** [HKUDS/DeepTutor](https://github.com/HKUDS/DeepTutor), by the HKU Data Intelligence Lab (the LightRAG team). Apache-2.0, 52,122 stars, v1.7.0 on 28 Oct, near-weekly releases. Self-hosted web app: upload documents, chat with citations, quizzes, learning paths, generated "books" and narrated video lessons.

**Cost:** free code, but you bring your own model key, so "free" means paying your AI provider.

**For ZAO: skip the app, steal ideas.** It is a heavy Python app. Two ideas fit Zaal's FL Studio course app: a daily practice question, and a learning path that unlocks the next lesson after a short check.

---
topic: dev-workflows
type: research
status: research-complete
last-validated: 2026-11-08
related-docs: 2440, 2435
original-query: "Instagram reel" (Zaal DM 25049): instagram.com/reel/DfS0h0Nqyi4
tier: QUICK
---

# 2442 - Five Claude Code tips (j.t.rivard reel), and which we already run

> **One line:** A reel listing five Claude Code tricks: long unattended runs, a second agent that checks the first, an auto compact setting, a tool for coordinating many agents, and his number one, `ultrathink`. We already run three of them. Verdict: COPY the second-agent check on every PR and `ultrathink` on hard jobs; SKIP the comment-for-DM gate.

## What the reel says

| Item | Detail |
|---|---|
| Who | j.t.rivard on Instagram, posted ~4 Nov 2026, 6.2K likes, 2.8K comments |
| Hook | "Comment LIST and I'll DM you all five commands" (the comments are people asking for the list) |
| Claim | Claude Code ran 690 hours straight and only stopped for a reboot |
| The five | 1) not named in the caption 2) a plugin where a second agent checks your agent's work 3) an auto compact setting for long runs 4) 690-hour runs 5) "Ultracode" for coordinating dozens to hundreds of agents |

**Update 8 Nov, video watched frame by frame.** The on-screen text gives the full list and the exact commands he typed:

| Rank | Command on screen | What he says it does |
|---|---|---|
| 1 | `ultrathink` (typed in the prompt) | Makes Claude Code think hardest before it answers; his favourite |
| 2 | Ultracode | Coordinates "hundreds of agents" on one job |
| 3 | `/autocompact 600000` | Lowers the auto compact point from 1 million tokens to 600,000, so long runs stay sharp |
| 4 | `/loop` with no fixed interval | Lets Claude pace its own repeats; his 690-hour run |
| 5 | `/plugin enable cc-plugin-you-should-know@builtin...` (name cut off on screen) | A plugin where "an agent watches your agent" and tells it when it is wrong |

"Ultracode" and the exact plugin name are as shown on screen; we did not check them against Claude Code's docs.

## What we already have

| Tip | Us today | Action |
|---|---|---|
| Second agent checks the work | Claude Code's built-in `/code-review` (and `/code-review ultra` for a multi-agent cloud review) | COPY: run `/code-review` on every PR before asking Zaal to merge |
| Auto compact on long runs | Claude Code auto compacts when context fills; on by default | Already on, nothing to do |
| Very long unattended runs | We already run long builds and research jobs; the PC overheating is the real limit, not the tool | Keep heavy jobs one at a time |
| Many agents at once | Claude Code subagents and parallel sessions | Use only when a job splits cleanly; each one costs |
| Number one: `ultrathink` | Works in our Claude Code too | COPY: use it on hard bugs and research, not on small jobs (it costs more) |

## Verdict

- **COPY** the second-agent review as a standing step on our PRs. Cheap, catches bugs before Zaal sees them.
- **SKIP** commenting for the list. It is engagement bait, and the other four are already in our setup.

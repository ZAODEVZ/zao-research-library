---
topic: dev-workflows
type: research
status: research-complete
last-validated: 2026-11-16
superseded-by:
related-docs: "1002, 1003, 1005, 2509"
original-query: Zaal DM 26272 (15 Nov 2026) and 26457-26458 (16 Nov) - research n8n's new agent node
tier: STANDARD
---

# 2511 - n8n Agents: the new agent type, what it is, and whether ZAO needs it

From IMan, Mon 16 Nov 2026.

> **One line:** n8n launched **Agents** on 25 Sept 2026: you describe a goal, pick a model, attach tools and workflows, and the agent works out the steps itself, with memory, sessions, approvals and channels (Telegram, Discord, Slack, Linear, schedules) built in. A new **Message an Agent** node lets any workflow call one. The old AI Agent node is unchanged. It is still in preview. For ZAO it overlaps with ZOE, RewindZ and PlugZ, so the call is: watch it, test it once, don't move anything onto it yet.

## What shipped

| | |
|---|---|
| Announced | 25 Sept 2026, n8n blog "Introducing n8n Agents" |
| What it is | An agent you set up once in plain language and use anywhere: goal + model + tools + workflows. It plans its own steps |
| Built in | Memory (session by default, can remember across sessions), stored and resumable sessions, versions, approvals, channels |
| Channels | Slack, Telegram, Linear, Discord, schedules; any workflow can call it |
| Tools | MCP servers, n8n nodes, workflows, sub-agents, skills, knowledge files (CSV, PDF, Markdown, TXT; knowledge on Cloud) |
| Approvals | A tool marked sensitive pauses the agent for Approve / Reject; each tool runs with its own credential |
| New node | **Message an Agent**: sends the agent a message built from workflow data, passes its answer to the next node |
| AI Agent node | Unchanged. Still the right pick when the AI step sits inside a fixed process |
| Cost | One agent turn = one execution; tool calls to workflows and sub-agents do not count separately |
| Status | **Preview**: "can make mistakes, and their behavior may change" |

## Self-hosted (free Community edition)

- Available on all plans from **n8n 2.32.3**, no license key, on by default (Settings > Agents to switch off). Tested by a third party on 2.43.8 Community.
- The npm package needs **Node.js 24+**.
- Telegram / Discord channels need a public `WEBHOOK_URL`.
- Cross-session memory needs an OpenAI credential; self-hosted knowledge bases need a Daytona sandbox.
- **Queue mode is not supported** for agents yet: run regular mode.
- Ollama is not in the provider list.

## Agents vs the AI Agent node

| Use | When |
|---|---|
| AI Agent node | The AI step is one box in a fixed flow (classify, summarize, route). Needs at least one tool sub-node |
| Agents | The work is open-ended, or people chat with an assistant that picks its own tools |
| Message an Agent | A fixed workflow hands one open-ended step to an agent and continues with the answer |

## For ZAO

What we already run covers most of what Agents does:
- **ZOE** already answers Zaal on Telegram, and its Discord side is built (ZAOOS doc 2685), with memory, tools and Approve buttons.
- **RewindZ** records calls and writes notes; **PlugZ** handles intros. Both live in ZAO Music.
- Doc 1005's stance still holds: prove one n8n workflow cheaply before expanding. The lowest-overhead rule (26 Oct) says no new tool unless it beats Claude Code / Codex.

Where it could earn a place:
1. **Glue, not a brain:** a fixed n8n workflow (for example a new Paragraph post or a new WaveWarZ battle) that uses **Message an Agent** for the one open step (write the post copy, pick the clip) and then posts behind an approval.
2. **A no-code agent for the team:** someone without a terminal could build a small Telegram helper (an event FAQ) without touching ZOE's code.
3. **Approvals on sensitive tools** are the right shape for anything that posts or pays.

What not to do:
- Do not put ZOE on it, or run a second bot on ZOE's Telegram or Discord token (two pollers on one token both answer).
- Do not build on it while it is in preview for anything Zaal relies on.

## Verdict

Watch, then one test. If n8n is running for ZAO, upgrade to 2.32.3+ and try one Message an Agent step inside an existing workflow, approvals on. If n8n is not running, there is no reason to start it for this.

Sources: [Introducing n8n Agents (n8n blog)](https://blog.n8n.io/introducing-n8n-agents/), [n8n community announcement](https://community.n8n.io/t/introducing-n8n-agents-a-new-way-to-build-agents-you-set-up-once-and-use-anywhere/306323), [Agents vs AI Agent node on self-hosted n8n (DEV Community)](https://dev.to/crypteasensei/n8n-ai-agent-tutorial-2026-the-new-agents-feature-vs-the-ai-agent-node-on-free-self-hosted-n8n-22ce), [n8n AI tutorial docs](https://docs.n8n.io/advanced-ai/intro-tutorial/).

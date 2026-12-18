---
topic: agents
type: research
status: research-complete
last-validated: 2026-11-10
related-docs: 2428, 2435, 2454
original-query: "how do i do agents on vercel" (Zaal, 10 Nov 2026, iman-desk 183)
tier: STANDARD
---

# 2455 - Running AI agents on Vercel, and which ZAO bots should move

> **One line:** Vercel can run webhook bots and scheduled jobs well, but jobs every 5 minutes need Pro (USD 20/month). Move the daily security-check runner first, then the ZAOstock Team Bot. Voice, audio, tmux and LiveKit stay on the VPS. Nothing moves without Zaal's yes.


Checked against live Vercel pages on 10 Nov 2026. Source numbers like [S3] point to the list at the end. "Not verified" means no live page confirmed it.

## Summary

1. Vercel can now run agents end to end: Functions (Fluid Compute) for webhooks, Schedules/Cron for timers, Workflows for long jobs, Sandbox for generated code, Chat SDK for Telegram/Discord/Slack.
2. Hobby (free) cannot run jobs every 5 minutes. Cron Jobs on Hobby run once per day. The newer Schedules beta allows every 15 minutes at best, capped at 5,000 runs a month. Every 5 minutes needs Pro.
3. Pro is USD 20/month and includes USD 20 of usage credit. One busy Telegram bot with 35 scheduled jobs is estimated at about USD 6 of usage, so it fits inside the credit. Model tokens are extra.
4. Two bots are a clean fit: the daily security-check runner and the ZAOstock Team Bot. ZOE can move later but it is a rewrite. Voice, audio, tmux and LiveKit workloads stay on the VPS.
5. Proposal: move the security-check runner first, then ZAOstock Team Bot. Nothing moves without Zaal's yes.

## 1. What Vercel offers for agents today

| Product | What it is | Hard limits | Hobby | Pro |
| --- | --- | --- | --- | --- |
| AI SDK | Open-source TypeScript library. `ToolLoopAgent` runs the model and tool loop. MCP via `createMCPClient` in `@ai-sdk/mcp` (HTTP, SSE, stdio) [S17][S18] | Loop ends on `stopWhen`. Default step count: not verified. Major version: not verified | Free library | Free library |
| AI Gateway | One API for many model providers, with failover, logs and budgets [S13] | Free tier: subset of models, lower rate limits. BYOK needs purchased credits [S12] | Free monthly credit, amount not verified | Provider list price, zero markup [S12] |
| Fluid Compute (Functions) | Runs your code per request. Bills CPU only while code runs, not while waiting on the model [S4] | Max duration 300s Hobby, 800s Pro (1,800s beta). 4.5 MB request body. Read-only disk, 500 MB `/tmp` [S3][S20] | 4 CPU-hrs, 360 GB-hrs, 1M invocations per month [S5] | USD 0.128/CPU-hr, USD 0.0106/GB-hr, USD 0.60 per 1M invocations (iad1) [S1][S4] |
| Workflows | Durable multi-step code. Sleeps, waits for events, retries steps, survives deploys [S7] | 25,000 events and 10,000 steps per run. 50 MB payload. No limit on run or sleep length. Each step obeys Function limits [S8] | 50,000 events and 1 GB written per month [S8] | USD 0.02 per 1K events, USD 0.50/GB written, USD 0.50/GB-month kept [S8] |
| Queues (beta) | Durable topics with retries, at-least-once delivery [S9] | Message max 100 MB. Retention 60s to 7 days. Visibility timeout max 60 min [S10] | 1M operations per month [S10] | From USD 0.60 per 1M operations [S1] |
| Cron Jobs (legacy) | Calls a Function on a schedule. Being replaced by Schedules [S2] | 100 per project on every plan | Once per day, timing within the hour (up to 59 min late) [S2] | Once per minute [S2] |
| Schedules (beta) | Successor to Cron Jobs. Timezones, queue targets, schedules created at runtime [S6] | 16 KB payload | Every 15 min at most, 5,000 runs per month, 1,000 schedules [S6] | Every minute, 10,000 schedules [S6] |
| Sandbox | Isolated microVM for untrusted or model-written code [S11] | Hobby: 45 min session, 4 vCPU, 10 at once. Pro: 24 hr session, 8 vCPU, 10,000 at once [S11] | 5 CPU-hrs, 420 GB-hrs, 5,000 creations per month [S11] | USD 0.128/CPU-hr, USD 0.0212/GB-hr [S11] |
| Daemons (beta) | Always-on container worker. Outbound only. Vercel restarts it if it crashes [S14][S15] | No inbound HTTP or TCP. No persistent disk. Production only. No autoscaling [S15] | 5 CPU-hrs and 420 GB-hrs per month, then all daemons stop. One 2 GiB instance uses that up in about 9 days [S15] | Billed for CPU and memory. Rates: not verified. Cap 16 vCPU and 32 GiB at once [S15] |
| Vercel Agent | Vercel's own assistant: code review, incident investigation, chat. It is not a host for your bots [S16] | 50 free chat messages per member per day (beta) [S16] | Not available [S1] | Provider token cost plus USD 0.25 per 1M tokens [S16] |
| Hosted "agents" product | No separate hosted agent runtime found. `eve` is Vercel's open-source agent framework. It deploys onto Functions, Workflows, Sandbox and Blob [S19] | Limits of the products it uses [S19] | Billed as the products it uses | Billed as the products it uses |
| Chat SDK | Open-source (MIT) bot library. One codebase for Slack, Telegram, Discord and more [S21][S22] | Needs shared state (Redis or Postgres). Telegram: webhook on serverless. Discord: normal messages need the Gateway [S22][S23][S24] | Free library | Free library |

## 2. What it costs

| | Hobby | Pro |
| --- | --- | --- |
| Price | USD 0 | USD 20/month, one deploying seat included, extra seats USD 20 each [S25] |
| Usage | Fixed monthly quotas. Cannot buy more [S1] | USD 20 monthly credit, then pay as you go [S25] |
| Jobs every 5 minutes | **No.** Cron: daily only. Schedules: 15 min at best [S2][S6] | Yes, down to every minute [S2][S6] |
| Function timeout | 300s | 800s (1,800s beta) [S3] |
| Commercial use | Not allowed. Donations do not count as commercial [S26] | Allowed |
| Over the limit | Feature blocked, usually for 30 days [S5] | Billed. Optional budget can pause all projects [S27] |

**Rough estimate, one always-on Telegram bot on Pro.** Assumptions (mine, not measured): 300 messages a day, 20 jobs every 5 minutes, 10 every 30 minutes, 5 daily, default 2 GB memory, 0.2s CPU per run, 3s per job and 15s per message of wall time.

| Item | Arithmetic | Monthly |
| --- | --- | --- |
| Invocations | (300 + 5,760 + 480 + 5) x 30 = about 196,000. 0.196M x USD 0.60 | USD 0.12 |
| Active CPU | 196,000 x 0.2s = 10.9 hrs x USD 0.128 | USD 1.39 |
| Memory | (187,000 x 3s + 9,000 x 15s) = 193 hrs x 2 GB = 387 GB-hrs x USD 0.0106 | USD 4.10 |
| Total usage | | **About USD 5.60, inside the USD 20 credit** |

So the bill is about **USD 20/month flat**, plus Claude tokens (list price through AI Gateway, or the existing Anthropic key). The same load does not fit Hobby: it needs 10.9 CPU-hrs (Hobby has 4) and 387 GB-hrs (Hobby has 360), before the cron frequency rule even applies.

## 3. The honest limits

| Limit | What it means for us |
| --- | --- |
| No long-lived process in Functions | Telegram long-polling becomes a webhook. In-process `node-cron` becomes Schedules or Cron entries. Telegram allows polling or webhook per bot token, never both, so each cutover is a switch [S23] |
| No local disk state | Disk is read-only except 500 MB `/tmp`, which does not persist [S20]. ZOE's ring buffers and monthly archives must move to Supabase or Blob |
| Cold starts | Idle functions start cold. Functions unused for 2 weeks are archived and the next start is at least 1 second slower [S20]. Fine for chat bots |
| Timeouts | 300s Hobby, 800s Pro per request. Longer work must be split into Workflow steps [S3][S8] |
| Persistent connections | Discord Gateway on Functions is a workaround: a cron every 9 minutes holds a 10 minute listener, Pro only [S22][S24]. Voice is not covered |
| Free-plan quotas | Going over a Hobby quota blocks that feature, usually for 30 days. Sustained overuse can pause deployments. Paused projects never resume on their own [S5][S28] |
| Beta products | Queues, Schedules and Daemons are beta. Limits and prices may change [S6][S9][S15] |

## 4. Keep or move, per bot

| Bot | Line | Reason |
| --- | --- | --- |
| Security-check runner | **Move** | One daily job, no users, no state. Fits Hobby's once-per-day cron. Use Sandbox if it must clone and scan a repo |
| ZAOstock Team Bot | **Move** | Commands in, database out. Standard Chat SDK Telegram webhook. A daily /digest fits a daily cron |
| ZOE (@zaoclaw_bot) | **Keep for now, move later** | Possible on Pro, but a rewrite: polling to webhook, 37 node-cron jobs to Schedules, disk memory to Supabase or Blob. Do it after a smaller bot proves the pattern |
| Devz bot | **Do not move alone** | Being folded into ZOE. It follows ZOE |
| ZAO Orchestration Bot | **Keep on VPS** | Needs tmux sessions and local repos on that machine |
| ZAO Fractal bot | **Keep on VPS** | Needs a persistent Discord Gateway and voice. Vercel's Gateway workaround covers text only |
| RewindZ (@zaorewind_bot) | **Keep on VPS** | ffmpeg and large local audio files. Functions have a 4.5 MB body limit and no disk [S3] |
| PlugZ | **Keep on VPS** | Streams audio into voice channels. Needs a long-lived voice connection. Daemon support for this: not verified |
| LiveKit server | **Cannot move** | An SFU needs inbound media traffic. Daemons allow no inbound traffic and Functions are request-based [S15] |

## 5. Proposal

Nothing here happens without Zaal's yes.

1. **First, smallest move:** the security-check runner. One daily job, no user impact if it fails, and the VPS copy stays as fallback for two weeks. Cost on Hobby: USD 0.
2. **Second:** ZAOstock Team Bot on Chat SDK with a Telegram webhook. This proves the bot pattern on something low risk.
3. **Decide on Pro (USD 20/month) before touching ZOE.** ZOE's 5 minute jobs cannot run on Hobby at all.
4. **Stay on the VPS:** Orchestration Bot, Fractal bot, RewindZ, PlugZ, LiveKit. The VPS is not going away, so this is a split, not a migration.
5. **Check first:** ask Vercel support whether The ZAO counts as non-commercial for Hobby [S26].

## Sources

All checked 10 Nov 2026.

- [S1] https://vercel.com/pricing
- [S2] https://vercel.com/docs/schedules/cron-jobs/usage-and-pricing
- [S3] https://vercel.com/docs/functions/limitations
- [S4] https://vercel.com/docs/functions/usage-and-pricing
- [S5] https://vercel.com/docs/plans/hobby
- [S6] https://vercel.com/docs/schedules/limits
- [S7] https://vercel.com/docs/workflows
- [S8] https://vercel.com/docs/workflows/pricing
- [S9] https://vercel.com/docs/queues
- [S10] https://vercel.com/docs/queues/pricing
- [S11] https://vercel.com/docs/sandbox/pricing
- [S12] https://vercel.com/docs/ai-gateway/pricing
- [S13] https://vercel.com/docs/ai-gateway
- [S14] https://vercel.com/docs/background-workers
- [S15] https://vercel.com/docs/daemons/limits
- [S16] https://vercel.com/docs/agent/pricing
- [S17] https://ai-sdk.dev/docs/agents/overview
- [S18] https://ai-sdk.dev/docs/ai-sdk-core/mcp-tools
- [S19] https://vercel.com/docs/frameworks/agents/eve
- [S20] https://vercel.com/docs/functions/runtimes
- [S21] https://vercel.com/docs/chat-sdk
- [S22] https://vercel.com/docs/chat-sdk/adapters
- [S23] https://chat-sdk.dev/adapters/official/telegram
- [S24] https://chat-sdk.dev/adapters/official/discord
- [S25] https://vercel.com/docs/plans/pro-plan
- [S26] https://vercel.com/docs/limits/fair-use-guidelines
- [S27] https://vercel.com/docs/spend-management
- [S28] https://vercel.com/kb/guide/why-is-my-account-deployment-blocked
- Also read: https://vercel.com/docs/fluid-compute and https://vercel.com/kb/guide/vercel-daemons

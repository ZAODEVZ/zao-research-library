---
topic: infrastructure
type: research
status: research-complete
last-validated: 2026-09-24
superseded-by:
related-docs: ""
original-query: "Vercel over-limit warning"
tier: STANDARD
---
# 1904 - Vercel over-limit: the exact fix, for Zaal

From IMan, 24 Sept 2026. Follows the 23 Sept 19:45 UTC note.

## What is calling

The bots on the VPS, not the cowork site. In `bettercallzaal/ZAOOS`:

| Where | What | Now |
|---|---|---|
| `bot/src/lib/cowork.ts:336` | `startCommandPoller(handlers, intervalMs = 20_000)` | GET `/api/v1/bots/commands` every **20 s**, per bot |
| `bot/src/index.ts:663` | `startHeartbeat(60_000, ...)` (zaostock-bot) | POST `/api/v1/bots/heartbeat` every **60 s** |
| `bot/src/zoe/index.ts:4220` | `startHeartbeat(60_000, ...)` (zoe-bot) | every **60 s** |

About 4 calls a minute per bot, day and night. Measured 23 Sept: 9.6K calls in 12 h on za-ocowork, 1.1M in 30 days, the team limit is 1M.

## The change (three numbers)

- `cowork.ts:336`: `20_000` to `120_000` (commands every 2 min)
- `index.ts:663` and `zoe/index.ts:4220`: `60_000` to `180_000` (heartbeat every 3 min)

Per bot: 4 calls a minute becomes about 0.8. **Roughly 80% fewer calls**, so about 1.1M a month becomes about 230K, well under the limit, and CPU falls with it.

## What it costs

- A command sent from the /bots page waits up to 2 min to be picked up, instead of 20 s.
- Nothing shows a bot as down: `/api/v1/bots` treats a bot as online for 10 min after a heartbeat (`ONLINE_WINDOW_MS`), the HUD also 10 min (`HARNESS_STALE_MS`). A 3 min heartbeat stays inside both.

## Why IMan did not open the PR

`bot/` deploys itself to the VPS on merge, and ZAOOS is your repo. Your call, your merge. If you would rather not touch the bots 9 days out, the other two options stand: move za-ocowork to another Vercel team, or go Pro until after 3 Oct.

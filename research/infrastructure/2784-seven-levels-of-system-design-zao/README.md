---
topic: infrastructure
type: explainer
status: research-complete
last-validated: 2026-12-13
superseded-by:
related-docs: 176, 093
original-query: "Zaal sent a reel (13 Dec 2026): 'The 7 levels of system design, explained simply'. Where does The ZAO sit on those levels, and what is the next one we would add?"
tier: STANDARD
---

# 2784 - The 7 levels of system design, and where The ZAO sits

> **Source:** an Instagram reel Zaal sent on 13 Dec 2026 (@_devoops, "The 7 levels of system design, explained simply").
> **Short answer:** most ZAO apps already sit at levels 2 and 6 for free, because Vercel and Supabase give us a separate database and a CDN out of the box. The one level we keep needing and keep building by hand is level 5, a queue for slow jobs. Zaal's new Pi setup is level 1, on purpose.

## The 7 levels (from the reel, in plain words)

| Level | What it is | When you need it |
|---|---|---|
| 1. One server | Code, database and files on one machine | Day one |
| 2. Separate database | The database gets its own machine | When the app and the data fight for the same box |
| 3. Load balancer | Several copies of the app, one box spreads the traffic | When one copy can't keep up |
| 4. Cache | Keep popular answers in memory (Redis), under 1 ms | When the same question hits the database over and over |
| 5. Queue | Slow jobs (emails, image resizing) go to a background worker | When a user waits on something they don't need to wait on |
| 6. CDN | Copies of images and pages in hundreds of cities | When users are far from the server |
| 7. Replicas and shards | Copies take the reads, then the data itself is split | When one database can't hold or serve it all |

The reel's own rule is the important one: you add each level the day something breaks, not on day one.

## Where our stack sits

| Level | The ZAO today |
|---|---|
| 1. One server | Zaal's Pi ("ansuz") runs his bots on one box since 13 Dec, reachable over Tailscale. Right for bots: cheap, private, one place to restart. |
| 2. Separate database | Every web app (thezao.xyz board, Sparkz, SONGCHAINN) keeps its data in Supabase, apart from the app. Already done. |
| 3. Load balancer | Vercel runs as many copies of each app as traffic needs. We never set it up, we just get it. |
| 4. Cache | Light, by hand: the HUD caches its site and PR checks for a minute (ZAOcowork PR 301). Nothing needs Redis yet. |
| 5. Queue | Built ad hoc each time: the social post queue, the research dispatch cron, the bot command queue in ZAOcowork (`bot_commands`). |
| 6. CDN | Vercel serves every page and image from the edge. Already done. |
| 7. Replicas and shards | Not needed. Our biggest tables are in the thousands of rows. |

## What this means for us

1. **Don't build levels we don't need.** Levels 3, 6 and most of 2 come with Vercel and Supabase. Level 7 is years away at our size.
2. **Level 5 is the one we keep rebuilding.** Three separate home-made queues today. If a fourth comes up (for example DJ ZAO rendering mixes, or Sparkz minting), use one shared pattern: a Supabase table of jobs plus a worker on the Pi, like `bot_commands` already does.
3. **The Pi is level 1 by design.** It is fine for bots. Anything public that fans hit stays on Vercel, so the Pi going down never takes a site down. The HUD's Site watch (PR 301) is how we see that from the phone.

## Sources

- The reel's caption, downloaded 13 Dec 2026.
- ZAOcowork `CLAUDE.md` (Supabase data layer, `bot_commands` queue) and PR 301.
- [Doc 176](../176-supabase-scaling-optimization/README.md), Supabase scaling.

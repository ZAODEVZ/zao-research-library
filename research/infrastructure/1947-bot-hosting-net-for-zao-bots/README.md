---
topic: infrastructure
type: research
status: research-complete
last-validated: 2026-10-26
superseded-by:
related-docs: "1904"
original-query: "Zaal, ZAO AGNETZ 22217-22220: 'Why. That's what bot hosting website is for' + bot-hosting.net/pricing, research this"
tier: STANDARD
---
# 1947 - bot-hosting.net for RewindZ, PlugZ and Lwimbo

From IMan, Mon 26 Oct 2026. Today the three ZAO bots run on IMan's PC, so they go down when it does (power, internet, reboot). The plan in AGNETZ was Cloudflare ($5/month plus a container, since PlugZ is not a pure Worker). Zaal asked why not a bot hosting site and sent bot-hosting.net.

**Answer: yes. Starter+ at $2.09/month runs all three bots and the observer. Test RewindZ voice on the free plan first.**

## Plans (bot-hosting.net/pricing, read 26 Oct, prices before tax)

| Plan | Month | Year | RAM | CPU | Disk | Deployments | Uptime target |
|---|---|---|---|---|---|---|---|
| Free | $0 | $0 | 256 MB | 25% | 512 MB | 1 | 99% |
| Starter | $1.39 | $13.90 | 1 GB | 50% | 5 GB | 2 | 99.9% |
| **Starter+** | **$2.09** | **$20.90** | **2 GB** | **100%** | **8 GB** | **4** | 99.9% |
| Advanced | $3.69 | $36.90 | 4 GB | 200% | 15 GB | 8 | 99.9% |
| Pro | $5.39 | $53.90 | 8 GB | 250% | 25 GB | 12 | 99.9% |

Free plan: no card, renew by hand every 4 days. Paid in credits (1 credit = 1 EUR, never expire).

## What our bots need (measured on IMan's PC, 26 Oct)

| Bot | RAM now | Data |
|---|---|---|
| Lwimbo | 204 MB | about 2 MB |
| RewindZ | 63 MB | about 1 MB |
| PlugZ | 57 MB | about 1 MB |
| Observer | 43 MB | under 1 MB |
| **Total** | **about 370 MB** | **about 4 MB** |

- Free (256 MB, 1 deployment) cannot hold all three. Fine for a one-bot test.
- Starter (2 deployments) is one short.
- Starter+ (4 deployments, 2 GB) fits the three bots plus the observer with room to spare.

## Against Cloudflare

| | bot-hosting.net Starter+ | Cloudflare |
|---|---|---|
| Price | $2.09/month | $5/month plus container use |
| Code changes | None. Same `node src/index.js`, same local JSON files | PlugZ needs Gateway + GuildMembers intent, resvg native, local files: has to run in a container, not a Worker |
| Deploy | From the private GitHub repo or an upload, shell in the container | Wrangler, container config |
| Restarts | Crashed processes restart on their own | Ours to set up |

## Facts that matter

- Node.js on every plan. Deploys from public or private GitHub repos. Shell access in the container.
- Run by Leo Andert, sole trader in France, online since 2021. Nodes in the EU and US. Backups encrypted, in France (OVHcloud).
- Terms ban self-bots, raid tools and anything that breaks a platform's terms; Discord bots must follow the Discord Developer Terms. RewindZ only records listed talkers, so keep it that way.
- Refund: full within 24 hours of paying.

## Not answered by the site

1. **ffmpeg and Discord voice (UDP).** RewindZ needs both to record calls. Not mentioned anywhere. This is the test.
2. Which Node.js version, and whether native modules (resvg for PlugZ cards) build there.
3. How secrets are stored (bot tokens go in environment variables, never in the repo).

## Next

1. Free plan, one deployment: RewindZ. Join a call, check that it records and the notes come out.
2. If voice works: Starter+ ($2.09), move PlugZ and Lwimbo, then the observer, one at a time. Stop each bot on IMan's PC before it starts on the host (two copies answer twice).
3. If voice fails: host PlugZ and Lwimbo there, keep RewindZ on the PC, or look at a VPS.

Money is Zaal's call: $2.09/month, or $20.90/year.

## Source

- https://bot-hosting.net/pricing
- https://bot-hosting.net/ (FAQ)
- https://bot-hosting.net/legal (terms, imprint)
- RAM measured from the running node processes on IMan's PC, 26 Oct 2026 14:50 CAT

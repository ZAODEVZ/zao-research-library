---
topic: farcaster
type: decision
status: research-complete
last-validated: 2026-11-29
superseded-by:
related-docs: "2738, 2736, 2666, 2418, 2498, 2378, 2386, 309, 304, 643, 2485"
original-query: "Zaal 2026-11-29 08:33 (order ORD-993): deep research Hypersnap vs Snapchain vs Neynar, and figure out a plan to move all things to Hypersnap. Plan only, nothing gets migrated."
tier: DEEP
---

# 2750 - Hypersnap vs Snapchain vs Neynar, and a plan to move ZAO things to Hypersnap

> **Goal:** Compare the three on 29 Nov 2026, list every ZAO thing that touches Farcaster (from code, not memory), and give a smallest-risk-first plan with a rollback for each step. **Plan only. Nothing was installed, changed or migrated, and no secret value was read.**

**This builds on, and does not repeat:** [2738 Hypersnap clients](https://github.com/bettercallzaal/ZAOOS/blob/main/research/farcaster/2738-terminus-hypersnap-clients/README.md) (clients, Terminus, Quilcast, live node figures 19 Nov), [2736 Sparkz build guide](https://github.com/bettercallzaal/ZAOOS/blob/main/research/farcaster/2736-sparkz-farcaster-hypersnap-build-guide/README.md) (the 12 Nov fork, HTTP-not-gRPC, client licences), [2666 hard fork protocol layer](https://github.com/bettercallzaal/ZAOOS/blob/main/research/farcaster/2666-hypersnap-hard-fork-protocol-layer-oct2026/README.md), [2418 state and feasibility, route table and node cost](https://github.com/bettercallzaal/ZAOOS/blob/main/research/farcaster/2418-hypersnap-state-and-zao-feasibility/README.md), [2498 Neynar surface after SIWN](https://github.com/bettercallzaal/ZAOOS/blob/main/research/farcaster/2498-neynar-2026-surface-after-siwn/README.md), [2378 ZOL Neynar dependency audit](https://github.com/bettercallzaal/ZAOOS/blob/main/research/farcaster/2378-zol-neynar-dependency-audit/README.md). Older in this repo: [304](../304-quilibrium-hypersnap-free-neynar-api/), [309](../309-snapchain-hypersnap-protocol-deep-dive/), [643](../643-hypersnap-run-a-node/), [2485](../2485-sparkz-as-a-hypersnap-client-open-source-clients-and-the-build/). Docs 2736, 2738, 2418, 2666, 2498, 2378 and 2386 are not yet in this repo (they live in ZAOOS), so those links point to GitHub.

**What is new here:** (1) a same-day measurement of both public nodes, which shows haatz is missing recent FID registrations; (2) Neynar's current plan table and the SIWN retirement; (3) a per-repo inventory taken from code across about 68 cloned repos; (4) the move order and rollbacks.

## Verdict (3 lines)

1. **Most ZAO reads can move to Hypersnap today, and several already have.** Writes through Neynar managed signers, sign-in, mini app catalog and search, and conversation summaries cannot move without new work, or at all.
2. **Do not call it "move everything".** Hypersnap and Snapchain are now two separate validator sets (fork on or about 2026-11-12), and haatz is missing FID registrations newer than about 19 Nov. Keep Neynar as the live fallback through every step.
3. **Start with read-only tools and bots (small), then the shared read seam in ZAOOS, then a Desktop node, and leave per-member signers for last (big).**

## Part 1 - The three, side by side (measured 2026-11-29)

| Question | Snapchain (Farcaster's official node) | Hypersnap (fork) | Neynar (company API) |
|---|---|---|---|
| Who runs it | The farcasterxyz org. Newest commits are by topocount; release v0.17.0 on 2026-11-16 ([releases](https://github.com/farcasterxyz/snapchain/releases)). The Farcaster app and protocol repos are being transferred to Network School per a Neynar CEO cast of 2026-10-15 (secondhand via the [2666 addendum](https://github.com/bettercallzaal/ZAOOS/blob/main/research/farcaster/2666-hypersnap-hard-fork-protocol-layer-oct2026/README.md)); who maintains Snapchain after that is UNCONFIRMED | farcasterorg/hypersnap. Cassandra Heart (Quilibrium) merges most work; Nikita Kolmogorov (backmeupplz), mvr and arfonzo contribute ([commits](https://github.com/farcasterorg/hypersnap/commits/main)) | Neynar, a company. In Aug 2026 it said it was seeking a new team to run its dev platform ([2378](https://github.com/bettercallzaal/ZAOOS/blob/main/research/farcaster/2378-zol-neynar-dependency-audit/README.md)); its current status is UNCONFIRMED (docs and API still answer on 2026-11-29) |
| Licence | GPL-3.0 ([repo](https://github.com/farcasterxyz/snapchain)) | GPL-3.0 ([repo](https://github.com/farcasterorg/hypersnap)) | Closed service; some SDKs and repos MIT (see [2666](https://github.com/bettercallzaal/ZAOOS/blob/main/research/farcaster/2666-hypersnap-hard-fork-protocol-layer-oct2026/README.md)) |
| Repo activity (GitHub API, 2026-11-29) | created 2024-09-25; last push 2026-11-27; 224 stars, 129 forks, 134 open issues and PRs | created 2026-01-04; last push 2026-11-28; 79 stars, 28 forks, 25 open. 92 commits since 2026-10-30, about 51 by Cassandra Heart and 29 by Nikita Kolmogorov / backmeupplz | n/a |
| Releases | v0.17.0 (2026-11-16), v0.16.0 (2026-10-28) | GitHub releases lag: latest v0.11.8 (2026-05-07). The live node reports 0.17.22 | n/a |
| Public node | `snap.farcaster.xyz:3381` answered `/v1/info`: version 0.17.0, 914,669,004 messages, 3,359,493 FID registrations, about 554 GB | `haatz.quilibrium.com` (run by Quilibrium): version 0.17.22, 914,819,925 messages, 3,358,375 registrations, about 800 GB | `snapchain-api.neynar.com` and `snapchain-grpc-api.neynar.com:443`, with an API key ([2498](https://github.com/bettercallzaal/ZAOOS/blob/main/research/farcaster/2498-neynar-2026-surface-after-siwn/README.md)) |
| API shape | Hub API: `/v1/*` HTTP and gRPC. No `/v2/farcaster/*` | The same `/v1/*` plus a Neynar-shaped `/v2/farcaster/*` read API (users, casts, feeds, search, channels, notifications) ([docs](https://hypersnap.org/llms-full.txt)). Public reads need no key | Full `/v2/farcaster/*` read and write API, hosted |
| Writes | Signed protobuf messages to `/v1/submitMessage` or gRPC | Same. Every Neynar-style write route returns 501 "Not Implemented" and tells you to submit signed messages ([docs](https://hypersnap.org/llms-full.txt)). `@farcaster/hub-nodejs` 0.18.0 failed against haatz on gRPC (2026-11-12, [2736](https://github.com/bettercallzaal/ZAOOS/blob/main/research/farcaster/2736-sparkz-farcaster-hypersnap-build-guide/README.md)); HTTP works (the Quilcast pattern) | Managed signers: Neynar holds the key, you send a `signer_uuid` |
| Extras | none | Gasless signers (KEY_ADD as a network message), native FIDs from 2^32, webhooks (EIP-712 signed, HMAC deliveries), mini app registration and a notification send endpoint ([docs](https://hypersnap.org/llms-full.txt)) | Webhooks, mini app notification hosting, managed signers, search, trending, agents, app wallets ([llms.txt](https://docs.neynar.com/llms.txt)) |
| Rate limits | not published in what was read: UNCONFIRMED | "No built-in per-IP rate limit" on public reads; webhook deliveries capped at 1,000 events per 60 seconds per webhook; per-FID cap of 25 webhooks and 25 mini apps ([docs](https://hypersnap.org/llms-full.txt)). Operator proxies may add limits | Free 600 requests per minute per endpoint and 1,000 global; Scale 1,200 and 2,000 ([rate limits](https://docs.neynar.com/reference/what-are-the-rate-limits-on-neynar-apis.md)) |
| Cost | Self-run node: 16 GB RAM, 4 cores, 1.5 TB free disk per README ([2418](https://github.com/bettercallzaal/ZAOOS/blob/main/research/farcaster/2418-hypersnap-state-and-zao-feasibility/README.md)) | Same floor, plus hyper mode removes pruning (unbounded disk). Reading from haatz costs nothing | Free: 10M credits a month, 10 webhooks, 5 apps. Scale: $249 a month, 60M credits, 1,200 RPM. Starter ($9) and Growth ($49) closed to new customers since June 2026. Enterprise custom ([source](https://docs.neynar.com/reference/what-are-the-rate-limits-on-neynar-apis.md)). Per-endpoint credit costs: UNCONFIRMED (the pricing page at dev.neynar.com/pricing is a JavaScript page) |

### Data parity: measured, and it is not equal (2026-11-29, about 14:30 UTC)

- Message totals are within 0.02 percent (914,819,925 on haatz vs 914,669,004 on `snap.farcaster.xyz`). The two sides relay each other's messages through a shuttle ([2736](https://github.com/bettercallzaal/ZAOOS/blob/main/research/farcaster/2736-sparkz-farcaster-hypersnap-build-guide/README.md)).
- **FID registrations are not equal.** haatz reports 3,358,375 registrations, the same number [doc 2738](https://github.com/bettercallzaal/ZAOOS/blob/main/research/farcaster/2738-terminus-hypersnap-clients/README.md) recorded on 19 Nov. `snap.farcaster.xyz` reports 3,359,493. A direct check of `GET /v1/onChainEventsByFid?fid=N&event_type=EVENT_TYPE_ID_REGISTER` returned a register event for FID 3358000 on both nodes, but **none for FIDs 3359400 and 3359490 on haatz**, while `snap.farcaster.xyz` returned both. So an FID registered in the last 10 days or so may not exist on haatz. Cause UNCONFIRMED (it may be a stalled on-chain event feed, or a deliberate cutoff after the fork). Only two FIDs were sampled.
- Why it matters: a new ZAO member who signs up for Farcaster this week could sign in with the official relay (which checks Optimism, not a hub, per 2736) and then show as "no such user" on any Hypersnap read.
- The 22 and 23 Oct field notes in [2418](https://github.com/bettercallzaal/ZAOOS/blob/main/research/farcaster/2418-hypersnap-state-and-zao-feasibility/README.md) were not re-measured today: the Hypersnap `/v2` API answered 404 or 501 on a few paths ZAOOS uses (best friends, trending topics, follow suggestions, frame catalog, frame search, relevant frames), and conversation summary returned HTTP 200 with a placeholder sentence. The route table may have changed since; re-probe before step 3.

### What Neynar gives that a self-run node does not

| Neynar feature | On a Hypersnap node | Replacement |
|---|---|---|
| Hosted, always-on, one key | No. You depend on haatz or run your own | haatz as read base, own node as second, Neynar as failover |
| Managed signers (`signer_uuid`, user taps approve) | Signer creation routes return 501 ([docs](https://hypersnap.org/llms-full.txt)) | App-held Ed25519 signer registered on-chain, or a gasless KEY_ADD on Hypersnap; per-member custody is a security design (2418 decision C2) |
| Sign In With Neynar | Retired by Neynar: new connections stopped after 2026-08-14 ([2498](https://github.com/bettercallzaal/ZAOOS/blob/main/research/farcaster/2498-neynar-2026-surface-after-siwn/README.md)) | Farcaster relay sign-in (SIWF) or Quick Auth; neither touches a node |
| Mini app notifications | Send endpoint and registration exist ([docs](https://hypersnap.org/llms-full.txt)). Whether the Farcaster app delivers notification tokens to a Hypersnap webhook URL is UNCONFIRMED | Keep Neynar until proven in a test |
| Webhooks | Yes, EIP-712 signed, 25 per FID by default | Register against own node; events above 1,000 a minute are dropped, not queued |
| Search, trending, feeds | Served if the index is on; 503 when off. Trending topics returned an empty list on 2026-10-23 ([2418](https://github.com/bettercallzaal/ZAOOS/blob/main/research/farcaster/2418-hypersnap-state-and-zao-feasibility/README.md)) | Turn on the indexes on the Desktop node; keep Neynar failover for empty answers |
| Neynar user score, relevance ranking, conversation summaries, frame catalog | Not on-node (score not filled, summary is a placeholder, frame routes 501) per 2418 | Stay on Neynar or drop the feature |
| Support and an SLA | None | None; an Enterprise plan would be the paid route |

### Risks of each

| Option | Single points of failure | Cost | Being cut off |
|---|---|---|---|
| Snapchain | The official public node and the owners behind it (transfer to Network School announced 2026-10-15; effect on node operation UNCONFIRMED) | Free to read; self-run needs the 1.5 TB floor | Low for reads; the protocol is open and GPL |
| Hypersnap | One public node (haatz, Quilibrium). The `validators.toml` read on 2026-10-22 gave Neynar 6 of 8 keys ([2418](https://github.com/bettercallzaal/ZAOOS/blob/main/research/farcaster/2418-hypersnap-state-and-zao-feasibility/README.md)); the current set after the fork was not re-read, UNCONFIRMED. One main maintainer. Fork drift ("the two forks will drift", Cassandra Heart, issue 51, quoted in 2736) | Free to read; unbounded disk in hyper mode | A write made through Neynar to Snapchain reaches Hypersnap only through a relay that charges fees ([2666](https://github.com/bettercallzaal/ZAOOS/blob/main/research/farcaster/2666-hypersnap-hard-fork-protocol-layer-oct2026/README.md)); read-after-write can fail |
| Neynar | One company and one set of keys (a vault note quoted in 2498 found seven distinct `NEYNAR_API_KEY` values across ten locations on 2026-09-17), plan changes (Starter and Growth closed June 2026), SIWN retired | Free tier covers the current use per 2498 (not re-read today); Scale is $249 a month | Real: rate limits (600 requests per minute per endpoint on Free), plan changes, and the Aug 2026 operator notice |

## Part 2 - Inventory (from code, about 68 repos cloned depth 1 on 2026-11-29)

Method: `gh repo list bettercallzaal --limit 300` (205 repos) and `gh repo list ZAODEVZ` (about 50 repos; ZAODEVZ is a user account, not an org), then shallow clones of about 70 candidates and a grep for `neynar`, `snapchain`, `hypersnap`, `haatz`, `hub-nodejs`, `/v2/farcaster/*` paths and `process.env` or `os.environ` key names. `gh search code` hit the rate limit and returned nothing for ZAODEVZ, so counts came from the clones. Env key names only; no `.env` file was opened. Counts are mentions, not calls.

| Item (repo) | Neynar use (paths, SDK) | Hub / Hypersnap use | Env key names | Can move | Effort |
|---|---|---|---|---|---|
| ZOE (`ZAOOS/bot/src/zoe/farcaster/`: read-node, write, signer, event-stream) | none required | haatz reads, `/v1/submitMessage` writes with `@farcaster/hub-nodejs`, gRPC event stream to a self-hosted node | `FARCASTER_READ_API_BASE`, `FARCASTER_READ_FALLBACK_BASE`, `FARCASTER_WRITE_API_BASE`, `FARCASTER_WRITE_API_KEY`, `FARCASTER_WRITE_MODE`, `FARCASTER_SIGNER_PRIVATE_KEY`, `FARCASTER_NODE_GRPC`, `FARCASTER_NODE_GRPC_SSL`, `FARCASTER_BOT_FID`, `SIGNER_BACKEND` | Yes (mostly already) | Small |
| ZAO OS app (`ZAOOS` src) | about 30 `NEYNAR_API_KEY` refs; `user/bulk`, `reaction`, `topic/trending`, `cast`, `feed/*`, `user/follow`, `best_friends`, `webhook`, managed signers (`signer_uuid`) | seam to `FARCASTER_READ_API_BASE` (haatz); `signer-provenance` reads `/v1/onChainSignersByFid` on haatz plus a second hub | `NEYNAR_API_KEY`, `ZAO_OFFICIAL_NEYNAR_API_KEY`, `ZAO_OFFICIAL_SIGNER_UUID`, `NEYNAR_SIGNER_UUID`, `FARCASTER_READ_API_BASE`, `FARCASTER_READ_FALLBACK_BASE`, `FARCASTER_SIGNER_SECOND_HUB`, `FARCASTER_WRITE_SIGNER_CHECK`, `FARCASTER_SIGNER_PROVENANCE_INGEST`, `NEYNAR_CAST_DELETED_TOMBSTONE`, `FARCASTER_AUTOCAST_DAILY_CAP` | Reads: yes. Writes and mini app features: not yet | Reads medium; writes big |
| zao-app (`bettercallzaal/zao-app`) | `NEYNAR_API_KEY`, `NEXT_PUBLIC_NEYNAR_CLIENT_ID` (`@neynar/react`), `feed/parent_urls`, `user/bulk`, `reaction`, `cast`, `user/follow`, webhook secret | `read-feed.ts` and `diagnose-workspace.mjs` hit a hub; auth-kit, quick-auth, relay sign-in | `NEYNAR_API_KEY`, `NEYNAR_WEBHOOK_SECRET`, `FARCASTER_READ_API_BASE`, `APP_SIGNER_PRIVATE_KEY`, `FARCASTER_WRITE_SIGNER_CHECK`, `FARCASTER_SIGNER_AUTHORITY_FILTER`, `FARCASTER_OPEN_FRONT_DOOR` | Partly | Medium |
| farscout (`bettercallzaal/farscout`) | `feed/channels` | `lib/reader.js` reads hub `/v1/*`; haatz | `NEYNAR_API_KEY`, `HAATZ_BASE`, `HUB_URL`, `FARCASTER_API_BASE`, `FARCASTER_FID` | Yes (mostly already) | Small |
| Sparkz (`bettercallzaal/sparkz`, Farcaster sign-in) | `cast`, `cast/search` (fallback) | Hypersnap client: `/api/hypersnap/{signer,submit,profile,health}`, haatz default; sign-in by relay.farcaster.xyz and auth-kit | `HYPERSNAP_NODE_URL`, `NEYNAR_API_KEY`, `NEYNAR_SIGNER_UUID` | Yes for data; sign-in cannot (not a node feature) | Small |
| zabal.thezao.com mini app (best match `ZAODEVZ/zabalgames`; the domain appears only in redirects in `ZAOOS/next.config.ts` and `zao-website/lib/frontdoor.ts`, so which repo serves the host is UNCONFIRMED) | `user/bulk` (19), `by_username`, `user/search`, `feed/user/casts`, `cast/search`, `cast/conversation`, `cast`; `@neynar/nodejs-sdk`; `@farcaster/miniapp-sdk` | haatz (27 mentions) | `NEYNAR_API_KEY`, `NEYNAR_SIGNER_UUID`, `HAATZ_BASE`, `FARCASTER_HUB_URL` | Reads yes; the signer write partly | Small to medium |
| ZAO TCG (`bettercallzaal/zao-tcg`) | none; one comment about embed sizes | none | none | Nothing to move | None |
| MixZ (`bettercallzaal/ZAOMixZ`) | none; text labels only | none | none | Nothing to move | None |
| channelz (`bettercallzaal/channelz`) | `user/channels`, `user/bulk`, `@neynar/react` | none | `NEYNAR_API_KEY` | Partly (channel membership route not confirmed on Hypersnap) | Small to medium |
| zlank (+ `ZAODEVZ/zlank-iman-version`) | `user/bulk` | hub signer check; default `https://haatz.quilibrium.com`; Quick Auth | `NEYNAR_API_KEY`, `ZLANK_SNAPCHAIN_HUB`, `FARCASTER_MANIFEST_HEADER`, `FARCASTER_MANIFEST_PAYLOAD`, `FARCASTER_MANIFEST_SIGNATURE` | Yes | Small |
| Castcaster (`bettercallzaal/castcaster`, private) | `feed/channels` in code | `gateway.py` reads hub `/v1/*` on haatz | none found | Yes (mostly already) | Small |
| Percs | No ZAO repo found. `percs.app` appears only as a cited third-party article in research docs | n/a | n/a | n/a | n/a |
| WaveWarZ bots and data (`wavewarz-protocol`, `wavewarz-connect`, `wavewarz-community`, `wwtracker`, `wavewarzapp`) | none found | `tools/resolve-farcaster-identity.py --hub https://haatz.quilibrium.com` (reads verifications) | none found | Yes (already) | None |
| ZOL (`bettercallzaal/zol`, `zol-agent`) | `user/bulk`, `feed/user/casts`, `cast/search`, `reactions/user_reactions`, `notifications`, `feed/channels`, `feed`, `cast` | `@farcaster/hub-nodejs` writes, `ZOL_HUBS` (haatz, hub.pinata.cloud) | `NEYNAR_API_KEY`, `SIGNER_PRIVATE_KEY`, `ZOL_HUBS` | Partly (search and notifications need the node indexes) | Medium |
| ZAOscout (`ZAODEVZ/ZAOscout`) | `user/bulk` | haatz, hub.pinata.cloud | `NEYNAR_API_KEY`, `FARCASTER_API` | Yes | Small |
| zao-fractal-bot (`bettercallzaal/zao-fractal-bot`) | `user/bulk`, `user/bulk-by-address` | none | `NEYNAR_API_KEY`, `FARCASTER_BOT_FID` | Yes | Small |
| ZAOcowork (`ZAODEVZ/ZAOcowork`) | `signer`, `user/follow`, `notifications`, `feed`, `cast`, `user/bulk` | none | `NEYNAR_API_KEY`, `NEXT_PUBLIC_NEYNAR_CLIENT_ID` | Reads yes; writes and signer no | Medium |
| zoostr (`ZAODEVZ/zoostr`) | `cast`, `cast/reactions`, `cast/conversation`, `user/bulk` | none | `NEYNAR_API_KEY`, `NEYNAR_SIGNER_UUID` | Reads yes; cast write via managed signer no | Medium |
| ZAONEXUS (`bettercallzaal/ZAONEXUS`) | `user/by_username`, `feed/user/casts` | haatz, `@farcaster/miniapp-node` | `NEYNAR_API_KEY`, `FARCASTER_API_BASE` | Yes | Small |
| Small users: `Zuke`, `zao-website` (`lib/neynar.ts`), `zabalbot`, `ZAOVideoEditor`, `poidhz` (design doc only), `bettercallzaalwebsite` | `user/bulk`, `feed/channels`, `cast/search`, `cast` (publish) | none | `NEYNAR_API_KEY`, `FARCASTER_NEYNAR_API_KEY` | Reads yes; ZAOVideoEditor publish no | Small |
| GitHub Actions | Only placeholder values for a build step: `ZAOOS` and `zao-app` `ci.yml` set `NEYNAR_API_KEY` and `NEXT_PUBLIC_NEYNAR_CLIENT_ID` to placeholders. `wavewarz-protocol` runs an offline selftest. No workflow was found calling Neynar for real | none | placeholders only | Nothing to move; remove placeholders last | None |

**Not found or not checked:** the repo `bettercallzaal/ZAOscout` and `unifiedchatclient` failed to clone; the live Vercel and VPS environments (which key values and base URLs are set in production) were not read. Whether `FARCASTER_READ_API_BASE` is set in production is UNCONFIRMED, as in 2418.

## Part 3 - Plan (smallest risk first)

**Rule for every step:** keep the Neynar key and the failover path in place until the step has run clean for 7 days. Roll back by unsetting one env var or reverting one PR; no data moves, so there is nothing to restore.

| # | Move | Items | Replaces | Effort | Rollback |
|---|---|---|---|---|---|
| 0 | **Parity gate before anything.** Re-run the haatz vs `snap.farcaster.xyz` registration check (above); decide which fork the ZAO reads. Do not point sign-up flows at haatz until new FIDs resolve there | all | n/a | Small | Nothing to roll back |
| 1 | **Read-only tools to a public node:** `zao-fractal-bot`, `ZAOscout`, `zlank`, `Zuke`, `zao-website` (`lib/neynar.ts`), `ZAONEXUS`, `farscout`, `Castcaster`, `zabalbot` reads. Swap the base URL, keep `NEYNAR_API_KEY` only as fallback | 9 repos | `user/bulk`, `by_username`, `bulk-by-address`, `feed/user/casts`, `feed/channels` map 1:1 per the Hypersnap docs | Small | Revert the one base-URL setting; the Neynar key is still there |
| 2 | **ZOE and Sparkz data paths** (already Hypersnap-shaped). Make read-after-write failover explicit (a cast written through Neynar may not appear on Hypersnap) | ZOE, Sparkz | `read-node.ts`, `/api/hypersnap/*` | Small | Set `FARCASTER_READ_API_BASE` back to Neynar |
| 3 | **Shared read seam in ZAOOS and zao-app:** re-probe and fix the 4 silent paths from 2418 (best friends, trending topics, suggestions, summary placeholder), route the 20 files that bypass `neynar.ts` through it, then flip `FARCASTER_READ_API_BASE` | ZAOOS, zao-app | `neynar.ts` reads | Medium | Unset `FARCASTER_READ_API_BASE` |
| 4 | **Desktop node as second read base** (private, localhost), behind haatz, then Neynar. Turn on the API, social graph, channels and search indexes (off by default per 2418) and re-run the probe table | Desktop node | haatz single point | Medium | Stop the node; the chain falls through to haatz then Neynar |
| 5 | **ZOL reads, search, notifications and mentions** on the node indexes; ZOL writes already use the hub path | ZOL, zol-agent | `cast/search`, `notifications`, `reactions/user_reactions` | Medium | Point back to Neynar for those three paths |
| 6 | **Mini app notifications and webhooks on Hypersnap** after a test: register one test mini app with the custody key and confirm the Farcaster app delivers tokens to the Hypersnap webhook URL | zabal.thezao.com mini app, zlank | Neynar mini app hosting | Medium (UNCONFIRMED it works) | Keep the Neynar webhook URL in the manifest; revert the manifest |
| 7 | **Writes with app-held signers** (the Quorum model in 2418): `/v1/submitMessage`, KEY_ADD. Bots first (ZOE and ZOL already do), then members one at a time. Needs its own design doc and Zaal approval | ZAOOS, ZAOcowork, zoostr, ZAOVideoEditor, zao-app | managed signers (`signer_uuid`) | Big | Keep both signer paths; switch per user |
| - | **Stays as it is:** sign-in (relay SIWF and Quick Auth), Neynar score, frame catalog and search, summaries, `notifications/seen` | - | - | - | - |

### What the Desktop node needs

- **Hardware floor (repo README, via [2418](https://github.com/bettercallzaal/ZAOOS/blob/main/research/farcaster/2418-hypersnap-state-and-zao-feasibility/README.md)):** 16 GB RAM, 4 cores, 1.5 TB free disk. Measured today: haatz about 800 GB, `snap.farcaster.xyz` about 554 GB. A fresh node downloads snapshots and needs up to about 2 hours to catch up (2418). Hyper mode (no pruning) has no published disk figure.
- **Z: drive:** the node data lives at `Z:\hypersnap` (see `zao-community-client/ops/hypersnap/HYPERSNAP-STATUS.md`). Z: appeared unmounted on 2026-11-29 per the order; **this worker did not check it**, and it has no backup. Treat the node as **disposable**: chain data re-syncs from snapshots, so what needs a copy is only the config file and any signer keys, not the 800 GB. A second copy of config and a written rebuild are cheaper than backing up the database.
- **Uptime:** a desktop sleeps, reboots and loses its mount. That is why step 4 is "second base behind haatz", never "primary".
- **Cost to compare:** a dedicated server was priced at EUR 45.70 a month with VAT on 2026-05-04 ([2418](https://github.com/bettercallzaal/ZAOOS/blob/main/research/farcaster/2418-hypersnap-state-and-zao-feasibility/README.md)); that quote is old and needs a re-quote.

## Questions for Zaal (recommended pick first)

1. **How far does "move all things" go?** A) Reads and bots only; keep Neynar for writes, sign-in and mini app extras (recommended). B) Everything including per-member signers (big, security design first). C) Stop at research.
2. **Which side of the fork do ZAO reads follow?** A) Hypersnap (haatz) with the official Snapchain node as a cross-check (recommended). B) Snapchain only. C) Both, compared on a schedule.
3. **Where does the node live?** A) Desktop as a private second read base; haatz stays primary; no production dependence on it (recommended). B) Desktop as primary. C) A rented server (needs a fresh quote).
4. **How long does Neynar stay as the live fallback?** A) 7 days clean after each step, then keep it dormant, not deleted (recommended). B) Drop it from reads after step 3. C) Keep Neynar permanently for reads too.
5. **Hold step 1 until haatz shows new FIDs?** A) Yes, re-run the registration check first (recommended). B) No, start with the read-only tools that do not need new FIDs. C) Ask Cassandra Heart in the Hypersnap chat what the cause is.

## Next Actions

| Action | Owner | Type | By when |
|---|---|---|---|
| Answer questions 1 to 5 | Zaal | Decision | Next batch |
| Re-run the haatz vs `snap.farcaster.xyz` registration check and record the FID gap | A lane (read-only) | Test | Before step 1 |
| Confirm which repo serves zabal.thezao.com | Zaal or a lane | Check | Before step 6 |
| Re-read production env names (`FARCASTER_READ_API_BASE` set or not) | A lane with Vercel access | Check | Before step 3 |

## Unconfirmed list

- Why haatz stopped gaining FID registrations (only two FIDs sampled).
- Neynar's current operator status after the Aug 2026 notice, and per-endpoint credit costs.
- Hypersnap's current validator set after the fork.
- Whether the Farcaster app delivers mini app notification tokens to a Hypersnap webhook.
- Whether `FARCASTER_READ_API_BASE` is set in production; which repo serves zabal.thezao.com.
- Snapchain rate limits and its maintainer after the Network School transfer.
- Z: drive state (not touched by this worker).

## Sources

- [farcasterorg/hypersnap](https://github.com/farcasterorg/hypersnap) (GitHub API: repo record, commits, releases, contributors, read 2026-11-29) [FULL]
- [farcasterxyz/snapchain](https://github.com/farcasterxyz/snapchain) (GitHub API: repo record, commits, releases, contributors, 2026-11-29) [FULL]
- [Hypersnap docs, llms-full.txt](https://hypersnap.org/llms-full.txt) (rate limits, 501 routes, webhooks, mini app send; 190,486 bytes, searched by heading) [PARTIAL]
- [haatz /v1/info](https://haatz.quilibrium.com/v1/info) and [snap.farcaster.xyz:3381 /v1/info](https://snap.farcaster.xyz:3381/v1/info), plus `onChainEventsByFid` checks, 2026-11-29 [FULL]
- [Neynar rate limits and plans](https://docs.neynar.com/reference/what-are-the-rate-limits-on-neynar-apis.md) (fetched 2026-11-29) [FULL]
- [Neynar llms.txt](https://docs.neynar.com/llms.txt) (SIWN deprecation note, webhooks, mini app notifications) [PARTIAL]
- Code in the repos listed in Part 2, shallow clones read 2026-11-29 [PARTIAL: grep, not full read]
- The ZAOOS docs linked at the top [FULL for 2738, PARTIAL for the others]

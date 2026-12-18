---
topic: community
type: research
status: research-complete
last-validated: 2026-11-12
related-docs: 2457, 2454, 2471
original-query: "https://sahban.dev/ ... Research both of these" (Zaal, DM, 11 Nov 2026)
tier: STANDARD
---

# 2470 - Sahban (cashlessman): a Farcaster Snap and mini app builder for hire, and what of his we can use

> **One line:** Sahban is the developer behind cashlessman.eth (doc 2457 covered his boostr-tip repo). His site says he is open to full-time work and lists 15+ shipped apps, all in the stack we use (Next, Hono, viem, Base, Cloudflare). Two of his repos matter to us now: **twitter-snap** is the smallest working Farcaster Snap we have seen and the right template for a WaveWarZ or MixZ snap, and **Kite** is an open-source Farcaster client that reads from your own Snapchain node, the same ground Warpstack (doc 2454) stands on. Verdict: **USE** him as a contact for Zaal's dev meets, **COPY** the twitter-snap shape, **TEST** Kite against a Snapchain node.

Read on 11 and 12 Nov 2026 from sahban.dev, his 29 public GitHub repos (sah-ban) and the repo READMEs. His Farcaster profile page did not render without a login, so no follower numbers here. Source numbers like [S2] point to the list at the end.

## Who he is

| | |
|---|---|
| Name he uses | Sahban |
| Handles | GitHub sah-ban [S1], Farcaster cashlessman.eth, X kashlessman [S2] |
| Line on his site | "I build the things that should already exist" [S2] |
| Status | Open to full-time work (his own words on the site) [S2] |
| Stack | React, Next.js, React Native, Hono, Prisma, Postgres, Solidity, viem and wagmi, Base, Cloudflare Workers [S2] |
| GitHub | 29 public repos, 6 followers, joined December 2023 [S1] |
| Shipped | 15+ apps by his count [S2] |

Read: a solo full-stack builder, two years on GitHub, who ships small complete things fast and wants a job. That is the profile of the people Zaal meets on Sundays, and the one ZAO has never had on the dev side.

## What he has built (checked 11 Nov 2026)

| Repo or app | What it is | Why it matters to ZAO |
|---|---|---|
| **twitter-snap** | A real Farcaster Snap that shows the viewer's linked X profile. Hono server with `@farcaster/snap-hono`, hosted on Neynar Host [S1] | The smallest working Snap we have found. A WaveWarZ "vote in the cast" or MixZ "now playing" snap starts as a copy of this |
| **Kite** | Open-source Farcaster client: chronological Following feed, client-side filters, reads from **your own Snapchain read node**, setup guide included. MIT, last push 24 Oct 2026, 1 star [S1] | Same idea as Warpstack (doc 2454) and our own-client plan: no Neynar, our node, our feed |
| **Boostr** and boostr-tip | Onchain engagement marketplace for Farcaster; boostr-tip is the $BOOSTR tip tracker mini app, Next 16 + Prisma + viem on Base, pushed 10 Nov 2026 [S1] | Covered in doc 2457 as the shape for tipz |
| **Xchedule** | Chrome extension to schedule X posts, paid in USDC on Base [S1] | A small paid product on Base, same pattern as Sparkz hats |
| **cast-keys** | His own Farcaster signer flow [S1] | The piece Mx Jxn said was in his way in ZAO DEVZ on 11 Nov ("getting a signer so I can write casts to hyper snap") |
| petition, pfp-mint, AnonPost, change-fname, gif miniapp, degen-stats, FarProfile | Small Farcaster mini apps and Base contracts [S1] | Show range; none is a product we need |
| TrrackFit | Offline-first Android workout tracker [S2] | Shows he ships mobile too |

## Where he fits with us

| His side | Our side | The fit |
|---|---|---|
| Wants full-time work, ships Snaps and mini apps on Base | ZAO has one builder (IMan) and a long Farcaster list: tipz (2457), hypersnap token (2409), our own client (2454), snaps for WaveWarZ and MixZ | **First dev hire or first paid bounty dev.** Start with one poidh bounty: port twitter-snap into a WaveWarZ battle snap |
| Kite reads from an own Snapchain node | Warpstack and the castcaster idea do the same | **One node, two clients.** If we run a Snapchain read node for Warpstack, Kite runs off it the same day |
| cast-keys (own signer) | Mx Jxn blocked on a signer for hypersnap | **Introduce them.** His signer flow may be the missing piece in ZAO DEVZ |

## What to do

| Action | Owner | By |
|---|---|---|
| Zaal: follow cashlessman.eth and ask him onto a Sunday dev call | Zaal | this week |
| IMan: open one poidh bounty, "WaveWarZ battle snap from the twitter-snap template", link this doc | IMan | after Zaal says go |
| IMan: TEST Kite against a local Snapchain read node when the Warpstack test (2454) runs; same node | IMan | with 2454 |
| Point Mx Jxn at cast-keys in ZAO DEVZ | IMan | now |

## Not verified

- His Farcaster follower count and his activity there (page needs a login).
- Whether any of the 15+ apps has paying users. The repos show code, not numbers.
- His location and rate. Ask on the call.

## Sources

- [S1] github.com/sah-ban: repo list, READMEs and push dates for twitter-snap, Kite, boostr-tip, Xchedule, cast-keys, petition, pfp-mint, AnonPost, change-fname, degen-stats, FarProfile. Read 11 Nov 2026.
- [S2] sahban.dev: headline, status line, stack list, featured apps (TrrackFit, Boostr, Xchedule, Kite). Read 11 Nov 2026.
- Related: ZAOresearch 2457 (boostr-tip and cashlessman), 2454 (Warpstack, own client on Snapchain), 2471 (snap compute, the other half of this ask).

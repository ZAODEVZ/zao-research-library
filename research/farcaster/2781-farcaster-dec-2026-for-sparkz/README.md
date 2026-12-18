---
doc: 2781
title: Farcaster on 10 Dec 2026, what changed and which SDKs Sparkz should use
date: 2026-12-10
source: Zaal in DM, 10 Dec 2026 16:15Z, "Research hard on farcaster if u can", in the thread about SDKs and tools for Sparkz
tags: [farcaster, hypersnap, snapchain, neynar, sparkz, sdk, base-app]
related-docs: 1922, 2750, 2485, 2603, 2736, 2780
---

# 2781: Farcaster on 10 Dec 2026, for Sparkz

> **One line:** Farcaster has had three owners this year: Merkle, then Neynar (21 Jan), then Network School (15 Oct, renamed the Network State Protocol). The network has also split into two node networks, Snapchain and Hypersnap. **The urgent finding:** the Hypersnap node Sparkz reads from has added no new Farcaster account since about 19 Nov, while the official node has added 1,777. Anyone who joined Farcaster in the last 3 weeks may look like "no such user" on Sparkz. Fix it first, then choose SDKs.

This builds on, and does not repeat: 1922 (the Network School sale), 2750 (Hypersnap vs Snapchain vs Neynar, 29 Nov), 2485 and 2736 (Sparkz as a Hypersnap client), 2603 (ZAO reads and member writes).

## What changed this year (short)

| When | What |
|---|---|
| 21 Jan 2026 | Neynar buys Farcaster from Merkle Manufactory, with Clanker |
| 9 Apr 2026 | Base App treats every app as a standard web app and stops invoking several Farcaster mini app SDK methods. Base publishes a migration skill (`npx skills add base/skills`) |
| 14 Aug 2026 | Neynar stops new Sign In With Neynar connections (doc 2498) |
| 15 Oct 2026 | Network School (Balaji) buys Farcaster from Neynar. It's renamed the Network State Protocol, with an opt-in "social smart contract": users who decline go read-only in the main app, but keep their keys and followers in other clients |
| ~12 Nov 2026 | Hypersnap and Snapchain become two separate validator sets (doc 2750) |

## Measured today (10 Dec 2026)

| | Snapchain, `snap.farcaster.xyz` | Hypersnap, `haatz.quilibrium.com` (Sparkz's default) |
|---|---|---|
| Messages | 914,775,083 | 915,040,717 |
| FID registrations | **3,360,152** | **3,358,375**, the same number as on 19 Nov and 29 Nov |
| Latest release | v0.17.0 (16 Nov) | repo pushed 4 Dec, GitHub release v0.11.8 (May) |

- **The FID gap is growing:** 1,777 accounts are missing on haatz, up from about 1,100 on 29 Nov.
- Messages still relay between the two, so casts mostly show up. New accounts don't.
- Sparkz reads from haatz by default (`src/lib/hypersnap.ts`, `DEFAULT_NODE_URL`).

### SDK versions on npm today

| Package | Version | Published | Note |
|---|---|---|---|
| `@farcaster/miniapp-sdk` | 0.4.0 | 27 Oct | Sparkz is on ^0.3.0 |
| `@farcaster/quick-auth` | 0.1.0 | 9 Nov | New: sign-in that doesn't touch a node |
| `@farcaster/auth-client` | 0.7.1 | 5 Feb | Sparkz uses it |
| `@farcaster/hub-nodejs` | 0.18.0 | 25 Oct | gRPC failed against haatz (doc 2736). Use HTTP |
| `@neynar/nodejs-sdk` | 3.177.0 | 2 Jul | No release in 5 months, since the team moved |

## What Sparkz should use

| Job | Use | Why |
|---|---|---|
| Sign-in | Farcaster relay (SIWF, `auth-client`), and try **Quick Auth** | Neither depends on a node. Sign-In With Neynar is gone |
| Reading profiles and casts | haatz first, **with a fallback to `snap.farcaster.xyz` when an FID isn't found** | Fixes the missing-new-accounts problem today |
| Writing casts as a member | Signed messages over HTTP `/v1/submitMessage`. The member holds the signer | No keys held by us (never-private-keys). Neynar managed signers lock us to a team that is gone |
| Mini app | Bump `@farcaster/miniapp-sdk` to 0.4.0, and keep Sparkz a plain web app first | Base App ignores Farcaster manifests since 9 Apr. Sparkz must work as a normal site there |
| Search and trending | Neynar's free plan as an optional extra only | Not on nodes. Don't build core features on it |

## Plan, smallest first

1. **Fix now (one small PR):** when haatz returns no user for an FID, retry on `snap.farcaster.xyz`, and log the miss. Test it with an FID registered after 19 Nov.
2. **Quick Auth sign-in test** next to the current SIWF flow, behind a switch.
3. **Bump miniapp-sdk to 0.4.0**, and check Sparkz inside the Base App as a plain web app.
4. **Watch Network School.** If the main app's "social smart contract" puts ZAO accounts in read-only, Sparkz posting has to go through other clients. Hypersnap-based clients are the backup (doc 2485).

## Open question

- Do we run our own node? Doc 2750 says a Desktop node later. With haatz stuck on FIDs, it matters more now.

## Sources

- Measured live, 10 Dec 2026: `/v1/info` on both nodes; GitHub API for farcasterxyz/snapchain, farcasterorg/hypersnap, farcasterxyz/miniapps and hub-monorepo; npm registry for each package.
- The Block, Network School acquires Farcaster (15 Oct 2026): https://www.theblock.co/news/ecosystems/2026-10-15-network-school-acquires-farcaster-from-neynar-418720
- Crypto Briefing, rebrand to Network State Protocol: https://cryptobriefing.com/network-school-acquires-farcaster-network-state-protocol/
- Base docs, Farcaster mini app to standard app: https://docs.base.org/ai-agents/skills/migrations/convert-farcaster-miniapp-to-app
- Neynar, convert a web app to a mini app: https://docs.neynar.com/docs/convert-web-app-to-mini-app
- Our docs 1922, 2750, 2485, 2603, 2736, 2498

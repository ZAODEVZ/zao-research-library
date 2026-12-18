---
topic: farcaster
type: research
status: research-complete
last-validated: 2026-11-13
related-docs: 969, 1921, 1951, 2409, 2415, 2454, 2470, 2471, 2476
original-query: "Make sparkz a hypersnap client. Asap. There's lots of opensource clients out there people post to farcaster research on farcaster and also research on GitHub before we start. I have a repo castcaster somewhere aswell" (Zaal, DM, 12 Nov 2026, 23:02Z)
tier: STANDARD
---

# 2485 - Sparkz as a Hypersnap client: the open-source clients to lift from, and the build in three steps

> **One line:** A Hypersnap client is an app that reads Farcaster data straight from a Hypersnap node's HTTP API and writes by signing protocol messages itself, with no Neynar or hosted API in between. The public read node (haatz.quilibrium.com) is live tonight at version 0.17.5 with 914 million messages and 3.36 million FIDs, and it serves Zaal's FID 19640. The client to lift from is **Quilcast** (MIT, browser plus iPhone and Android, pure Hypersnap, keys in the browser, gasless app key, mini apps inside): its `src/fc.ts`, `src/api.ts` and `src/eth.ts` are the read, sign and wallet layers Sparkz needs. Verdict: **BUILD in three PRs: reads from the node with Neynar as fallback, a gasless Hypersnap app key at sign-in, then Hearth actions as signed casts and reactions. Sparkz stays a Next.js app and a Farcaster mini app; it stops depending on Neynar.** Zaal's castcaster repo is not readable from the ZAODEVZ account; see the last section.

Read on 12 and 13 Nov 2026: GitHub for every client below (stars, licence, last push, READMEs and trees), the farcasterorg/hypersnap README and docs (hyper, shuttle, native registration), the haatz node live, Sparkz main at 7d9611b, and our docs 1921, 1951, 2415, 2470, 2454. Source tags like [S3] point to the list at the end.

## What "Hypersnap client" means, in plain words

| | |
|---|---|
| Hypersnap | A fork of Farcaster's Snapchain run by nobody in particular: the code is farcasterorg/hypersnap (GPL-3.0, 74 stars, pushed 12 Nov), Quilibrium runs the public read node, Felirami runs hypersnap.org (doc 1921). Same wire format, same FIDs, same app keys [S1][S2] |
| What is new since October | The validator fork happened: native account registration from the fork heights (shard 0 at block 50,433,538; the node is at 50,482,554 tonight), FIDs from 2^32 assigned by validators with a proof of work, custody-authorized, and gasless `KEY_ADD` and `KEY_REMOVE` for signers. No IdRegistry transaction for a native account. A "shuttle" process relays signed user messages both ways between Hypersnap and Snapchain, so a cast on one shows on the other [S2][S3] |
| Reading | HTTP API compatible with Snapchain's: `/v1/info`, `/v1/userDataByFid`, `/v1/castsByFid`, `/v1/castById`, `/v1/reactionsByCast`, `/v1/linksByFid`, trending feed, search. No key, no account [S2][S3] |
| Writing | Build a protobuf message, hash it (blake3), sign it with an Ed25519 app key, POST `/v1/submitMessage`. The app key is added to the FID by a `KEY_ADD` message signed by the custody wallet (EIP-712), gasless on Hypersnap [S4] |
| The node to use | haatz.quilibrium.com (public), or our own: 16 GB RAM, 4 cores, 1.5 TB, about two hours to sync (README). Kite's guide and the "three commands" repos below do exactly this (doc 2470) [S2] |

## The open-source clients (GitHub, 13 Nov 2026)

| Client | Stars, licence, last push | Stack | Pure Hypersnap | What to lift |
|---|---|---|---|---|
| **backmeupplz/quilcast** (quilcast.com) | 11, MIT, 12 Nov | TypeScript, Vite; deps are only `@farcaster/miniapp-sdk`, `@noble/curves`, `@noble/hashes` | Yes: reads haatz, writes signed messages to `/v1/submitMessage`, keys in IndexedDB, gasless KEY_ADD, new accounts via IdGateway on Optimism for about $0.20, external wallet as custody, mini apps inside, iPhone and Android builds [S4] | **Everything we need:** `src/fc.ts` (protocol messages and signing), `src/api.ts` (node reads), `src/eth.ts` (custody wallet and KEY_ADD). MIT, so it can be copied into Sparkz with credit |
| arcacomputer/opencaster | 1, AGPL-3.0, 11 Nov | TypeScript, fork of Quorum Desktop | Yes | The custody-wallet-makes-a-scoped-device-key flow (doc 1951). AGPL: read it, do not copy it |
| Quorum (Quilibrium) | closed | | Yes, the reference client | The UX bar |
| farcasterxyz/client | 128, MIT, 30 Oct | TypeScript monorepo, mobile and web, points at Farcaster's production API | No, it reads Farcaster's hosted API | Screens and components for a social client; "fork it and build on it" is its README [S5] |
| danromero/fatline-monorepo | 14, MIT, 11 Nov | Swift (Mac, iPhone), Chrome extension, a Cloudflare worker that forwards to your own Neynar | No (Neynar through your worker) | Nothing for us; a reference for a tiny native client [S6] |
| jpfraneto/fatline | 3, MIT, 30 Oct | Node plus client "in three commands", USDC launchpad | Both | The three-command node setup (doc 1951) |
| sah-ban/kite | 1, MIT, 24 Oct | Vite client plus a Snapchain read-node guide | Snapchain, node-agnostic | The read-node runbook (doc 2470), the Following feed built from links |
| hellno/herocast | 91, AGPL-3.0, Jun 2026 | Next.js, Supabase, power users, many accounts | No (Neynar) | The closest stack to Sparkz (Next.js plus Supabase); AGPL, read only |
| stephancill/opencast | 195, MIT, 2024 | Self-hostable Twitter-style client | No | Old; skip |
| dylsteck/litecast | 69, MIT, Aug 2026 | Expo plus Neynar | No | The Expo shape, if the iPhone road in doc 2476 is ever taken |
| ael-dev3/Allthing | AGPL, archived Oct 2026 | Rust plus Leptos | Yes | Dead; skip |
| Warpstack (doc 2454), casty, outpost, farcaster-in-3, homestead | MIT, Oct and Nov 2026 | "Your own node and client in three commands" | Snapchain | The same recipe five times; Kite's is the documented one |
| GenuineJack/selfcaster, Clawberto-Hypersnap-Client | small | | Hypersnap (Clawberto, with a Telegram interface) | The Telegram-driven client is the shape of ZOE or RewindZ posting through Hypersnap later |

Read: one client is both pure Hypersnap and MIT and shipping weekly: Quilcast. Its author also kept the dependency list to three packages, which is the right size for a Next.js app to absorb.

## Sparkz today, and what changes

| Piece | Now (main at 7d9611b) | As a Hypersnap client |
|---|---|---|
| Identity | Sign in with Farcaster (auth-kit, SIWF) plus Sign-In with Ethereum for admins; session cookie signed by the server | Same sign-in. At sign-in, also create an Ed25519 app key in the browser and add it to the FID with a gasless `KEY_ADD` signed by the custody wallet (quilcast `eth.ts`). Key stays in IndexedDB, never on our server (our rule: never hold a user's key) |
| Reads (profiles by fid, feeds, notifications) | Neynar API key (`NEYNAR_API_KEY`, "FEF") | The node: `/v1/userDataByFid`, `/v1/castsByFid`, `/v1/reactionsByCast`, `/v1/linksByFid`. Neynar stays as fallback behind one flag until the node has run a month |
| Writes | None on Farcaster today: Boost and Hearth data live in Supabase | A Spark (show, drop, launch) posts a cast to /zao (or the Hearth's channel) signed by the app key; a Boost can also be a like on that cast. Supabase keeps the Hearth, backers and receipts as now |
| Mini app | Sparkz is a Farcaster mini app (`fc:miniapp`, `addMiniApp`) | Unchanged. Quilcast opens mini apps inside it, so Sparkz-inside-Quilcast works on day one |
| iPhone | Capacitor shell (doc 2476) | Unchanged. Reads from the node are plain HTTPS |
| Hosting | Vercel | Unchanged. The node is someone else's box until we run one |

## The build, three PRs

1. **Reads from the node (PR 1, two evenings).** `src/lib/hypersnap.ts`: a thin client for the five endpoints above, node URL from `HYPERSNAP_NODE_URL` (default haatz), five-minute cache. Switch `/api/capsules/by-fid` and the profile and Hearth pages to it, Neynar behind `FARCASTER_READS=neynar|hypersnap`. A `/api/hypersnap/health` route that reports the node's version and block height. Tests: the by-fid route against a recorded node answer.
2. **The app key (PR 2, three evenings).** Lift quilcast's `fc.ts` and `eth.ts` (MIT, credited in NOTICE): Ed25519 key in IndexedDB, `KEY_ADD` signed by the custody wallet through the existing SIWF session, `KEY_REMOVE` on sign-out. Shows in Me as "Sparkz can post for you on Hypersnap: on/off". Nothing is posted yet.
3. **Hearth actions on chain (PR 3, after Sparks exist, brief item E2 in doc 2476).** New Spark posts a cast; Boost likes it; the Hearth page reads its own casts back from the node. Then the 3-line PR to hypersnap_stuff to get Sparkz listed (doc 1951).

Risks and how they are held: doc 2666 found migrated FIDs rejected Ed25519-only messages in October; the native-registration fork since then changes the rules, so PR 2 starts with one test FID, not Zaal's. The node is Quilibrium's; PR 1's flag keeps Neynar one env var away. The shuttle means a cast written to Hypersnap also lands on Snapchain, so nothing is lost by writing there first; if the shuttle stops, Hypersnap casts stay on Hypersnap.

## castcaster

github.com/bettercallzaal/castcaster returns 404 to the ZAODEVZ account and does not show in a GitHub search, so it is private to Zaal's account. Nothing from it is in this doc. One line to Zaal: add ZAODEVZ as a collaborator and it gets folded into PR 1.

## Verdict

**BUILD**: Sparkz reads from the Hypersnap node first (PR 1), gets a gasless app key (PR 2), then writes Sparks and Boosts as casts and likes (PR 3). **LIFT** quilcast's three files, MIT, with credit. **KEEP** Neynar behind a flag until the node has a month of uptime behind it. **SKIP** herocast, opencaster and Allthing as sources (AGPL or dead). **ASK** Zaal for castcaster access.

## Extension, 13 Nov 2026: feature matrix of 16 open-source clients against Sparkz

Added by the Sparkz lane on Zaal's Mac. Zaal asked (12 Nov) to "review all repos and all open clients for Farcaster, cast from Sparkz, and research more". This extends the client table above without redoing it, and the verdict above stands. Depth, read this first: each client was shallow-cloned (nothing installed, built or run) and read through its README, file tree and keyword greps. Only Quilcast's README and layout were read closely. So **Y** means a file path backs it (listed under "Evidence"), **n** means a grep found nothing (likely no, not proven), and **?** means not checked. Licences come from the head of each LICENSE file, not the GitHub API field. Stars and pushes come from `gh api`, 12 to 13 Nov.

### Clients

| Code | Repo | Licence (file) | Stars | Last push | Stack | Read source | Write method |
|---|---|---|---|---|---|---|---|
| QC | backmeupplz/quilcast | MIT (LICENSE, "Copyright (c) 2026 Nikita Kolmogorov") | 11 | 2026-11-13 | Preact + Vite, tiny Node server (server/), iOS WKWebView app (ios/Quilcast/App.swift), Android | Hypersnap node HTTP (haatz default; src/api.ts); farcaster.xyz private APIs for DMs, Spaces, channel list | Browser-signed protobuf to /v1/submitMessage (src/fc.ts, src/write.ts); gasless KEY_ADD |
| FC | farcasterxyz/client | MIT (LICENSE, "Copyright (c) 2026 Neynar, Inc.") | 128 | 2026-10-30 | React Native/Expo mobile (apps/farcaster-mobile) + React web (apps/farcaster-web), pnpm monorepo | Farcaster hosted API (packages/farcaster-client-data/src/client/FarcasterApiClient.ts) | Hosted API plus signed-key flow; snapshot, "without the Farcaster Wallet implementation" (README) |
| HC | hero-org/herocast | AGPL-3.0 (LICENSE) | 91 | 2026-06-25 | React/Vite web + TanStack routes (src/web/routes), legacy Next app/ dir, Supabase | Neynar SDK + hub-web (package.json) | Supabase edge function signer (supabase/functions/farcaster-signer/lib/sign.ts) |
| OC | arcacomputer/opencaster | AGPL-3.0 (LICENSE) | 1 | 2026-11-11 | React + Vite (apps/web-client), Electron offline signer (apps/signer), Cloudflare gateway (services/gateway) | Hypersnap via gateway (packages/client-core/src/api.ts) | Wallet-approved scoped device key (packages/protocol/src/signedKeyRequest.ts, messageBuilder.ts) |
| KT | sah-ban/kite | MIT (LICENSE, "Kite contributors") | 2 | 2026-10-24 | React/Vite + Node, Snapchain node tutorial | Snapchain HTTP via HUBURL plus indexed feed (feed/, src/lib/hub.ts, src/lib/indexed-feed.ts) | Local signing (src/lib/signing.ts), gasless key (src/lib/gasless.ts) |
| SC | GenuineJack/selfcaster | MIT (LICENSE, "Jack DeManche") | 7 | 2026-10-17 | Next.js App Router, one Vercel deploy per person | Neynar (lib/neynar.ts) | Neynar signer via signed key request (lib/signed-key-request.ts, app/setup/SetupFlow.tsx) |
| TH | townhall-fc/townhall | MIT (LICENSE) | 1 | 2026-10-27 | TS client + small server (client/, server/index.mjs), Snapchain node install scripts | Your own Snapchain node (client/src/hub.ts) | App key signing in browser (client/src/keys.ts, msg.ts) |
| OP | Spider333/outpost | MIT (LICENSE, "David Stancel") | 3 | 2026-11-03 | TS CLI + web (src/cli, src/core, src/web) | Own Snapchain node (src/core/hub.ts) | Gasless app key (src/core/appkey.ts, actions.ts) |
| F3 | Sats100M/farcaster-in-3 | MIT (LICENSE, "Bilal Saeed") | 12 | 2026-10-20 | Node ESM scripts + local web client (client/fc.mjs, web.mjs) | Own Snapchain node (client/hub.mjs) | Gasless KEY_ADD (client/fc.mjs); browser wallet signs (client/wallet.mjs) |
| FM | danromero/fatline-monorepo | MIT (LICENSE, "Dan Romero") | 14 | 2026-11-11 | Swift (Mac + iPhone, apple/), Chrome extension (chrome/), Cloudflare Worker (server/) | Neynar key, invite code, or custom server (README "Connecting") | On-device posting key in Keychain (apple/Shared/PostingSession.swift, RecoverySigner.swift) |
| FT | jpfraneto/fatline | MIT (LICENSE, "Fatline contributors") | 3 | 2026-10-30 | Node CLI + SwiftUI iPhone app (apps/ios), Solidity launchpad | Snapchain or Hypersnap node (apps/ios/README.md) | Keychain Ed25519 key, key request signed by "hatchery" (apps/ios/README.md, apps/ios/Fatline/Protocol/) |
| HY | pierce403/hypecast | NONE FOUND (no LICENSE file; all rights reserved by default) | 0 | 2026-10-15 | Vanilla TS + Vite PWA | Neynar (src/services/neynar.ts) + snapshot JSON | Direct signing (src/services/farcaster-signer.ts), hosted Neynar signer fallback |
| LC | dylsteck/litecast | MIT (LICENSE.md, "Dylan Steck", 2025) | 69 | 2026-08-31 | Expo / React Native | Neynar (lib/neynar/) | none found (read-only app) |
| CA | arcabotai/castora | NONE FOUND (no LICENSE; README says "source-available while the formal reuse license is clarified"; NOTICE.md says derived from felirami/supercast-dump) | 2 | 2026-06-25 | Next.js + Prisma + Postgres + Redis | Neynar (README "Stack") | Neynar (README); not read in depth |
| TUI | backmeupplz/farcaster-tui | MIT (LICENSE, "backmeupplz") | 4 | 2026-11-02 | Bun TUI | Hub HTTP (src/hub/) | Local encrypted signer (src/hub/submit.ts, src/signer/store.ts) |
| CL | ael-dev3/Clawberto-Hypersnap-Client | NONE FOUND (no LICENSE file) | 0 | 2026-05-28 | TS, OpenClaw skills + Telegram bot | Remote Snapchain-compatible node (src/client/hypersnap.ts) | Ed25519 key, node submit (src/skills/post) |

Dropped: arcacomputer/hypersnapweb (the hypersnap.org site), farcasterorg/hypersnap and farcasterxyz/snapchain (nodes), ael-dev3/Allthing (archived), stephancill/opencast (2024). Not found this run: Warpstack, casty, homestead. Closed: Terminus, Recaster, Quorum.

### Matrix (SP = Sparkz main; "+344" = only once Sparkz #344 merges)

| Feature | QC | FC | HC | OC | KT | SC | TH | OP | F3 | FM | FT | HY | LC | CA | TUI | CL | SP |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Compose / cast | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | n | ? | Y | Y | n |
| Replies / threads | Y | Y | Y | Y | ? | Y | Y | Y | Y | n | Y | Y | read only | ? | Y | Y | n |
| Likes / recasts | Y | Y | Y | Y | Y | Y | Y | Y | Y | n | Y | Y | counts only | ? | Y | Y | n (Boost is a Supabase row; like counts +344) |
| Channels | Y | Y | Y | Y | n | Y | Y | ? | ? | n | ? | ? | Y (read) | ? | n | ? | n (channel reads +344) |
| Feeds: following | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | ? | ? | Y | n | n |
| Feeds: trending / channel | Y | Y | Y | Y | n | n | n | ? | ? | n | Y | ? | Y | ? | n | n | n |
| Notifications (in app) | Y | Y | Y | Y | Y | Y | partial (replies, mentions) | Y | ? | n | ? | Y | Y | ? | Y (mentions) | n | n |
| Push notifications | Y (web push) | Y | ? | n | n | n | n | n | n | n | ? | n | n | ? | n | n | n |
| Search | Y | Y | Y | Y | Y | Y | Y (user/FID) | ? | ? | n | ? | Y | Y | ? | Y | n | n |
| DMs | Y | Y | Y | n | n | n (on purpose) | n | n | n | n | n | seam only | n | ? | n | n | n |
| Mini app host | Y | Y | Y | n | n | n | n | n | n | n | n | ? | embed card only | ? | n | n | n (Sparkz is a mini app, does not host) |
| Wallet / tips / swap | Y | Y | partial | connect only | n | n | n | n | n | n | Y (USDC launchpad) | Y | n | ? | n | n | partial (Reown, launcher only) |
| Multi-account | Y | ? | Y | ? | ? | n | n | ? | ? | n | ? | ? | n | ? | Y | n | n |
| Scheduled casts | n | Y | Y | n | n | n | n | n | n | n | n | n | n | n | n | n | n |
| Drafts | Y | Y | Y | Y | partial (kept in memory) | n | n | n | n | Y | ? | ? | n | ? | n | n | n |
| Image / video upload | Y | Y | Y | Y (images) | Y | Y | Y | Y | ? | ? | ? | Y | n | ? | n | n | admin logo upload only |
| Signer / app-key flow | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | n | ? | Y | Y | n |
| New-account onboarding | Y | Y | Y | n | ? | ? | n | n | n | n | n | Y | n | ? | n | n | n |
| Mute / block / report | Y | Y | ? | Y (local) | Y (filters) | Y (filters) | ? | ? | ? | n | ? | Y (local) | n | ? | n | n | n |
| Offline / cache | ? | ? | Y | ? | Y (in memory) | PWA manifest | ? | ? | ? | ? | ? | Y (PWA) | n | ? | n (by design) | n | n |
| Native iOS | Y (web view) | Y (RN) | n | n | n | n | n | n | n | Y (Swift) | Y (Swift) | n | Y (Expo) | n | n | n | Y (Capacitor web view) |
| Sign-in with Farcaster | n/a | n/a | ? | ? | ? | ? | ? | ? | ? | ? | ? | Y | ? | ? | ? | ? | Y |

### Evidence for every "Y"

Compose / cast
- QC src/compose.tsx, src/write.ts, src/fc.ts (castBody). FC apps/farcaster-web/src/components/composer/Composer.tsx, apps/farcaster-mobile/src/screens/CreateCast/CreateCastScreen.tsx. HC src/common/components/Editor/NewCastEditor.tsx, supabase/functions/publish-cast-from-db/index.ts. OC apps/web-client/src/components/Composer.tsx. KT src/CastComposer.tsx. SC components/Composer.tsx, app/actions.ts. TH client/src/main.ts (README: casts, replies, quotes). OP src/core/actions.ts. F3 client/fc.mjs. FM apple/Shared/PostingSession.swift. FT apps/ios/Fatline/Views/Compose.swift. HY src/services/farcaster-signer.ts. TUI src/hub/submit.ts, src/components/CastComposer.tsx. CL src/skills/post.
- LC: no write code found; README says Neynar read app. SP: no cast path; src/lib/adapters/signal-source/farcaster.ts is read-only Neynar cast search, "NOT a signer (no posting)" (its own header comment).

Replies / threads, likes / recasts
- QC src/app.tsx, src/write.ts, src/fc.ts (reactionBody). FC packages/farcaster-client-hooks/src/hooks/generic/useTrackCastReaction.ts, apps/farcaster-mobile/src/components/casts/RecastLabel.tsx. HC src/common/components/CastRow/ReactionBar.tsx, src/hooks/mutations/useCastActions.ts. OC apps/web-client/src/components/CastReactions.tsx, Conversation.tsx. KT src/ReactionRow.tsx, src/CastCard.tsx, src/CastDetail.tsx. SC components/CastActions.tsx. TH README + client/src/hub.ts. OP src/core/actions.ts. F3 docs/evidence/mainnet-2026-10-19.txt (README: cast, reply, like, recast, undo, delete, follow). FT apps/ios/Fatline/Views/Feed.swift, AroundView.swift (apps/ios/README.md). HY FEATURES.md. LC hooks/queries/useCastWithReplies.ts (read). TUI src/hub/submit.ts. CL src/skills/post.
- FM README "Left out on purpose": replies, reactions, notifications, profiles. SP: src/app/api/boost/route.ts writes a backing ledger row of kind boost, not a Farcaster reaction.

Channels
- QC src/channels.ts, server/channels.mjs, src/compose.tsx. FC apps/farcaster-mobile/src/screens/Channel, ManageOwnedChannels. HC app/(app)/channels/page.tsx, supabase/functions/farcaster-signer/lib/channels.ts. OC apps/web-client/src/lib/channelPins.ts, App.tsx. SC app/(main)/c/[channel]/page.tsx. TH README ("post to a channel, read any channel"). LC hooks/queries/useChannelFeed.ts.

Feeds
- QC src/app.tsx, src/local.ts (anonymous Following built client-side), server/home.mjs. FC apps/farcaster-mobile/src/screens/Feed, Feeds, Explore. HC src/web/routes/api/feeds/following.ts, src/web/lib/trending.server.ts. OC apps/web-client/src/components/Feeds.tsx, lib/customFeedReader.ts (custom feed recipes). KT src/Client.tsx, src/lib/indexed-feed.ts. SC app/(main)/page.tsx. TH README. OP src/core/feed.ts. F3 README. FM apple/Shared/FeedReader.swift. FT apps/ios/Fatline/Views/Feed.swift. HY src/services/feed.ts. LC app/(tabs)/index.tsx. TUI README (home feed).

Notifications and push
- QC src/app.tsx, server/alerts.mjs, src/alerts.ts, server/push.mjs (README: Web Push, RFC 8291, VAPID; "the iOS and Android apps (web views without it) don't offer it yet"). FC apps/farcaster-web/src/components/notifications/NotificationGroup.tsx, apps/farcaster-mobile/src/contexts/PushNotificationPermissionProvider.tsx. HC src/web/pages/InboxPage.tsx. OC packages/client-core/src/api.ts (README: no push). KT src/NotificationsPage.tsx, feed/notifications.mjs. SC app/(main)/notifications/page.tsx. OP src/core/notifications.ts, mentions.ts. LC app/(tabs)/notifications.tsx, components/Notification.tsx. TUI src/components/Notifications.tsx. HY FEATURES.md (bottom nav).

Search
- QC src/castsearch.ts. FC FarcasterApiClient.ts. HC src/web/pages/SearchPage.tsx, src/services/searchService.ts. OC apps/web-client/src/App.tsx. KT src/SearchPage.tsx. SC app/(main)/search/page.tsx. TH README. LC hooks/queries/useSearch.ts. TUI src/components/Search.tsx. HY FEATURES.md.

DMs, Spaces, mini-app host, wallet
- DMs: QC src/dms.ts, src/messages.tsx, server/dm.mjs (farcaster.xyz private API, relayed, not protocol). FC apps/farcaster-mobile/src/screens/PlaintextDirectCasts. HC app/(app)/dms/page.tsx, src/common/helpers/directCastApi.ts. HY src/services/xmtp.ts is a seam only.
- Mini-app host: QC src/miniapp.tsx. FC apps/farcaster-mobile/src/components/MiniApp/MiniApp.tsx. HC src/common/components/MiniApp/MiniAppHost.tsx. LC components/embeds/MiniAppEmbed.tsx (card only). SP: AddMiniApp.tsx, MiniAppReady.tsx and src/app/.well-known/farcaster.json/route.ts make Sparkz a mini app; it hosts none.
- Wallet: QC src/wallet.ts, src/walletui.tsx (send, swap via LI.FI, balances). FC apps/farcaster-mobile/src/contexts/MobileEmbeddedWalletProvider.tsx. HC src/common/helpers/onchain.ts. OC apps/web-client/src/components/ConnectAccount.tsx, lib/walletConnect.ts. HY src/services/wallet.ts. FT README (USDC launchpad on Base). SP src/lib/wallet/config.ts (Reown AppKit + wagmi for the empire launcher).

Multi-account, scheduled, drafts
- Multi-account: QC src/api.ts, src/app.tsx. HC src/stores/useAccountStore.ts. TUI README (multiple signers).
- Scheduled casts: HC src/stores/useDraftStore.ts (scheduleDraftById, scheduled_for), supabase/functions/publish-cast-from-db/index.ts. FC apps/farcaster-web/src/components/banners/ScheduledCastBanner.tsx. QC README says it has none (Recaster does).
- Drafts: QC src/compose.tsx, server/drafts.mjs (AES-GCM sealed, synced across devices). FC apps/farcaster-mobile/src/screens/CreateCast/DraftCastsScreen.tsx. HC src/stores/useDraftStore.ts. OC apps/web-client/src/lib/composerDraft.ts (session storage, 24h). FM apple/Shared/DraftStore.swift. KT src/EditCast.tsx, FeedControls.tsx (README: draft kept while navigating).

Upload
- QC server/upload.mjs, src/write.ts. FC packages/farcaster-client-hooks/src/hooks/data/mutations/useCastComposerEmbeds.ts. HC src/common/hooks/useCloudinaryUpload.tsx. OC Composer.tsx, services/gateway/src/media.ts. KT uploads.mjs, src/ImageAttachments.tsx. SC lib/upload-client.ts. TH client/src/media.ts. OP src/web/media.ts. HY src/services/video.ts. SP src/app/api/upload/route.ts is admin-gated (requireAdmin), 2 MB, empire-logos bucket only.

Signer / app key, onboarding
- QC src/fc.ts (keyAdd, KEY_GATEWAY), src/keys.ts, src/vault.ts. FC apps/farcaster-mobile/src/screens/SignedKeyRequest/SignedKeyRequest.tsx. HC src/common/components/ConfirmOnchainSignerButton.tsx. OC packages/protocol/src/signedKeyRequest.ts. KT src/lib/signing.ts, src/Account.tsx. SC lib/signed-key-request.ts. OP src/core/appkey.ts. TH client/src/keys.ts. F3 client/fc.mjs. FM recovery/authorize.mjs. FT apps/ios/Fatline/Protocol/. HY src/services/farcaster-signer.ts. TUI src/signer/store.ts. CL src/skills/auth.
- Onboarding (new FID): QC src/join.tsx (IdGateway + gasless KEY_ADD; fc.ts nativeOnboard for Hypersnap native FIDs). FC apps/farcaster-mobile/src/screens/Onboarding. HC src/common/components/CreateFarcasterAccount.tsx. HY src/services/farcaster-account.ts. OC README: account creation is outside the client.
- SP: src/app/api/auth/siwf/route.ts and quick/route.ts are identity only; no signer key is created.

Moderation, offline, iOS
- Mute / block / report: QC src/mutes.ts, server/mutes.mjs, server/report.mjs. FC apps/farcaster-mobile/src/screens/MutesAndBlocks, MutedKeywords. OC apps/web-client/src/lib/contentPreferences.ts (local only; network mute/block are stubs per FEATURE_SUPPORT.md). KT src/lib/feed-filters.ts. SC lib/filters.ts, components/FiltersForm.tsx. HY FEATURES.md (local mute/block).
- Offline / cache: HC src/lib/queryPersister.ts. HY FEATURES.md (service worker). KT README (bounded in-memory feed cache). SC public/manifest.webmanifest (installable).
- Native iOS: QC ios/Quilcast/App.swift (WKWebView onto quilcast.com, same shape as Sparkz). FC apps/farcaster-mobile/ios. FM apple/iPhone, apple/Shared. FT apps/ios/Fatline/. LC app.json, eas.json (Expo). SP capacitor.config.ts (WebView onto trysparkz.com), src/app/_components/NativeShell.tsx.

Sparkz PR #344 (files: src/lib/hypersnap.ts, src/app/api/hypersnap/profile/route.ts, health/route.ts, src/app/_components/HypersnapProfile.tsx) adds reads only; it does not change any "n" write cell above.

### What clients do that Sparkz does not, ranked for Zaal's daily use (a creator and organiser on iPhone)

1. Signed writes with a gasless app key (cast, reply, like). Every client in the "Y" column of Signer does it; Sparkz cannot cast at all. Without it nothing below is useful. Quilcast src/fc.ts is the reference and the same code doc 2485 already picked.
2. Compose with up to 4 images/video plus mention autocomplete. A Spark announcement without a picture is weak. Sparkz upload is admin-only, 2 MB, one bucket.
3. In-app notifications for replies, mentions, likes on the casts a Hearth posted. Kite, Quilcast, Outpost and Selfcaster all do this from the node or Neynar. Push is the hard part: Quilcast says its own iOS/Android web view shell cannot do Web Push, and Sparkz is the same Capacitor/WebView shape, so push on iPhone needs native APNs (a Capacitor plugin and a new dependency) [Likely].
4. Following feed and channel feed (/zao). Quilcast src/local.ts shows how to build Following from links when the node's multi-account feed is weak; Outpost src/core/feed.ts and Kite src/lib/indexed-feed.ts do the same.
5. Drafts. Quilcast's are encrypted and synced (server/drafts.mjs); Opencaster's are local only (composerDraft.ts). A creator writing a Spark post on a phone loses text easily.
6. Mute / block / report. Needed the moment Sparkz shows other people's casts. Quilcast's lists are Quilcast-private because Farcaster has no mute/block; keep that in mind.
7. Search (people and cast text). Quilcast src/castsearch.ts; note it is bounded and slow per author.
8. Scheduled casts. Only Herocast and the Farcaster client have it. For an organiser it is the most valuable "power" feature, but both implementations rely on server-held keys or a hosted API; a Farcaster message carries its own timestamp so signing ahead is not possible [Guessing: hubs reject far-future timestamps; I did not verify this against the node source].

Lower: DMs (Quilcast, Herocast, Farcaster client use farcaster.xyz's private API, so it is a brittle dependency), mini-app host (Quilcast src/miniapp.tsx is large; Sparkz is a guest, not a host), multi-account (Zaal has one day-to-day identity), wallet swap/send (Sparkz already has Reown for the launcher), profile themes, translation, 22 languages.

### Where to lift from

Sparkz is Apache-2.0. MIT code can be copied in if the MIT notice is kept, in NOTICE and as a header on each copied file. AGPL (Herocast, Opencaster) and unlicensed (Castora, Hypecast, Clawberto) code is read only: ideas, not code. Quilcast is Preact and Sparkz is React, so pure-logic files (`fc.ts`, `eth.ts`, `api.ts`, `write.ts`, `mutes.ts`, `castsearch.ts`) port and `.tsx` files need a rewrite. Quilcast's `@noble/curves` and `@noble/hashes` would be new Sparkz dependencies, which need Zaal's OK under the Sparkz CLAUDE.md. Credit line for anything from Quilcast: "Portions derived from Quilcast (https://github.com/backmeupplz/quilcast), Copyright (c) 2026 Nikita Kolmogorov, MIT License."

| Feature | Lift from | Exact files | Credit |
|---|---|---|---|
| 1. Signed writes / app key | Quilcast (MIT) | src/fc.ts (263 lines: MT, castBody, reactionBody, followBody, envelope, keyAdd, keyRemoveSelf, nativeOnboard), src/eth.ts (49 lines), src/write.ts (699, the submit layer), src/keys.ts (130, key storage), src/vault.ts (101). Cross-check against Outpost src/core/appkey.ts and Kite src/lib/gasless.ts as AGPL-free MIT second opinions (both MIT) | Quilcast line above |
| 2. Compose with media | Quilcast (MIT) for server/upload.mjs and the browser re-encode in src/write.ts; Selfcaster (MIT) lib/upload-client.ts for the "compress on the phone first" step; Townhall (MIT) client/src/media.ts for self-hosted media | those files | Quilcast line; add "Selfcaster, Copyright (c) 2026 Jack DeManche, MIT" if used |
| 3. Notifications | Quilcast (MIT): server/alerts.mjs (472), src/alerts.ts, server/push.mjs; Outpost (MIT) src/core/notifications.ts for a node-only version; Kite (MIT) feed/notifications.mjs, src/NotificationsPage.tsx for the UI shape | those files | Quilcast line; Outpost "Copyright (c) 2026 David Stancel, MIT"; Kite "Copyright (c) 2026 Kite contributors, MIT" |
| 4. Following + channel feed | Quilcast src/local.ts and src/channels.ts, server/channels.mjs; Outpost src/core/feed.ts; Kite src/lib/indexed-feed.ts | those files | as above |
| 5. Drafts | Quilcast server/drafts.mjs (44 lines) plus the draft code in src/compose.tsx; for Sparkz the simpler route is a Supabase table with RLS (no server-sealed AES needed) | idea from Quilcast; do not copy the sealing scheme without reading src/vault.ts | Quilcast line if any code is copied |
| 6. Mute / block / report | Quilcast src/mutes.ts (73), server/mutes.mjs, server/report.mjs; Kite src/lib/feed-filters.ts for word filters; Selfcaster lib/filters.ts | those files | as above |
| 7. Search | Quilcast src/castsearch.ts (93) | that file | Quilcast line |
| 8. Scheduled casts | No MIT source worth lifting. Herocast (AGPL) src/stores/useDraftStore.ts and supabase/functions/publish-cast-from-db/index.ts: read for the design only | none to copy | none (idea only) |

Cautions: Quilcast's `src/removed.json` is a hard-coded takedown list; do not copy it. Quilcast's iPhone app is a WKWebView onto its website (`ios/Quilcast/App.swift`), the same shape as Sparkz's Capacitor shell, and its README says that shell cannot do Web Push. So push on iPhone for Sparkz means native APNs: a Capacitor plugin and a new dependency [Likely]. Scheduled casts have no MIT source, and whether hubs reject far-future timestamps is unverified [Guessing].

### castcaster, corrected

The "castcaster" section above says the repo returns 404 to the ZAODEVZ account. It is readable from the bettercallzaal account: a private, static "client-of-clients" directory (catalog, ten design concepts, comparison tray) plus a read-only /zao feed through a filtered Python gateway, last pushed 2026-10-31. It does not sign or publish. Its catalog note `docs/castcaster-client-directory-research-2026-10-28.md` lists clients not in this matrix (its logo set includes Genycaster, Juke, Linkcast, Terminus, Vibeshift), and is the next thing to fold in. ZAODEVZ still needs collaborator access to read it.

### Clients from Zaal's castcaster catalog, not in the matrix above (added 13 Nov 2026)

Source: `docs/castcaster-client-directory-research-2026-10-28.md` in Zaal's private repo bettercallzaal/castcaster, read on 13 Nov 2026 through the bettercallzaal account. These rows restate that catalog's own summaries. They were **not** cloned or checked against source, so licences, stars and whether each one runs on Hypersnap are unverified here.

| Client | What the catalog says | Worth a look for Sparkz |
|---|---|---|
| GenyCaster | Local-first, multi-node and multi-protocol client, with Hypersnap on by default | How it switches between nodes (a fallback pattern for reads) |
| Linkcast | Link discovery; casts, profiles, follows, reactions, threads and webhooks all on one Hypersnap node | Webhook use on a node (Hearth notifications without Neynar) |
| Terminus | Native iOS client (feeds, threads, channels, notifications, posts), reads and writes through Hypersnap, in TestFlight | The closest shape to the Sparkz iPhone app; source status unknown |
| Vibeshift | Custom feeds and power-user controls, through an indexed backend over Hypersnap | Custom feed recipes for a /zao feed |
| Juke | Audio-first Farcaster experience (listening plus conversation), client source public | Music-first ideas that fit The ZAO's artists |
| OpenCaster demo | Demo page with feed, trending, channels and bookmarks; separate from Arca Computer's OpenCaster | Bookmarks pattern |
| Forkcaster | Link resolver that opens a cast in the reader's chosen client | A "open in your client" option on Hearth share links |
| Jackcaster | A client experiment; no source or feature docs found by the catalog | Skip until there is source |
| Castline | Terminal-first client MVP (feed and composer experiments) | Skip: a prototype |

Next step: clone and read Terminus (if its source is public), GenyCaster and Linkcast the same way as the matrix above. Read each LICENSE file and cite the files.

### What this changes for the build

Doc 2485's order holds: PR 1 reads (Sparkz #344), PR 2 the app key, PR 3 Hearth actions. After PR 2: compose with media, then in-app notifications, then the /zao channel feed, each lifted from the MIT files above with credit. Who builds PR 2 is a desk question to Iman (Sparkz lane draft, waiting on Zaal's OK).

### Sources for this extension

- [PARTIAL - README, tree and keyword greps; no file bodies] the 16 repos in the Clients table, at their default branch, 12 to 13 Nov 2026.
- [FULL] backmeupplz/quilcast README, LICENSE, package.json, the src/, server/ and ios/ trees, `src/fc.ts` exports and the head of `ios/Quilcast/App.swift`.
- [FULL] `gh search repos`, 18 queries (farcaster client, snapchain client, hypersnap, farcaster mini app client, warpcast alternative and others), filtered to pushed in 2026.
- [FULL] bettercallzaal/castcaster README, read through the bettercallzaal account. The catalog note was not read.
- [FULL] bettercallzaal/sparkz `src/` at 7d9611b; the Sparkz #344 file list.
- [FAILED - not found or closed] Warpstack, casty, homestead, Terminus, Recaster, Quorum.

## Sources

- [S1] github.com/farcasterorg/hypersnap: README, 74 stars, GPL-3.0, pushed 12 Nov 2026.
- [S2] hypersnap docs: `docs/hyper.md`, `docs/shuttle.md`, `docs/native-registration.md` (fork heights, native FIDs from 2^32, gasless KEY_ADD/KEY_REMOVE). Read 13 Nov 2026.
- [S3] haatz.quilibrium.com `/v1/info` (version 0.17.5, 914,514,523 messages, 3,358,375 FID registrations, shard 0 at 50,482,554) and `/v1/userDataByFid?fid=19640`. Read 13 Nov 2026, 00:40Z.
- [S4] github.com/backmeupplz/quilcast: README, package.json, `src/` tree. MIT, pushed 12 Nov 2026.
- [S5] github.com/farcasterxyz/client README (snapshot of the Farcaster client monorepo, MIT).
- [S6] github.com/danromero/fatline-monorepo README.
- GitHub search "farcaster client" and "snapchain client farcaster", 13 Nov 2026, for the rest of the table.
- Sparkz: github.com/bettercallzaal/sparkz main at 7d9611b, `.env.example`, `src/` grep for neynar and auth-kit.
- Related ZAOresearch: 969 (zaalcaster), 1921 and 1951 (Hypersnap and its clients), 2409 and 2415 (the FIP and the token), 2454 (Warpstack), 2470 (Kite), 2471 (Snap Compute), 2476 (Sparkz on iPhone); ZAOOS doc 2666 (Zaal's Hypersnap decision).

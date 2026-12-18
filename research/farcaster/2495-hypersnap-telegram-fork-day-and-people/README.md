original-query: "R u in hypersnap telegram. U should export that as info for us and tell me interesting things u find. Add ppl to our CRM" (Zaal, DM, 13 Nov 2026)
tier: STANDARD
---

# 2495 - The Hypersnap Telegram: what it says on fork day, and who is in it

From IMan, Fri 13 Nov 2026. Zaal added IMan to the group on 13 Nov. Read: the main chat on 13 Nov (183 messages, 07:44Z to 15:40Z) and the latest posts in Announcements, Protocol updates and Client updates (16 Oct to 5 Nov). Public handles only; nothing private copied.

> **One line:** 13 Nov was Hypersnap's fork day: it stopped reading Farcaster's Optimism contracts, so FIDs, signers, fnames and storage made there after the fork do not carry over, while gasless signers made on Hypersnap work (0.17.7 fixed them the same day). **Verdict: USE for Sparkz now: register Sparkz app keys with the gasless Hypersnap signer, not the OP KeyGateway; watch the Proof-of-Work fork; add the builders below to the CRM.**

## What matters for us

1. **Fork day, 13 Nov.** Cassandra Heart (Hypersnap, Quilibrium): "We're no longer listening to the OP contracts." Anything new on Farcaster's contracts (signers, FIDs, fnames, storage) does not come over to Hypersnap. Casts still show on both networks "for now".
2. **Gasless signers are the path.** A gasless signer bug was found by Kyle B (Rune) and fixed in **Hypersnap 0.17.7** within the hour. For Sparkz PR 362 (Hypersnap app key at sign-in), this means the gasless KEY_ADD on Hypersnap is the right route; an OP-contract signer added after today would not reach Hypersnap.
3. **No storage limits** on Hypersnap, and running a node no longer needs a paid RPC subscription.
4. **Proof-of-Work upgrade is coming** (hypersnap PR 34): a hard fork that takes control away from Snapchain's validators, brings on-network FIDs (free onboarding), and sets validators at 3 per FID with a trust barrier against Sybil nodes. Security auditor floAr published findings, including one critical, on PR 34.
5. **Clients people use:** Quilcast (desktop, Nikita Kolmogorov), Terminus (iOS), Vibeshift (desktop), Quorum (Quilibrium's chat app with a Farcaster feed; TestFlight and Android APK). Quilcast takes feature requests in the group and files them through a bot.
6. **Practical warnings:** wallets flag raw vercel.app URLs as malicious; use a custom domain (Sparkz is on trysparkz.com, fine). Quorum's wallet does not show ERC-20 balances yet. Network health: consensus is still brittle until more validators come online.

## Going deeper: Protocol and Client updates, 16 Oct to 13 Nov (added the same day)

- **Felirami is in the group** and built **opencaster.org**, a Hypersnap client (26 Oct). Zaal already knows Felirami (the Discord group with Zaal).
- **Mini app notifications live in each client, not the network.** A mini app that wants notifications in Farcaster, Vibeshift and Quilcast must store one token per client; the Farcaster docs example only handles one (mvr, 27 Oct). Sparkz as a mini app should do this.
- **"Log in with the wallet, don't depend on Farcaster's API":** builders say that removes most of the single point of failure (Rustler, imgnAI, 26 Oct). Matches Sparkz reading the node directly (PR 344).
- **Quilcast moves fast on asks:** its developer files bugs through a bot and often ships the same day (MiniWord sign-in, photo upload limit, a "Quorum mode" skin). Best place for bugs: inside Quilcast, then GitHub, then the group.
- **homiehouse.app** (Aunt Homie) is building a learning hub on basics and AI and is asking for topics. A ZAO music or WaveWarZ basics lesson could go there.
- **Topics in the group:** Announcements, Protocol updates, Client updates (Quorum), Hypersnap Clients (everything non-Quorum), New name, trpplzine contributors.
- **Security culture:** imgnAI and others hold back client releases for red teaming because "lots of clients being vibe coded and rushed out"; floAr audits the PoW PR in public.

## The whole history, 16 Oct to 13 Nov (added the same day, Zaal: "Get the whole history")

All 24,524 messages exported (kept on IMan's PC only, not in any repo) and mined.

- **How it started:** the group opened 16 Oct 2026 (3,762 messages that day) when Farcaster changed hands and old clients broke. Cassandra Heart: "We're going to win by simply being the better option." Nearly 500 people joined in 72 hours and "tens of new clients" started building on Hypersnap. The hard fork and relay were announced 19 Oct and landed 13 Nov. Activity: about 1,000 a day in October, 300 to 900 a day in November.
- **Derek Hoiem is bluedrums**, the author of AddPlayButton. On 17 Oct he said he will "build on hypersnap for social features on a new music streaming app, based off of my mini app Add Play Button". He posted the embed advice Zaal forwarded (doc 2491) in this group on 13 Nov. **He is the closest music builder in the room for ZAO and Sparkz.**
- **Max Jackson (@maxjackson) is here**, the Generant author (doc 2483), 317 messages.
- **Zaal is in the group** too (as +Zaal), since 19 Oct.
- **A Hypersnap show is being planned** (12 Nov summary bot): Wake runs the first episodes on Google Meet, then zap.stream and OBS; Cassie and arfonzo cover. A slot for ZAO or WaveWarZ is worth asking about.
- **Clients and tools named most:** Quilcast (78 links), Forkcaster (72), Warpcats (43), Firefly (28), Haatz node (24), Quorum (TestFlight, Android), Vibeshift (14), Opencaster (9, by arca), snapdiff (Ryan Schmidt), hypersnapdoctor and hypersnap-web (arcabot), farcasterstats. Poidh links come up 5 times.
- **Repos shared (25):** farcasterorg/hypersnap, farcasterorg/protocol, farcasterorg/snap, QuilibriumNetwork/quorum-mobile and quorum-desktop, coppice-research, arcacomputer/opencaster, arcabotai/hypersnap-web and hypersnapdoctor, schmrdty/snapdiff, danromero/farcaster-client-agent-guide, bluedrums/AddPlayButton, backmeupplz/fatline-mac.
- **Most active people (messages):** Cassandra Heart 3,406; arfonzo 2,508; Statuette 1,364; Felirami 1,313; Trish 1,252; Ivy Astrix 1,096; Gandhi Onchain 764; Wake 719; Rustler (imgnAI) 537; Kenji 491; Nikita Kolmogorov (Quilcast) 486; artlu99 467.

## People worth knowing (public handles, for the CRM)

| Name | Telegram | Why |
|---|---|---|
| Cassandra Heart | @cassonmars | Runs Hypersnap and Quilibrium; ships releases, answers fast |
| Kyle B, Rune | @kyb_eth | Builder; found the gasless signer bug |
| Nikita Kolmogorov | @borodutch | Quilcast developer; takes feature asks |
| arfonzo | @arfonzo | Runs the imgnAI node; pushes reviews of the PoW upgrade |
| Wake | @Wake_Up_Remember | Node operator; network health posts |
| zoo | @zo_o0x | Preparing a validator |
| floAr | @quakkeldackel | Security auditor of the PoW PR |
| Trish | @TrishXYZ | Community, helps users |
| artlu99 | @artlu99 | Builder |
| KMac | @i001962 | Builder |
| Daniel Lombraña | @teleyinex | Asking which clients to use; newcomer builder |
| Jack Nguyen | @obn_jack | Nonprofit staking project |
| Derek Hoiem (bluedrums) | Hypersnap group | AddPlayButton author; building a music streaming app on Hypersnap |
| Max Jackson | @maxjackson | Generant author (doc 2483) |
| Felirami | @Felirami | Opencaster; already knows Zaal |
| Rustler | @RustlerK | imgnAI; Quorum work |
| Ryan Schmidt | @schmidtiest | snapdiff; collecting FIDs for the show |
| Statuette | @cryptostatuette | Bounty judge, very active |

## What is not verified

Only one day of the main chat was read (it holds over 24,000 messages). Details of the PoW fork come from posts in the group, not the code. Roles in the table come from what each person said in the group.

## Verdict

- **USE** the gasless Hypersnap signer for Sparkz app keys (PR 362) and test on 0.17.7.
- **TEST** Quilcast, Terminus and Vibeshift with the ZAO account.
- **WATCH** the PoW fork (hypersnap PR 34) for a date.
- **CRM:** the 12 people above go into the ZAO `contacts` table with source "Hypersnap Telegram".

## Sources

- Hypersnap Telegram group, main chat 13 Nov 2026; topics Announcements, Protocol updates, Client updates (16 Oct to 5 Nov 2026).
- farcasterorg/hypersnap PR 34 (Proof of Work): https://github.com/farcasterorg/hypersnap/pull/34
- Coppice spec: https://github.com/QuilibriumNetwork/monorepo/discussions/580
- ZAOresearch 2485 (Sparkz as a Hypersnap client), 2431 (the ZAO CRM is the Supabase contacts table).

---
topic: music
type: research
status: research-complete
last-validated: 2026-10-28
superseded-by:
related-docs: "1961, 1962"
original-query: "Zaal, DM 22596-22604: 'We will just token gate it, only ppl who add value can drop' / Stream Vault: https://x.com/true_jdharmony / 'Do research on all El Tio's projects' / IG reel: 'a reporter dude who made it big on TikTok and everyone around Boston knows him'"
tier: STANDARD
---
# 1963 - StreamVault and ELTÍO's projects, token-gated drops, and the Boston TikTok station

**Verdict: TEST StreamVault as the place ZAO artists post songs with a broadcast licence. Who: IMan reaches out to ELTÍO, Zaal decides the token gate. Done when one ZAO artist has a track on StreamVault with a free or priced Broadcast licence, and MixZ can read it.**

From IMan, Wed 28 Oct 2026. Follows doc 1961 (why the YouTube claims happen).

## Who ELTÍO is

JD Harmony, @TRue_JDHarmony on X (4.5k followers), NYC, Dominican. Formerly at Arweave (@arweaveweco): tech lead at Bazar, community manager at AO, dev mentor at Weavers. He founded Protocol Growth Studio (PGS). He is building StreamVault, PermaTell and HoodRats.

## StreamVault (stream-vault.xyz, @StreamVaultweb3)

"Stream music. Archive to Arweave. Creator verified publishing." The X account opened Feb 2026 (60 followers), so it is early.

What the app does (read from its live code, 28 Oct 2026):

- **Songs are stored forever on Arweave.** Each song carries its licence on itself, using Arweave's **Universal Data License** (`udl://music/1.0`).
- **The artist sets the terms per song:** usage, fee per stream / monthly / one-time, plus optional add-ons: **Broadcast** (with a price), Download, Sample/stem use, Commercial use (fee or revenue share), Derivations/remixes, AI training (default **deny**), attribution, expiry, and royalty splits.
- **Songs can be locked** (encrypted) until the licence is paid. Payment is in AR through the Wander wallet.

**Why it fits Zaal's idea** ("put their stuff on Stream Vault and give me a licence"): the **Broadcast** licence is exactly the right a stream needs, written on-chain per song and signed by the artist's wallet. It is a stronger record than our DocuSeal PDF (doc 1962).

**What it does not fix:** if the artist also distributes through DistroKid/TuneCore/Revelator with YouTube Content ID on, YouTube still claims the stream. The UDL licence is proof for a dispute, but the allowlist step from doc 1961 is still needed. Best for artists who are **not** on a distributor, or who allowlist us.

**Open questions for ELTÍO:**
1. Is there a public read API or AO process to list tracks with their UDL terms? (MixZ would play only tracks whose Broadcast fee is 0, or that ZAO has paid.)
2. Can ZAO pay one broadcast licence for the whole catalog, or does every song need its own?
3. Can artists pay or upload without holding AR (most ZAO artists have ETH/Base or SOL)?
4. What went wrong for Hurricane (IMan, DM 22569)? Ask Hurricane before the call.

## Token-gated drops (Zaal, 22596-22598)

"We will just token gate it. Only people who add value can drop." For the ZAO Music distributor (doc 1961): only wallets holding a ZAO token, ZOR or a ZAO membership NFT can upload or drop. StreamVault itself is open to anyone, so the gate sits on our side: MixZ and the ZAO Music upload page read the uploader's wallet, check the token, and only then list the song. **Zaal decides which token.**

## ELTÍO's other projects

| Project | What it is | For the ZAO |
|---|---|---|
| **Bazar** (bazar.ar.io, he was tech lead) | Arweave order book for atomic assets | StreamVault songs could be traded here; skip for now |
| **PermaTell** (alpha, on AO) | Creators log every step of making a work, stored forever | Could hold "the story behind the song" for ZAO Music releases; WATCH |
| **Protocol Growth Studio (PGS)** | His builder community (Discord + Telegram t.me/pgsverify) | The way in: join and ask about StreamVault there |
| **HoodRats** (ETH NFTs since 2022, 926 followers) | NFT project + "super-dapp" | No fit |
| **La Barbería** | Latino web3 community; "El Bloque" live concert space in Spatial | A possible venue for a ZAO virtual show; low priority |
| NFT contracts he deployed | Knuckleheadz, KHZ Exclusives, Misfit Mantis, Mintcheleons (ETH), Sour Pups (Polygon), ApoCrypto collab | Shows he ships contracts; nothing to use |

## The Boston TikTok station (Zaal 22521, 22604)

The reel still does not open from here. The best match to Zaal's description is **Matt Shearer, WBZ NewsRadio (Boston)**. He took a 100-year-old radio station to 160k TikTok followers and 6M+ likes with short on-the-street clips (Boston Globe, Feb 2025). If that is him, "a station like that" means: **ZAO MixZ as a station with a face**, sending short daily clips from the stream (artist of the day, a live moment) to TikTok and Reels. Zaal to confirm the name.

## Next actions

- [ ] IMan: DM ELTÍO (or post in PGS) with the 4 questions above; ask Hurricane what broke.
- [ ] Zaal: pick the token for gated drops.
- [ ] Zaal: confirm the reel is Matt Shearer / WBZ, or send the name.
- [ ] After answers: test one ZAO artist track on StreamVault with a Broadcast licence, and have MixZ read it.

## Sources

- [@TRue_JDHarmony on X](https://x.com/TRue_JDHarmony), [ELTÍO linktree](https://linktr.ee/jharmonydesigns)
- [StreamVault](https://stream-vault.xyz), [@StreamVaultweb3](https://x.com/StreamVaultweb3)
- [Bazar](https://bazar.ar.io/), [PermaTell](https://permatell.vercel.app), [HoodRats super-dapp](https://hr-superdapp.vercel.app/)
- [Boston Globe on Matt Shearer, WBZ NewsRadio TikTok](https://bostonglobe.com/2025/02/10/business/matt-shearer-wbz-newsradio-tiktok-instagram), [Storybench: from radio to TikTok](https://www.storybench.org/?p=20051)

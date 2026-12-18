---
topic: music
type: research
status: research-complete
last-validated: 2026-10-28
superseded-by:
related-docs: "1660, 1709, 333"
original-query: "Zaal, DM 22532-22577: YouTube blocked the ZAO MixZ stream over 3 songs. 'Let's research this plus stream vault. I wanna tell people to put their stuff on stream vault and give me a licence. Can u write down a document for licensing things. Can we become a distributor. Can we become a label. Let's research ZAO Music as a mechanism for our community.'"
tier: STANDARD
---
# 1961 - Stream-safe music for ZAO MixZ: why the claims happen, the play licence, label vs distributor

**Verdict: USE. Who: IMan runs the artist asks, Zaal signs as ZAO Music. Done when every artist on the online MixZ roster has (1) signed the ZAO play licence and (2) allowlisted the ZAO YouTube and Twitch channels with their distributor, or is off the online roster.**

From IMan, Wed 28 Oct 2026.

## What happened

YouTube blocked Zaal's "ZAO MixZ" stream video on 28 Oct. 5 claims, 3 seen in the email:

| Song | Artist | Claimed by | Where MixZ got it |
|---|---|---|---|
| B.T.T.B | NDA | [Merlin] Revelator | SongChainn |
| BOSSED UP | NDA | [Merlin] Revelator | SongChainn |
| Flip | Camstar & Krytic ft Dagger | TuneCore | WaveWarZ Africa page on Audius |

Fix shipped the same day: branch `mixz-claims-off-air` (ZAODEVZ/Aurdour, commit 9299ef4). All of NDA and Camstar & Krytic are off the online app; IMan's local copy still plays NDA. The other 2 claims are behind "VIEW ALL 5 CLAIMS" in the email: Zaal to screenshot them so they come off too.

## Why it happens (this is not an Audius problem)

1. An artist puts a song out through a distributor (Revelator, TuneCore, DistroKid...). Most distributors turn on **YouTube Content ID** for the song, often by default.
2. YouTube now fingerprints the song. Any video or stream that plays it gets a claim for the distributor, wherever our copy came from (Audius, SongChainn, a file).
3. Audius and SongChainn only give us the right to stream it inside their apps. That is not a licence to put it in a YouTube or Twitch video.

So the risk is any artist who **also** distributes to Spotify/YouTube. NDA distributes his whole catalog through Revelator, so every NDA song can be claimed, not only Vol 1 and 2 (which we blocked on 15 Oct after "Still").

A claim is not a strike. But a claim can block the video (as here), and Twitch acts on DMCA notices against the channel, which is worse.

## The fix that works: licence + allowlist, per artist

A licence alone does not stop Content ID; the robot does not read our contract. Each artist has to do two things:

1. **Sign the ZAO play licence** (below). This is what lets us play them, and what we show if a claim needs disputing.
2. **Allowlist (whitelist) our channels with their distributor**, so the fingerprint skips our videos:
   - **Revelator** (NDA): safelist form in their help center, "Safelisting / Whitelisting a YouTube Channel"; they want only the channel ID from the URL.
   - **TuneCore** (Camstar & Krytic): Channel Preferences covers the artist's own channel; for another channel (ours) they ask TuneCore support. TuneCore says its claims do not block unless the artist asks, so this block may have come from the YouTube side or a third party: worth asking Camstar.
   - **DistroKid**: "YouTube whitelist" on the release; add our channel URL.
   - Artist with no distributor (only Audius / SongChainn): nothing to allowlist, the licence is enough.

Once both are done, the artist goes back on the online roster (`VERIFIED_ARTISTS` in `web/dj/SongChainn.js`, and out of `OFF_AIR` in `web/dj/ZaoCrate.js`).

Channels to give them: ZAO YouTube channel ID (Zaal to send), Twitch channel URL.

## The ZAO play licence (what artists sign)

We already have one: IMan's own grant, `iman-desk/media/iman-afrikah-play-rights.md`, read by MixZ's `Licence.js` (`SIGNED`). Same text for every artist, short:

> I, [artist], own or control the recordings below (or all my recordings). I let ZAO Music (BCZ Strategies LLC) play them in ZAO MixZ, DJ sets and live streams on YouTube, Twitch, X and Farcaster, mixed or whole, with my name shown. No selling, no new releases, no ads money on my songs without asking me. I keep all my rights. I can end this with 14 days notice. I have allowlisted the ZAO channels with my distributor: [yes / no distributor].

Each signed one becomes a `SIGNED` entry in `Licence.js` and a file next to IMan's. Then MixZ can show "licensed by the artist" on the now-playing card.

## Stream Vault

We could not find a live product called Stream Vault. The only match is an ETHGlobal hackathon project (StreamVault, pay-per-stream on Base Sepolia, a testnet prototype). Hurricane had problems with the one Zaal means. **Zaal: send the link.** Whatever it is, it only fixes the claims if artists also allowlist our channels; a platform cannot switch off Content ID for a distributor.

## Can we become a label?

**We already are.** ZAO Music is a DBA under BCZ Strategies LLC, distributing through the ZAO Music DistroKid account, with 70/20/10 on-chain splits (docs 1660, 1709). What is missing is using it for this:

- Songs released **through ZAO Music's own DistroKid** are ours to allowlist: one dashboard, every ZAO channel safe. That is the cleanest stream-safe catalog we can build.
- New ZAO Music releases: turn Content ID on (to earn from others' re-uploads) and allowlist every ZAO channel at release.

## Can we become a distributor?

**Yes, as a white-label distributor. Not with our own DSP deals.** IMan's angle (DM 22578): independent artists are rising, so a distributor with perks will hit.

- **Own deals: no.** Spotify, Apple and YouTube only take music from approved distributors; direct deals want a catalog and revenue history, often multi-year and exclusive.
- **White-label: yes.** A partner runs delivery to the stores, we run the brand, the artists and the perks. Listed prices (vendor pages, check before paying):

| Partner | From | Notes |
|---|---|---|
| LabelGrid | $59/month + $250 setup, 1,000 tracks | Public API with sandbox, so MixZ / SongChainn can plug in |
| VerseOne | $199/month | African music focus |
| Revelator Pro (White Label) | $249/month, 3,000 assets | Same company that claimed NDA; has Content ID and allowlisting built in |

**The perks only ZAO can give:** ZAO channels allowlisted at release (stream-safe on MixZ, Twitch, YouTube from day one), plays on the ZAO MixZ stream, WaveWarZ battles as release events, 70% on-chain split (doc 1709), SongChainn upload.

**When:** start on the ZAO Music DistroKid account (doc 1660) for the first 10 to 20 releases; move to white-label once the cost is covered: LabelGrid's lowest plan is about $960 in year one ($59 x 12 + $250), so about 40 artists at $25/year, or a sponsor. Zaal decides the money (lowest-overhead rule).

## ZAO Music as the community mechanism

1. Artist joins: signs the play licence, allowlists our channels (or releases through ZAO Music).
2. Their songs go on the online MixZ roster and the stream.
3. Plays and streams show their name and links; ZAO Music releases pay 70% to the artist on-chain.
4. Anyone not done with step 1 plays only on local copies, never on stream.

That turns "can we play this?" into a list we can check, and gives artists a reason to release through ZAO Music, which later becomes the white-label distributor above.

## Next actions

- [ ] Zaal: screenshot the other 2 claims; send the ZAO YouTube channel ID; send the Stream Vault link.
- [ ] Zaal: merge the `mixz-claims-off-air` PR.
- [ ] IMan: send the play licence + allowlist ask to each roster artist, starting with NDA (Revelator) and Camstar (TuneCore).
- [ ] IMan: add each signed artist to `Licence.js` `SIGNED` and back on the online roster.

## Sources

- [Revelator: YouTube help folder (Safelisting / Whitelisting a YouTube Channel)](https://helpdesk.revelator.com/support/solutions/folders/69000641528)
- [TuneCore: YouTube Content ID help](https://support.tunecore.com/hc/en-ca/sections/360009424711-YouTube-Content-ID)
- [DistroKid Content ID fees and rules (Third Chair)](https://usethirdchair.com/blog/distrokid-content-id-fees-rules-and-red-flags)
- [StreamVault, ETHGlobal showcase](https://ethglobal.com/showcase/streamvault-8niwo)
- [LabelGrid: white-label distribution platforms compared](https://labelgrid.com/compare/best-white-label-music-distribution-platforms/)
- [Revelator Pro pricing](https://revelator.com/pricing/revelator-pro)
- [VerseOne white label distro (Music In Africa)](https://www.musicinafrica.net/node/333650)
- [LabelGrid: direct DSP deals (SOBO)](https://labelgrid.com/blog/guides/sobo-direct-dsp-deals-guide/)
- [Interspace: music sub-distribution](https://interspacemusic.com/blog/?p=5264)
- ZAOresearch 1660 (release pipeline), 1709 (release protocol), 333 (licensing and label)

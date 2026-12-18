---
topic: music
type: research
status: research-complete
last-validated: 2026-10-26
superseded-by:
related-docs: "1942, 1937"
original-query: "Zaal DM 22174-22179: collabs only for ZAO music, a virtual studio, research open source"
tier: STANDARD
---
# 1943 - An open-source virtual studio for ZAO collabs

From IMan, Mon 26 Oct 2026. Stars and dates from the GitHub API, 26 Oct 2026.

## Answer
Yes, built for working on the same song at different times. **openDAW** (AGPL-3.0, runs in the browser) shipped live multi-user rooms on 26 Mar 2026: edits sync in real time, samples move peer to peer (WebRTC), recordings are shared with the room. Truly live jamming Zambia to Maine is not possible with any tool: the distance alone puts the round trip around 250 ms or more (estimate).

## Candidates
| Name | Role | License | Last push | Stars | Runs on | Fit (1-5) |
|---|---|---|---|---|---|---|
| openDAW | Browser DAW, live rooms | AGPL-3.0 | 2026-10-25 | 2,377 | Browser | 5 |
| 0xSplits | On-chain revenue splits | GPL-3.0 / MIT SDK | 2026-10 | 162 | Contracts | 4 |
| Demucs (adefossez) | Split a song into stems | MIT | 2026-08-31 | 3,451 | Server | 4 |
| ACE-Step 1.5 | Open music generation | MIT | 2026-10-11 | 14,039 | GPU / fal.ai | 4 |
| YuE | Songs with lyrics | Apache-2.0 | 2026-10-06 | 12,716 | GPU | 3 |
| NINJAM | Jam in delayed loops (lag-proof) | GPL-2.0 | 2025-06-01 | 368 | Desktop | 3 |
| Audiotool 3 / NEXUS | Multiplayer DAW (closed), SDK open | Apache-2.0 SDK | 2026-09-26 | 16 | Browser | 3 |
| GridSound | Browser DAW, one user | AGPL-3.0 | 2026-10-25 | 1,882 | Browser | 3 |
| DAWproject | Move projects between DAWs | MIT | 2025-07-12 | 1,046 | Format | 3 |
| SonoBus | Live peer-to-peer audio | GPL-3.0 | 2026-09-04 | 2,216 | Desktop | 2 |
| Jamulus / JackTrip | Low-latency live jamming | GPL-2.0 / mixed | 2026-10 | 1,140 / 1,057 | Desktop | 2 |
| Wit / OpenJam / Pepper | Version control for music | Apache-2.0 / ? / ? | 2026 | 1 / ? / ? | Early | 1 |

## The ZAO virtual studio (3 pieces)
1. **The room:** our own openDAW at e.g. studio.thezao.com (AGPL: our changes stay public).
2. **The stem shelf:** Demucs + ACE-Step on a server or fal.ai; every bounce saved as a version, and a Discord bot (RewindZ style) posts "v3 by Afrikah".
3. **The payout:** one 0xSplits contract on Base per release, shares from who added which stems.

**How a song gets made:** Maine lays the beat in the room; Zambia joins live or hours later and records vocals; the bot logs each version; on release the split pays both wallets. For a live session, NINJAM's delayed-loop mode is the only thing that survives the lag. Fits Zaal's "collabs only" rule for ZAO Music: the first drop is the trading cards track with Cannon Jones (doc 1942).

## Gaps
- No open-source live jamming over intercontinental latency.
- openDAW self-hosting docs, room size and stem export: not verified.
- No mature open-source version control for audio; no project ties stem history to on-chain splits (that glue is ours to build).
- Big WAV transfers from Zambia may be slow: plan compressed previews.

## Not verified
OpenJam / Pepper licenses, openDAW self-hosting and room limits, Audiotool's latency claim, JackTrip's exact license.

## Sources
- https://github.com/andremichelle/openDAW ; https://buttondown.com/opendaw/archive/live-collaboration-is-here-u1f30f/
- https://github.com/audiotool/nexus ; https://github.com/gridsound/daw ; https://github.com/justinfrankel/ninjam
- https://github.com/jamulussoftware/jamulus ; https://github.com/jacktrip/jacktrip ; https://github.com/sonosaurus/sonobus
- https://github.com/adefossez/demucs ; https://github.com/ace-step/ACE-Step-1.5 ; https://github.com/multimodal-art-projection/YuE
- https://github.com/0xSplits/splits-contracts ; https://github.com/bitwig/dawproject ; https://github.com/sep-lab/Wit
- https://www.waterandmusic.com/splitting-the-difference-music-and-web3s-multiplayer-problem/

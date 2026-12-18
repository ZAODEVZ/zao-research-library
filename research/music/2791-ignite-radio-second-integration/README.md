# 2791 - Ignite Radio as the second WaveWarZ integration

**Researched:** 2026-12-17
**Asked by:** Zaal, DM 16 Dec ("Thry would br a perfect second integratiom")
**Builds on:** ZAOOS doc 2269 (Ignite Radio teardown, Aug), ZAODEVZ/ignite-radio-bot (built with RJ's OK, Oct), the 20 Oct MixZ import ask to RJ, bettercallzaal/wavewarz-arena-demo (the first integration).

## One-line answer

Ignite Radio launched blind song battles on 16 Dec, the same shape as a WaveWarZ battle, so the second WaveWarZ Connect integration is to put a WaveWarZ market on each Ignite battle, with Ignite keeping its own vote and AI judge.

## What Ignite shipped (checked live, 17 Dec)

| Thing | What it is |
|---|---|
| Battles page | igniteradio.xyz/battles. "Two songs, no names": listeners hear Song A and Song B, vote, then see who made which. |
| Length | About 48 hours per battle (16 Dec battle ends 18 Dec 16:31 UTC). |
| AI judge | "Sonar" scores every song blind, scores hidden until you vote. |
| Challenges | "Throw a challenge": one station challenges another. |
| Live now | 2 battles, both from R&Rj (RJ's own station): vs ThunderStruck (Electronic), vs Velvet Static Rebellion (Pop). 0 closed, no standings yet. |
| Public API | `GET /api/battles` and `GET /api/battles/:id`, no key: id, status, genre, start, end, both stations (id, name, art), Sonar status. Votes and results are not in the public read. |
| Embed | igniteradio.xyz/embed already gives a player for other sites. |
| Backend | Still one server on SQLite (`/api/health`), same as in August. |

## Why they fit as integration number two

1. **Same game.** Two songs head to head, the crowd decides. WaveWarZ adds the money side (trade shares on a side, claim when it settles) that Ignite does not have.
2. **Already family.** Ignite sponsors WaveWarZ (doc 2269), RJ OK'd our Discord bot, and Tom Fellenz's catalogue is on Ignite.
3. **The arena proved the path.** wavewarz-arena-demo runs every WaveWarZ action from the Connect SDK alone. A second site using the same SDK is the point of the SDK.
4. **Their battles have no stakes yet.** No closed battles, no standings: the right moment to offer the market before their format sets.

## The integration, three steps

| Step | What | Who |
|---|---|---|
| 1. Read | ZAO arena lists live Ignite battles beside WaveWarZ ones, from `/api/battles`, every link to Ignite's player. No audio copied. | Us, no ask needed |
| 2. Market | Each Ignite battle gets a WaveWarZ battle (same two artists, same end time). Ignite's page shows "Back a side on WaveWarZ" from the Connect SDK. Ignite's vote and Sonar stay as they are. | RJ adds the button; we write the snippet |
| 3. Settle | When Ignite closes a battle, its result settles the WaveWarZ one. Needs Ignite to publish the winner in the public API. | RJ |

## Open points

- **Chains differ.** Ignite is on Sui, WaveWarZ is on Solana. Step 2 asks a Sui audience to use a Solana wallet (Phantom). Fine for a start, worth saying to RJ up front.
- **Who signs the launch.** Each WaveWarZ battle launch is an on-chain action; whether Ignite, the artist or we launch it is RJ's and Zaal's call.
- **Result in the API.** Step 3 depends on Ignite exposing the winner; today the public read has no votes or winner.
- **Old asks still open:** the 20 Oct ask to open Ignite songs to MixZ, and the tipping bug from doc 2269 (station owner address missing from the API).

## Next

Send RJ one short note: we would like each Ignite battle to also run as a WaveWarZ battle, starting with a read-only list in the ZAO arena; can the API include the winner when a battle closes?

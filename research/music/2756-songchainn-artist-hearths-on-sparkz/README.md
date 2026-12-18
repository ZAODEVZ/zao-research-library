---
topic: music
type: decision
status: research-complete
last-validated: 2026-12-01
superseded-by:
related-docs: "2485, 2491, 2753"
original-query: "Zaal 2026-12-01 (#28328 + the 1 Dec coworking call): 'make a wavezstation hearth too and make every drop a spark', which became a SongChain Hearth: every artist gets their own Hearth on Sparkz and their songs are Sparks."
tier: STANDARD
---

# 2756 - SongChainn artists as Hearths on Sparkz, every song a Spark (scope)

> **Goal:** Scope how each SongChainn artist gets their own Hearth on Sparkz, with every released song shown as a Spark. **Scope only, nothing is built yet.** SongChainn (songchainn.xyz, also the home of WaveWarZ Africa) stays the product. Sparkz only mirrors it, and no second music site gets built.

## Verdict (3 lines)

1. **It fits with no Sparkz schema change.** A SongChainn artist becomes a `creator` Hearth, a published song becomes a `moment` Spark ("a drop"), and a song with a coin becomes a `token` Spark. All three already exist in Sparkz (migrations 0001 and 0008).
2. **Only verified, opted-in artists.** Use SongChainn's `artist_claims` and `artist_accounts`. Never create a Hearth for someone who hasn't claimed their profile.
3. **Pilot by hand with one artist this week (IMan), then a small one-way sync job.** SongChainn is the source of truth, Sparkz only mirrors it, and every Spark links back to songchainn.xyz.

## The mapping

| SongChainn (songchainn2, Supabase) | Sparkz | Notes |
|---|---|---|
| `artist_accounts` + a verified `artist_claims` row | Hearth, `type = 'creator'`, slug from the artist handle | Owner signs in to Sparkz (Farcaster, wallet, or the no-crypto sign-ins). The SongChainn artist id is kept in Hearth metadata |
| `songs` where `is_published = true` | Spark, `kind = 'moment'`, `status = 'live'`, title = song title, link = the song's songchainn.xyz page | The "drop". `published_at` gives the order |
| `song_coins` row for that song | Spark, `kind = 'token'`, link = the coin | Only when a coin exists. No new coin is launched from Sparkz for this |
| `battles` the artist won (WaveWarZ Africa) | Spark, `kind = 'event'` (optional, phase 2) | Links to songchainn.xyz/wavewarz-africa |
| `liked_artists`, plays (`song_analytics`) | Not mirrored | Boost on Sparkz is its own backing signal |

**Why no migration:** Spark `kind` already allows `moment, token, nft, bounty, event`, Hearth `type` already allows `creator`, and `link` must be `https://`, which songchainn.xyz pages are. The SongChainn ids live in existing metadata fields. So this needs no HOLD-labelled migration PR.

## How it gets built

| Phase | What | Who | Size |
|---|---|---|---|
| **0. Pilot** | Open one Hearth by hand for IMan's artist profile through the Sparkz admin flow, and light 3 song Sparks by hand from his published songs | IMan (admin) | 1 hour |
| **1. Sync job** | A script in the SongChainn repo that reads verified artists and published songs, then calls Sparkz `POST /api/sparks` as admin. Idempotent: the SongChainn song id is stored on the Spark, so a re-run never doubles it. One-way, nightly or on publish | IMan | 1 to 2 days |
| **2. Button on SongChainn** | "Open your Hearth on Sparkz" on the artist dashboard, which sends a request Zaal approves | IMan + Zaal | 2 days |
| **3. Optional** | WaveWarZ Africa battle wins as `event` Sparks | IMan | half a day |

**Rules it follows:**
- Sparkz Hearths open by invitation and Zaal approves who opens one. So phase 1 creates Hearths only for artists Zaal has approved, and the job only lights Sparks on them.
- No coin is launched by the sync. A `token` Spark only links to a coin that already exists.
- No "raise" or "buy" language on the Hearth (Sparkz positioning). The ask is "back the artist".
- SongChainn's service keys stay in SongChainn. Sparkz gets only an admin token for its own API, kept on the server.

## Questions for Zaal (2)

1. **Approval:** do you approve each artist Hearth one by one, or give one yes for every verified SongChainn artist? Default: one by one for the first 10.
2. **Pilot:** start with IMan's own artist Hearth this week? Default: yes.

## Sources

- Sparkz schema: `supabase/migrations/0001_capsule_foundation.sql` (Hearth types), `0008_sparks.sql` (Spark kinds, https links), `src/app/api/sparks/route.ts` (owner or admin lights a Spark) in bettercallzaal/sparkz, read 1 Dec 2026.
- SongChainn schema: `src/integrations/supabase/types.ts` in imanafrikah-base-eth/songchainn2 (tables `artist_accounts`, `artist_claims`, `songs`, `song_coins`, `battles`), read 1 Dec 2026.
- Sparkz /help copy: "A Spark is an event on a Hearth: a launch moment, a drop, a bounty, a show."

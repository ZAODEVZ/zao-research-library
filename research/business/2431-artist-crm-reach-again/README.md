---
topic: business
type: research
status: research-complete
last-validated: 2026-11-06
related-docs: 110, 446, 712, 737, 772, 1367, 1604
original-query: "I wanna make a CRM of any and all artists we can resend. Research"
tier: STANDARD
---

# 2431 - Artist CRM: one list of every artist we can reach again

> **One line:** We already have 3 half-built CRMs and 6 places artist names live; do not buy a tool, add an artist layer to the Supabase `contacts` table ZOE already writes to, import the 6 sources, and send per-event outreach lists that respect opt-out.

## Key decisions

| # | Decision | Why |
|---|----------|-----|
| 1 | **No new tool.** Build on the Supabase `contacts` table (ZOE's live CRM, 951 rows per the bot code, July 2026). | It is the only CRM store with real rows. ZOE and the ZAOcowork `/crm` page already read and write it. Passes the lowest-overhead rule. |
| 2 | **Add an artist layer, not a fourth CRM.** New tables `artists`, `artist_handles`, `artist_appearances`, `outreach_sends`, each linked to `contacts.id`. | Artists are contacts with extra facts (handles per platform, events played, consent). Doc 1604's `zao_artists` spec is the base shape, merged in, not a separate island. |
| 3 | **Consent is a column, not a promise.** `contact_ok` (yes / no / unknown) and `opted_out_at` on every artist. No send goes to `no` or opted-out. | "Resend" only works if artists keep wanting it. One unwanted blast burns a booking relationship. |
| 4 | **Public handles and artist-given info only.** Phones stay in the ZAOstock form sheet (ZAOstock decision 0006). No scraping of private data, no DMs harvested from chats. | Matches decision 0006 and doc 737's PII rules. |
| 5 | **ZOE keeps it fresh** with a weekly sync from WaveWarZ, ZAOstock, COC Concertz, and the sign-up form, plus "logged a DM with X" in Telegram. | Doc 712's point: CRMs die because humans do not log. ZOE already logs. |
| 6 | **Fix before adding:** confirm the `contacts` read policy is not open to the anon key (see Gap 4). | The legacy table was created with `FOR SELECT USING (true)`. Artist rows must not land in a world-readable table. |

## What exists already (searched 6 Nov 2026)

| Doc / build | What it is | State today |
|-------------|-----------|-------------|
| Doc 110, ZAOOS `/directory` | `community_profiles`: 49 members imported from the old Webflow CRM, socials per platform | Built. Members, not a booking list. |
| Doc 712, ZAOcowork `/crm` | `contacts` + `contact_log` inside the cowork tracker | Built (`src/app/crm`, `src/lib/contacts.ts`, `/api/crm/contacts/[id]/log`). |
| Doc 737, Airtable "ZAO CRM AGENTIC" | Contacts / Activity / Opportunities base | Superseded by 772. Archive only. |
| Doc 772, ZAOOS `/crm` + `/network` | `crm_contacts` + `crm_interactions`, public view for build-in-public | Code and SQL shipped (`scripts/20260529_crm.sql`). ZOE's code says these tables **do not exist** in the live Supabase (22 July note), so `/crm` and `/network` likely show nothing. ZOE was retargeted to `contacts`. |
| ZOE `bot/src/zoe/crm.ts` | Writes contacts + touch logs from Telegram, dedup by name, never publishes | Live. Writes to `contacts` (951 rows) + `contact_log`. Handles ride in `tags` as `fc:` / `x:` / `gh:` / `tg:`. |
| Doc 1604, `zao_artists` | Canonical artist directory: Audius + X + Farcaster handles, battles, SOL earned, booking status | **Spec only.** Build-by date was 22 Aug 2026. No migration or code found in ZAOOS, ZAOstock or ZAOcowork. |
| Docs 1367, 446 | COC #8 outreach tiers and templates; Crown Vics invite | One-off outreach briefs. The tiers are exactly what a CRM should produce on demand. |

No other doc in ZAOresearch (2,077 numbered docs) covers an artist CRM. No `crm` or `artist-directory` repo exists under ZAODEVZ or bettercallzaal.

## Where artist data lives today

| Source | Store | What it holds | Size (last known) |
|--------|-------|---------------|-------------------|
| ZAOstock | Supabase `artists` per `event_id` (ZAOstock repo) + Google form responses sheet | Acts, status, genre, city, socials, bio, photos; phones and emails only in the sheet | 9 acts in the old `stock_artists` (Apr), Oct 3 lineup in the new table |
| WaveWarZ | `wavewarz_artists` table in ZAOOS; hardcoded `ROSTER` in wwtracker `lib/artists.ts`; wavewarz.info public API | Audius handle, wins, SOL volume, linked ZAO FID | 34 roster artists in wwtracker |
| COC Concertz | Firebase Firestore `artists/{slug}` (CoCConcertZ repo) | Stage name, slug, social links, artist login | COC 6, 7, 8 lineups (setup scripts per show) |
| Farcaster /zao members | ZAOOS `users` + `community_profiles` | FID, socials, music links | 49 imported + live members |
| Telegram | Group chats, DMs | Who said yes, who asked to play | Not structured |
| Airtable | Archived CRM base | People from Gmail imports | Archive |
| Supabase `contacts` | ZOE + ZAOcowork CRM | Everyone ZAO met, artists mixed with sponsors and partners | 951 rows |

The same artist shows up under different names in each (Audius handle, X handle, stage name, legal name). Doc 1604 already named this as the core problem.

## The gap

1. **No single "who can we reach again" list.** Each event rebuilds its lineup from memory and chat search (doc 1367 did it by hand).
2. **No consent or opt-out field anywhere.** `contacts`, `crm_contacts` and `stock_artists` have none.
3. **No "events played" history across brands.** A ZAOstock act who also battled on WaveWarZ is two unlinked records.
4. **Two CRM schemas disagree.** ZAOOS `/crm` reads `crm_contacts` (missing); ZOE and ZAOcowork use `contacts`. The legacy `contacts` SQL also has a read policy of `USING (true)`; check it is not granted to anon before adding artists.
5. **The 1604 spec never got built,** so nothing reads it.

## Recommendation

### Data model (Supabase, same project as `contacts`)

| Table | Key columns |
|-------|-------------|
| `artists` | `id`, `contact_id` (fk `contacts`), `display_name`, `genre`, `city`, `country`, `artist_type` (solo / band / DJ / producer), `contact_ok` (yes / no / unknown), `consent_source` (form / DM / event sign-up), `consent_at`, `opted_out_at`, `preferred_channel` (farcaster / x / telegram / email), `last_contacted_at`, `booking_status` (from 1604), `source`, `notes` |
| `artist_handles` | `artist_id`, `platform` (audius / x / farcaster / instagram / telegram / spotify / soundcloud / website), `handle`, `verified` (bool), `is_public` (bool) |
| `artist_appearances` | `artist_id`, `brand` (zaostock / wavewarz / coc / mixz / cypher), `event_name`, `event_date`, `role` (headline / support / battle / DJ), `result` (WaveWarZ win/loss, SOL) |
| `outreach_sends` | `artist_id`, `list_name` (e.g. "ZAOstock 2027 invite"), `channel`, `sent_at`, `sent_by`, `reply` (yes / no / none), `follow_up_at` |

Emails stay in `contacts.email` (already private, service-role only). No phone column, per decision 0006.

### How artists get in

| Path | How | Who |
|------|-----|-----|
| One-time import | Script per source: ZAOstock `artists`, wwtracker `ROSTER` + wavewarz.info API, COC Firestore `artists`, `community_profiles` where category is musician, existing `contacts` tagged artist. Dedup on handle first, then name. | Claude Code, one run, dry-run first |
| Sign-up form | One public form "Play a ZAO event" (name, stage name, handles, genre, city, preferred channel, a checked "you can contact me about future shows" box). Writes `contact_ok = yes` with `consent_source = form`. Reuse the ZAOstock artist form pattern. | Artists |
| Event close-out | After each show, the lineup is appended to `artist_appearances` automatically from that event's table. | ZOE |
| Telegram | "add artist X, met at WaveWarZ" or "logged a DM with X" goes through ZOE's existing CRM write path. | Team |

Imported artists start as `contact_ok = unknown`. Unknown artists get one first message that asks if they want future invites; their answer sets the flag.

### How "resend" works

1. Someone asks ZOE or Claude Code: "list for ZAOstock 2027: genre hip hop, played before, not contacted in 60 days".
2. Query returns only `contact_ok in (yes, unknown)` and `opted_out_at is null`, with each artist's `preferred_channel` handle.
3. The list is saved as an `outreach_sends` batch. Messages are drafted from the event template (docs 1367 and 446 are the starting templates) and sent by a person from their own account.
4. Replies update `reply` and `booking_status`. "Stop" or "not interested" sets `opted_out_at` and the artist never appears in a list again.
5. No automated mass DMs on X or Farcaster. Platforms ban that, and it reads as spam.

### Privacy rules

| Rule | Detail |
|------|--------|
| Public only | Handles an artist shows publicly, or info they gave us. Nothing taken from private chats or other people's lists. |
| Private by default | Artist rows are not on any public page unless the artist agreed (same `is_public` idea as doc 772). |
| No phones | Day-of phones stay in the form sheet (decision 0006). |
| Off git | No artist emails or phones in any repo, doc or CSV. |
| Delete on ask | An artist who asks to be removed gets their row deleted, not just flagged. |

### How an agent keeps it fresh

| Job | Cadence | Does |
|-----|---------|------|
| WaveWarZ sync | Weekly | Pulls battles, wins and SOL per Audius handle from wavewarz.info (the 1604 sync pattern). Adds new battlers as `unknown`. |
| Event close-out | After each show | Appends lineup to `artist_appearances`. |
| Stale check | Monthly | Flags artists with dead handles or no contact in 6 months; never deletes on its own. |
| Dedup | Weekly | Proposes merges where handles match across platforms; a person approves. |

All runs from the existing ZOE VPS or a Claude Code session. No new service.

## Options compared

| | A. Extend Supabase `contacts` (recommended) | B. Airtable | C. Twenty (open source CRM) |
|---|---|---|---|
| Already running | Yes, ZOE + ZAOcowork use it | Archived base exists (doc 737) | No |
| Cost | $0 extra on the current Supabase plan | Free plan caps at 1,000 records per base; Team plan about $20 per seat per month | Free self-hosted (needs a server and upkeep); cloud about $9 to $12 per seat per month |
| Fits 951 contacts + artists | Yes | Over the free cap once artists are added | Yes |
| ZOE integration | Already wired | Needs a new token and sync (the reason 772 left it) | Needs API work |
| Consent + per-event lists | 4 new tables | Views and fields, easy | Custom objects, easy |
| What it does that Claude Code can't | Nothing needed; Claude Code builds and queries it | Nice spreadsheet UI for non-coders | Polished CRM UI, email sync |
| Verdict | Build | Skip, already reversed once | Skip, a second system for a UI only |

Attio (free plan up to 3 seats) fails the same test as Twenty: a better UI, no capability Claude Code plus a Supabase table cannot cover.

## Build order (small, Claude Code)

1. Check the `contacts` read policy and anon grants; lock it if open.
2. Migration: 4 tables above, RLS on, service role only.
3. Import scripts per source, dry run, then apply. Report counts.
4. Sign-up form + consent checkbox.
5. ZOE commands: "artist list for <event>", "log outreach", "opt out <artist>".
6. Retire the dead `crm_contacts` code path in ZAOOS `/crm` or point it at `contacts`, so there is one CRM.

## Verdict

**Build it on what we run, do not buy.** Add an artist layer (artists, handles, appearances, outreach sends, with consent and opt-out) to the Supabase `contacts` table ZOE already writes to. Import WaveWarZ, ZAOstock, COC Concertz and /zao members once, add one sign-up form, and let ZOE keep it current. Cost is $0 and a few Claude Code sessions. Do step 1 (check the `contacts` read policy) before any artist row goes in.

## Sources

- ZAOresearch docs 110, 446, 712, 737, 772, 1367, 1604: https://github.com/ZAODEVZ/ZAOresearch
- ZAOOS CRM SQL: https://github.com/bettercallzaal/ZAOOS/blob/main/scripts/20260529_crm.sql
- ZAOOS ZOE CRM write path (contacts, 951 rows note): https://github.com/bettercallzaal/ZAOOS/blob/main/bot/src/zoe/crm.ts
- ZAOOS legacy contacts table and policy: https://github.com/bettercallzaal/ZAOOS/blob/main/scripts/archive/supabase-applied/20260406_contacts.sql
- ZAOOS CRM sync scripts: https://github.com/bettercallzaal/ZAOOS/tree/main/scripts/zao-crm-sync
- ZAOOS ZAOstock row counts (Apr 2026): https://github.com/bettercallzaal/ZAOOS/blob/main/scripts/zaostock-spinout/row-counts.md
- ZAOcowork contacts layer: https://github.com/ZAODEVZ/ZAOcowork/blob/main/src/lib/contacts.ts
- ZAOstock decision 0006, phones stay in the form sheet: https://github.com/ZAODEVZ/ZAOstock/blob/main/docs/decisions/0006-artist-phone-numbers-stay-in-the-form-sheet.md
- wwtracker roster: https://github.com/bettercallzaal/wwtracker/blob/main/lib/artists.ts
- CoCConcertZ artist store (Firestore): https://github.com/bettercallzaal/CoCConcertZ/blob/main/scripts/list-artists.ts
- Airtable pricing: https://airtable.com/pricing
- Twenty CRM: https://twenty.com/pricing and https://github.com/twentyhq/twenty
- Attio pricing: https://attio.com/pricing

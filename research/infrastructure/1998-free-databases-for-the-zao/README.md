---
topic: free-databases-for-the-zao
type: research
status: draft
last-validated: 2026-11-02
related-docs: [1992, 1997]
original-query: "Zaal DM 23302-23307: research about databases, free ones, pros and cons of Vercel ones, Supabase, Cloudflare, and then optimize ours"
tier: standard
---
# 1998 - Free databases for the ZAO: Supabase, the Vercel Marketplace, Cloudflare, and how to optimize ours
**Verdict:** Stay on Supabase for data and auth. Use Cloudflare only for files (R2, no egress bill). Vercel has no database of its own any more; its Marketplace resells Neon and Upstash. Our real problem is not the vendor: we run four separate Supabase projects and paste SQL by hand.
From IMan, 2 Nov 2026

All limits below were read from the vendors' own pricing or limits pages on 2 Nov 2026, except where marked. Prices are per month.

## Free tiers side by side

| Service | What it is | Free tier | Where it bites | First paid step |
|---|---|---|---|---|
| [Supabase](https://supabase.com/pricing) | Postgres plus auth, storage, realtime, edge functions | 500 MB database, 1 GB files, 5 GB egress plus 5 GB cached egress, 50,000 monthly active users, 2 active projects | Projects pause after 1 week with no traffic (ZAOstock after the event). Only 2 active free projects per org. 5 GB egress is the first cap a media app hits | Pro from $25, includes a $10 compute credit (one Micro instance) |
| [Neon](https://neon.com/pricing), the Postgres Vercel's Marketplace sends you to | Serverless Postgres with branches | 100 projects, 1 GB storage per project (20 GB total), 100 compute-hours per project, 10 branches | Compute suspends after 5 minutes idle and that cannot be turned off on Free: first request after a pause is slow. No auth, no file storage, no realtime | Launch plan, pay as you go: $0.106 per compute-hour, $0.35 per GB-month |
| [Upstash Redis](https://upstash.com/pricing/redis), also on the Vercel Marketplace | Serverless Redis (cache, counters, queues) | 250 MB, 500,000 commands per month, 10 GB bandwidth, 1 database | A cache, not a database of record. 500k commands is about 11 per minute all month | $0.20 per 100,000 commands |
| [Vercel Blob](https://vercel.com/docs/vercel-blob/usage-and-pricing) | Vercel's own file store | 1 GB storage, 10,000 simple ops, 2,000 advanced ops, 10 GB transfer on Hobby | Over the limit the store is switched off for 30 days, no option to pay through it on Hobby. Browsing the dashboard counts as operations | Pro ($20 per seat) then usage: $0.023 per GB stored, $0.05 per GB transferred |
| [Cloudflare D1](https://developers.cloudflare.com/d1/platform/pricing/) | SQLite at the edge, runs inside Workers | 5 million rows read and 100,000 rows written per day, 5 GB total, 500 MB per database, 10 databases | Since 1 Sept 2026 queries fail outright when the daily cap is hit (Cloudflare changelog). SQLite, not Postgres: no auth, no realtime, only reachable from Workers. 100k writes a day is one busy bot | Workers Paid $5: 25 billion reads and 50 million writes per month, then $0.75 per GB-month |
| [Cloudflare KV](https://developers.cloudflare.com/kv/platform/limits/) | Key-value store | 100,000 reads and 1,000 writes per day, 1 GB | 1,000 writes a day rules it out for anything users update. Eventually consistent | Workers Paid $5 |
| Cloudflare R2 | S3-style file storage | 10 GB stored, 1 million writes and 10 million reads per month, zero egress fees (secondary sources, see below) | Files only. Needs a Worker or signed URLs for private files | $0.015 per GB-month, egress stays free |

Vercel Postgres and Vercel KV were discontinued; the [Vercel storage page](https://vercel.com/docs/storage) now says "Marketplace databases" and names Neon, Upstash and Supabase. So "Vercel's database" is one of those three with Vercel billing on top. The pro: one bill, env vars injected into the project automatically. The con: the same free limits as going direct, and the Hobby plan blocks instead of billing when you go over.

## Pros and cons in one line each

- **Supabase.** Pro: Postgres plus auth plus storage plus realtime in one project, which is why ZAOOS, ZAOstock and SPARKZ all chose it. Con: free projects pause, and the egress cap is small for audio and images.
- **Neon (via Vercel).** Pro: branches per PR, pay only for compute used. Con: cold starts on Free, and it is only a database, so auth and files need another service.
- **Upstash (via Vercel).** Pro: the easiest free cache. Con: not where data should live.
- **Vercel Blob.** Pro: zero setup on a Vercel app. Con: the 30-day lockout on Hobby.
- **Cloudflare D1 and KV.** Pro: free at the edge, fast reads. Con: daily hard caps that now fail queries, SQLite, and nothing but Workers can talk to it.
- **Cloudflare R2.** Pro: the only free file store with no egress bill, which is exactly where Supabase and Vercel charge. Con: nothing else, for files.

## What we run today

Found by reading the repos, not a dashboard. IMan has no Supabase dashboard access, so sizes and traffic are unknown.

| App | Database | Evidence |
|---|---|---|
| ZAOOS (zaoos.com, the bots, Hermes) | Supabase project A: Postgres, auth, realtime | `.env.example` in bettercallzaal/ZAOOS |
| Cowork tracker (thezao.xyz board, about 489 items) | Supabase project B, a separate project | `.env.example` lines 178 to 182: "points to a DIFFERENT Supabase project" |
| ZAOstock | Supabase project C | `ZAOstock/.env.example`: "new zaostock project" |
| SPARKZ (the Capsule store) | Supabase project D | `SPARKZ/.env.example` |
| Schema changes | 24 `.sql` files in `ZAOOS/scripts/`, no `supabase/migrations` folder | PR 4221 shipped with "run this SQL in Supabase first" and Zaal had to ask where it was |

Four projects means either two Supabase orgs on Free, or a Pro bill, or paused projects. Free allows 2 active projects per org.

## Optimize ours: the plan

1. **Inventory first (needs Zaal, 2 minutes).** Supabase dashboard, Organization, Usage: a screenshot per project of database size, egress and monthly active users. Or add info@thezao.com as a member of the org so IMan can read it. Nothing below should be done blind.
2. **One Pro project, four schemas.** Move cowork, zaostock and sparkz into schemas inside the ZAOOS project (`cowork.*`, `zaostock.*`, `sparkz.*`). One $25 bill replaces up to four projects, nothing pauses, and one auth user table serves all apps. Supabase's `pg_dump` and `psql` do the move in an evening; the apps change only their connection env vars and schema name.
3. **Files to R2.** If any Supabase storage bucket serves audio, images or video to the public, move it to R2 behind a `media.thezao.com` custom domain. Egress is the first Supabase cap we will hit, and R2 does not charge it.
4. **Migrations as files, applied by a workflow.** Add `supabase/migrations/` and run `supabase db push` from a GitHub Action on merge to main. Zaal stops pasting SQL and every applied change has a record. The 24 scripts become the baseline migration.
5. **Index and query check.** After step 1, run the Supabase "unused indexes" and "slow queries" reports (Database, Query Performance). Ship drops and adds as one migration. Do not add indexes blind; PR 4221's partial index on `public_name` is the right pattern.
6. **Cache before compute.** If the dashboard shows CPU or connection pressure, put Upstash Free in front of the hottest reads (member list, fractal results) before buying a bigger Supabase compute size.

Do not move to Cloudflare D1 or Neon. We would rewrite auth and realtime for nothing, and D1's write cap would stop a bot on a busy day.

## Sources

- Supabase pricing: https://supabase.com/pricing (read 2 Nov 2026)
- Neon pricing: https://neon.com/pricing (read 2 Nov 2026)
- Upstash Redis pricing: https://upstash.com/pricing/redis (read 2 Nov 2026)
- Vercel Blob usage and pricing, last updated 23 Sept 2026: https://vercel.com/docs/vercel-blob/usage-and-pricing
- Vercel storage overview: https://vercel.com/docs/storage
- Cloudflare D1 pricing: https://developers.cloudflare.com/d1/platform/pricing/ and limits: https://developers.cloudflare.com/d1/platform/limits/
- Cloudflare D1 free-tier enforcement from 1 Sept 2026: https://developers.cloudflare.com/changelog/post/2026-09-01-d1-free-tier-limit-enforcement/
- Cloudflare KV limits: https://developers.cloudflare.com/kv/platform/limits/
- Cloudflare R2 free numbers are from secondary write-ups (nubbo.app, eastondev.com, May 2026); confirm on developers.cloudflare.com/r2/pricing before building on them
- Our side: bettercallzaal/ZAOOS `.env.example` and `scripts/`, ZAOstock and SPARKZ `.env.example`

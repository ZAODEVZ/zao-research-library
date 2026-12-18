---
topic: security
type: research
status: research-complete
last-validated: 2026-10-30
superseded-by:
related-docs: "1971, 1978, 1983"
original-query: "Zaal, Zao empirez 23004 + 23008 (30 Oct 2026): 'deep dive empire and sparkz and get the apis in so that we can launch your empire from sparkz', 'Audit that project too'"
tier: STANDARD
---
# 1984 - Sparkz audit + launching an Empire from Sparkz

**Verdict: Sparkz is well built (auth on every write, secrets server-side, careful upload and deploy guards). Fix 3 things before a coin launches from it: bump Next.js (critical advisory), bump zod (high), and add rate limits to the public and sign-in routes. The Empire token-launch API is written; the browser deploy step needs one new package Zaal has to OK.**

From IMan, Fri 30 Oct 2026. Reviewed [bettercallzaal/sparkz](https://github.com/bettercallzaal/sparkz) at main d88a84a, using the doc 1971 quick web checks. `npm ci`, `tsc --noEmit` and eslint run locally; no live test against trysparkz.com.

## Launching IMan's Empire from Sparkz
| Step | Status |
|---|---|
| Spark (Hearth) for IMan | Seed script `npm run seed:zao` adds ZAO DEVZ, IMan Afrikah, ZABAL (insert-only) + a /zao section linking them |
| Tokenless Empire (treasury, no coin) | **Already in Sparkz**: `POST /api/empire/deploy` + /admin/empire, signed by the owner wallet |
| Coin launch, step 1: token config | **New**: `POST /api/empire/token-config` asks Empire for the Clanker v4 config (vault %, dynamic fees, sniper fees on). API key stays on the server |
| Coin launch, step 2: deploy | **Needs `clanker-sdk@4.2.16` + viem in the browser**: a new dependency, so Zaal OKs it first (repo rule) |
| Coin launch, step 3: register | **New**: `POST /api/empire/register-token` sends the deploy tx to Empire, which checks it and creates the treasury; the Hearth becomes "tokenized". Same one-deploy-per-Hearth lock as the tokenless route |
| Staking + boosters (the $HOME primitives, doc 1983) | Next: Empire `activate-staking` + staking boosters, wired the same way |

Needs on Vercel: `EMPIRE_API_KEY` (Zaal / Adrian). Branch `ws/zao-three-projects` (commits 8cddbcf, 233ac64); typecheck and lint pass.

## Audit findings
### Fix before a coin launch
1. **Next.js 16.2.10 has a critical advisory** (middleware/proxy bypass in App Router with Turbopack, fixed in 16.4.3, no major bump). Sparkz has no middleware file today, so the bypass itself does not hit current auth, but it is one `npm i next@16.4.3` and stops the next middleware from inheriting it.
2. **zod below 4.6.6** (high): oversized constrained collections can exhaust memory. Every API input goes through zod, including public routes. Bump to 4.6.6+.
3. **Rate limits on 2 of 33 API routes** (boost, create-spark). Public with no limit: `POST /api/waitlist` (anyone can fill the table), the sign-in routes (`auth/nonce`, `siwe`, `siwf`, `quick`), and the public reads (`directory`, `audius`, `capsules/by-fid`, `empire/[id]`). Reuse `lib/rate-limit.ts` (it already hashes the IP) or a Vercel Firewall rule.

### Watch
4. 18 high advisories in wallet / mini-app packages (@reown/appkit, @farcaster/miniapp-sdk) with no fix yet: re-run `npm audit` monthly.
5. Blog renders HTML from the repo's own markdown (`dangerouslySetInnerHTML`): safe while articles only come from git; never feed it user text.
6. The Capsule to Hearth rename is still half done: API paths are `/api/capsules/*` while the table is `hearths` (my seed script hit exactly this).

### What held up
- Every write route checks an admin, the Hearth owner or a session; cross-site POSTs are refused.
- The service-role key only runs on the server (API routes and server pages).
- Uploads: admin-only, raster images only (no SVG), 2 MB cap, server-chosen file names.
- Empire deploys: owner-signed, one per Hearth with an atomic claim, released if Empire fails.

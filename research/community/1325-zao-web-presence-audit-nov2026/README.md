---
topic: zao-web-presence-audit
type: research
status: draft
last-validated: 2026-11-29
related-docs: [1311, 1301, 1344]
original-query: "Zaal, 29 Nov 2026 (ORD-994): a Gemini audit of The ZAO's web presence, supplied as unverified; check each claim against live fetches, list the fixes smallest first, and name what only Zaal can decide (reconstructed)"
tier: standard
---
# ZAO Web Presence Audit: Verifying the Gemini Claims (Nov 2026)

**Status:** Verification record. Claims were supplied by Zaal (Nov 29 2026, ORD-994) as unverified and checked against live fetches on 2026-11-29.
**Doc number:** 1325
**Order:** ORD-994 (Mac orchestrator)
**Related docs:** none found that is a site-wide audit of these surfaces (see Dedupe). Context only: 1311 (open PR, ws/neon-sparkz-credit), 1301 (newsletter growth), 1344 (profitable businesses).

---

## Key decisions and recommendations

1. **Two claims are wrong as cited, and one is wrong in its premise.** The Neynar-acquires-Farcaster claim is true, but the cited source (cherry.fun) does not contain it; the primary source is the Neynar blog. The Base App claim is partly true (the docs confirm the model change) but the cited source (tlmnt.app) does not contain it and the April 9 date was not found anywhere we fetched.
2. **zabalgames.com is not a dead domain.** It returns 200 and serves the ZABAL Gamez Season 1 page. The problem is two live hosts for one brand, not a broken link. The fix is one canonical host with a 301, a decision for Zaal.
3. **zabal.art needs no redirect.** It returns 404 (DEPLOYMENT_NOT_FOUND), as Zaal said. The live ZABAL address is zabal.thezao.com, which returns 200. Index work goes to zabal.thezao.com only.
4. **The stale-copy findings hold.** bettercallzaal.com/zao still calls ZAOstock "planned" while zaostock.com says it was held Oct 3 2026 and is a wrap.
5. **Member count cannot be settled from the boxes.** The ZAO box gives 168 unique Respect holders (2026-10-22), not a member count. The 188 / 190 / 100+ figures are not in the pages fetched this run. Zaal must choose the number.

Confidence: [Certain] for the HTTP status codes and quoted text below (read this run). [Likely] for the wording fixes. [Guessing] for nothing in this doc.

---

## Claim table

Method key: CURL-TEXT = curl -sSL, HTML stripped and searched for the quoted phrase in visible text. ICM = plain curl to context.thezao.com/<box>. NOT FETCHED = named but not checked this run.

| # | Claim (as supplied) | Source named | Method | Verdict | Quote / evidence |
|---|---|---|---|---|---|
| A1 | Next.js ships AGENTS.md guidance for agents | nextjs.org/docs/app/guides/ai-agents | CURL-TEXT | VERIFIED | "Next.js makes the bundled documentation discoverable through managed instructions in AGENTS.md at the project root." |
| A2 | Next.js ships an MCP server, Oct 2026 | same | CURL-TEXT | UNCONFIRMED | AGENTS.md text found; no MCP server statement located; date not located |
| A3 | Modeinspect has a design-tool MCP, Nov 2026 | modeinspect.com | CURL-TEXT | UNCONFIRMED | One match for "MCP" on the homepage, and it is a link to "the Figma MCP server guide", not a Modeinspect MCP |
| A4 | Together AI "Hallmark" anti-slop skill (dev.to, May 2026) | dev.to | CURL-TEXT on dev.to homepage only | UNCONFIRMED | Article not fetched; homepage has no "hallmark" match |
| A5 | Vercel preview comments, DESIGN.md practice | none named | NOT FETCHED | UNCONFIRMED | |
| A6 | Lab pages (GitHub Next, Google Labs, Firefox Labs, Prop House) | none named | NOT FETCHED | UNCONFIRMED | |
| A7 | "Neynar announced acquiring Farcaster from Merkle in January 2026" | cherry.fun | CURL-TEXT on cherry.fun | WRONG AS CITED | cherry.fun page (7,460 chars) has no "acqui" or "merkle" match |
| A7b | Same claim, primary source | neynar.com/blog | CURL-TEXT | VERIFIED (core claim) | "Neynar is acquiring Farcaster. Neynar will maintain Farcaster protocol, run the Farcaster client and operate Clanker." Listing shows "Jan 21, 2026" beside the post. "From Merkle" not in the fetched text: UNCONFIRMED |
| A8 | "Base App moved to a standard web app model after April 9, 2026" | tlmnt.app | CURL-TEXT on tlmnt.app | WRONG AS CITED | No "april", "9 april" or "standard web" match on tlmnt.app |
| A8b | Same claim, primary source | docs.base.org/base-app/introduction/what-is-base-app | CURL-TEXT | PARTIAL | "Base App, now Coinbase Wallet, supports standard web apps in its in-app browser, so your app or site does not need a manifest, MiniKit, or any other special integration." MiniKit listed "Status: Sunset". The April 9 date: UNCONFIRMED (not on the page) |
| B1 | Resume links zabalgames.com; live is zabalgamez.com | zabalgames.com, zabalgamez.com | curl status | PARTIAL | zabalgames.com returns 200 with "ZABAL Gamez - 3 Months of Building With The ZAO ... Season 1 is complete." It is a second live host, not a dead link. Which host is canonical: Zaal's call |
| B2 | zabal.art is dead | zabal.art | curl status | VERIFIED | HTTP 404, "DEPLOYMENT_NOT_FOUND" |
| B3 | zabal.thezao.com is the only ZABAL address | zabal.thezao.com | curl status | VERIFIED (live) | HTTP 200, title "ZABAL - Vote on ZAO Direction" |
| B4 | Core apps on .vercel.app | zaofractal.vercel.app | curl status | VERIFIED (dead) | HTTP 404, "DEPLOYMENT_NOT_FOUND". The Fractal site is not on this host now |
| B5 | Festivals split across zaostock.com, zaofestivals.com, zaoos.com/stock | three hosts | curl text | VERIFIED as duplication | All three return 200 with the same ZAOstock 2026 page ("ZAOstock 2026 is a wrap"). zaofestivals.com also lists the series ("New York, Miami, Maryland and Maine so far") |
| B6 | Member counts conflict (100+ vs 188 vs ~190) | ICM thezao box; bettercallzaal.com; zabalgamez.com | ICM + CURL-TEXT | UNCONFIRMED | thezao box has no member total; it gives "168 unique Respect holders (122 OG + 67 ZOR, 21 hold both)" verified on-chain 2026-10-22. No 188 or 190 match on bettercallzaal.com or the others fetched |
| B7 | ZAOstock act count conflicts (7 vs 8) | ICM zaostock box; zaostock.com | ICM + CURL-TEXT | PARTIAL | ICM zaostock box: "Seven independent acts played back to back". The 8 figure was not found in any fetched page |
| B8 | cocconcertz.com still shows #8 "Coming soon" | cocconcertz.com | CURL-TEXT | PARTIAL | Page reads "COC Concertz #8 lineup announcement coming soon." The "Aug 2026" label was not on that line. The same page lists battles dated Aug 22, 2026. Whether this is stale depends on today's date and is Zaal's to confirm |
| B9 | bettercallzaal.com/zao calls ZAOstock "planned" | bettercallzaal.com/zao | curl status + CURL-TEXT | VERIFIED (stale) | HTTP 200: "ZAOstock - the next ZAO festival, planned for Ellsworth, Maine. Pre-public; ops in Telegram for now." zaostock.com: "Held Oct 3, 2026" |
| B10 | Research and Fractal whitepaper only on GitHub | research library, Fractal whitepaper | NOT FETCHED | UNCONFIRMED | |
| B11 | Giveth, YouTube, Twitch, GitHub, Paragraph surfaces have SEO gaps | various | curl status only | UNCONFIRMED | Status checked for giveth.io (200) and paragraph.com/@thezao (200). No gap analysis run |
| B12 | 15+ surfaces audited (SEO/GEO) | 15 named | curl status | PARTIAL | 18 hosts fetched for status (listed in the line below); text search only for the claims above |

Status codes read this run (curl -sSL, 2026-11-29): zabal.thezao.com 200; zabal.art 404; bettercallzaal.com 200; thezao.com 200; zabalgamez.com 200; zabalgames.com 200; zaostock.com 200; zaofractal.vercel.app 404; wavewarz.com 200; wavezstation.com 200; cocconcertz.com 200; bczyapz.com 200; paragraph.com/@thezao 200; zaofestivals.com 200; zaoos.com/stock 200; giveth.io 200; farcaster.xyz 200; base.org 200.

---

## Fix list (smallest first, one PR each)

Repos were found on 2026-11-29 by measuring, not by name: `gh repo list bettercallzaal --limit 300` and `gh repo list ZAODEVZ`, the GitHub link on the live page where it has one, then a shallow clone of each candidate searched for a phrase the live page shows. Redirects were read with `curl -sSI` the same day. Where no repo could be established it says "unknown" with what was searched.

1. zaostock.com, zaofestivals.com, zaoos.com/stock - pick one canonical host for ZAOstock and add 301s from the other two. Repo: ZAODEVZ/ZAOstock serves zaostock.com (its `src/app/page.tsx` holds the "is a wrap" text the live page shows). Measured 2026-11-29: zaoos.com/stock already answers 301 to https://zaostock.com/, from bettercallzaal/ZAOOS `src/middleware.ts` (the ZAOstock spinout redirect); zaofestivals.com already answers 302 to zaostock.com/festivals from an openresty server, not Vercel, so that forward is not in any repo. Repo for the zaofestivals.com forward: unknown (searched: both repo lists, ZAODEVZ/ZAOstock `vercel.json` and `next.config.ts`; the response header says openresty). What is left is making that 302 a 301. Needs Zaal's host choice (see Questions).
2. bettercallzaal.com/zao - change "planned for Ellsworth, Maine. Pre-public" to the held date (Oct 3 2026) and link zaostock.com. Repo: bettercallzaal/bettercallzaalwebsite (`zao/index.html` line 139 holds the "planned for Ellsworth, Maine. Pre-public" text; the site is served by Vercel). ZAODEVZ/bettercallzaalwebsite is a fork of it, last pushed 2026-10-15, so the fix goes to the bettercallzaal repo.
3. cocconcertz.com - replace the "#8 lineup announcement coming soon" line with the current state, after Thy Revolution confirms the wording (ICM box coc-concertz says this framing needs confirmation). Repo: bettercallzaal/CoCConcertZ (the live page links github.com/bettercallzaal/CoCConcertZ, and its `src/components/home/ArtistLineup.tsx` holds the "announcement coming soon" text).
4. zabalgames.com vs zabalgamez.com - one canonical host for ZABAL Gamez, the other 301s to it. Repo: ZAODEVZ/zabalgames serves zabalgamez.com (its `index.html` holds "3 Months of Building", the live page title). Measured 2026-11-29: zabalgames.com already answers 307 to https://zabalgamez.com/. That host redirect is not in the repo's `vercel.json` (path redirects only), so it is likely a Vercel domain setting; not confirmed. What is left is making the 307 a 301 if zabalgamez.com is the pick. Needs Zaal's host choice.
5. zabal.thezao.com - submit to search engines and add it to the sitemap of whatever app serves it. Repo: bettercallzaal/zabalartsubmission (named by Zaal and confirmed: its `src/app/layout.tsx` holds the "Vote on ZAO Direction" title, and the repo already has `sitemap.xml` and `robots.txt` to check). Blocked on Zaal's Search Console step (see Clicks).
6. Member and act counts - publish one dated facts page and point each surface at it. Not a PR until Zaal settles the numbers.
7. Do not add 301s for zabal.art. It is already a 404 and the Gemini plan that suggested one does not apply.

No fix in this list is outbound or public until Zaal merges its PR.

---

## Questions for Zaal (facts only you can settle)

1. Real member count for The ZAO: 188, about 190, 100+, or 168 (the verified on-chain Respect holder count, 2026-10-22)? Recommended pick: publish the on-chain number with its date and a separate member count when you confirm one.
2. ZAOstock act count for 2026: the ICM box says seven. Was there an eighth? Recommended pick: 7 until you say otherwise.
3. Canonical host for ZABAL Gamez: zabalgamez.com or zabalgames.com? Recommended pick: zabalgamez.com (the ICM box and the Season 1 results page use it).
4. Canonical host for ZAOstock: zaostock.com (the page with the 2026 replay). Recommended pick: zaostock.com.
5. Is the Neynar acquisition public copy you want to repeat? The primary source is the Neynar blog post (Jan 21 2026 listing). Recommended pick: cite the Neynar blog, not cherry.fun.

## Zaal's clicks (only you can do these)

1. Verify zabal.thezao.com in Google Search Console and submit its sitemap.
2. Choose the canonical host for ZABAL Gamez and ZAOstock (questions 3 and 4 above).
3. Decide whether zabalgames.com stays as a redirect or is released (DNS / domain renewal is yours).
4. Approve or reject each fix-list PR. Nothing is merged by this doc.

---

## Dedupe

- Searched research/ (git grep, this run, 2026-11-29) for: llms.txt (135 files), JSON-LD (57), SEO (155), GEO (340 - includes unrelated substrings), zabal.thezao.com (1 file: research/identity/544-bonfires-sdk-zao-wiring/README.md), "acquiring Farcaster" / "Neynar" acquisition (several files, mostly archive and agent landscape docs).
- Filename search for seo, geo, llms, json-ld, schema, canonical, site-audit: no doc titled as a site-wide audit of these surfaces. I did not read the 135 llms.txt files to rule out one covering the same ground.
- Open PRs checked: #10 (1311, ws/neon-sparkz-credit) only. 1325 has no folder, no open PR, and no whole-word match in research/ except FID 1325 in research/agents/761 (unrelated).

Not checked: whether any of the 135 llms.txt docs already audits zabal.thezao.com or the 15 surfaces.

---

## Sources

| Source | Status | Method |
|---|---|---|
| https://nextjs.org/docs/app/guides/ai-agents | FULL (AGENTS.md text) / PARTIAL (MCP and date not found) | curl -sSL, HTML stripped |
| https://modeinspect.com | PARTIAL | curl -sSL, one match read |
| https://dev.to | PARTIAL (homepage only, article not fetched) | curl -sSL |
| https://neynar.com/blog | FULL | curl -sSL, text read |
| https://farcaster.xyz | FAILED for text (58 chars of content) | curl -sSL |
| https://cherry.fun | FULL (checked; does not contain the claim) | curl -sSL |
| https://tlmnt.app | FULL (checked; does not contain the claim) | curl -sSL |
| https://docs.base.org/base-app/introduction/what-is-base-app | FULL | curl -sSL, text read |
| https://base.org and https://base.org/blog | FULL (no Base App date found) | curl -sSL |
| https://zabal.thezao.com | FULL (status 200) | curl -sS |
| https://zabal.art | FULL (status 404) | curl -sS |
| https://zabalgamez.com, https://zabalgames.com | FULL | curl -sSL |
| https://zaostock.com, https://zaofestivals.com, https://zaoos.com/stock | FULL | curl -sSL |
| https://zaofractal.vercel.app | FULL (status 404) | curl -sSL |
| https://bettercallzaal.com and https://bettercallzaal.com/zao | FULL | curl -sSL |
| https://cocconcertz.com | FULL | curl -sSL |
| https://paragraph.com/@thezao, https://giveth.io, https://wavewarz.com, https://wavezstation.com, https://bczyapz.com, https://thezao.com | status only | curl -sSL |
| https://context.thezao.com/thezao, /zaostock, /zao-festivals, /coc-concertz, /bettercallzaal, /zao-assistant | FULL | curl -sS (plain) |
| Not fetched: YouTube, Twitch, GitHub profile, Hallmark article, lab pages, Vercel preview docs, DESIGN.md, Fractal whitepaper | FAILED (not attempted) | n/a |

Note on tool use: every claim above that depends on a text match was searched with a Python script over visible text (ctx.py in the scratch folder), not a regex over raw HTML, because ugrep rejected the patterns with its complexity limit.

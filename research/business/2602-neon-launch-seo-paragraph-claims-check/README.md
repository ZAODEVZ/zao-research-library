---
topic: neon-launch-seo-paragraph-claims-check
type: research
status: draft
last-validated: 2026-11-29
related-docs: [2601, 1325, 1311, 1107, 1270, 1348, 2189, 1294, 416, 966]
original-query: "Verify the claims in an answer from Neon (a Gemini assistant) against live sources and file one research doc: (1) five launch places for open-source builders (Show HN, GitHub topics plus MCP directories, Farcaster /dev /base /builders, r/SideProject and r/opensource, Product Hunt) with each one's current rules, as input to ORD-1044; (2) an App Store listing for Sparkz (title, subtitle, keywords, screenshot headlines, honest unrewarded member reviews) checked against Apple's guidelines and App Store Connect limits; (3) Google presence for The ZAO across thezao.com, thezao.xyz and bettercallzaal.com/zao, the trysparkz.app name clash and a Fractal vercel.app URL, noting that ORD-1060 supersedes Neon's sparkz.lol and thezao.xyz redirect ideas; (4) Luma plus a public calendar feed and one /calendar page on thezao.com, as input to this week's calendar upgrade; (5) what blog.thezao.com has for SEO today; (6) Paragraph plans, email caps, MCP, API, export, custom domains, the Mirror history and roadmap, and the Beehiiv, Kit and Ghost alternatives. Each claim marked MEASURED or INFERRED; Neon's 10 Monday grill questions listed with defaults. (Zaal, 15:48 and 16:20 Sun 29 Nov, ORD-1052) (reconstructed)"
tier: standard
---
# 2602 - Neon's launch, App Store, SEO, calendar and Paragraph advice, checked against live sources

**Verdict:** Most of Neon's specifics hold, but three of its recommendations are already done or wrong for us. thezao.com/calendar already exists and embeds the Luma calendar. blog.thezao.com is already the canonical host: paragraph.com/@thezao post URLs redirect to it, and each post's canonical tag points to it. The "83 subscribers at one email a day" math uses the new monthly email allowance, but Paragraph's own docs say workspaces created before 21 Oct 2026 have no monthly allowance and are capped by subscribers per email instead. The real SEO gaps on blog.thezao.com are a 404 sitemap, a 404 robots.txt and no Article JSON-LD on posts.

Written by the orchestrator3 builder lane on the Mac, 29 Nov 2026 (ORD-1052). Every MEASURED row rests on a page fetched this run by curl with the HTML stripped, unless the Sources table says otherwise. No ZAO subscriber counts and no ZAO spend are in this doc. Neon's original answer was not provided as a file; the claims below are as restated in the order.

## Key decisions and recommendations

| # | Recommendation | Why (evidence) | Whose call |
|---|---|---|---|
| 1 | Do not build a new /calendar page. Extend thezao.com/calendar: add a visible "Subscribe (iCal)" link next to the existing Luma embed | thezao.com/calendar returns 200, is in the sitemap, has its own canonical, and embeds `lu.ma/embed/calendar/cal-jPH4al7AMlXzdNN/events`. Luma's calendar page offers "Add iCal Subscription" | Calendar upgrade lane, PR |
| 2 | Keep blog.thezao.com as the newsletter canonical | paragraph.com/@thezao post URLs redirect to blog.thezao.com, and post canonicals point there | Already in place, no change |
| 3 | Fix blog SEO on the Paragraph side: ask Paragraph (or check settings) for sitemap.xml, robots.txt and Article JSON-LD on blog.thezao.com | /sitemap.xml 404, /robots.txt 404, 0 `ld+json` blocks on a post page | Zaal (settings, or a support email) |
| 4 | Do not redo the "83 subscribers" math until Settings -> Billing is read | Docs: pre-21-Oct-2026 workspaces are capped by subscribers per email, not emails per month | Zaal reads Billing (one look) |
| 5 | Sparkz App Store copy as Neon drafted fits the limits; keywords must not name other apps or companies | Title 27 chars and subtitle 27 chars against 30-char limits; keywords limit is 100 bytes | Sparkz lane, when an iOS build exists |
| 6 | Member reviews only through Apple's standard prompt, no rewards of any kind, no coordinated push | Guidelines ban "paid, incentivized, filtered, or fake feedback" and manipulation of reviews (5.6.3) | Sparkz lane |
| 7 | Launch order for an open-source Sparkz release: Show HN only when there is something people can try without signup; Farcaster /dev and /base; GitHub topics; MCP registry only if a real MCP server ships | Show HN rules exclude landing pages, sign-up pages and newsletters | ORD-1044 input |
| 8 | Drop /builders from the Farcaster list | /builders has 548 followers and 8 members, against 183,433 for /dev and 481,363 for /base | ORD-1044 input |
| 9 | Name clash: say "Sparkz by The ZAO" or similar in titles and metadata | trysparkz.app is a live "couples bucket list app" also called Sparkz, legalName Wolin Ventures LLC in its JSON-LD | Zaal (brand) |
| 10 | Neon's sparkz.lol and thezao.xyz redirects are superseded by ORD-1060 (Zaal, 16:32 Sun 29 Nov): each spare domain gets its own purpose, sparkz.lol as a meme site | thezao.xyz today serves "The ZAO Co-Works" tracker, so a redirect would also have broken that | ORD-1060, Zaal |

## Claim-by-claim findings

Verdict key: HOLDS, PARTLY, WRONG, ALREADY DONE, UNVERIFIED. Basis: MEASURED = a source fetched this run; INFERRED = reasoning, not a fetch.

### 1. Five launch places (input to ORD-1044)

| Claim | Verdict | Basis | Source and what it says |
|---|---|---|---|
| Show HN is a launch place for builders | HOLDS, with limits | MEASURED | showhn.html: "Show HN is for something you've made that other people can play with". Off topic: "blog posts, sign-up pages, newsletters, lists". "Don't post quickly-generated one-offs". "Please make it easy for users to try your thing out, ideally without barriers such as signups or emails". "Don't post landing pages or fundraisers". Title must begin "Show HN" |
| HN tolerates self-posting | HOLDS, with limits | MEASURED | newsguidelines.html: "Please don't use HN primarily for promotion. It's ok to post your own stuff part of the time". Also "Please don't put generated text in HN posts" |
| GitHub topics help discovery | HOLDS | MEASURED | GitHub docs: lowercase letters, numbers and hyphens, 50 characters or less, no more than 20 topics |
| MCP directories exist | HOLDS | MEASURED | registry.modelcontextprotocol.io/v0/servers returns a live JSON server list. Only relevant if Sparkz ships a real MCP server |
| Farcaster /dev exists | HOLDS | MEASURED | Farcaster public API: /dev, 183,433 followers, 475 members |
| Farcaster /base exists | HOLDS | MEASURED | /base, 481,363 followers, 812 members |
| Farcaster /builders is a useful channel | WRONG for reach | MEASURED | /builders, 548 followers, 8 members |
| r/SideProject and r/opensource allow launches | UNVERIFIED | INFERRED | Rules fetch FAILED: reddit returns a "Blocked" page to scripts (both www and old.reddit JSON). Their self-promotion rules were not read |
| Product Hunt is open to makers | HOLDS | MEASURED | PH help "How to post a product": "You don't need a hunter. We recommend posting your own product". "New accounts need access to post". The /launch guide page itself FAILED (403) |

### 2. App Store listing for Sparkz

| Claim | Verdict | Basis | Source and what it says |
|---|---|---|---|
| Title limit 30 | HOLDS | MEASURED | App Store Connect, App information: name "at least two characters and no more than 30 characters". Guideline 2.3.7: "App names must be limited to 30 characters" |
| Title "Sparkz: Creator Project Hub" fits | HOLDS | MEASURED | 27 characters (`wc -c`) |
| Subtitle limit 30 | HOLDS | MEASURED | App Store Connect: subtitle "can't be longer than 30 characters" |
| Subtitle "Track and back indie builds" fits | HOLDS | MEASURED | 27 characters |
| Keywords limit 100 | PARTLY | MEASURED | It is 100 bytes, not characters: "You can provide up to 100 bytes of content". Also "Names of other apps or companies aren't allowed" and do not repeat the app or company name |
| Screenshot headlines | HOLDS, with a limit | MEASURED | 2.3.7: metadata "such as app names, subtitles, screenshots, and previews should not include prices" or irrelevant phrases. Neon's 3 headlines were not in the order text, so not checked |
| Honest member reviews, no rewards | HOLDS | MEASURED | Guidelines: no "paid, incentivized, filtered, or fake feedback"; 5.6.3 Discovery Fraud: manipulating "charts, search, reviews, or referrals" is not permitted. Ratings page: prompt "up to three times in a 365-day period" with the standard prompt |
| A coordinated "members, go review us" push is safe | UNVERIFIED | INFERRED | Not addressed in the fetched text either way; treat a coordinated push as a manipulation risk |
| Apple guidelines are current | HOLDS | MEASURED | Guidelines page reads "Last Updated: October 16, 2026" |

### 3. Google presence and domains

| Claim | Verdict | Basis | Source and what it says |
|---|---|---|---|
| "The ZAO" ranks split across three hosts | UNVERIFIED | INFERRED | Rankings were not measured. What was measured: three pages each describe The ZAO |
| thezao.com is set up as the main host | HOLDS | MEASURED | canonical `https://thezao.com`, Organization JSON-LD with `@id https://thezao.com/#org`, robots.txt allows all and names the sitemap |
| thezao.xyz competes for the brand | PARTLY | MEASURED | 307 to www.thezao.xyz, title "The ZAO Co-Works", no canonical tag, and its own Organization JSON-LD named "The ZAO" with `url https://thezao.xyz`. Two Organization records with different urls is a mixed signal (INFERRED) |
| bettercallzaal.com/zao competes | PARTLY | MEASURED | canonical `https://bettercallzaal.com/zao/`, title "The ZAO - BetterCallZaal". It is a personal page about The ZAO, which is normal; no fix needed (INFERRED) |
| "Sparkz app" competes with trysparkz.app | HOLDS for the name | MEASURED | trysparkz.app 307 to www, title "Sparkz \| Couples Bucket List App for Date Night Ideas", canonical self, robots index, JSON-LD Organization "Sparkz", legalName Wolin Ventures LLC. Ranking competition itself INFERRED |
| Fractal surfaces a vercel.app URL | PARTLY | MEASURED | zaofractal.vercel.app returns 404 (also in doc 1325). thezao.com/fractal has its own canonical. Whether Google still shows the old URL is INFERRED |
| Redirect sparkz.lol and thezao.xyz | SUPERSEDED | n/a | ORD-1060 (Zaal 16:32): each spare domain gets its own purpose, sparkz.lol as a meme site |
| Current redirects | MEASURED | MEASURED | curl -I this run: sparkz.lol 200 (serves the Sparkz app, title "Sparkz - light a Hearth, grow it with sparks"); zabalgames.com 307 to zabalgamez.com; thezao.xyz 307 to www.thezao.xyz. Doc 1325 measured zabalgames.com as 200 earlier the same day, so that redirect changed today |
| ZAOstock moves to Fall 2027 | Zaal's call | n/a | A content claim, not verifiable from a page. thezao.com today says ZAOstock was "Held 3 October 2026" |

### 4. Calendar (input to this week's ZAO calendar upgrade)

| Claim | Verdict | Basis | Source and what it says |
|---|---|---|---|
| Luma offers an iCal subscribe feed for a calendar | HOLDS | MEASURED | help.luma.com/p/ical-syncing: "go to the Luma Calendar's page ... In the sidebar, click Add iCal Subscription". Google Calendar refreshes "roughly every 12-24 hours". luma.com/zao HTML contains "Add iCal Subscription" |
| Luma offers embeds | HOLDS | MEASURED | help.luma.com/p/embed-luma-on-your-website covers per-event "Embed Registration Button" and "Embed Event Page". A Luma help page for whole-calendar embeds was not found; the calendar embed is shown working on thezao.com/calendar |
| Add one /calendar page on thezao.com | ALREADY DONE | MEASURED | thezao.com/calendar: 200, title "Calendar - The ZAO", canonical self, listed in sitemap.xml, embeds the ZAO Luma calendar |
| Also run a public Google Calendar feed | UNVERIFIED need | INFERRED | Luma's own iCal subscription already feeds Google, Apple and Outlook; a second hand-kept Google Calendar would be a duplicate to maintain |
| Luma calendar is live | HOLDS | MEASURED | luma.com/zao: title "ZAO CALENDAR - Events Calendar", canonical luma.com/zao, ItemList JSON-LD with 2 upcoming events at fetch time |

### 5. blog.thezao.com SEO today

| Item | What is there now | Basis |
|---|---|---|
| Host | blog.thezao.com 307 to /editions. paragraph.com/@thezao/(slug) redirects to blog.thezao.com/(slug), so this is Paragraph's custom-domain setup (response header `server: Vercel`) | MEASURED |
| Index page | title "The ZAO", description "The daily newsletter of The ZAO.", canonical blog.thezao.com/editions | MEASURED |
| A post (Day 320) | title "Day 320: S.R. Chappell sweeps Retrospect, 3 rounds to 0", a per-post meta description, canonical to its own blog.thezao.com URL, og:url the same | MEASURED |
| Article JSON-LD | none: 0 `ld+json` blocks in the post HTML | MEASURED |
| robots meta | no robots meta tag on the post or index | MEASURED |
| /sitemap.xml | 404 | MEASURED |
| /robots.txt | 404 | MEASURED |
| Tag hubs | no tag links seen in the editions index HTML; not checked further | MEASURED (shallow) |
| Neon: per-post titles and descriptions | ALREADY DONE | MEASURED |
| Neon: canonical choice | ALREADY DONE (blog.thezao.com) | MEASURED |
| Neon: Article JSON-LD, sitemap | HOLDS as gaps | MEASURED |

Paragraph's pricing page lists "Indexed by Google and Bing", "An llms.txt", and "Search authority on your own domain" as not included in Free and included in Launch and Team. Whether a legacy plan includes them is UNVERIFIED.

### 6. Paragraph

| Claim | Verdict | Basis | Source and what it says |
|---|---|---|---|
| Free = 2,500 emails a month | HOLDS for new workspaces | MEASURED | paragraph.com/pricing: "Newsletter emails a month 2,500 25,000 100,000" (Free, Launch, Team) |
| Launch $167/mo yearly, $199 monthly, 25,000 emails | HOLDS | MEASURED | pricing: "$167 $1,999 billed yearly", "Or pay monthly at $199/mo", 15,000 credits a month |
| Team tier | MEASURED | MEASURED | "$417 $4,999 billed yearly", "Or pay monthly at $499/mo", 100,000 emails, 40,000 credits. Managed "From $2,500/mo" |
| "About 83 subscribers at one a day" | WRONG for an older workspace | MEASURED rule, INFERRED application | docs, Plans and credits: "Workspaces created before October 21, 2026 don't have a monthly email allowance. Their plan sets how many subscribers each email reaches instead". If @thezao's workspace predates that, the cap is subscribers per send, not 2,500 a month. Creation date not measured |
| @thezao is on "basic pro" | UNVERIFIED | INFERRED | No plan by that name is on the public pricing page or docs. Docs: "Growth and Scale are now called Launch and Team", earlier subscribers keep their price, and pre-10-Oct-2026 workspaces keep their limits. Its real limits are only visible in Settings -> Billing. That @thezao uses a custom domain, which pricing lists as "Not included in Free", is consistent with a paid plan |
| Official MCP at mcp.paragraph.com | HOLDS | MEASURED | docs /developers/mcp: hosted server at `https://mcp.paragraph.com/mcp`, browser sign-in on first connect. That URL returns 401 without auth; the bare host returns 404 |
| Content Buckets | HOLDS | MEASURED | API docs: `bucketId` groups a drafted piece with the post it was made from; a "list content groups" endpoint exists |
| Public API | HOLDS | MEASURED | docs: REST API, TypeScript SDK, CLI; public reads such as get posts by publication slug and get subscriber count |
| Free CSV export on every plan | HOLDS | MEASURED | docs, Manage your account: "Export CSV ... works on every plan, including Free" |
| Custom domain needs a paid plan | HOLDS | MEASURED | docs: "Custom domains are included on every paid plan"; pricing: "A custom domain Not included in Free" |
| Paragraph absorbed Mirror | HOLDS (2024) | MEASURED | Paragraph's own post: "Paragraph will be taking ownership of the Mirror product" and a $5m raise from Union Square Ventures and Coinbase Ventures. A later full wind-down of Mirror appeared only in a search summary; the article fetch FAILED (403), so that part is UNVERIFIED |
| Moving toward an "AI media engine" | PARTLY | MEASURED direction, phrase not found | The phrase was not found on paragraph.com pages fetched or in a web search. The pricing page is built around agents and monthly credits for articles, social posts and launch videos, with "Nothing goes out until you approve it" |
| Beehiiv free up to 2,500 subscribers | HOLDS | MEASURED | beehiiv pricing: "Subscribers, Free, Up to 2,500", with "Unlimited email sends" |
| Kit free up to 10,000 | HOLDS | MEASURED | kit pricing: "Free-up to 10,000 subscribers", "Unlimited email broadcasts" |
| Ghost self-hosted | HOLDS | MEASURED | Ghost LICENSE is MIT-style ("Permission is hereby granted, free of charge"). Hosted Ghost(Pro) Starter is "$18 USD / mo Billed yearly" with a free custom domain |

**Count:** 58 rows in the tables of sections 1 to 6, counted by a script over the Basis column. MEASURED: 49 (one of them shallow). INFERRED: 5. Mixed: 2 (the "83 subscribers" row is a measured rule with an inferred application; the "AI media engine" row is a measured direction with the phrase not found). Neither (superseded, or Zaal's call): 2.

## Monday grill

Neon's 10 questions as listed in ORD-1052, each with a recommended default.

| # | Question | Recommended default |
|---|---|---|
| 1 | Sparkz iOS on the App Store or TestFlight? | TestFlight first. A public listing waits until the app works for someone outside The ZAO (see doc 2601) |
| 2 | blog.thezao.com or paragraph.com as canonical? | blog.thezao.com. Already in place: paragraph.com post URLs redirect there |
| 3 | Is luma.com/zao the hub? | Yes for RSVPs and the iCal feed; thezao.com/calendar is the page people land on, and it already embeds luma.com/zao |
| 4 | A public read-only API or MCP for Sparkz Hearths? | Read-only JSON first, MCP only once there is an outside caller. An MCP directory listing needs a real server |
| 5 | A /calendar page PR this week? | No new page: it exists. One small PR to add an iCal subscribe link and an "add to calendar" line |
| 6 | Current Paragraph plan and closeness to the cap? | Zaal reads Settings -> Billing once and records the plan name and per-send limit in the vault. No guess until then |
| 7 | Pay or move email sending past the cap? | Neither until item 6 is known. If a cap binds, compare Launch against Kit free (10,000) on cost and on losing wallet subscribers |
| 8 | Email vs wallet-only subscribers? | Keep both. Paragraph's import accepts email or wallet address per row; moving to Kit or Beehiiv would drop wallet-only readers (INFERRED) |
| 9 | The blog canonical | Same as 2: blog.thezao.com, done. Next step is sitemap, robots.txt and Article JSON-LD |
| 10 | A 3-times-a-week digest if near the cap? | Only if item 6 shows a binding cap. Default stays daily |

## Next actions

| # | Action | Owner | Type | Gate |
|---|---|---|---|---|
| 1 | Read Paragraph Settings -> Billing: plan name, per-send subscriber limit, whether search indexing is on | Zaal | one look | none |
| 2 | Ask Paragraph support (or find the setting) for sitemap.xml, robots.txt and Article JSON-LD on the custom domain | Zaal | outbound email | Zaal's send |
| 3 | PR to the thezao.com repo: iCal subscribe link on /calendar next to the existing embed | calendar upgrade lane | PR | merge per normal gate |
| 4 | Feed rows 1, 7 and 8 of the Key decisions table into ORD-1044 | orchestrator | handoff | none |
| 5 | Decide on thezao.xyz: either add a canonical and drop "The ZAO" Organization JSON-LD from the Co-Works page, or give it a distinct name in JSON-LD | Zaal (domain purpose, ORD-1060) | decision | Zaal |
| 6 | Any DNS or redirect change (sparkz.lol, thezao.xyz, zabalgames.com, any 301) | Zaal | DNS | Zaal's go, none done here |
| 7 | ZAOstock 2027 timing | Zaal | content | Zaal's call |
| 8 | Re-fetch r/SideProject and r/opensource rules with Reddit developer credentials or by hand | whoever runs ORD-1044 | fetch | none |

## Related docs

- [2601 - Sparkz app basics and outside users](../2601-sparkz-app-basics-and-outside-users/) (open PR #14 at time of writing, ORD-1044)
- [1325 - ZAO web presence audit](../../community/1325-zao-web-presence-audit-nov2026/) (domains, zabalgames.com, zaofractal.vercel.app)
- [1311 - Contribution credit and the Sparkz merged-PR record](../../governance/1311-contribution-credit-sparkz-merged-pr-record-nov2026/) (an earlier Neon claims check)
- [1107 - SEO and GEO strategy for ZAO brands](../../identity/1107-seo-social-profiles/) (thezao.com vs thezao.xyz canonical)
- [1270 - The ZAO Newsletter canonical reference](../../identity/1270-zao-newsletter-paragraph-canonical-jul2026/)
- [1348 - Paragraph paid tiers](../1348-zao-newsletter-paragraph-paid-tiers-jul2026/)
- [2189 - Paragraph brand growth playbook](../../cross-platform/2189-paragraph-brand-growth-playbook/)
- [1294 - The ZAO community calendar](../../community/1294-zao-community-calendar-jul2026/)
- [416 - Native app TestFlight and Play Store](../../infrastructure/416-native-app-testflight-playstore/), [966 - Expo TestFlight playbook](../../infrastructure/966-expo-testflight-playbook/)

## Sources

All fetched 2026-11-29. Method "curl+strip" means `curl -sL` with a browser user agent, then script, style and tags removed by a local Python script; quotes come from that raw text.

| URL | Status | Method |
|---|---|---|
| https://news.ycombinator.com/showhn.html | FULL | curl+strip |
| https://news.ycombinator.com/newsguidelines.html | FULL | curl+strip |
| https://help.producthunt.com/en/articles/479557-how-to-post-a-product | FULL | curl+strip |
| https://www.producthunt.com/launch | FAILED (403) | curl |
| https://www.reddit.com/r/SideProject/about/rules.json and old.reddit.com | FAILED (blocked page) | curl |
| https://www.reddit.com/r/opensource/about/rules.json and old.reddit.com | FAILED (blocked page) | curl |
| https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/classifying-your-repository-with-topics | FULL | curl+strip |
| https://registry.modelcontextprotocol.io/v0/servers?limit=1 | FULL | curl, JSON |
| https://api.farcaster.xyz/v1/channel?channelId=dev, =base, =builders | FULL | curl, JSON |
| https://developer.apple.com/app-store/review/guidelines/ | FULL | curl+strip |
| https://developer.apple.com/help/app-store-connect/reference/app-information/app-information (redirects to app-and-compliance-information) | FULL | curl+strip |
| https://developer.apple.com/help/app-store-connect/reference/app-information/platform-version-information | FULL | curl+strip |
| https://developer.apple.com/app-store/ratings-and-reviews/ | FULL | curl+strip |
| https://thezao.com/, /fractal, /calendar, /robots.txt, /sitemap.xml | FULL | curl, meta and JSON-LD extract |
| https://thezao.xyz/ | FULL | curl, meta and JSON-LD extract; curl -I |
| https://bettercallzaal.com/zao | FULL | curl, meta extract |
| https://trysparkz.app/ | FULL | curl, meta and JSON-LD extract; curl -I |
| https://sparkz.lol/ | FULL | curl, meta extract; curl -I |
| https://zabalgames.com | FULL | curl -I |
| https://zaofractal.vercel.app | FULL (404) | curl status |
| https://blog.thezao.com/ (to /editions), /sitemap.xml, /robots.txt, /feed | FULL | curl, meta extract, status |
| https://blog.thezao.com/day-320-sr-chappell-sweeps-retrospect-3-rounds-to-0 | FULL | curl, meta and JSON-LD count, curl -I |
| https://paragraph.com/@thezao/day-320-sr-chappell-sweeps-retrospect-3-rounds-to-0 | FULL (redirects to blog.thezao.com) | curl |
| https://luma.com/zao | FULL | curl, meta and JSON-LD extract |
| https://help.luma.com/p/ical-syncing.md | FULL | curl |
| https://help.luma.com/p/embed-luma-on-your-website.md | FULL | curl |
| https://help.luma.com/api/sitemap | FULL | curl (used to find the embed page) |
| https://paragraph.com/pricing | FULL | curl+strip |
| https://docs.paragraph.com/llms.txt | FULL | curl |
| https://docs.paragraph.com/account/plans-and-credits.md | FULL | curl |
| https://docs.paragraph.com/developers/mcp.md | FULL | curl |
| https://docs.paragraph.com/publishing/custom-domains.md | FULL | curl |
| https://docs.paragraph.com/account/manage-account.md | FULL | curl |
| https://mcp.paragraph.com/ and /mcp | FULL (404 and 401) | curl status |
| https://paragraph.com/@blog/paragraph-mirror-fundraise (to /articles/paragraph-mirror-fundraise) | FULL | curl+strip |
| https://cryptonews.com/news/web3-writing-platform-mirror-to-close-migrates-users-to-paragraph/ | FAILED (403) | curl |
| Web search "Paragraph acquires Mirror newsletter" and "Paragraph AI media engine" | PARTIAL (summaries only, not quoted) | WebSearch, triage |
| https://www.beehiiv.com/pricing | FULL | curl+strip |
| https://kit.com/pricing | FULL | curl+strip |
| https://ghost.org/pricing/ | FULL | curl+strip |
| https://raw.githubusercontent.com/TryGhost/Ghost/main/LICENSE | FULL | curl |

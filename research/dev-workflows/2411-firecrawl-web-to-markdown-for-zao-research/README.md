---
topic: firecrawl-web-to-markdown-for-zao-research
type: research
status: draft
last-validated: 2026-11-04
related-docs: [2405, 2408]
original-query: "Zaal DM 23954-23957 (4 Nov 2026): Firecrawl (research). Figure out the best use case for this and why we would need it"
tier: standard
---
# 2411 - Firecrawl: turns any website into clean text for agents; the ZAO's best use is reading the links our own tools cannot open
**Verdict:** TEST on the free credits. Best use case: the research loop. Zaal sends links every day, and from IMan's PC Reddit, Spotify and login-walled pages fail, so those asks stall. Firecrawl's hosted service fetches pages through its own browsers and proxies and returns clean markdown, which goes straight into a ZAOresearch doc. Second use: crawl a whole site (a partner's docs, an artist's site) into one file in minutes. Do not pay until the free credits prove it opens the pages we fail on.
From IMan, 4 Nov 2026

## What it is
- firecrawl.dev: an API that scrapes, crawls, maps and searches the web and returns markdown or JSON that an AI can read. Endpoints: scrape (one page), crawl (a whole site), map (list a site's URLs), search (web search plus page text), extract (structured fields by prompt).
- Has an MCP server, so Claude Code can call it as a tool.
- Open source core (AGPL-3.0 per most sources) you can self-host, but the self-hosted build has no proxy rotation and no anti-bot layer, which is the part we need. Use the hosted service.

## Price (third party, 2026; check firecrawl.dev/pricing)
| Plan | Price | Credits |
|---|---|---|
| Free | $0 | 500 to 1,000 one-time, no card |
| Hobby | about $16 a month | 3,000 a month |
| AI Extract | from $89 a month, separate | billed per query, hard to predict |
One credit is about one page for scrape and crawl.

## Why the ZAO would need it
| Problem today | With Firecrawl |
|---|---|
| Reddit links from Zaal fail on this PC (4 this week) | one scrape call, if Firecrawl gets through Reddit (test first) |
| Spotify episode pages return 403 | page title and show notes, if allowed |
| Research on a tool means reading 10 to 20 pages by hand | crawl its docs into one markdown file |
| ZOE answers members from a thin corpus | crawl thezao.com, fractal.thezao.com, Paragraph posts into her knowledge |
| Artist asset pack: bios and links per act | extract name, bio, links from each artist page |

## What it does not fix
- Pages behind our own logins (comethru dashboard, Notion): those need a signed-in browser, not a crawler.
- ZAOscout (ZAODEVZ/ZAOscout) already reads Reddit, X and Farcaster from the command line with no keys; try it on the Reddit links first, it is free and ours.

## Next step
1. Sign up on the free plan with info@thezao.com, put the key in IMan's local env only.
2. Test on the three failing links from this week (Reddit 23914, Reddit 23919, Spotify 23936). Count how many open.
3. Two or more open: add the Firecrawl MCP to the research setup. Fewer: drop it, use ZAOscout.

Sources: https://www.firecrawl.dev/pricing, https://dev.to/beton/firecrawl-pricing-teardown-2026-2eh8, https://use-apify.com/blog/firecrawl-review-2026, https://toolradar.com/tools/firecrawl-mcp

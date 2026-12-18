---
topic: technology
type: research
status: research-complete
last-validated: 2026-10-08
superseded-by:
related-docs: "1107"
original-query: "SEO items from doc 1107"
tier: STANDARD
---
# 1910 - SEO items from ZAOOS doc 1107, Thu 8 Oct 2026

From IMan. The doc 1107 actions in IMan's name ([doc](https://github.com/bettercallzaal/ZAOOS/blob/main/research/identity/1107-seo-social-profiles/README.md)), checked against the live sites on 8 Oct.

## Where each site stands (measured 8 Oct)

| Site | llms.txt | sitemap.xml | JSON-LD on home | Built on |
|---|---|---|---|---|
| bettercallzaal.com | yes | yes | yes | done |
| zaostock.com | yes | yes | yes | done |
| **thezao.com** | **no (404)** | **no (404)** | **no** | Webflow, so no code PR. Zaal pastes it in Webflow |
| **wavewarz.com** | **no (404)** | **no (404)** | **no** | Next.js on Vercel. Not in any repo we can push to; likely Hurricane's |

## The three doc 1107 items

1. **thezao.xyz, "redirect to thezao.com":** don't. thezao.xyz is now its own site, "The ZAO Co-Works", not a copy of thezao.com. A redirect would take it down. The doc's other option fits: leave it, and make sure it links to thezao.com.
2. **llms.txt on thezao.com and wavewarz.com:** paste-ready text for thezao.com below. wavewarz.com needs its owner.
3. **JSON-LD on thezao.com and wavewarz.com:** paste-ready snippet for thezao.com below.

Also found: thezao.com links out to only two socials (X @thezaodao, Instagram @zaofestivals). No Farcaster, YouTube or Discord.

## For thezao.com (Webflow)

**JSON-LD.** Webflow: Site settings, Custom code, Head code. Paste:

```html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "Organization",
  "name": "The ZAO",
  "alternateName": "ZTalent Artist Organization",
  "url": "https://thezao.com",
  "description": "An independent community of musicians and digital creators. Music first, community second, technology third.",
  "founder": { "@type": "Person", "name": "Zaal Panthaki", "url": "https://bettercallzaal.com" },
  "foundingDate": "2024",
  "sameAs": [
    "https://thezao.xyz",
    "https://zaoos.com",
    "https://x.com/thezaodao",
    "https://www.instagram.com/zaofestivals/",
    "https://warpcast.com/~/channel/zao",
    "https://zaostock.com"
  ]
}
</script>
```

**llms.txt.** ZAOOS already generates one (`research/identity/icm-boxes/generated/thezao.com.llms.txt`). It is the source of truth, but its WaveWarZ numbers are from 16 July (1,245 battles). zaostock.com now says **1,596 battles, as of 1 October 2026**. So: Zaal's lane updates the box and re-runs the build, then the file goes up on thezao.com. If Webflow can't host a file at `/llms.txt`, the file can live on another ZAO domain and thezao.com links to it.

## For wavewarz.com

Needs whoever owns the site (Hurricane?). It is live now (doc 1107 had it as 403), titled "WaveWarZ Music Battles". The same three things apply: llms.txt, a sitemap, and an Organization JSON-LD with `sameAs` to wavewarz.info and the X account.

## Asks

- Zaal: paste the JSON-LD into thezao.com's Webflow, and say who owns wavewarz.com.
- Zaal's lane: refresh the thezao box numbers and re-run the llms.txt build.

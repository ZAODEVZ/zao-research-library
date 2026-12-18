---
topic: community
type: plan
status: draft-for-zaal
last-validated: 2026-11-16
superseded-by:
related-docs: "2431 (artist CRM), 2515 (Sparkz audit)"
original-query: Zaal DM 26580-26581, 16 Nov 2026 - find ways to improve the ZAO website; it has lots of old artists, add more artists, teammates, community members
tier: STANDARD
---

# 2520 - thezao.com: bring the people up to date

From IMan, Mon 16 Nov 2026. Repo bettercallzaal/zao-website (Next.js rebuild of thezao.com), main at 90f8a9d.

> **One line:** The site's community is still the 43 profiles carried over from Webflow in Sept 2026 (plus IMan), 39 of them tagged Musician, 13 with dead links, and none of the people who joined since: most of the WaveWarZ roster, the ZAOstock 2026 lineup, or the team. Fix it with one people list (artists, team, community, each active or alumni), fill it from sources we already have, and let people add themselves.

## What is on the site now

| Where | What | Source |
|---|---|---|
| /community | 43 Webflow profiles + IMan Afrikah (added 23 Oct) | lib/webflowMembers.ts |
| /<handle> | 7 "living article" profiles of Fractal Respect earners | lib/members.ts |
| Link audit | 13 of 183 member links dead (Sept 2026), kept because removing a member's link is Zaal's call | top of webflowMembers.ts |

## Who is missing (checked 16 Nov against the site list)

**ZAOstock 2026 lineup** (zaostock.com): The Crown Vics, OPEN X, Grass Rug, Michael Anderson, LyonsDen, Tom Fellenz. (DCoop is already on.)

**WaveWarZ roster** (wwtracker, 34 Audius handles): on the site already: Hurric4n3Ike, GodClouD, GESD1, DCoop, Stilo, BetterCallZaal. Not on the site: Shawn Sporter, Stormbourne, Lui, XTincT, Cannon Jones, AporkALYPSE78, Geek Myth, PKMNCTO, RoCkY2GriMeY, BennyJ504, TuckNuisance, hoodrats, NDA, 0xQuan, ace1yoda, Money Miller, Kata7yst, MetaVerseSlim, NemesisLadyRyn, NFTWonderfull, ozthecryptogoat, Retrospect, Sicariobaby, srchappell, sweetbiddi, zKeyz, frameworkfortune. That is 27 battle artists.

**Team:** no team page. Who is on it is Zaal's list to give (default below).

**Community:** 173 Respect-holding wallets (zao-stats) and the Fractal regulars; only 7 have a profile.

## The plan

1. **One people list.** Every person gets `kind` (artist / team / community), `status` (active / alumni), `joined` and `source`. The Webflow 43 become alumni unless active now. Nobody is deleted, so links and history stay.
2. **Fill it from what we already have.** ZAOstock 2026 lineup (public bios on zaostock.com), WaveWarZ roster (Audius handle, battles, public Audius bio), Fractal Respect earners (Farcaster, live via Neynar like /<handle> today). Public handles and the artist's own words only (CRM rule, doc 2431).
3. **A Team section** on /about: Zaal plus the people who run things, each with a role line.
4. **Add yourself.** A "Join the directory" form that opens a pull request (the ZM pattern), reviewed before it goes live. Artists keep their profile current themselves.
5. **Filters on /community:** Artists, Team, Community, WaveWarZ, ZAOstock, Active only.
6. **Live proof on the home page:** WaveWarZ battles and SOL paid to artists (wavewarz.info), Respect holders (zao-stats), next fractal date.
7. **Dead links:** show a "link needs an update" note to the member instead of a broken link (decision stays Zaal's).

## Build order

| PR | What | Needs |
|---|---|---|
| 1 | People list + kind/status fields; Webflow 43 marked alumni where inactive; filters | nothing |
| 2 | Add the 6 ZAOstock 2026 acts and the 27 WaveWarZ roster artists (public bios only) | nothing |
| 3 | Team section | Zaal's team list (default: Zaal, IMan, Candy, Ohnahji, DCoop as people already credited on ZAO pages) |
| 4 | Join-the-directory form to PR | nothing |
| 5 | Live numbers on home | nothing |

## For Zaal

- Team list: who goes on it, with a role each. Default: the five above, changed any time.
- Who counts as alumni: default is no ZAO activity in 90 days.

Sources: bettercallzaal/zao-website (lib/webflowMembers.ts, lib/members.ts, app/community), ZAOstock repo (lib/lineup-fallback.ts), wwtracker (lib/artists.ts ROSTER), ZAODEVZ/zao-stats.

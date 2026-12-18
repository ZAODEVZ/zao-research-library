---
topic: zen-browser-zao-browser-and-github-sponsors
type: research
status: draft
last-validated: 2026-11-04
related-docs: [2405]
original-query: "Zaal DM 23918 (3 Nov 2026): https://github.com/zen-browser lets research zen and make a zao browser. Zaal DM 23932-23933 (4 Nov): https://github.com/sponsors/dimsumlabs woah what if we made these for ZAO devz"
tier: standard
---
# 2410 - A ZAO browser on Zen (skin and extension, not a fork) and a GitHub Sponsors page for ZAO DEVZ
**Verdict:** Zen: BUILD a ZAO theme plus a ZAO extension on stock Zen, do not fork. Sponsors: USE, turn on GitHub Sponsors for the ZAODEVZ org with five tiers modelled on Dim Sum Labs.
From IMan, 4 Nov 2026

## Zen Browser
- github.com/zen-browser/desktop: 45,558 stars, 1,953 forks, MPL-2.0, pushed 4 Nov 2026. "Welcome to a calmer internet." A Firefox fork with vertical tabs, workspaces, split view, compact mode and a mods store.
- MPL-2.0 lets us fork, but a fork means building all of Firefox (Gecko) ourselves: many GB of source, hours per build, a security update every few weeks forever. Not worth it for a two person dev team.
- What gives the same result:
| Piece | What it does |
|---|---|
| ZAO Zen mod (CSS theme) | ZAO colours, logo, layout; published in the Zen mods store |
| ZAO extension (works in Zen, Firefox, Chrome) | new tab with ZAO events, Sparkz, WaveWarZ, live stream status; one click to the ZAO apps |
| ZAO workspace preset | pinned tabs: ZAOOS, Farcaster, Sparkz, zao.frapps.xyz, zaostock.com/live |
- Fork only if the ZAO needs things an extension cannot do (a built-in wallet, our own sync). Revisit then.

## GitHub Sponsors for ZAO DEVZ
- Dim Sum Labs (Hong Kong hackerspace) runs seven monthly tiers from $12 to $512, states its monthly cost (about $2,300) and the number of sponsors needed to cover it. That is the model.
- GitHub takes no fee on sponsorships from personal accounts. The org needs a payout set up (Stripe Connect, bank account in a supported country) by the org owner, so Zaal.
- Proposed tiers:
| Tier | Monthly | Gets |
|---|---|---|
| Supporter | $5 | sponsor badge |
| Backer | $25 | name in the ZAODEVZ README |
| Builder | $50 | ZAO Supporter hat (Hats tree 226) |
| Studio | $100 | logo in the README and on the desk site |
| Patron | $250 | monthly call with the DEVZ |
- State the goal the same way: what the ZAO DEVZ cost a month (hosting, Claude, Vercel) and how many sponsors cover it.

## Next step
1. Zaal: enable Sponsors on ZAODEVZ (Settings, Sponsors, join waitlist or set up payout).
2. IMan writes the profile text and tiers, links it from the ZAO DEVZ GitHub profile (desk #143).
3. IMan builds the ZAO Zen mod first (one day), then the extension.

Sources: https://github.com/zen-browser/desktop, https://github.com/sponsors/dimsumlabs, https://docs.github.com/en/sponsors

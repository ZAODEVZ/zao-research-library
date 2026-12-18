---
topic: unlock-protocol-vs-unlock-dao-and-stella-achenbach
type: research
status: draft
last-validated: 2026-11-04
related-docs: [863, 865, 867]
original-query: "Zaal DM 4 Nov 2026: https://paragraph.com/@stellaachenbach/journaling-or-my-open-source-story also research this and research stella i found her from unlock protocol we need to honestly research unlock protocol vs unlock dao and find ways to use what they have built as good workflows and adapt what doesnt fit us"
tier: standard
---
# 2416 - Unlock Protocol vs Unlock DAO, and Stella Achenbach
**Verdict:** USE Unlock Protocol (the contracts) for ZAOstock tickets and member keys on Base or Optimism. COPY the Unlock DAO workflows (newsletter, steward council, Gitcoin rounds, Incented bounties), not its token. Reach out to Stella as a peer, she builds the same kind of creator tools we do.
From IMan, 4 Nov 2026

## The article (3 Nov 2026)
- Her yearly creator software bill: $2,110.75 (Adobe $839.88, Adobe 3D $599.88, Marvelous Designer $280, Figma $192, Microsoft 365 $99.99, Milanote $99).
- Point: creators are tired of rising subscriptions and lock-in (she says Adobe up about 40% in ten years). She calls it the "Pushback Era".
- Her answer: Material Creator, her own open source texture tool (Apache 2.0 and MIT, pre-release on GitHub for Linux, Windows, iOS). Code stays open, she plans to sell installers later.
- She joined ArtCraft (open suite meant to replace Office and Adobe tools; its Discord grew 6x in under two weeks, her numbers).
- Same idea as the ZAO: creators own their tools and their work.

## Stella Achenbach
| What | Detail |
|---|---|
| Unlock role | Lead Steward of Unlock DAO for nearly two years; stepped down in Jan 2026, stays as a community contributor (Jan 2026 newsletter) |
| Built for Unlock | voter participation leaderboard from the Tally API; Phoenix Gate NFC check-in scanner app (with Karel) |
| Other work | founder of the Alana Project (the-alana-project.xyz), proposed a 3D merch boutique for Unlock; web apps creatorpricing.com, creator-branding.com, creatorcontractbuilder.com, adoptame.pe |
| Links | paragraph.com/@stellaachenbach, x.com/stellaachenbach, youtube.com/@stellaachenbach, beacons.ai/stellaachenbach |
| Hats link | spoke at Unlock's ETH Denver 2025 recap, co-hosted with Hats Protocol and Decent DAO |
- How we connect: comment on the article, then DM on X. Ask for a short call on Phoenix Gate (ZAOstock check-in) and how she ran the steward council. Offer a ZAO spotlight or a WaveWarZ guest slot in return.

## Protocol vs DAO
| | Unlock Protocol | Unlock DAO |
|---|---|---|
| What it is | open contracts: a "lock" sells "keys" (NFTs) as memberships, tickets, subscriptions; checkout, dashboard, Locksmith backend | the group that owns and governs the contracts |
| Chains | Ethereum, Optimism, Base, Arbitrum, Polygon, Gnosis, Celo, BNB, Avalanche, Linea | governance on Base since Sept 2024 |
| Token | none needed to use it; protocol fee is set to 0% (DAO can change it) | UP on Base (1 UDT = 1,000 UP); quorum 3M UP, proposals need 50,000 UP |
| Money | buyers pay the lock owner, card, Apple/Google wallet passes, promo codes | Gitcoin rounds (2 in 2025, over 10k raised), Incented content bounties paid in USDC |
- Recent change: Unlock Labs (the company) ran out of runway and stopped funding the DAO after Jan 2026. The front ends are now kept up by community members. The Labs Foundation is being dissolved, about 40% of its tokens go to the DAO treasury.
- Quorum was missed on the Q1/Q2 2026 budget (Feb). A delegation-to-active-stewards vote passed after that, and the March newsletter says quorum is now being hit.

## What fits the ZAO
| Unlock piece | Fit | How we use or adapt it |
|---|---|---|
| Event tickets (locks) | yes | ZAOstock and ZAO talk tickets as keys on Base; the RSVP plus live-claim plan in doc 865 already uses this |
| Membership keys | partly | keys expire and can be bought; ZAO roles live in Hats. Use a key only as the "bought" step, then the Hats module gives the hat. No relayer key, the user signs |
| Check-in (Phoenix Gate, NFC) | yes | ask Stella; test it at the door against our current ticket tool |
| Hosted checkout and Locksmith | careful | now community-run, no company behind it. Keep a fallback for card payments |
| UP token and Tally voting | no | ZAO decides with fractal Respect and Sparkz. Copy the steward council idea, skip the token vote and the 3M quorum problem |
| Gitcoin rounds and Incented bounties | yes | same shape as the ZAO DEVZ sponsors plan in doc 2410; Incented could pay ZAO content makers |
| Monthly DAO newsletter | yes | copy the format for the ZAO Newsletter: wins, votes, contributor spotlight |

## Could not verify
- Whether app.unlock-protocol.com, Locksmith and card checkout still run with no Labs funding today (docs only say "maintained by members").
- Newsletters after April 2026, the current treasury size, and the Q3/Q4 2026 budget result (a search snippet says it passed with 3.58M of 3M, I could not open the page).
- Whether Phoenix Gate is public or open source.

## Next step
1. IMan deploys one free test lock on Base for a ZAOstock ticket, buys a key, and checks the checkout and Locksmith still work end to end (one hour).
2. If it works, IMan DMs Stella on X about Phoenix Gate for ZAOstock check-in.

Sources: https://paragraph.com/@stellaachenbach/journaling-or-my-open-source-story, https://unlock-protocol.com/blog/unlock-dao-newsletter---january-2026, https://unlock-protocol.com/blog/unlock-dao-newsletter---february-2026, https://unlock-protocol.com/blog/unlock-protocol-dao-completes-migration-to-base, https://docs.unlock-protocol.com/core-protocol/unlock/networks, https://docs.unlock-protocol.com/governance/roadmap/, https://governance.unlock-protocol.com/, https://blockdrops.substack.com/p/blocktalks-with-stella-achenbach-dcd, https://app.unlock-protocol.com/event/eth-denver-recap-2025-with-hats-protocol-decent-dao

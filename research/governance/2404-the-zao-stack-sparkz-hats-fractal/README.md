---
topic: the-zao-stack-sparkz-hats-fractal
type: research
status: draft
last-validated: 2026-11-03
related-docs: [942, 975, 1984, 1994, 2403]
original-query: "Zaal DM 23567-23574 (3 Nov 2026): analyze all things I have given you and put them together, so the Sparkz plus hats tree plus ZAO fractal governance, all together, lmk what u think"
tier: standard
---
# 2404 - The ZAO stack in one picture: Hats is who you are, the Fractal is who decides, Sparkz is what gets built and backed
**Verdict:** The three are already one system on paper; nothing contradicts. Season 3 (ZIP, zao-papers) makes membership a Manifesto Hat on tree 226 and delivers roles and achievements through Hats. The 21/22 Sept rulings put every ZAO project's own fractal and ledger under ZAO tooling, with governance Respect coming only from the ZAO fractal. Sparkz gives each of those projects its home (Hearth), its backers and its receipts, with a token last. The missing piece is the wiring: today none of the three reads the other two. The first join is cheap: a Spark's team list = wearers of that project's hat, and a Hearth's receipts read fractal attendance and Respect from the chain. Build that in Sparkz PR 311's successor, before any token, before Season 3 ships on 1 December.
From IMan, 3 Nov 2026

## The three layers
| Layer | What it answers | Where it lives today | State |
|---|---|---|---|
| **Hats Protocol** | Who are you in The ZAO, what role do you hold | Tree 226 on Optimism, 68 hats, Zaal wears 13, IMan none (doc 2403) | Built in 2024 as an org chart, never filled, gates nothing yet |
| **ZAO Fractal** | Who decides, and how much weight | Weekly Respect game, OREC on Optimism; OG Respect ERC-20 (paused), ZOR Respect ERC-1155 (754 mints to 78 wallets, 25 Sept 2025 to 2 Nov 2026); meeting 122 ran 2 Nov 23:00 UTC | Live every week, 100+ weeks; recording and ledger history being audited (Zaal's Airtable, DM 23555) |
| **Sparkz** | What gets built, who backs it, what it earned | trysparkz.com, six ZAO Sparks on PR 311: ZAO DEVZ, IMan Afrikah, ZABAL, CoC ConcertZ, ZAO Fractals, ZAO Festivals | Core loop works end to end; receipts measure nothing yet; team list is a Supabase row |

## Where they already agree (from the record, not from me)
- **Membership is a hat.** ZIP Season 3, section 1: "Onchain, membership is a Manifesto Hat on Hats Protocol tree 226 (Optimism, chain 10)". Roles, titles and achievements are "delivered automatically through Hats Protocol". So the tree at hats.thezao.com is not a side project, it is the Season 3 membership layer.
- **The fractal is the government, projects sit under it.** Brainstorm #21 (11 Sept): "ZAO Fractal is the governance of The ZAO. Not a project inside it. Projects sit under it." Grill 21/22 Sept: any ZAO-incubated project may run its own fractal under ZAO tooling, with its own ledger; governance Respect comes only from the ZAO fractal; ZAO Festivals gets its own fractal first.
- **Sparkz is the project layer, token last.** Sparkz CLAUDE.md: every project is a Hearth, the coin is optional output; "each audited ZAO project is a Hearth candidate", CoCConcertZ first. Zaal 3 Nov: Sparkz goes internal to ZAO, one Spark per ZAO project.
- **Same chain, same wallets.** Hats, OREC and Respect are all on Optimism; Sparkz graduations go to Base through Empire or Clanker. One identity (the wallet behind the Manifesto Hat) can carry all three.

## Where they do not touch yet (the wiring gaps)
1. **Sparkz team lists are off-chain.** PR 311 writes name + wallet to `team_signups`. The hat for that project (COC ConcertZ 226.1.1.13, ZAO Fractals 226.1.1.4, ZAO FESTIVALS 226.1.1.6) has 0 or 1 wearer. Two lists of "who is on the team", neither reads the other.
2. **Receipts have no fractal input.** A Hearth's receipts are meant to show what the work earned. The clearest ZAO earning is Respect from showing up to the fractal, and it is on chain, and Sparkz does not read it.
3. **Three Sparks have no hat.** ZAO DEVZ, IMan Afrikah, ZABAL exist in Sparkz only. Future Project 1 and 2 on the tree are mutable placeholders waiting for exactly this.
4. **Project fractals have nowhere to show.** The 21/22 Sept ruling gives ZAO Festivals its own fractal and ledger; Sparkz is the obvious page for that ledger and nothing is wired.
5. **Nothing is gated.** No Telegram group, Discord channel, Safe or Snapshot reads a hat. The tree is a map, not a lock (doc 2403).

## The one picture
```
wallet (Privy login, gas sponsored)
  |
  v
Hats tree 226 ............ Manifesto Hat (member), role hats, achievement hats, one hat per ZAO project
  |                          eligibility: hold Respect, be on a Spark team, win a fractal round
  v
ZAO Fractal .............. weekly game -> Respect (ZOR) -> OREC vote weight -> decides for all of The ZAO
  |                          project fractals (Festivals first) -> their own ledger, no governance Respect
  v
Sparkz ................... one Hearth per ZAO project: identity, backers, team (= hat wearers), receipts
                             receipts read: fractal attendance + Respect, Empire leaderboards and boosters, posts
                             token only when backing is real, via Empire or Clanker on Base
```

## Build order (what I think)
1. **Sparkz reads hats, now.** Each Spark gets `hat_id` in its config. Team = `isWearerOfHat` for the signed-up wallets, read with viem (doc 2403 did this in 60 lines). Join the team stays as the form, but the submit also calls `claimHatFor` through a ZAO relayer so the wallet gets the project's member hat (Season 3 already plans this relayer for the Manifesto Hat). One PR on sparkz after 311 merges.
2. **Receipts read the chain, next.** A Hearth's first real receipt row: fractal attendance and Respect earned per member per week, from ZOR mints (the 754-row pull in the scratchpad is the proof it is readable), plus Empire leaderboards and boosters for the projects that launch through Empire. This is the "receipts through Empire" line Zaal asked for in the Reddit draft, done properly.
3. **Fill the tree before Season 3.** Zaal mints IMan Developer and ZAO FRACTALS Manager; renames Future Project 1 and 2 to ZAO DEVZ and ZABAL; adds a member hat under each of the six project hats; ZAO Festivals gets its fractal hat. All gas-only edits in the Hats app.
4. **Gate one thing.** Collab.Land on the ZAO team Telegram keyed to the Governance Council Members hat, so the tree does something a person can feel.
5. **Then the Manifesto Hat** (Season 3, 1 December): provisional and full members as hats, monthly activation, OREC reading Respect live. The Sparks are then "projects a member backs", and the fractal is "where a member earns weight". Everything else (project fractals, ZABAL Gamez, Signer Gate) follows.

## Zaal ruled the same night (DM 23589-23601, 3 Nov 00:04-00:11 UTC), this supersedes the build order above
- **Fractal stays off Sparkz for now.** The ZAO Fractals Spark is removed from PR 311 (five Sparks). Fractal receipts (build order step 2) are parked; "let us talk about all the fractal stuff" is a call.
- **Sparkz exists to get people their first free hat.** "That is how you can start commitment." The free hat is the first rung.
- **Then the paid rungs, before any token.** "Do whatever buying thing you have out there, a token, an NFT, a specific Stripe payment, all get you a different NFT, based on how you want to monetize the brand, before a token." Each Spark picks its own buying path; every path hands the backer a different hat or NFT for that Spark.

**The ladder, per Spark:** free hat (commitment) -> paid hat or NFT per buying path (Stripe, NFT mint, early token) -> token last, only when backing is real. The first build is the free rung: a "Get your first hat" button on /zao, wallet or Farcaster sign-in, a ZAO relayer calls claimHatFor on a claimable ZAO Member hat (MultiClaimsHatter), gas sponsored, hat shown on the member page; Join the team then mints the project hat instead of only writing a row. Needs from Zaal: the claimable Member hat id, and ETH on Optimism in the relayer wallet.

## What I would not do
- No token on any Spark before step 2 is live and shows real backing. Zaal's own rule, and the Sparkz gates.
- No second identity system. Supabase `users`, `allowlist`, `respect_members`, Discord membership: Season 3 already names these as the five meanings of "member" to collapse into the hat. Sparkz should not add a sixth.
- No new repo. Sparkz, zao-fractal-bot and the Hats app are enough; the glue is small code in Sparkz plus edits in the Hats app.

## Open for Zaal (max 5, in DM, one at a time)
1. Mint IMan the Developer and ZAO FRACTALS Manager hats (asked, DM 23562).
2. OK a `hat_id` per Spark and the relayer claim on Join the team.
3. ~~Which Spark's receipts first~~ (moot: fractal off Sparkz). Instead: the claimable ZAO Member hat id and relayer ETH on Optimism.

## Sources
- Doc 2403 (Hats + tree read from the contract), doc 975 (Respect numbers and contracts), doc 1984 (Sparkz audit), doc 1994 (ORDAO Respect).
- ZIP Season 3: https://github.com/bettercallzaal/zao-papers/blob/main/zips/zip-0000-season-3.md
- Fractal timeline: https://github.com/bettercallzaal/zao-fractal-bot/blob/main/docs/history/zao-fractal-timeline.md
- Sparkz PR 311: https://github.com/bettercallzaal/sparkz/pull/311 ; Sparkz CLAUDE.md and README (state of the project, 17 Aug audit)
- ZOR mints pulled 3 Nov 2026 from https://optimism.blockscout.com (contract 0x9885CCeEf7E8371Bf8d6f2413723D25917E7445c)

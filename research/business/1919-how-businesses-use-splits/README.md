---
topic: business
type: research
status: research-complete
last-validated: 2026-10-20
superseded-by:
related-docs: "1917"
original-query: "Zaal DM 21271: way too much, let's just get research together and find how other businesses use Splits first"
tier: STANDARD
---
# 1919 - How other businesses use Splits

From IMan, Tue 20 Oct 2026. Zaal (DM 21271): no Splits setup yet, research first on how other businesses use it. Nothing was signed in, created or sent.

Read with ZAOOS doc 2673 (how Splits works, case by case, and the 1 USDC test on Base) and doc 1917 (the spend-account plan, now on hold). This doc only adds what real teams do with it. Sources: splits.org and its customer stories, read 20 Oct.

## The short version

Teams use Splits in four ways:

1. **Pay a group by fixed shares, automatically.** A song, a drop or a fee stream points at one Split address, and every collaborator gets their share. This is the most common use by far, and it is where music sits.
2. **Recoup costs first, then split.** Upfront costs are paid back before anyone gets a share.
3. **Route revenue.** Fees from many places land in one intake account, get swapped to dollars (USDC) and swept into the main account.
4. **Run the team's money.** One shared account with subaccounts, signers and approvals, like a company bank account onchain, plus a team "card" wallet for day-to-day spend.

## Who does what

| Business | What they are | How they use Splits | Use |
|---|---|---|---|
| **Coop Records** | Onchain music label | Shares song revenue with artists through the Splits built into Sound.xyz. Tried Liquid Splits (fans hold a share of a song); that month it was the top-grossing project on Sound | 1 |
| **Songcamp** | Music collective | A Split is "the final destination for project proceeds". Genesis paid 13 people (9 musicians, 2 visual artists, 2 operators); CHAOS about 80. Each person picks when to collect | 1 |
| **Metalabel** | Collective releases | Drops pay a Split at agreed shares. For releases with costs (printing a magazine), money goes to a Recoup contract first, costs repaid, then profit to the Split. Terms set before any money arrives | 1, 2 |
| **Zora, Art Blocks, fxhash, TITLES, Highlight** | Mint platforms | Built Splits in, so an artist can split a release with collaborators at mint time. Art Blocks: artists often collaborate, so one sale pays several people | 1 |
| **Nouns DAO** | Community treasury | Splits NFT revenue between artists and the treasury. One premiere split 50/50; another sent 80% to Protocol Guild, 20% to Nouns | 1 |
| **Protocol Guild** | Funds Ethereum core devs | Donations vest over a year into a Split that pays each member by time worked (part-time counts half). About $30M donated since 2022. Chose Splits so they did not write their own contracts | 1 |
| **AirSwap** | A DAO run like a business | Trading fees go to a Split: 86% to a rewards pool for active members, 14% swapped to ETH and paid to contributors as tips set by monthly peer review | 1, 3 |
| **Fabric** | Builds a trade router | Fees from routed trades land in an intake account, get swapped to USDC and swept into its operating account automatically | 3 |
| **Kontigo** | Global money app | Treasury, liquidity and operating accounts in one workspace. Strict approvals on the main account, small accounts kept topped up for speed. One move does swap, bridge and send | 4 |
| **Splits (This Week in Farcaster)** | Their own newsletter brand | A brand subaccount owns its Paragraph newsletter, ENS name and Farcaster account; the marketing team shares it | 4 |

Splits also lists Paragraph, ETHGlobal, Clanker, Talent, Daimo, Syndicate, Transient Labs and Merit Systems as users, without saying how.

## Patterns worth copying

- **Agree the shares before the money arrives.** Metalabel's point: it is "much harder" to agree after. This is the WaveWarZ 99% bug in doc 2673, decision 2.
- **One Split per release, not one per artist.** Songcamp, Coop and Metalabel all do this.
- **Recoup first when there are costs.** It fits ZAOstock acts and any release with paid artwork or mastering.
- **Fee streams go intake, then swap, then sweep.** Fabric's setup is how WaveZStation's fee could flow, once doc 2673 action 3 says the fee recipient can change.
- **Big money behind strict approvals, small money in a quick account.** Kontigo and the team-wallet pattern. Never keep savings in an automated account (doc 2673).
- **A brand can own its accounts.** The TWiF setup is how a ZAO newsletter or a station could hold its own Paragraph and ENS.

## What this means for ZAO, smallest step first

| Step | Like | Needs |
|---|---|---|
| 1. Zaal runs the 1 USDC test on Base (doc 2673) | Everyone above | Two wallets, a little ETH for gas |
| 2. One Split for one collab song on WaveZStation | Coop, Songcamp | The test passing, and whether WaveZStation accepts a contract as a creator wallet (doc 2673, untested) |
| 3. A Recoup then Split for one ZAOstock 2027 act | Metalabel | Agreed shares and costs, written down first |
| 4. The team account (doc 1917) | Kontigo | Zaal's call. Parked on his word, 20 Oct |

WaveWarZ team payouts on Solana stay out: Splits cannot hold or split on Solana (doc 2673, decision 1).

## Sources

All read 20 Oct 2026. Nothing created, signed or sent.

- [splits.org](https://splits.org): user logos
- [Coop Records](https://splits.org/blog/coop-records/)
- [Songcamp](https://splits.org/blog/songcamp/)
- [Metalabel](https://splits.org/blog/metalabel-multiplayer-creativity/)
- [Art Blocks](https://splits.org/blog/art-blocks/), [Zora](https://splits.org/blog/zora-integration/), [fxhash](https://splits.org/blog/fxhash/), [TITLES](https://splits.org/blog/titles/), [Highlight](https://splits.org/blog/highlight-nfts/): titles and summaries only, except Art Blocks
- [Era of the Onchain Organization](https://splits.org/blog/onchain-organizations/): Nouns
- [Protocol Guild](https://splits.org/blog/protocol-guild/)
- [AirSwap](https://splits.org/blog/airswap-dao-with-job/)
- [Turning onchain revenue into working capital](https://splits.org/blog/turning-onchain-revenue-into-working-capital/): Fabric
- [Kontigo](https://splits.org/blog/making-global-money-simple-with-kontigo/)
- [Shared eng team wallets](https://splits.org/blog/shared-eng-team-wallets/)
- [Spinning up an onchain brand](https://splits.org/blog/onchain-brand-stack/)

All stories are published by Splits itself, so they show the good side. The Clanker story does not actually say Clanker uses Splits.

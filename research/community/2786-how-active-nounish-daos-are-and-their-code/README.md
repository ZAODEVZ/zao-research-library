---
topic: community
type: market-research
status: research-complete
last-validated: 2026-12-13
superseded-by:
related-docs: 2785, 1985, 2481
original-query: "Zaal, 13 Dec 2026: 'Deep dive how active the most active nouns communities are and what they do, see if we can find yellow nouns code anywhere or gnars'"
tier: STANDARD
---

# 2786 - How active the Nounish DAOs on Base are, what they do, and where their code is

> **Read 13 Dec 2026, about 14:30 UTC.** Auction and treasury state from each DAO's own contracts on Base (Nouns Builder manager `0x3ac0E64Fe2931f8e082C6Bb29283540DE9b5371C` gives each DAO's auction and treasury). Bids and sales from the auction contracts' `AuctionBid` and `AuctionSettled` events over the last 30 days (base-rpc.publicnode.com). Code from GitHub.
> **Short answer:** on Base, the daily auction has gone quiet for everyone. Collective Nouns sold nothing in 30 days, Gnars' auction has sat ended since 5 Nov, and ours since 31 Oct. The life in these communities is now off the auction: bounties, rounds, Zora coins and video. Both codebases are public.

## Auction activity, last 30 days

| DAO | Auction now | Bids (30d) | Sold (30d) | Treasury |
|---|---|---|---|---|
| **ZOUNZ** (ours) | #18 ended 31 Oct 2026 with no bid, **never settled**, so no new auction since | 0 | 0 | 0 ETH |
| Collective Nouns (Yellow) | #1023 live, ends 13 Dec 15:31 UTC, no bid yet; reserve 0.0069 ETH, 24h auctions | 0 | 0 of 2 settled | 17.44 ETH |
| Gnars | #7088 ended 5 Nov 2026, never settled; reserve 0.01 ETH, 4h20m auctions | 0 | 0 | 6.86 ETH |

Nouns DAO and Lil Nouns on Ethereum were also checked, but most of the public RPC's log reads failed, so no numbers are given for them here.

**What this means for ZOUNZ:** our auctions are not broken, they are stopped. An ended auction only rolls to the next token when someone calls `settleCurrentAndCreateNewAuction()` on the auction contract (`0xB2D43035c1D8B84bC816a5044335340dbf214BfB`). Anyone can send it from their own wallet; it costs only Base gas. Once the new traits are in, that one call restarts daily auctions.

## What they do instead of (or beside) the auction

**Gnars** (action sports, gnars.com). Their site, per its README, runs:
- Community bounties through **poidh**, the same tool Zaal wants to use for ZOUNZ traits.
- Rounds with NFT-weighted voting, Zora creator coins and "droposals" (drops passed by proposal).
- Gnars TV, a Farcaster video feed; propdates (proposal updates attested on EAS); a USDC storefront; a Farcaster mini app.

**Collective Nouns** (Yellow Collective, artists and creatives in Nouns and the Superchain). Their site runs:
- Content coining: members coin posts on Zora, every coin paired with one fixed Base coin, and a gallery indexes every coin paired to it.
- Art rounds; winning traits are added by proposal ([doc 1985](../1985-yellow-collective-nouns-cost-contests/README.md)). Their repo keeps the trait art in versioned folders (heads, heads-v2 to v5, accessories-v2), so they add traits in batches over time.

## Where the code is

| Repo | What it is | Licence | Last push | Use for us |
|---|---|---|---|---|
| [Yellow-Collective/yellow-collective](https://github.com/Yellow-Collective/yellow-collective) | Their full auction site (Next.js), plus `traits/` | GPL-3.0 | 10 Dec 2026, 7 commits in 30 days | Can fork, but anything built on it must also be GPL-3.0 |
| [neokry/noun-site](https://github.com/neokry/noun-site) | The template Yellow started from | (check before use) | | The clean starting point for a ZOUNZ auction site |
| [gnars-dao/gnars.com](https://github.com/gnars-dao/gnars.com) | Gnars' site: auctions, governance, poidh bounties, rounds, TV, store | **none stated** | 4 Dec 2026, 12 commits in 30 days | Read and learn only; no licence means no copying |
| [gnars-dao/gnartwork](https://github.com/gnars-dao/gnartwork) | Gnars, Gnars OG and Gnars HD trait art | CC0 | | Free to reuse, same as Nouns art |
| [gnars-dao/gnars-docs](https://github.com/gnars-dao/gnars-docs) | Ecosystem docs | none | 7 Dec 2026 | Read for how they run bounties and rounds |

No repo was cloned or installed; all of this was read through the GitHub API, per the security gate.

## For ZOUNZ

1. **Restart the auction once the traits land.** One settle call; nothing else is broken.
2. **Don't count on the auction alone for activity.** The two most alive Base communities run bounties, rounds and Zora coins around it. ZOUNZ already has the pieces: poidh for traits, Sparkz for coins.
3. **If we want our own ZOUNZ auction page,** start from the noun-site template rather than Yellow's GPL site, unless we are fine publishing ours as GPL too.

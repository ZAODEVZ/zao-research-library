---
doc: 2780
title: Sparkz colabs, the next SDKs and tools to plug in
date: 2026-12-10
source: Zaal in DM, 10 Dec 2026 16:08 to 16:14Z, "we should add nouns functionality as nft auctions as options for sparkz", "We should research more sdks and tools we want to use"
tags: [sparkz, colabs, sdk, nouns, splits, eas, drips, hats]
related-docs: 2481, 1140, 2413, 1307, 863, 1765, 525, 2778
---

# 2780: Sparkz colabs, what to plug in next

> **One line:** Sparkz's /colabs page has 3 today: poidh, Empire Builder and Audius. Add these, in this order: **Nouns Builder auctions** (Zaal's ask), **0xSplits** for collab money, **EAS attestations** as the contribution record, and **Drips** for funding open-source Hearths. Each one is open: no deal, no key held by us, and the person signs with their own wallet.

## The test every colab passes

From Sparkz's own rules (CLAUDE.md):
1. Does it help someone earn, take part, or distribute?
2. Can we measure it?
3. Does it add to the Hearth's record?
4. Can a real ZAO project test it within 30 days?

Plus two ZAO rules:
- **Users sign with their own wallet.** We never hold a key.
- **Permissionless.** We can build it today without anyone's sign-off.

## The shortlist

| # | Tool | What it gives a Hearth | Our past research | Verdict |
|---|---|---|---|---|
| 1 | **Nouns Builder** | A Hearth can run an NFT auction (one a day, or a set run), with the money going to its treasury and holders voting | 2481, 078 | **Build first, on testnet.** Doc 2481: test one DAO on testnet.nouns.build, go to mainnet after the hat ladder. Builder DAO takes 2.5% of each auction |
| 2 | **0xSplits** | A collab song or bounty pays every contributor their share automatically | 1140 (Sparkz music collab splits), 1917, 1919 | **Build.** Fits "every helper gets credit" with real money. One split per Spark |
| 3 | **EAS (attestations)** | The contribution record on chain: "X did Y for this Hearth, approved by Z" | 2413 (EAS with ZAO hats) | **Build after splits.** This is Sparkz's planned PR-record feature, made portable |
| 4 | **Drips** | Funding for open-source Hearths: drip lists, streams, splitting to dependencies. TypeScript SDK (viem or ethers) | none yet | **Research next.** Matches Sparkz's open-source target. Drips runs funding rounds through 2026 |
| 5 | **Hats Protocol** | Already in: per-Hearth hats, free on Optimism | 1307, 075 | Live. Extend: hat-gated bounties (Zaal, 9 Dec) |
| 6 | **Unlock Protocol** | Memberships and tickets for a Hearth's shows | 863, 2066 | Later, when a Hearth sells tickets |
| 7 | **Coinflow** | Card checkout, so fans without crypto can back a Hearth | 125, 1765 | Later. It's a payment partner (needs onboarding), so not permissionless |
| 8 | **Guild.xyz** | Role gating in Discord and Telegram from Hearth hats and holdings | 525 | Later, after hats |
| 9 | **Nostr / Wavlake** | Zaps per song for a music Hearth | 2778 | Watch. Steps 1 to 3 of doc 2778 first |

**Not checked yet:** Hypercerts (impact certificates). Its fit is strong for contribution credit, but I found no current 2026 SDK status. Check it before listing.

## Build order (one PR each, one at a time)

1. **Nouns auction Spark (testnet).**
   - The "Run an auction" Spark links a Nouns Builder DAO on testnet.
   - The Hearth shows the live auction and the treasury.
   - Test with one ZAO project's art, for example ZAO Festivals, as doc 2481 suggests.
2. **Splits on a collab Spark.** A Spark can name the split, the Hearth shows who gets what, and payouts happen on chain.
3. **EAS records.** An approved bounty or merged PR writes one attestation that a Hearth admin signs. It shows in the Hearth's record.
4. **Drips research doc**, then a "Fund this repo" option on open-source Hearths.

## How we measure it

- **Auctions:** bids and ETH raised per auction.
- **Splits:** collabs paid out through a split.
- **EAS:** records written per Hearth per month.
- **Drips:** funds dripped to open-source Hearths.

## Sources

- Sparkz /colabs page (src/app/colabs/page.tsx, main, 10 Dec 2026)
- Drips SDK overview: https://docs.drips.network/advanced/drips-sdk/overview
- Drips Q1 2026 roundup: https://www.drips.network/blog/posts/q1-2026-roundup
- Our docs 2481, 1140, 1917, 1919, 2413, 1307, 863, 2066, 1765, 525, 2778

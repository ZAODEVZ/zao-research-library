---
topic: technology
type: research
status: research-complete
last-validated: 2026-11-11
related-docs: 2462, 2457
original-query: "I want another option just in case of emergency for sparkz and other tool instead of getting forced to go only one path ... see what from clanker sdk we can take out opensource and build in house" (Zaal, ZAO DEVZ, 11 Nov 2026)
tier: STANDARD
---

# 2463 - A backup token launcher for Sparkz, and what of Clanker we can own

> **One line:** Clanker's SDK and its v4 contracts are both MIT licensed, so we may copy, change and run them ourselves. The cheap backup is not a fork: it is a small "launcher" layer in Sparkz with Clanker as rail one and a second rail behind it. Doppler is the strongest second rail (it sits under Zora and Bankr launches and has an MIT SDK); Flaunch is the most open one (SDK and contracts both MIT). A full in-house factory is possible but needs an audit, so it is the last step, not the first.

Read on 11 Nov 2026 from the repos, the projects' docs and news reports. Source numbers like [S2] point to the list at the end. Nothing was built and no token was launched.

## Why a backup is worth having

- Clanker has changed hands three times in about a year: bought by Farcaster in October 2025, moved to Neynar in January 2026, and reported this month as run by Mask Network's team with a new chief executive. The November change comes from secondary reports only. [S1]
- The factory contract has an owner. The owner can switch off new launches (`setDeprecated`), and choose which hooks, lockers and extensions are allowed. [S2] Tokens already launched keep trading, because their liquidity is locked. So the risk is to the next launch, not to past ones.
- The partner API needs a key that Clanker gives out. [S3] Calling the contracts through the SDK does not.

## What is open in Clanker

| Piece | Licence | What it is | Can we take it |
|---|---|---|---|
| `clanker-sdk` 5.1.0 | MIT (package.json) | TypeScript that builds the launch transaction for the user's own wallet to sign | Yes. Already fits our rule that users never hand us a key |
| `v4-contracts` | MIT (file headers) | The factory, token, fee locker, liquidity lockers, Uniswap v4 hooks, airdrop, vault and anti-sniper modules. Audited by Macro (twice) and Cantina | Yes, the code. Not the deployed addresses, which stay under their owner |
| The bot, website, API and indexer | Not public | The "tag @clanker" agent and clanker.world | No |

Neither repo has a LICENSE file at the top; the licence is stated in the package file and in each contract's header. Worth one line to their team to confirm before a fork. [S2]

The newest Clanker launches (v5) replace the pool fee with a buy and sell tax of 1 to 10 percent set by the creator; Clanker takes the larger of 10 percent of the tax or 0.5 percent of the trade, capped at 1 percent of the trade. [S3] The public contracts repo was last updated in November 2025, so the v5 contracts may not be public yet. This was not confirmed.

## The options

| Rail | Open? | Fees to the protocol | Fit for Sparkz |
|---|---|---|---|
| **Clanker** (today) | SDK and v4 contracts MIT | See above | Works now. Best known on Farcaster |
| **Doppler** | SDK MIT. Core contracts under the Business Source License, so they can be used but not forked for a rival product | 5 percent of trading fees on Base; the app that integrates sets where the rest goes | Strongest backup. Reported to sit under most Base launches through Zora and Bankr. [S4][S5] |
| **Flaunch** | SDK MIT, contracts MIT | Reported as none today, with a possible switch of up to 10 percent by token-holder vote. Sources disagree, so check before relying on it | Most open. Has a ready "revenue manager" so a platform like Sparkz takes its own cut, and a fixed-price first 30 minutes to blunt snipers. [S6] |
| **Zora coins** | Protocol repo MIT | Creator gets a share of each trade | Good where the thing being backed is a post or a piece of content, less so for a project token. Runs on Doppler underneath. [S4][S7] |
| **Our own factory** | Fork of Clanker v4 or Flaunch | None, we set them | Full control. Needs deploying the hooks and lockers, an indexer, and an audit of any change we make. Weeks of work and real audit cost |

## What to build in house, in order

1. **A launcher layer in Sparkz.** One small interface: `prepareLaunch(project, settings)` returns a transaction for the project owner's wallet to sign. Clanker is the first rail behind it. No page or database row names Clanker directly; they store `rail` and the token address. This is the whole "not forced down one path" fix, and it is days, not weeks.
2. **A second rail behind the same interface.** Doppler or Flaunch, tested on Base Sepolia with a throwaway token. If Clanker is switched off or changes its terms, new launches move to the second rail by changing one setting.
3. **Our own copy of what we read from Clanker.** Keep the contract addresses and ABIs in our repo and read fees and rewards straight from the chain, so nothing in Sparkz depends on clanker.world or their API being up.
4. **Only if 1 to 3 are not enough: our own factory.** Fork the MIT contracts, change nothing in the first version so the existing audits still describe the code, and deploy under a ZAO Safe as owner.

Steps 1 to 3 need no money and no one's permission. Step 4 is a decision for Zaal.

## Risks

- **A fork without an audit is a new, unaudited launcher.** The existing audits cover Clanker's code as deployed, not our changes.
- **Doppler's core cannot be forked** for a competing product under its licence. Using it through the SDK is fine.
- **Fee numbers move.** Every fee in this doc is from docs or reports read today; check the contract before a real launch.
- **The token is still last.** None of this changes the Sparkz order: page, free hat, paid hat or NFT, then a token.

## Open questions

1. Which second rail to test first: Doppler (most used) or Flaunch (most open)?
2. Should the Empire plan on desk #170 wait for the launcher layer, or go ahead on Clanker as it is?
3. Is an owned factory a goal for 2027, or only a fallback?

## Sources

- [S1] The Defiant, Farcaster acquires Clanker: https://thedefiant.io/news/nfts-and-web3/farcaster-acquires-clanker-tokenbot ; The Block, Neynar acquires Farcaster, 21 Jan 2026: https://www.theblock.co/news/deals/2026-01-21-haun-backed-neynar-acquires-farcaster-after-founders-pivot-to-wallet-app-386549 ; The Defiant, Neynar seeks a new owner: https://thedefiant.io/news/nfts-and-web3/neynar-seeks-new-owner-farcaster-clanker ; Phemex, What is Clanker (November 2026 change, secondary): https://phemex.com/academy/What-Is-Clanker
- [S2] clanker-devco/v4-contracts (src/Clanker.sol, audits folder) and clanker-devco/clanker-sdk (package.json), read 11 Nov 2026: https://github.com/clanker-devco/v4-contracts , https://github.com/clanker-devco/clanker-sdk
- [S3] Clanker docs, token deployments: https://clanker.gitbook.io/clanker-documentation/general/token-deployments
- [S4] The Block, Doppler expands to Solana, 5 Mar 2026: https://www.theblock.co/news/defi/2026-03-05-doppler-token-platform-powering-majority-base-launches-expands-solana-392440
- [S5] Doppler docs, fees and economics: https://docs.doppler.lol/how-it-works/fees-and-economics ; whetstoneresearch/doppler (LICENSE) and whetstoneresearch/doppler-sdk: https://github.com/whetstoneresearch/doppler-sdk
- [S6] flayerlabs/flaunch-sdk and flayerlabs/flaunchgg-contracts: https://github.com/flayerlabs/flaunch-sdk ; DefiLlama, Flaunch: https://defillama.com/protocol/flaunch
- [S7] ourzora/zora-protocol: https://github.com/ourzora/zora-protocol ; Base docs, launch tokens: https://docs.base.org/cookbook/launch-tokens

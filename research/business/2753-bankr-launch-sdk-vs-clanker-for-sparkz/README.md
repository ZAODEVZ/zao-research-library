---
topic: business
type: decision
status: research-complete
last-validated: 2026-12-01
superseded-by:
related-docs: "2752, 2754"
original-query: "Zaal 2026-12-01 (#28332, and the 1 Dec coworking call): deep research Bankr and see pros and cons vs Clanker. Goal: offer more than one launch SDK in Sparkz, next to Empire Builder."
tier: STANDARD
---

# 2753 - Bankr Launch SDK vs Clanker for Sparkz

> **Goal:** Can Sparkz offer "launch with Bankr" next to the current Empire Builder / Clanker path, and what does each side give us? Read-only: docs and README read, no code installed or run.

## Verdict (3 lines)

1. **Yes, add Bankr as a second launch option, as a test pad first.** The Bankr Launch SDK (`@bankr/launch-sdk`, out 30 Nov 2026) runs fully in the browser with the user's own wallet and no server key, which fits our never-private-keys rule.
2. **Sparkz becomes a launchpad owner and earns on every coin launched through it** (our "payee" share). With Clanker today the creator reward goes to the creator and Clanker keeps its cut. Sparkz has no launchpad-level revenue line there.
3. **Keep Clanker / Empire Builder as the default.** Bankr's SDK is a day old (repo: 5 commits). Its fee split is fixed per coin at launch, so a bad pad config can't be fixed later. Test on a fork, then on one ZAO coin, before showing it to users.

## Side by side

| | Bankr Launch SDK | Clanker (what Sparkz uses via Empire Builder) |
|---|---|---|
| Contracts | Bankr's own Uniswap v4 hook suite | Clanker v4/v5 on Uniswap v4 (Farcaster-owned since Oct 2025) |
| Who signs | User's own wallet in the browser. Server signer only if we want to gate launches | User wallet / Empire Builder API flow |
| Cost to us | One-time 0.01 ETH bond to register a launchpad on Base (non-refundable) + gas | None at the launchpad level |
| Cost per launch | Gas only, no launch fee | Gas |
| Protocol cut | 10% of every trading fee, minimum 0.025% of the trade. Half goes to the coin's holders. Cannot be turned off | 20% of the creator LP fee (DefiLlama) |
| Our revenue | Up to 4 "payees" on our launchpad take a share of every coin launched on it | No launchpad share |
| Trading fee range | 0.05% to 10% per launch (new pad default 0.05%), with an opening fee that decays (snipe protection) | Static fee 0 to 10% (SDK default 1%) |
| Built-in extras | Creator vesting (default 15%, 30-day cliff, 1 year), wallet cap 2% for 24 h, holder rewards, auto-LP, buyback, dev buy up to 2%, scheduled start up to 7 days | Creator rewards, vaulting, dev buy (via Clanker / Empire Builder) |
| Chains | Base, Ethereum, Arbitrum, BNB, Robinhood Chain, Arc | Base, Arbitrum, Monad and other EVMs |
| Maturity | New: SDK out 30 Nov 2026, repo 5 commits | Mature: 200k+ tokens, ~$27M protocol revenue |
| Index / discovery | Bankr's index and terminal. Ethereum and BNB launches are hidden there | Clanker.world, Farcaster-native discovery |

## Pros of Bankr for Sparkz

- **Revenue for the ZAO:** our launchpad payee share is paid on every trade of every coin launched through Sparkz.
- **No keys held by us:** the open-pad flow needs no server. `client.launch(...)` asks the user's wallet to send it.
- **More launch controls** than our current flow: decaying opening fee, wallet cap, vesting, holder rewards, buyback.
- **Bankr's audience:** launches show in the Bankr terminal and index, which is a second discovery channel next to Clanker.

## Cons and risks

- **Young code.** A day-old public repo. Bugs here cost real ETH, so test on a fork first (the SDK has a `fork` option).
- **Locked terms.** Fee, split, vesting and wallet cap are fixed per coin forever. A wrong default hits every coin launched before we notice.
- **Small share for us by default.** In Bankr's own worked example (1% fee, one 20% payee) the payee earns 0.18% of a trade. We need to set our pad's fee and payee share on purpose.
- **Bankr dependence.** Their cut can't be changed, their API runs the index (and can lag), and a "takeover" switch (off by default, keep it off) would let a Bankr authority move fees from abandoned coins.
- **Two stacks to support.** Each launch option is another set of contracts, errors and docs to keep current in Sparkz.

## Next steps (proposed)

1. Register a test launchpad on a Base fork, launch one coin end to end from the browser, read back the fee split.
2. Decide our pad settings with Zaal: trading fee, our payee share, vesting default, wallet cap. One decision message, not a list.
3. Pay the 0.01 ETH bond only after step 2 (IMan's wallet or the ZAO Safe, signed by its owner).
4. Add "Launch with Bankr" as a second option in the Sparkz launch flow, Clanker / Empire Builder stays default.

## Sources

- [BankrBot/launch-sdk on GitHub](https://github.com/BankrBot/launch-sdk)
- [Bankr Launch SDK docs: overview](https://docs.bankr.bot/token-launching/launch-sdk/overview), [fees](https://docs.bankr.bot/token-launching/launch-sdk/fees), [launch from your app](https://docs.bankr.bot/token-launching/launch-sdk/launch-from-your-app), [configuration](https://docs.bankr.bot/token-launching/launch-sdk/configuration)
- [Coinlaw: Bankr opens its launch infrastructure to developers](https://coinlaw.io/bankr-launch-sdk-token-launchpad-developers/)
- [Clanker on DefiLlama](https://defillama.com/protocol/clanker)
- [Clanker CLI docs](https://clanker.gitbook.io/documentation/sdk/clanker-cli)
- [The Block: Clanker revenue](https://www.theblock.co/post/349549)

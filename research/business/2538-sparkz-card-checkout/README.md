---
topic: business
type: build-scope
status: research-complete
last-validated: 2026-11-21
related-docs: 2536
original-query: "ZAO DEVZ 2544-2554, 21 Nov: fan pays card or crypto, gives just an email, NFT lands in an email wallet through Reown on Sparkz. Zaal: do it for ZAO newsletter, make it a spark."
tier: STANDARD
---

# 2538 - Sparkz card checkout: collect a Spark with a card and an email

> **Goal:** a fan with no wallet pays by card, types an email, and the collectable lands in a wallet they own. First test: the collect Spark on the ZAO Newsletter Hearth (trysparkz.com/c/zao-newsletter).

From IMan, Sat 21 Nov 2026. Read from the Sparkz main branch (be2d955), Reown and Crossmint docs, and Coinbase Onramp's FAQ on 21 Nov.

## Where Sparkz is today

| Piece | State on main |
|---|---|
| Wallet | Reown AppKit + wagmi, Base and Optimism, used by the Empire launcher only (`src/lib/wallet/config.ts`). Email login and onramp are not switched on. |
| Collect record | `hearth_backers` table already has kind `collectable`, plus `provider`, `chain`, `provider_ref`. The backing-provider seam takes a new rail as one file, no migration. |
| Mint contract | None. Sparkz has no NFT contract and no mint call. |
| Card payments | None. |

## Key decisions

| # | Decision | Why |
|---|---|---|
| 1 | **Use Reown email wallets plus the AppKit onramp. Do not use a custodial checkout as the default.** | The fan owns the wallet and signs the mint, so Sparkz holds no keys and runs no relayer (Zaal's 4 Nov rule). Reown is already in the app and its project is free. |
| 2 | **Mint through an existing protocol, Zora 1155 on Base, not a new Sparkz contract.** | No contract to write, audit or own. The Hearth owner creates the token from their own wallet, and fans mint it publicly. |
| 3 | **The fan pays the onramp fee.** | Card onramps charge the buyer. Coinbase lists 2.5% on cards. Sparkz pays nothing per sale. |
| 4 | **Keep Crossmint as the fallback, only if the two-step flow loses fans.** | Crossmint does card to NFT to email in one step and takes chargebacks, but it is a paid vendor with a per-sale fee it does not publish, and the wallet is theirs, not Reown's. |
| 5 | **Test on one Spark first: the ZAO Newsletter collect.** | The Spark is saved and waiting. One price, one Hearth, easy to check end to end. |

## The fan's flow (decision 1 + 2)

1. Tap **Collect** on the Spark.
2. Reown opens: type an email, enter the code. A wallet is made for that email.
3. If the wallet has too little ETH on Base, the onramp opens: pay by card or Apple Pay.
4. Confirm the mint. The collectable lands in the email wallet.
5. Sparkz writes a `hearth_backers` row: kind `collectable`, provider `zora`, chain `base`, provider_ref = transaction hash. It shows in the Hearth activity as "collected".

## Build list (Sparkz)

| # | Task | Size |
|---|---|---|
| 1 | Turn on `email` and `onramp` in the AppKit `features`, share the provider beyond `/admin/empire`. | Small |
| 2 | Collect button on a Spark: connect, check balance, open onramp if short, send the Zora mint. | Medium |
| 3 | `zora` backing provider: verify the transaction on Base, then write the row. Server checks the chain, never trusts the client. | Small |
| 4 | Spark form: Hearth owner pastes the Zora token (contract + token id) and price. | Small |
| 5 | Tests, then one live collect on the Newsletter Spark with a real card. | Small |

## Open before the test

- Which onramp providers Reown shows in Zambia and the US today. Coinbase ends its guest card checkout on 30 June 2026, so a card buy without a Coinbase account goes through Reown's other providers. Check this in the live modal before telling fans.
- Price of the Newsletter collect, and whether it is free (gas only) for the first test.
- Who creates the Zora token for the Newsletter Hearth: the Hearth owner's wallet.

## Sources

- Sparkz main: `src/lib/wallet/config.ts`, `src/lib/adapters/backing-provider/`, `src/lib/supabase/types.ts`
- Reown onramp: https://docs.reown.com/appkit/features/onramp
- Reown payments: https://docs.reown.com/appkit/payments/overview
- Coinbase Onramp FAQ (fees, guest checkout end): https://docs.cdp.coinbase.com/onramp/additional-resources/faq
- Crossmint checkout: https://docs.crossmint.com/payments/introduction
- Crossmint fees: https://help.crossmint.com/articles/9841194361-how-much-does-crossmint-cost-to-use

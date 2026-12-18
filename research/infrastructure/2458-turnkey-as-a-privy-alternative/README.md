---
topic: infrastructure
type: research
status: research-complete
last-validated: 2026-11-10
related-docs: 2455
original-query: "Research turnkey as a privy alternative" + "Make a turnkey repo please" (Zaal, 10 Nov 2026)
tier: STANDARD
---

# 2458 - Turnkey as a Privy alternative

> **One line:** Turnkey can replace what we use Privy for today (three agent wallets in ZAOOS that sign on Base under spending rules), and the swap is one file. At our size Privy costs nothing and Turnkey costs a few dollars a month, so money is not the reason to move. The reasons would be: not depending on a Stripe-owned product, pay per signature and not per user if we ever give members wallets, and keys we can export.

Read on 10 Nov 2026 from both pricing pages, Turnkey's docs and the ZAOOS code. Source numbers like [S2] point to the list at the end. Nothing was signed up for and no code was run: a Turnkey account is needed first.

## Summary

1. **What we use Privy for.** Only one thing. ZAOOS has `@privy-io/node` and one file, `src/lib/agents/wallet.ts`, that lets three agents (VAULT, BANKER, DEALER) send transactions on Base from wallets Privy holds in a secure enclave, with rules checked before each signature. We do not use Privy for member login: that is Farcaster sign-in and RainbowKit. [S1]
2. **Turnkey does the same job.** Keys are made and used inside secure enclaves, rules ("policies") are checked before signing, and a server signs through an API key. It plugs into viem, which ZAOOS already uses. [S3, S4, S5]
3. **Price at our size: Privy is free, Turnkey is a few dollars.** See the table below.
4. **Price if members get wallets: Turnkey can be cheaper.** Privy charges by active users and jumps to USD 299 a month at 500 users. Turnkey charges by signature, so users who sign rarely cost little.
5. **Turnkey fits the "never hold a user's key" rule.** Each user gets their own walled-off space unlocked by their passkey; the parent account cannot change what is inside it. Keys can be exported by their owner. [S5, S6]

## Prices

| | Privy [S2] | Turnkey [S3] |
|---|---|---|
| Free plan | 0 to 499 monthly active users, 50,000 signatures a month | 25 signatures a month, up to 1,000 wallets |
| First paid step | USD 299 a month (500 to 2,499 users) | USD 0.10 per signature, no monthly fee |
| Next step | USD 499 a month (2,500 to 9,999 users) | USD 99 a month, then USD 0.05 per signature, up to 2,000 wallets |
| Large | Custom, from USD 0.001 per signature | Custom, from USD 0.0015 per signature, unlimited wallets |
| Rules (policies) | Included | 5 per account on the two small plans, 250 on the large one |
| Sending the transaction for us | Included | Optional: USD 0.20 each (0.10 on the USD 99 plan). Free if we send through our own RPC |
| Paying gas for users | Not read | Up to USD 10 a month on the free plan, 25 on the USD 99 plan |

Two worked cases:

- **Today: three agents, about one trade a day each, 90 signatures a month.** Privy: USD 0. Turnkey: 65 paid signatures at USD 0.10 = USD 6.50 a month.
- **Later: 600 members with a wallet, two signatures a month each, 1,200 signatures.** Privy: USD 299 a month. Turnkey: about USD 118 on pay-as-you-go, or USD 99 plus about USD 59 on the Pro plan. Pay-as-you-go is cheaper until about 2,000 signatures a month.

One thing the Privy page does not say: whether signatures from server or agent wallets (our case) count against the free plan the same way as user wallets. Their definitions only mention embedded wallets. [S2]

## How they differ

| | Privy | Turnkey |
|---|---|---|
| Built for | Login plus a wallet inside an app, front end first | Signing and rules, back end first |
| Owner | Bought by Stripe in June 2025 (reported by other vendors, not confirmed on Stripe's site today) [S7] | Independent company |
| Login screens | Ready-made, many options | Passkey, email, OAuth; fewer ready-made screens |
| Rules before signing | Yes | Yes, written as allow or deny conditions, for example "only send to this address". Everything is denied unless a rule allows it [S4] |
| Who can reach the keys | Enclave, key split into shares | Enclave; Turnkey states no single engineer can reach an enclave or rebuild its secrets [S6] |
| Export keys | Not read | Yes, as an encrypted bundle the owner opens locally [S5] |

## What moving would take

1. IMan or Zaal opens a Turnkey account and makes one API key. (Sign-up, so not done here.)
2. Create three wallets, one per agent, and up to five policies: Base only, allowed contracts, a spending cap.
3. Rewrite `src/lib/agents/wallet.ts` to use `@turnkey/sdk-server` and `@turnkey/viem`. The rest of the agent code calls `executeSwap` and does not change.
4. Move funds from the three Privy wallets to the three Turnkey wallets.
5. Swap the env vars (`PRIVY_APP_ID`, `PRIVY_APP_SECRET`, three wallet ids) for Turnkey's (organisation id, API key pair, three addresses).

Limit to know: 5 policies per account on the small plans. Three agents with separate caps and allow-lists may need the rules merged to fit.

## Recommendation

Do not move the agents now: Privy is free for us and works. Do run a small test, which is what the repo is for: one Turnkey wallet, one policy, one signed transaction on Base Sepolia. If that works, Turnkey becomes the first choice when members need wallets (Sparkz, tipz), because the cost follows use and each member's key stays theirs.

The test repo (script and steps) is drafted and not yet on GitHub as of this doc.

## Open questions

1. Is the worry about Privy price, Stripe owning it, or something that broke? The answer changes how fast to move.
2. Who opens the Turnkey account, and on which email?
3. Is this for the agents only, or for member wallets too?

## Sources

- [S1] ZAOOS `package.json` and `src/lib/agents/wallet.ts`, read 10 Nov 2026: https://github.com/bettercallzaal/ZAOOS
- [S2] Privy pricing, read 10 Nov 2026: https://privy.io/pricing
- [S3] Turnkey pricing, read 10 Nov 2026: https://www.turnkey.com/pricing
- [S4] Turnkey docs, policies overview: https://docs.turnkey.com/concepts/policies/overview
- [S5] Turnkey docs, server SDK, sub-organisations and key export (via search summary of docs.turnkey.com/sdks/javascript-server and docs.turnkey.com/embedded-wallets/code-examples/export)
- [S6] Turnkey docs, security approach: https://docs.turnkey.com/security/our-approach
- [S7] Turnkey's own comparison page (marketing, treat with care): https://www.turnkey.com/vs/privy

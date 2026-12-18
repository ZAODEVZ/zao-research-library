---
topic: infrastructure
type: research
status: research-complete
last-validated: 2026-11-11
related-docs: 2465, 2464, 2458
original-query: "I like safe does it give us fiat payments?" then "Research" and "I have stripe integration" (Zaal, 11 Nov 2026)
tier: STANDARD
---

# 2466 - Safe and fiat: how card and bank money gets in and out

> **One line:** A Safe is only a wallet, so it does not take card payments by itself. With the Stripe account we already have there are two clean routes: keep taking cards the normal way and move money to the Safe when we choose, or let a buyer pay by card and have USDC delivered straight to the Safe through Stripe's onramp. The onramp needs an application, works for buyers in the US and EU only, and its docs do not list Base.

Read on 11 Nov 2026 from Stripe's docs, Safe's docs and blog, and news reports. Source numbers like [S2] point to the list at the end. Nothing was applied for, switched on or tested.

## What a Safe does and does not do

- It holds funds and only moves them when enough signers approve. That is all.
- It has no checkout, no card form and no bank account number of its own.
- Fiat reaches it through a service that turns dollars into a stablecoin and sends that to the Safe's address. A Safe's address works like any other wallet address for receiving.

## The routes

| Route | How it works | Who can use it | Lands in the Safe as | Notes |
|---|---|---|---|---|
| **1. Normal Stripe, then move it** | Customer pays by card as today. Money sits in the Stripe balance in dollars. We pay out to the bank, or send a stablecoin payout to the Safe | Any customer Stripe supports | USDC, when we send it | Nothing new to build for the customer. Stablecoin payouts to wallets were reported as opened to US businesses on 4 Nov 2026, with Base on the list. That report is third-party; not confirmed on Stripe's own page [S3] |
| **2. Stripe onramp, straight to the Safe** | Buyer pays by card inside our page. Stripe sells them USDC and delivers it to the address we set, which can be the Safe. We can lock that address [S1] | Buyers in the US (not Hawaii) and the EU only. Buyer gives name, address, date of birth and, in the US, a social security number [S1] | USDC | Needs an onramp application (reviewed in about 48 hours). Public preview. Networks in the docs: Ethereum, Solana, Polygon, Bitcoin, Stellar. **Base is not listed.** Stripe carries fraud and disputes. Fees in their example: about USD 3 on USD 100, plus a network fee [S1] |
| **3. Customer pays in USDC through Stripe** | Customer picks "crypto" at Stripe checkout and pays USDC from their wallet, on Base among others | US businesses; EU, Hong Kong, Mexico and Switzerland in private preview | It does not. It settles in the Stripe balance in dollars [S2] | Good for taking crypto without touching it. Limit USD 10,000 per payment. No chargebacks |
| **4. Safe's own app** | A signer buys with a card inside the Safe app | The Safe's own signers | Crypto | Powered by MoonPay on iOS, per Safe's 2023 post. It is for topping up our Safe, not for taking payments from customers [S4] |
| **5. Bank account number on the Safe** | Monerium gives a Safe an IBAN: euros sent to it arrive as a euro stablecoin, and the Safe can send to bank accounts | Europe (SEPA) | EURe | Announced by Safe in 2023. Not confirmed as still live. Not useful for US dollars [S4] |

## What fits us

- **A sponsor or member paying a normal invoice:** route 1. It is what the Stripe account already does. The Safe gets topped up when we decide, in one transfer the signers can see.
- **A fan buying a paid hat or backing a project on Sparkz with a card:** route 2 is the one built for this, with the project's Safe as the locked address. The limits are real: US and EU buyers only, an identity check on the buyer, and no Base today, so funds would land on Ethereum or Polygon and need a bridge.
- **Someone who already holds USDC:** they do not need Stripe at all. They send to the Safe's address on Base. Route 3 only helps if we want the dollars, not the USDC.

## Things to settle before building

- **Which entity is the Stripe account under?** Payouts and the onramp application belong to that entity. It is the same question as Fractured Atlas (desk #173).
- **Whose money is it?** If Sparkz takes card money for a project and forwards it, Sparkz is handling other people's money, which is the operator problem in doc 2464. Sending straight to the project's own Safe avoids that.
- **Refunds.** On route 2 the sale is Stripe's and the buyer holds USDC afterwards; there is no simple card refund from us.
- **Buyers outside the US and EU** cannot use route 2. For Africa a different ramp is needed; not researched here.

## Recommendation

1. Use route 1 now. No build.
2. Submit the Stripe onramp application so route 2 is available when Sparkz needs card checkout. It costs nothing to apply. This is a sign-up on the Stripe account, so it is Zaal's to do.
3. Ask Stripe support two things before building: is Base a delivery network for the onramp, and is the wallet payout feature live on our account.

## Open questions

1. Is the Stripe account under BCZ Strategies or another entity?
2. Should card money for a project go to that project's own Safe, or to one ZAO Safe?
3. Do we need buyers outside the US and EU at launch?

## Sources

- [S1] Stripe docs, fiat-to-crypto onramp and the embedded onramp guide: https://docs.stripe.com/crypto/onramp , https://docs.stripe.com/crypto/onramp/embedded
- [S2] Stripe docs, stablecoin payments: https://docs.stripe.com/payments/stablecoin-payments
- [S3] DeFi Prime, Stripe opens stablecoin wallet payouts to US businesses (third party): https://defiprime.com/stripe-stablecoin-wallet-payouts
- [S4] Safe blog, fiat on-ramp in the Safe mobile app: https://safe.global/blog/fiat-on-ramp-now-available-in-safe-wallet-mobile-app-ios ; Safe partners with Monerium: https://safe.global/blog/safe-partners-with-monerium

---
topic: infrastructure
type: research
status: research-complete
last-validated: 2026-11-11
related-docs: 2458, 2463, 2464
original-query: "Can u research other privy and turkey alternatives. See if we can find something else" (Zaal, 11 Nov 2026)
tier: STANDARD
---

# 2465 - Beyond Privy and Turnkey: other ways to give our agents a wallet

> **One line:** For what we use Privy for today (three agents that sign on Base under spending rules), the two options worth a test are Coinbase's server wallets, which are free at our size with rules built in, and a Safe with an on-chain rules module, which needs no vendor at all. Openfort is the open-source pick if members ever get wallets. Most of the other names are now owned by a bigger company, which is the thing we were trying to get away from with Privy.

Read on 11 Nov 2026 from pricing pages, repos and comparison articles. Source numbers like [S2] point to the list at the end. Nothing was signed up for and no code was run. Prices marked "not confirmed" come from third-party pages, not the vendor's own.

## What we need

From doc 2458: ZAOOS has one file that lets three agents (VAULT, BANKER, DEALER) send transactions on Base, with rules checked before each signature. About 90 signatures a month. Member login is Farcaster and RainbowKit, not a wallet vendor.

So the test for any option is: a server can sign, rules limit what it can sign, it works with viem, and nobody at the vendor can move the funds.

## The options

| Option | What it is | Price at our size | Open? | Owner |
|---|---|---|---|---|
| **Coinbase CDP server wallets** | Keys held by Coinbase in secure hardware, rules ("policies") checked before signing | Free: 5,000 operations a month, then USD 0.005 each. A send counts as 2, a rule check as 1 [S1] | SDK is MIT, the service is not | Coinbase |
| **Safe plus a rules module** | The agents' funds sit in a Safe. Each agent holds an ordinary key that the Safe only obeys inside set limits (amount, address, function). The rules live on chain | No vendor fee. Gas only | Yes, contracts are open (LGPL) [S2] | Nobody. We own it |
| **Openfort** | Wallets for users and for servers, with rules. Its key manager, OpenSigner, can be self-hosted | Free plan exists; paid from USD 99 a month (not confirmed) [S3] | OpenSigner is MIT. The rules engine and server wallets are reported as closed and run by Openfort (not confirmed on their docs) [S3] | Independent |
| **thirdweb server wallets** | Server wallets inside a larger toolkit | Sources disagree: from free to USD 99 a month, plus a reported 5 percent on gas (not confirmed) [S4] | SDK and Engine are Apache-2.0 | Independent |
| **Dynamic** | Login plus wallets | Not read | Closed | Bought by Fireblocks in October 2025 [S5] |
| **Web3Auth** | Login plus wallets | Not read | Partly | Now MetaMask Embedded Wallets [S5] |
| **Para, Magic, Crossmint, Circle** | Login plus wallets, built for apps with many users | Not read | Closed | Various |
| **Lit Protocol** | Keys split across a network of nodes, rules in code | Not read | Open | A network, not one company. Its agent toolkit repo was last updated in January 2026 [S2] |

## How they compare for us

- **Cheapest that works today: Coinbase CDP.** Our 90 signatures a month is about 270 operations, far inside the free 5,000. Rules are built in. The cost is trust: it is one more large company, the same worry as Privy under Stripe, with a different name.
- **Most ours: a Safe with a rules module.** No company can switch it off, change the price or see the keys. The rules are public and on chain. It also matches the Safe we are already setting up signers for. The cost is work: each agent still holds a key on our server, so the limits must be tight, and we write and test the rules ourselves.
- **Best if members get wallets later: Openfort.** It is the only one here whose key manager we could run ourselves, and keys stay exportable. How much of the rest is open needs checking on their own docs before we rely on it.
- **Not worth a test now:** Dynamic, Web3Auth, Para, Magic, Crossmint and Circle are built for apps that onboard many users with email login. That is not our need, and several are owned by larger firms.

## Against the rules we already have

- **Never hold a user's key:** all of these are for our own agents' wallets, not members'. Members keep signing from their own wallets.
- **Lowest overhead:** Privy is free for us today and working. None of these saves money now. The reason to move is control, not cost.
- **Not locked to one path:** the wallet code in ZAOOS is one file. Keeping it behind one small interface, as doc 2458 says, lets us swap any of these in a day.

## Recommendation

1. Stay on Privy for now. Nothing is broken and it costs nothing.
2. Test two backups on Base Sepolia with a throwaway wallet: Coinbase CDP (an hour, needs a Coinbase developer account) and a Safe with a spending-limit rule (a day).
3. If the Safe test works, make it the long-term home for agent funds. It is the only option here with no vendor.
4. Look at Openfort again only when members need wallets.

## Open questions

1. Is the goal a backup for Privy, or leaving Privy?
2. Should the agents' funds move into the same Safe the team is setting up, or a separate one?
3. Who opens the Coinbase developer account for the test?

## Sources

- [S1] Coinbase Developer Platform, server wallet pricing: https://docs.cdp.coinbase.com/server-wallets/v2/introduction/pricing ; coinbase/cdp-sdk (MIT): https://github.com/coinbase/cdp-sdk
- [S2] Repos read 11 Nov 2026: https://github.com/safe-fndn/safe-smart-account , https://github.com/openfort-xyz/opensigner , https://github.com/thirdweb-dev/engine , https://github.com/LIT-Protocol/Vincent
- [S3] CostBench, Openfort plans (third party): https://www.costbench.com/software/web3-wallet-sdk/openfort/ ; a third-party evaluation of what is open: https://capxul-docs.pages.dev/appendices/openfort-evaluation
- [S4] CostBench, thirdweb plans (third party): https://costbench.com/software/web3-wallet-sdk/thirdweb/ ; thirdweb Engine FAQ: https://portal.thirdweb.com/engine/v3/faq
- [S5] Openfort, embedded wallets compared (a vendor's own comparison): https://www.openfort.io/blog/top-10-embedded-wallets ; Bloc Labs, Privy alternatives 2026: https://bloclabs.com/blog/privy-alternatives-2026
- Doc 2458, Turnkey as a Privy alternative: ../2458-turnkey-as-a-privy-alternative/

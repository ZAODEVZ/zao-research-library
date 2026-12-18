---
topic: kaspa-what-it-is-wallet-activity
type: research
status: draft
last-validated: 2026-11-25
related-docs: [2473, 2486]
original-query: "Zaal DM 27759-27760, 27769 (25 Nov 2026): x.com/kaspaspheredao/status/2125374641938251925. Research what kaspa is how to get a wallet and how it's doing with activity. For discord."
tier: standard
---
# 2547 - Kaspa: what it is, how to get a wallet, how active it is (and the KaspaSphere DAO invite)

**Verdict:** Kaspa is a real, five-year-old proof-of-work chain that is still busy, but its coin is down hard this year. Joining the KaspaSphere DAO Discord costs nothing. Do it from a normal account, and do not connect a wallet or mint anything they link. The ZAO only needs a Kaspa wallet once there is a concrete collab that pays or airdrops in KAS. When that happens, use Kaspium on a phone.

From IMan, 25 Nov 2026

## Why this came up

KaspaSphere DAO (@kaspaspheredao, about 3,200 followers on X) tagged Zaal, @thezaodao, @MetaM00 and @ModMediaNow on 24 Nov 2026 at 23:42 UTC: "Hi brother please join the discord to contact me: dsc.gg/kaspasphere".

What their X profile says about them:
- Token: $SPHERE, a "DAO on Kaspa".
- Project: kaspanet.online, which they call an "alt-Web".
- Mint: they coordinate a token called $SNOWDN, "KCC-20", minted at snowdn-kcc.vercel.app.

## What Kaspa is

| | |
|---|---|
| Type | Proof-of-work Layer 1, like Bitcoin, but blocks form a DAG instead of a single chain (the GHOSTDAG protocol). Blocks made at the same time are all kept, not orphaned. |
| Speed | 10 blocks per second since the Crescendo upgrade (2025). Payments confirm in seconds. |
| Launch | Mainnet 7 Nov 2021. Fair launch: no premine, no ICO, no team allocation. |
| Coin | KAS. Max supply 28.70 billion. The block reward drops a little every month instead of halving every four years. |
| Tokens | KRC-20 tokens (via the Kasplex protocol) exist on top. Kaspa itself has no smart contracts on the base layer. |

## How it is doing (read live 25 Nov 2026, about 13:00 UTC)

| Measure | Value | Source |
|---|---|---|
| Coins issued | 27.83 billion of 28.70 billion (96.9%) | api.kaspa.org `/info/coinsupply` |
| Block reward | 1.9445 KAS. It dropped from about 2.06 on 4 Nov. | api.kaspa.org `/info/blockreward` |
| Next reward drop | 5 Dec 2026, to 1.8354 KAS | api.kaspa.org `/info/halving` |
| Network hashrate | 302,394 TH/s (about 302 PH/s) | api.kaspa.org `/info/hashrate` |
| Transactions, all time | About 2.44 billion at the 5th anniversary (Nov 2026) | news reports below |
| Price | $0.0259 | CoinGecko |
| Market cap | About $720 million | CoinGecko |
| 24h trading volume | About $6.6 million | CoinGecko |

**Read:** the chain itself is healthy. Miners are still on it, blocks are fast, and transactions are in the billions. The coin is weak. Reports put it about 41% below its September 2026 high, and $6.6M a day in volume is thin for a coin that size. Builder activity is real but early: .kas names on testnet (23 Nov), a token launchpad, and ZK tooling.

## How to get a wallet

Every option below is self-custody. You get a 12 or 24 word recovery phrase, and whoever has it owns the coins.

| Wallet | Kind | Good for |
|---|---|---|
| **Kaspium** | Phone app, iOS and Android | Simplest. Receive and send KAS. **Recommended for us.** |
| **Kaspa NG** | Desktop and web, made by the Kaspa core developers | Most "official" option, at kaspa-ng.org |
| **KasWare** | Browser extension | Needed only for KRC-20 tokens and dapps |
| **Tangem or Ledger** | Hardware | Only if real money sits there |

Steps (Kaspium):
1. Install Kaspium from the App Store or Google Play. Check the publisher before installing, because fake copies exist.
2. Create a new wallet and write the recovery phrase on paper. Never put it in a photo, a chat or a website.
3. The address starts with `kaspa:`. That is what you share to receive KAS.
4. To get KAS: buy it on an exchange that lists it (KuCoin, Bybit, Gate and others) and withdraw it to that address. Tangem's app can also buy it directly.

## The KaspaSphere DAO invite: what is fine and what is not

| Fine | Not fine |
|---|---|
| Joining the Discord and reading | Connecting any wallet on a link from them |
| Asking what they want from The ZAO, in writing | Minting $SNOWDN or $SPHERE, or "claiming" anything |
| A call, once the ask is clear | Sharing a recovery phrase, ever. No real team asks for one. |

Flags to keep in mind:
- They are a small account.
- The mint site sits on a free vercel.app address.
- They call it "KCC-20", while Kaspa's token standard is KRC-20.

None of these flags proves a scam. They are reasons to keep the first step to talking only. Run any repo they send through the security gate first (doc 2486).

**Next step:** join dsc.gg/kaspasphere and ask in one message what they want from The ZAO.

## Sources

- Live chain data: https://api.kaspa.org (`/info/coinsupply`, `/info/blockreward`, `/info/halving`, `/info/hashrate`)
- Price: https://api.coingecko.com/api/v3/simple/price?ids=kaspa
- The post: https://x.com/kaspaspheredao/status/2125374641938251925
- 5th anniversary, 2.443B transactions: https://www.hokanews.com/2026/11/kaspa-celebrates-fifth-mainnet.html
- 4 Nov reward drop: https://alpha-maven.com/story/crypto/kaspa-crypto-block-reward-drops-56-on-nov-4-2026-reducing-new-coin-supply-amid-968-circulation-pluang
- Overview and 2026 emission: https://cryptoticker.io/en/what-is-kaspa-kas/
- Recent updates: https://coinmarketcap.com/cmc-ai/kaspa/latest-updates/
- Wallets: https://tangem.com/en/wallet-for/kaspa, https://www.guru99.com/best-kaspa-wallet.html, https://onekey.so/blog/ecosystem/best-kaspa-wallets-in-2025-software-and-hardware-solutions-compared

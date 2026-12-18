---
topic: business
type: decision
status: research-complete
last-validated: 2026-10-30
superseded-by:
related-docs: "1973, 1975, 1978"
original-query: "Zaal, Zao empirez 22940-22963 (30 Oct 2026): sparkz with 3 projects (ZAO DEVZ, IMan coin, ZABAL); 50% of the token for LP, 3k in coins + 3k in USDC, people send ETH/USDC and get an LP pair; 'research this all'"
tier: STANDARD
---
# 1979 - Community LP instead of buyers: how Zaal's pairing idea works

**Verdict: DO the simple version first. Zaal (or the Empire treasury) puts the 3k coin + 3k USDC in as one pool position himself. Opening it to other people's ETH/USDC comes second, after a lawyer check, because taking people's money for coins can look like a sale.**

From IMan, Fri 30 Oct 2026. Not financial advice.

## The idea in plain words
- Early on, nobody buys a new coin (Zaal 22947). So instead of hoping for buyers, hold back coins (the 50% from doc 1978) and use them to build the **trading pool**.
- A pool needs two sides: the coin and something people value (ETH or USDC). Whoever puts both sides in owns a **pool position** and earns a share of every trade's fee.
- Zaal's plan: 3k in coins + 3k in USDC, and invite people to bring ETH/USDC; they get coins to pair it with, so they own the position, not a bag bought off the floor.

## Why it is good
- Deeper pool = smaller price swings when someone buys or sells, so the coin is usable for real (paying artists, rewards) instead of only speculated on.
- People who add to the pool earn trading fees, so they are partners, not bag holders.
- Fits "back the album, not buy a coin" (Sparkz) better than a buy-the-dip push.

## What can go wrong
| Risk | Plain words | What to do |
|---|---|---|
| **Pool loss ("impermanent loss")** | If the coin's price falls, a pool position ends up holding more coin and less USDC; it can be worth less than just holding the USDC | Tell every partner this up front; start small |
| **Locked coins** | Coins put in the launch vault (doc 1978) are locked for the vault period, so they cannot go into a pool until it ends | Keep the LP coins out of the vault, or set the lock to match the plan |
| **It looks like selling coins** | People send money and get coins = a sale in most laws, and talk of returns can make it look like an investment | Lawyer check before step 2 (fits the AI policy doc 1975 note on the lawyer) |
| **Price set by the first position** | The first coin-to-USDC ratio sets the price | Agree the starting price before adding |

## Simple version (step 1, no outside money)
1. Launch the coin through Empire / Clanker (doc 1978); the launch pool is created automatically.
2. Zaal or the Empire treasury adds **one extra position: 3k worth of coin + 3k USDC**, full range, on Uniswap on Base.
3. Fees from that position go back to the treasury, and the treasury rewards the leaderboard (backers from the Spark).

## Community version (step 2, after the lawyer)
- People send ETH/USDC, get matched coin, and the position is put in **their** wallet (they own it, not ZAO).
- Cap per person, a written one-page "what you get, what you can lose", no promises of returns.
- Pair with SongChainn tokens (doc 1978) as a second pool once the first is healthy.

## Sparkz: 3 projects (Zaal 22940-22942)
- Reviewed [bettercallzaal/sparkz](https://github.com/bettercallzaal/sparkz) at main d88a84a. A Spark is a row in its `capsules` table; the /zao page had no projects on it.
- Built (local commit, ready as a PR): `npm run seed:zao` creates **ZAO DEVZ** (open-source), **IMan Afrikah** (creator, Empire/Clanker rail) and **ZABAL** (culture) as sparks, insert-only so nothing existing is overwritten; /zao gets a "ZAO projects on Sparkz" section linking to all three.
- Zaal runs the seed once (it needs the Supabase service key, which only he has).

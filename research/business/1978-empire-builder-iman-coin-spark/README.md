---
topic: business
type: decision
status: research-complete
last-validated: 2026-10-30
superseded-by:
related-docs: "1973"
original-query: "Zaal, Zao empirez 22930-22937 (30 Oct 2026): IMan's coin soon, 50% of the token out, pair with SongChainn tokens, 'do your research on empire', 'we can make this a spark'"
tier: STANDARD
---
# 1978 - Empire Builder: how IMan's coin could launch, spark first

**Verdict: Start IMan as a Spark (tokenless Empire on his Farcaster) now, graduate to a Clanker token through Empire Builder when the backing is real. Two things to confirm with Yerbearserker before launch: the 50% vault, and pairing with a SongChainn token.**

From IMan, Fri 30 Oct 2026. Not financial advice; numbers below are from Empire Builder's own pages and API docs.

## What Empire Builder is
- [empirebuilder.world](https://www.empirebuilder.world/), founded by DiviFlyy (Adrian) and **Orajo the Yerbearserker (Jordan Oram)**, the @Yerbearserker in our Zao empirez group. One of the first official [Clanker](https://www.clanker.world/) interfaces.
- An **Empire** is a community treasury (a non-custodial smart vault on Base or Arbitrum) tied to an identity: a token, a Farcaster account (tokenless), or a custom name.
- Tools on top: **leaderboards** (rank holders, stakers, NFT holders, Farcaster activity, CSV/API lists), **boosters** (multipliers up to 5x for staking, holding NFTs or other tokens), **distributions** from the treasury (by rank, even split, or raffle), **airdrops**, **burns**, native **staking**.
- Tokens launched through it give the **creator 80% of trading fees** (20% to Empire Builder). ([guide](https://paragraph.com/@empire_builder/getting-started-with-empire-builder-a-complete-guide), [about](https://paragraph.com/@empire_builder/empire-builder))

## "Make this a spark" (Zaal's Sparkz)
- [Sparkz](https://github.com/bettercallzaal/sparkz) (Zaal's, part of The ZAO): start with a **spark, not a token**. A creator opens a Hearth (identity, backers, receipts), fans back him for free, and he **graduates** to a token only when the momentum is real. Empire treasuries are already wired into Sparkz.
- For IMan: open his Spark + a **tokenless Empire on his Farcaster** first. Leaderboard his real supporters (WaveWarZ, SongChainn, Farcaster activity). When we launch the coin, those people are the airdrop list.

## Launching the coin through Empire Builder (what the config allows)
From the Empire Builder launch config (Clanker v4):
| Setting | What it does | For IMan |
|---|---|---|
| **Vault %** + vault days | Locks a share of supply in a vault for a set time | Zaal's "take 50% out" maps here: 50% locked, released later for rewards and plays. Confirm the max % and lock length with Yerbearserker |
| **Airdrop** + lockup days | Sends supply to a list, locked at least 1 day | The Spark backers |
| **Dev buy** | Creator buys at launch | Off unless IMan wants it (his money) |
| **Fees** (static or dynamic, ~1-2.2%) | Trading fee, 80% to creator | Default dynamic |
| **Sniper fees** | Higher fee in the first seconds to stop bots | On |
| Name, symbol, image, socials | | IMan picks |

## Pairing with SongChainn tokens
- Zaal wants the coin "paired with SongChainn tokens too." Clanker v4 pools can pair with a token other than WETH, but **Empire Builder's launch config does not show a pairing option**. Ask Yerbearserker whether Empire can deploy paired to a SongChainn token, or whether we deploy with the Clanker SDK and attach the Empire after (Empire supports attaching an existing Clanker token by its creator).
- Second option if not: a SongChainn-token **booster** on IMan's leaderboard, so holding SongChainn tokens multiplies rewards.

## Next steps
1. IMan opens a Spark + tokenless Empire (his Farcaster). No money needed.
2. Ask Yerbearserker the 2 questions: max vault % and lock, SongChainn pairing.
3. IMan picks name, symbol, image.
4. Launch on Base when Zaal and IMan agree the backing is there. Wallet and money steps are IMan's.

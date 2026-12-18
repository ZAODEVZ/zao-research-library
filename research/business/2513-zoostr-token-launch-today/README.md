---
topic: business
type: decision
status: draft-for-zaal
last-validated: 2026-11-16
superseded-by:
related-docs: "2121 (Zoostr launch plan, July), 1098 (Sparkz), 2101 (Clanker v5 fees)"
original-query: Zaal DM 26477-26479, 16 Nov 2026 - we need to launch token today, at least zoostr token, make a plan for the zoostr token launch
tier: STANDARD
---

# 2513 - Zoostr token: launch-today plan

From IMan, Mon 16 Nov 2026. Builds on doc 2121 (July). **The launch itself is Zaal's: his wallet signs, nobody else holds a key.**

> **One line:** Everything in doc 2121 still stands (50% creator vault, 25% LP, 1% to boostr contributors, three tracks). Four decisions are still open from July, and the boostr API that holds the airdrop list is not answering today. Close those four, snapshot the list, launch on Clanker from Zaal's wallet, then post. Realistic today if Zaal answers the four by early afternoon ET.

## What changed since July

| | July (doc 2121) | Today |
|---|---|---|
| Launch rail | Clanker, waiting on v5 | Clanker live at clanker.world (run by Neynar since Jan 2026). Reported v5 model: a buy/sell tax the creator sets at launch, up to 7 reward recipients with % splits. **Check on the launch screen before signing** |
| Zoostr home | planned | Hearth live at trysparkz.com/c/zoostr. Its copy still says "token only if and when it makes sense": update the same hour the token goes live |
| Airdrop list | boostr API: 53 contributors | boostr.itscashless.com/api/zabaal/stats **not answering on 16 Nov**. Get the list from cashlessman, or freeze the July 53 |
| Sparkz rule | | Zaal 3 Nov hat ladder: free hat, paid hats, token last. Zoostr goes first as the proving ground, on purpose |

## The four decisions (Zaal, before launch)

1. **The unallocated ~24%** (50 + 25 + 1 = 76%). Options: ZAO treasury lock, a reserve airdropped to the three tracks, or open supply. Recommend: 20% track reserve + 4% ZAO.
2. **Whose creator vault** (the 50%): Zaal's wallet or a ZAO multisig. Lock length.
3. **LP: Trinity or plain Clanker pool.** Trinity's fee split and TRINI dependency were never confirmed (doc 2121). For a same-day launch, plain Clanker LP is the safe call; Trinity can come later.
4. **Fee / tax and recipients** on Clanker: rate, and the split (for example Zaal, ZAO treasury, cashlessman for boostr). Max 7 recipients.

## Launch day, in order

| # | Step | Who |
|---|---|---|
| 1 | Answer the four decisions | Zaal |
| 2 | Freeze the airdrop list (cashlessman's export or the July 53), save it with the date | IMan |
| 3 | Name, ticker (ZOOSTR?), image, description from the Hearth | IMan drafts, Zaal OKs |
| 4 | Launch on clanker.world, signing with his own wallet | **Zaal** |
| 5 | Check the contract on Basescan, vault + LP + recipients as decided | IMan |
| 6 | Update the Hearth copy and link the token | IMan |
| 7 | The Farcaster post (doc 2121 draft, CTA: submit or vote in a track) | Zaal posts |
| 8 | Airdrop the 1% to the frozen list | Zaal signs (Empire Builder or Clanker airdrop) |

## Rules

- No private keys anywhere: Zaal signs in his own wallet (Zaal, 4 Nov).
- No price talk, no "buy" calls in any post. Say what it is and how to get in (submit, vote).
- ZAO DAO X stays paused: the launch post goes on Zaal's Farcaster.

Sources: doc 2121; [trysparkz.com/c/zoostr](https://trysparkz.com/c/zoostr) (live, 16 Nov); [clanker.world](https://www.clanker.world/); Clanker fee notes from [Phemex: What Is Clanker](https://phemex.com/academy/What-Is-Clanker) and the [Bankr Clanker skill](https://skillselion.com/skills/bankrbot/openclaw-skills/clanker) (secondary, confirm on the launch screen); Clanker to Neynar: [Pulse](https://www.pulse.bot/crypto/news/clanker-jumps-350-after-farcaster-acquires-the-ai-token-launchpad-30ff493a-1a35-4cee-b761-958b8a8d5185/).

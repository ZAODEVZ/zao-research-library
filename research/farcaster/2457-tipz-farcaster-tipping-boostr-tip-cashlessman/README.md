---
topic: farcaster
type: research
status: research-complete
last-validated: 2026-11-10
related-docs: 2454
original-query: "i wanna make a token called tipz and let people use the farcaster feed to send tipz out to people" + github.com/sah-ban/boostr-tip + "then research cashless man" (Zaal, 10 Nov 2026)
tier: STANDARD
---

# 2457 - tipz: tipping in the Farcaster feed, the boostr-tip repo, and who cashlessman is

> **One line:** boostr-tip is a small points ledger, not a token sender: you reply "100 $BOOSTR" to a cast, a bot checks your weekly allowance and scores it. No money moves. That is the right shape for tipz, because it lets us start with no token (Zaal's 7 Nov rule) and no keys held for users. The repo has no licence, so we ask its author or rebuild it; it is about one week of work.

Read on 10 Nov 2026 from the repo's code and README, the author's GitHub, DexScreener and one Bankless article. Source numbers like [S2] point to the list at the end. Low priority on Zaal's word: nothing is built yet.

## Summary

1. **What boostr-tip does.** A Farcaster Mini App plus a bot. A user tips by replying to a cast with an amount and the ticker. A webhook receives the reply, checks it is not a self-tip and that the sender has allowance left this week, records the tip, takes it off the allowance, gives points to both sides, and the bot replies under the cast. The Mini App shows your allowance, tips sent and received, and two leaderboards. [S1]
2. **No tokens move on a tip.** Tips are rows in a database. The only on-chain step is a weekly script that reads how much of the token each wallet holds on Base and sets that week's allowance from it. [S1]
3. **The token address in the README is DEGEN's.** `0x4ed4e862860bed51a9570b96d89af5e1b0efefed` on Base is the DEGEN token (created Jan 2024, about USD 230k in its main pool). I found no separate $BOOSTR token at that address, so this repo reads as a DEGEN-style tracker with a new name on it. [S3]
4. **No licence.** The repo has no licence file, zero stars, and was last pushed today. Without a licence the code is not ours to copy. [S2]
5. **Who cashlessman is.** GitHub `sah-ban`, name sahban, X `@kashlessman`, site sahban.dev, default app address in the code `pro.itscashless.com`. A solo Farcaster builder: 29 public repos, most of them small Mini Apps (a DEGEN tipping stats dashboard, a Farcaster client that runs on your own node, change your username, anonymous posting, turn your profile picture into an NFT, attach GIFs to casts). [S2]

## How the three known tipping apps differ

| App | How you tip | Does money move? | Token |
|---|---|---|---|
| DEGEN (the original) | Reply with an amount, or approve a budget per like | Allowance set by a treasury, paid out later | DEGEN on Base |
| Tipn | Like a cast; a set amount (for example 2 cents) goes out until your limit is spent | Yes, straight away | USDC on Base |
| Noice | Likes, recasts, comments, follows, each with its own amount | Yes | Any ERC-20 in the user's Farcaster wallet, Base or Arbitrum |
| boostr-tip | Reply "100 $BOOSTR" | No. Points only | Allowance read from token holdings |

Source for the first three: Bankless, 16 July 2025 [S4]. That article is 16 months old; check each app again before quoting it.

## What tipz could be

Zaal's rules that shape it: no token before a tokenless start with 50 to 100 people (7 Nov); users never hand us a key (4 Nov); ZOE never posts to Farcaster (ruling 305).

**Step 1, no token.** Same shape as boostr-tip. Reply "50 tipz" under a cast. A tipz bot account on Farcaster answers and keeps score. The weekly allowance comes from something ZAO members already have: Respect, or wearing a ZAO hat. A Mini App shows your allowance, your tips and the leaderboard. Nobody connects a wallet to tip.

**Step 2, the token.** Once 50 to 100 people tip every week, launch tipz as a token and pay out the points earned so far. Allowance can then also come from holding it. This is the DEGEN path.

What it needs:

| Piece | Note |
|---|---|
| A Farcaster account for the tipz bot | Its own account, not ZOE. The bot holds a posting key for that account only. It cannot move anyone's money |
| A feed of new replies | A webhook from Neynar or a Snapchain node. boostr-tip accepts either |
| A database | Four tables: users, tips, weekly allowance, weekly points |
| The Mini App | Four screens: home, tips, allowance, leaders |
| A weekly job | Sets everyone's allowance each Monday |

Size: one webhook, nine small read routes, four tables, four screens. About a week to rebuild cleanly, less if the author lets us start from his code.

Risks:

- **Farming.** People tip their own second accounts for points. boostr-tip only blocks tipping yourself. We would need a rule such as "only tips between people with a ZAO hat count".
- **The token step is a real launch.** It needs its own plan and Zaal's go, the same as any token.
- **Code reuse.** No licence. Ask first.

## Open questions

1. What sets the weekly allowance: Respect, a hat, or both?
2. Can anyone on Farcaster receive tipz, or only ZAO members?
3. Do we ask cashlessman for a licence or to build it with us, or rebuild on our own?

## Sources

- [S1] boostr-tip, README, `src/app/webhook/route.ts`, `prisma/schema.prisma`, read 10 Nov 2026: https://github.com/sah-ban/boostr-tip
- [S2] GitHub profile and repo list for sah-ban, read 10 Nov 2026: https://github.com/sah-ban
- [S3] DexScreener, token 0x4ed4e862860bed51a9570b96d89af5e1b0efefed on Base, read 10 Nov 2026: https://dexscreener.com/base/0x4ed4e862860bed51a9570b96d89af5e1b0efefed
- [S4] Bankless, "Farcaster tipping trifecta", 16 July 2025: https://www.bankless.com/read/farcaster-tipping-trifecta

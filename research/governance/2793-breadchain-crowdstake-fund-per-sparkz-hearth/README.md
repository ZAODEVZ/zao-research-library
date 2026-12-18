# 2793 - Breadchain in Sparkz: a crowdstake fund per Hearth

**Researched:** 2026-12-17
**Asked by:** Zaal, DM 16 Dec ("find way to add to sparkz too"), link github.com/BreadchainCoop
**Builds on:** 1781 (Bread's model), 1783 (Bread primitives into ZAO, July), 2441 (Gitcoin x Bread), 2531 (Bread repo attack, Nov).

## One-line answer

Bread's new crowdstake.fun lets any group open its own fund: members deposit USDC, can take it back any time, and only the interest pays for the group's goals. Sparkz adds it as a "Fund" on each Hearth, where the Hearth owner opens a fund from their own wallet and Sparkz links to it. Nothing goes into the creator coin itself.

## What is new since July

In July (doc 1783) Bread had one fund, the Bread Solidarity Fund. Now they ship **crowdstake.fun** (repo active 16 Dec, contracts v0.0.2), which lets anyone run their own:

| Thing | How it works |
|---|---|
| Open a fund | A deploy page sets up a fund for one group. Each fund gets its own link, `crowdstake.fun/app/?i=<address>`, with a QR code, branded with the group's banner and ticker. |
| Deposit and keep | Members deposit, get the group's token 1:1, and can redeem it for their deposit at any time. Only the yield is spent. |
| Yield | USDC in Morpho vaults: Optimism about 6.65%, Arbitrum about 4.17%. Gnosis uses sDAI. |
| Voting | Members vote on how the yield is split between the group's recipients. Votes are gasless (Privy pays), signed once and counted on every chain the fund runs on. |
| No server | The app is one static site that reads everything from chain. |
| Telegram | It also runs as a Telegram Mini App. |
| Chains live | Gnosis, Optimism, Arbitrum. **Not Base yet.** |

## Why it fits Sparkz

1. **Hearths already have goals.** A Hearth is a community around a creator; a fund gives it a way to pay for shows, studio time or a festival slot without asking anyone to give money away.
2. **Users sign with their own wallet.** The Hearth owner deploys from their own wallet on the crowdstake page. No ZAO key, which matches the rule from 4 Dec.
3. **Respect is on Optimism.** Optimism has the best yield (6.65%) and is where ZAO Respect already lives, so a Hearth fund there can later weight votes by Respect.
4. **Outside the coin.** Doc 1783 warned that yield inside a creator coin starts to look like a security. A separate fund the Hearth links to keeps the Sparkz coin as it is.

## How it goes into Sparkz

| Step | What | Who |
|---|---|---|
| 1. Link | A "Fund" button on a Hearth page. The owner pastes their crowdstake fund link once and Sparkz shows it with the balance and the yield, read from chain. | Sparkz (us) |
| 2. Open from Sparkz | "Open a fund for this Hearth" sends the owner to crowdstake.fun's deploy page with the Hearth name and art filled in. They sign with their own wallet. | Sparkz (us) |
| 3. Base | Ask Bread to add Base, where Sparkz coins live, so a fund and a coin sit on one chain. | Bread |

Start with one Hearth as a pilot, as doc 1783 suggested for the circles fund.

## Security note

The zaowire gate marks crowdstake.fun BLOCK: 6 high flags. All 6 were checked. Five are the repo's own CI reading RPC addresses from its secrets, and one is a `husky` install hook. None are a threat to read the code, but after the November attack on Bread's repos (doc 2531) **we do not clone or install their code**. Sparkz only links to crowdstake.fun and reads its contracts on chain.

## Open points

- **Base:** not live, the one real gap. Optimism is the fallback.
- **Who takes the risk:** deposits sit in a Morpho vault. If the vault fails, members lose their deposit. Sparkz has to say that plainly on the Fund button.
- **Bread contact:** doc 2441 already has Owocki and Bread in a thread with Zaal. That is the route for the Base ask.

## Next

Build step 1 (the Fund link on a Hearth page) in Sparkz, then send Bread the Base ask.

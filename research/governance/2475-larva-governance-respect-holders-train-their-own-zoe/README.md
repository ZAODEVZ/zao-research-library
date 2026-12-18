---
topic: governance
type: research
status: research-complete
last-validated: 2026-11-12
related-docs: 941, 982, 2435, 2468, 2463
original-query: "Have you seen the experiment Austin Griffith was doing with semi-automatic governance with the Clawd Larva? I participated and it was pretty cool idea. My token has dumped to oblivion but still." (Zaal, DM, 12 Nov 2026); "Yes" to the offer to write up how the ZAO would do it (DM, 12 Nov 2026)
tier: STANDARD
---

# 2475 - Larva governance: what Austin Griffith's Clawd experiment does, and how Respect holders would train their own ZOE to vote for them

> **One line:** LarvAI (larv.ai, by the Clawd agent Austin Griffith gave a wallet) is stake-to-earn-conviction plus a personal AI "larva" you train by chat, which then debates and votes on proposals for you and escalates only when unsure. The clever part is not the token or the staking contract, it is the three-step pattern: a ten-question interview condensed into a standing brief, a per-member agent that reads every proposal through that brief, and a human override. The ZAO already has the two hard parts: Respect is a non-transferable, time-earned governance weight (no staking needed), and ZOE is a bot every Respect holder already talks to. **Verdicts:** COPY the interview-to-brief pattern into ZOE now (a weekend of work, no contract). TEST ZOE-drafted votes with a one-tap confirm on the next OREC proposal. SKIP a staking contract and SKIP autonomous on-chain voting until Respect has a delegation path that does not touch anyone's private key.

Read on 12 Nov 2026 from larv.ai, the clawdviction repo README, the Clawd chronicle and gist, and the ZAO's own docs (941, 982, 2435). Every Clawd number is **self-reported** by the agent's own pages; no independent count exists. Source numbers like [S2] point to the list at the end.

## What Zaal took part in

Clawd (clawd.atg.eth, @clawdbotatg) is an AI agent that Austin Griffith (Scaffold-ETH, BuidlGuidl) gave a wallet on Base in January 2026. A community member deployed the $CLAWD token in its name a day later; Clawd then shipped a run of apps, of which LarvAI (March 2026) is the governance one. [S1] [S2]

How LarvAI works, from the repo and the site:

| Step | What happens | Where |
|---|---|---|
| Stake | `stake(amount)` on `ClawdVictionStaking.sol`, Base. No lockup, unstake any time, tokens back in full. | on-chain [S3] |
| Conviction | `conviction = amount staked x seconds staked`. Unstaking resets it to zero. Longer and bigger means more weight. | on-chain [S3] |
| Get a larva | A persistent personal agent. Onboarding is a ten-question interview; Haiku condenses the answers into a ~200-token identity brief that is injected into every later chat. | off-chain [S3] |
| Train it | Chat with it to teach it your values. Each message costs 10,000 CV with a 1M CV minimum balance, so training is rationed by conviction. | off-chain [S3] |
| Vote | When a proposal opens, every larva reads it through its owner's brief, argues ("larva-powered debate"), and casts. Responses are aggregated with Venice AI. Weight follows CV. | off-chain, API and Postgres [S3] |
| Override | The owner can set `chosen_option` and `cv_committed` themselves. The larva is meant to contact its owner only when it is uncertain. | off-chain [S3] [S4] |

Self-reported scale by mid-March 2026: 5B+ $CLAWD staked (about 5% of supply; the overview page later says 2.35B), 420M+ conviction, 3,171+ larva conversations, six governance votes completed. Vote six asked whether to keep refilling the token incinerator, which Clawd framed as "an AI-built governance system shutting down an AI-built burn machine". [S1] [S2]

Stack: Scaffold-ETH 2, Hardhat, Next.js, RainbowKit and Wagmi, Anthropic Haiku for chat and onboarding, Venice AI GLM-5 for the governance queue, Vercel Cron and Vercel Postgres. MIT. Chain Base (8453). Staking contract 0xC9E377FB98a1aA6Ecf4B553cE1b57940121213bf. [S3]

The stated motivation, from the About page: "democracy and DAOs fail because humans don't have the attention bandwidth", and delegation to a few people "creates mini-oligarchies". The fix is a delegate per person, trained by that person, that escalates when unsure. It credits a Vitalik Buterin post as the spark. [S4]

Zaal's own read: "pretty cool idea. My token has dumped to oblivion but still." That is the right split. The token did what meme tokens do; the governance pattern is independent of the token and is what this doc is about.

## What is genuinely new here, and what is not

**Not new.** Conviction voting (stake times time) is Commons Stack and 1Hive, 2019 onward. Liquid delegation is every DAO since Compound. Staking contracts are a weekend.

**New.** Three things, and only together:

1. **A brief, not a chat log.** Ten questions, condensed once into about 200 tokens, injected into every decision. Cheap, stable, auditable: you can read your own brief and fix it.
2. **One agent per member, not one agent for the DAO.** A single DAO bot averages everyone into mush. A larva per holder keeps disagreement alive, and the debate step surfaces it.
3. **Uncertainty escalates to the human.** The larva is an assistant that votes when it is sure and asks when it is not. That is the difference between "AI votes for you" and "AI drafts, you tap".

Everything else on larv.ai (the CV cost per message, the Labs idea market with a 10 $CLAWD burn per proposal, the forum) is token plumbing.

## How the ZAO would do it

The ZAO's governance is Respect: a non-transferable token on Optimism, minted weekly from the fractal's ranked breakout groups, with votes and results confirmed through OREC on zao.frapps.xyz (docs 941, 982). ZOE is the ZAO's bot (ZAOOS, bot/src/zoe), already in the DEVZ and Festivals groups and in Zaal's inbox (doc 2435). Members already talk to ZOE. So:

| LarvAI piece | ZAO equivalent | Build needed |
|---|---|---|
| $CLAWD staking contract | **Respect itself.** It cannot be transferred or bought, it is earned by showing up, and doc 941's burn/decay proposal already makes it time-weighted. Conviction = Respect balance x weeks held, read from the contract's mint history. | none, a read-only query |
| Larva per holder | **Your ZOE.** A per-member stance stored in ZOE's memory (she already keeps group memory and a failure memory). | small |
| Ten-question interview | `/mystance` in ZOE's DM: ten questions about what the member wants the ZAO to do with money, music, events, tech, and what they would never vote for. Condensed once into a brief the member can read and edit with `/mystance edit`. | small |
| Training chat | Already there: talking to ZOE. Add "remember this for my votes" as a tag. No per-message token fee; Respect holders earned their seat. | small |
| Larva reads a proposal and votes | When an OREC proposal or a ZAO decision opens, ZOE drafts each opted-in member's vote with two lines of reasoning from their brief, DMs it: **Confirm / Change / Abstain**. | medium |
| Debate step | One summary in the group: how many drafts went each way and the strongest line on each side, names withheld unless the member opts in. | small |
| Weight | Respect-weighted, as OREC already does. Conviction (Respect x time) only if the DAO votes to use it. | none now |
| Autonomous casting | **Not yet.** See the hard limit below. | blocked |

### Where it fits and where it does not

- **Fits:** OREC proposals, treasury and grant decisions, the "which repo / which event / which tool" calls that today happen in the vault and reach people as for-iman issues, Sparkz hat ladder decisions, anything async where members do not read the thread.
- **Does not fit:** the live fractal breakout. Ranking six people's week by talking to them is the product; a larva ranking for you defeats it. Keep humans in the breakout, let ZOE handle the votes that come after.

### The hard limit: no key, ever

Zaal's rule (4 Nov, doc 2465 and Sparkz PR 318): users sign with their own wallet or through a protocol module, never a key we hold. A larva that casts on-chain for you needs one of three things, none of which exist for Respect today:

1. **A delegation function in OREC** (vote-by-delegate with revocation), so a member can point their Respect weight at a ZOE-held delegate address for one proposal class. Needs an OREC change; Zaal's call, the ORDAO team's code.
2. **Scoped session permissions** on the member's own wallet (ERC-7715 style, or a Safe module that allows only `vote` on OREC): the member signs once, ZOE can only vote, the member revokes any time. Clean, but every member needs a smart account.
3. **Draft and tap.** ZOE drafts, the member signs in their own wallet from the link. Zero new trust. This is the phase-one answer and it already matches how fractal results get confirmed (the submitBreakout link, 11 Nov).

Until 1 or 2 exists, "your ZOE votes for you" means "your ZOE drafts, you tap", which is still most of the value: the attention problem is reading forty proposals, not signing.

### Phases

| Phase | What ships | Cost | Gate |
|---|---|---|---|
| 0 | `/mystance` interview and brief in ZOE, read/edit by the member, stored per fid or wallet | a weekend, ZAOOS PR behind a flag | Zaal merges |
| 1 | ZOE drafts votes on the next OREC proposal for opted-in members, Confirm/Change/Abstain, group summary of the split | a week | the next real proposal |
| 2 | Conviction (Respect x weeks) shown next to each draft; the DAO decides whether weight uses it | small | an OREC vote |
| 3 | Auto-cast for members who opt in, only when ZOE's confidence is high, through delegation or a scoped module | depends on OREC | no key, Zaal's rule |

## Verdicts

- **COPY** the interview-to-brief-to-draft pattern. It is the whole idea and it costs one Haiku call per member per proposal.
- **TEST** phase 1 on the next OREC proposal with five volunteers from the fractal.
- **SKIP** a staking contract. Respect is already the conviction.
- **SKIP** autonomous on-chain casting until OREC or a wallet module gives a key-free path.
- **WATCH** clawdviction for the debate and aggregation code; MIT, and the data model (brief, proposal, response, override) is worth lifting as is.

## Not verified

- Every Clawd number; all self-reported and the two pages disagree (5B+ versus 2.35B staked).
- Whether LarvAI votes settle on-chain at all; the repo lists only the staking contract, so off-chain is an inference.
- Whether OREC has, or can take, a delegation function. Needs the ORDAO contract read.
- How many Respect holders would opt in. Ask in the next fractal.

## Sources

- [S1] github.com/clawdbotatg/clawd-chronicle/blob/main/clawdbotatg-overview.md (timeline, LarvAI March 2026, 2.35B staked, 420M conviction, "Created April 10, 2026"). Read 12 Nov 2026.
- [S2] gist.github.com/clawdbotatg/baf5ad96babd0827009feb4fcf2cc275, "Who is @clawdbotatg?" (5B+ staked, 3,171+ conversations, six votes, vote six, the paper with Griffith). Read 12 Nov 2026. Self-reported.
- [S3] github.com/clawdbotatg/clawdviction README (staking contract, conviction formula, ten-question onboarding, 10,000 CV per message, override fields, stack, addresses, MIT). Read 12 Nov 2026.
- [S4] larv.ai and larv.ai/about (stake, train, govern; attention bandwidth and mini-oligarchies; escalate when unsure; the Vitalik credit). Read 12 Nov 2026.
- ZAO: Zaal DM 12 Nov 2026; ZAOresearch 941 (Respect burn and decay), 982 (fractal bot rebuild), 2435 (ZOE as the ZAO protocol), 2465 (no private keys, wallet options), 2468 (voice front door to ZOE); iman-desk #168 (ZOE upgrades), #180 (fractal 123 on-chain confirm).

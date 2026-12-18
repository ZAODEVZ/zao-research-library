---
topic: governance
type: research
status: research-complete
last-validated: 2026-11-12
related-docs: 078, 2410, 2463, 2475, 2478
original-query: "Hi! Best places: github.com/BuilderOSS, docs.nouns.build, paragraph.com/@builder ... Review and research" (Zaal, DM 12 Nov 2026, forwarding a reply he got from the Builder side)
tier: STANDARD
---

# 2481 - Builder DAO and Nouns Builder reviewed: what a Nounish DAO would give ZAO, and the Stellar port

> **One line:** Nouns Builder is the open protocol (MIT) that turns a community into a DAO with one NFT auctioned a day, a treasury the auctions fill, and on-chain votes; Builder DAO maintains it, takes 2.5 percent of every auction, and has 234 DAOs and 971 proposals behind it. BuilderOSS is its GitHub org, now also porting the protocol to Stellar as Tribe Builder with a $140.5K Stellar Community Fund award. For ZAO the fit is a **funding wrapper, not a governance replacement**: the fractal and Respect already decide, a Nounish DAO would be the auction that funds ZAO Festivals or WaveWarZ the way Gnars funds skaters. Verdict: **TEST one DAO on testnet.nouns.build with ZAO Festivals art, SKIP a mainnet launch until the hat ladder (doc 2410) is live, WATCH Tribe Builder for the Stellar side.**

Read on 12 Nov 2026: the BuilderOSS repos and READMEs, the docs repo (nouns-builder-docs), nouns.build, the Stellar Community Fund page, Builder Buzz 41, our archived doc 078. Source tags like [S2] point to the list at the end.

## Who sent what

Zaal forwarded a reply from the Builder side: "Best places: github.com/BuilderOSS, docs.nouns.build, paragraph.com/@builder. If you have any concrete questions, or someone asked, feel free to ask follow ups or point them our way." That is an open door to a conversation, so this doc ends with the three questions worth sending back.

## What Nouns Builder is

| | |
|---|---|
| The protocol | Version 3: generative ERC-721 governance tokens, English auctions ("usually every 24 hours"), an upgradeable Governor with updatable proposals and signed sponsorship, a timelock Treasury with veto, pluggable minters (merkle claims, redemption), deterministic cross-chain deploys. MIT, Solidity, github.com/BuilderOSS/nouns-protocol [S1] |
| The app | nouns.build (mainnet) and testnet.nouns.build; monorepo with the `@buildeross/*` packages: sdk, hooks, zord design system, create-dao-ui, proposal-ui, feed-ui. 108 stars, MIT [S2] |
| Chains | Ethereum, Base, Optimism (Zora Network legacy only). The home page features "Recent DAOs on Base" [S3][S6] |
| Founder allocation | A configurable share of minted tokens to founders, the Nouns default being 10 percent over 5 years (every tenth token) [S6] |
| Protocol rewards | A cut of each winning bid: 2.5 percent to Builder DAO, 2.5 percent referral to the client that hosted the bid, plus a founder share the DAO sets (the docs example is 50 percent). Set at deploy, cannot be changed later. Passed 29 Jan 2024 [S4] |
| Scale | 234 DAOs created on the protocol, 971 proposals (Builder Buzz 41) [S5] |
| Builder DAO | The DAO that develops and maintains the protocol, originally built by Zora; rewards go to a 3-of-6 multisig per network run by its Operations Working Group [S4] |
| BuilderOSS | The GitHub org: nouns-builder, nouns-protocol, docs, builder-farcaster (@builderbot sends DAO members proposal and vote notifications on Farcaster), builder-template-app and noun-site (templates for a DAO's own site), builder-deploy-direct (one-click Vercel deploy of the template) [S2] |
| Stellar | builder-stellar, "Tribe Builder" (tribes.build): a Soroban port where a DAO is a tribe with an NFT membership (one token, one vote), treasury, proposals anyone can execute after the delay, plus Auction, Marketplace and ClaimMinter modules. Awarded $140.5K by the Stellar Community Fund (SCF 44) [S2][S7] |

## The DAOs that show the pattern

From the docs' own case studies [S8]:

- **Purple**: funds Farcaster public goods, grants, events and content. The nearest model for a ZAO Farcaster or ZM media fund.
- **Gnars**: skate, snow and BMX; sponsors athletes and events, video bounties, IRL activations, daily token incentives for athletes. The nearest model for ZAO Festivals and WaveWarZ.
- **Nouns Esports**, **Collective Nouns** (lore, art commissions, themed auctions), **Kendama DAO** (play, workshops, gear drops).
- Their lesson, in the docs' words: clarity of purpose, flexible tooling, on-chain transparency.

## What it would mean for ZAO

ZAO already decides things: the fractal, Respect, ZOE relaying rulings, the hat ladder (doc 2410) and the "no new token before the hats" rule. A Nounish DAO does not replace any of that. What it adds is a **funding machine with a public ledger**:

| | Without | With a ZAO Festivals DAO |
|---|---|---|
| Money in | Sponsors, tickets, Zaal | One auction a day in ETH on Base; the treasury is the festival fund |
| Who decides spend | Zaal, the fractal | Token holders vote proposals; the fractal can hold the founder allocation and vote as a block |
| Public record | Splits accounting (doc 2478) | Every proposal and payment on chain, @builderbot pings on Farcaster |
| Artists | Paid by hand or by Split | Proposals pay a Split per show; artists can hold tokens |
| Cost | | 5 percent of each bid (2.5 Builder, 2.5 referral; our own site can take the referral), gas, the art |

Honest risks: a daily auction needs daily bidders, and most of the 234 DAOs went quiet; a token with a treasury is a token (ask before Zaal's rule on tokens); the founder allocation and rewards recipient cannot be changed after deploy, so the parameters must be right the first time; the art is a generative set we do not have.

## Verdict

**TEST**: one DAO on testnet.nouns.build named for ZAO Festivals, with a 12-trait generative set cut from the festival art, founder allocation to the fractal's Safe or Splits account, referral to our own site. One evening, no money. **SKIP** mainnet until the hat ladder is live and the fractal has voted on whether ZAO wants an auction token at all. **WATCH** Tribe Builder (Stellar) for the day the ZAO needs a DAO without gas. **COPY** @builderbot's idea for our own governance: ZOE already relays rulings; a Farcaster ping per proposal is the same shape as doc 2475.

Three questions to send back through the door they opened: does Builder DAO fund new DAOs or only the protocol (retro funding, grants); can the referral reward go to a Split so artists share it; and is Tribe Builder meant for communities outside Stellar's own ecosystem.

## Sources

- [S1] github.com/BuilderOSS/nouns-protocol README (Protocol V3). Read 12 Nov 2026.
- [S2] github.com/BuilderOSS: org listing (15 repos), nouns-builder, builder-farcaster, builder-stellar READMEs. Read 12 Nov 2026.
- [S3] docs.nouns.build and the docs repo BuilderOSS/nouns-builder-docs: getting-started-onboarding, creating, examples. Read 12 Nov 2026.
- [S4] docs: guides/builder-protocol-rewards and onboarding/founder-rewards-vs-token-allocation. Read 12 Nov 2026.
- [S5] paragraph.com/@builder, Builder Buzz 41 (234 DAOs, 971 proposals), via search; the publication lists 60 posts and 300+ subscribers. Read 12 Nov 2026.
- [S6] nouns.build home page. Read 12 Nov 2026.
- [S7] communityfund.stellar.org/project/nouns-builder-protocol-ae7 (SCF 44, $140.5K awarded). Read 12 Nov 2026.
- [S8] docs: onboarding/examples (Purple, Nouns Esports, Collective Nouns, Gnars, Kendama). Read 12 Nov 2026.
- Related ZAOresearch: 078 (archived Nouns Builder integration note), 2410 (hat ladder), 2463 (token launcher), 2475 (larva governance), 2478 (Splits trading desk).

---
topic: community
type: research
status: research-complete
last-validated: 2026-10-31
superseded-by:
related-docs: ""
original-query: "Zaal DM 23038-23042 (30 Oct 2026): research yellowcollective.art, deep research. I want u to see how much it is to buy a yellow noun off secondary or auction minimum, and I want u to learn about their contests etc + https://github.com/Yellow-Collective"
tier: DEEP
---
# 1985 - Yellow Collective: what a Yellow Noun costs, and how their contests work

**Verdict: Buy one at auction, not on OpenSea. The minimum is 0.0069 ETH (about $15.45) and most days nobody bids at all. Then enter their Rounds as artists.**

From IMan, Sat 31 Oct 2026. Sources: onchain reads on Base (auction `0x0aa23a7e112889c965010558803813710becf263`, token `0x220e41499cf4d93a3629a5509410cbf9e6e0b109`), the Nouns Builder Base subgraph (Goldsky, the one their own site uses), [yellowcollective.art](https://yellowcollective.art), [yellowcollective.art/rounds](https://yellowcollective.art/rounds), [OpenSea collective-nouns](https://opensea.io/collection/collective-nouns), [github.com/Yellow-Collective](https://github.com/Yellow-Collective), DAO props 21-32, [Toady Hawk on Paragraph](https://paragraph.com/@toadyhawk/it-was-all-yellow), CoinGecko ETH price. All numbers checked 31 Oct 2026, about 08:53 UTC (Base block 53,323,729). ETH = $2,239.

## The answer: minimum cost

| Route | Price | USD | Notes |
|---|---|---|---|
| Auction, reserve price | **0.0069 ETH** | **$15.45** | Reserve set onchain. Live auction #982 has 0 bids, ends 31 Oct 23:53 UTC. |
| Auction, if someone bid first | +10% per bid | | Min bid increment is 10%. Last contested sale: #977 at 0.0079 ETH. |
| OpenSea floor | 0.1235 ETH | ~$276 | 18x the auction price. 7-day volume about $14. Nobody pays it. |

Plus Base gas, a few cents.

**Cheapest realistic way today:** bid 0.0069 ETH on the live auction at yellowcollective.art (or nouns.build). If it ends with no bid, the Noun is burned and the next auction only starts when someone calls settle. Whoever settles can then bid on the new one.

## 1. What Yellow Collective is

| Item | Fact |
|---|---|
| What | Nouns Builder DAO on Base. "Collective Nouns", symbol YELLOW. Art and artist support club for Nouns, Base and Farcaster. |
| Founded | First auction ended 19 Jan 2024. |
| Founder | Toady Hawk (also The Noun Square, Nouncil). |
| Holders | 357 wallets (subgraph and OpenSea agree). |
| Supply | 843 Nouns minted and alive. Latest token id 982; unsold ones are burned. |
| Treasury | 17.58 ETH (~$39,400) in `0x5533...e92c`. No USDC or WETH there. |
| Lifetime auction sales | 49.52 ETH. |
| Founder reward | 10% of Nouns (every 10th id) to "Based and Yellow" multisig `0x0b37...6A6e`, vesting to Jan 2029. It holds 34 Yellow Nouns and 1 Nouns DAO Noun on mainnet. |
| Props | 32 so far. Last one: #32 on 23 Oct 2026. |
| Farcaster | /yellow channel. Site is also a Farcaster mini app. |

**What one Yellow Noun gives you:**
- 1 vote in Yellow DAO governance.
- Proposal threshold is 4 votes, so one Noun cannot put up a prop alone. Quorum is 84 votes. Voting: 1 day delay, 4 day vote.
- Round voting power: 100 + your votes (see section 4). So 1 Noun = 101 votes per Round.
- Since prop #28 (Jul 2026), holders vote on Nouns DAO props through the yellowcollective.eth Snapshot space, which steers a Yellow metagov Safe.

## 2. Auction mechanics

| Setting | Value (onchain, 31 Oct) |
|---|---|
| Length | 24 hours |
| Reserve | 0.0069 ETH |
| Min increment | 10% |
| Time buffer | 5 min (late bid extends it) |
| Paused | No |
| Owner | DAO treasury |

**Last 12 auctions:**

| Token | Ended | Bids | Price |
|---|---|---|---|
| 982 | 31 Oct (live) | 0 | none yet |
| 981 | 30 Oct | 0 | no sale |
| 979 | 29 Oct | 0 | no sale |
| 978 | 28 Oct | 0 | no sale |
| 977 | 27 Oct | 2 | 0.0079 ETH ($17.69) |
| 976 | 24 Oct | 0 | no sale |
| 975 | 23 Oct | 0 | no sale |
| 974 | 21 Oct | 0 | no sale |
| 973 | 19 Oct | 0 | no sale |
| 972 | 16 Oct | 0 | no sale |
| 971 | 15 Oct | 1 | 0.0069 ETH ($15.45) |
| 969 | 13 Oct | 0 | no sale |

(980 and 970 are founder tokens, not auctioned.)

**Demand, by window:**

| Last N auctions | Sold | Price range |
|---|---|---|
| 10 | 1 | 0.0079 |
| 30 | 11 | 0.0069 to 0.0079 |
| 90 | 46 | 0.0069 to 0.00924 |
| 200 (since Oct 2025) | 96 | 0.0069 to 0.01 |

Median sale price in every window: 0.0069 ETH, the reserve. Highest in a year: 0.011 ETH (#687, 5 bids).

## 3. Secondary market

- Contract: `0x220e41499cf4d93a3629a5509410cbf9e6e0b109` on Base.
- OpenSea floor 0.1235 ETH, 357 owners, 843 supply, 24h volume $0, 7-day volume about $14.
- Listings and recent sale rows were not readable from OpenSea without a login or API key. Not confirmed.
- Takeaway: the floor is a wish price. The auction is 18x cheaper.

## 4. Contests: "Rounds"

**How it started.** Prop #29 "A Yellow Summer" passed 17 Jul 2026 (167 for, 78 against). It paid 4.92 ETH plus 61 Collective Nouns:

| Line | Amount |
|---|---|
| Prize pools, 8 Rounds | 3.15 ETH + 61 Nouns |
| Site and Rounds dev (retro) | 1.00 ETH |
| Hosting and moderation | 0.50 ETH |
| QRcoin.fun promo bids (9 x 0.03) | 0.27 ETH |

The 61 Nouns came from a prize stash held by Toady Hawk's wallet since launch.

**Format.** One prompt. 1 week to submit, 1 week to vote. Overlapping, so a new Round opens every week. Submit on yellowcollective.art with a wallet. Public voting on the site. Host can remove spam or off-prompt work. All entries are CC0.

**Prizes per Round (from prop #29):**

| Round | 1st | Top 5 total | Places 6-10 |
|---|---|---|---|
| Farcaster Nominations | 5 Nouns | 15 Nouns | 1 Noun each |
| Trait Design (ran 8 weeks) | 0.15 ETH | 0.49 ETH | 0.05 ETH, then Nouns to 25th |
| Poster or Banner | 0.10 ETH | 0.275 ETH | 1 Noun each |
| Simple Yellow Characters | 0.15 ETH | 0.40 ETH | 1 Noun each |
| Sticker Pack | 0.15 ETH | 0.40 ETH | 1 Noun each |
| Comic Strip | 0.20 ETH | 0.45 ETH | 1 Noun each |
| Physical Artwork | 0.20 ETH | 0.575 ETH | 1 Noun each |
| Propaganda | 0.25 ETH | 0.625 ETH | 1 Noun each |

**What happened (site, 31 Oct):** 9 Rounds, all ended, none open.

| Round | Entries | Votes |
|---|---|---|
| Trait Design Contest | 102 | 1,668 |
| Farcaster Nominations | 24 | 795 |
| Physical Artwork | 23 | 1,629 |
| Simple Yellow Characters | 22 | 3,577 |
| Yellow Propaganda | 22 | 2,841 |
| Yellow Poster | 21 | 1,563 |
| Comic Strips | 20 | 2,772 |
| Future Yellow Rounds | 14 | 1,000 |
| Sticker Packs | 13 | 2,985 |

Anyone can ask for a new Round at yellowcollective.art/rounds/request.

**Voting rules (from their code and audits).** Four strategies exist: one per wallet, one per NFT, fixed per wallet, and "base plus voting power". The art Rounds used the last one: a wallet with at least 1 Yellow vote at the snapshot gets 100 + its votes. Zero Nouns means zero votes. Max 25 votes per entry. You cannot vote for your own entry (same address only).

**The problem they hit.** A 0.0069 ETH Noun buys 101 votes in a Round that pays up to 0.25 ETH. Their own audits (in the repo) flag clusters of wallets voting together in Comic Strips (Oct 1) and Propaganda (Oct 24). Four wallets in one Propaganda cluster bought auctions #958, #959, #961 and #962 at reserve in late Sep and early Oct. They found a submitter voting from a second wallet. Auction sales were busiest during the Rounds (Sep) and near zero since they ended. Likely linked, not proven.

**Other funding (props, not Rounds):**

| Prop | Date | Ask | Result |
|---|---|---|---|
| #32 Yellow in The Lobby (trivia prizes, Farcaster mini app) | 23 Oct 2026 | 0.25 ETH | Passed |
| #25 Paint FarCon Yellow (live art at FarCon Rome) | 27 Apr 2026 | 1.60 ETH | Passed |
| #24 Farcaster native culture at FarCon Rome | 22 Apr 2026 | 2.00 ETH | Failed |
| #27 Yellow at Words In Motion 2026 | 31 May 2026 | 0.37 ETH | Failed |
| #21 Yellow Squad animated series (6 months) | 10 Feb 2026 | 1.80 ETH upfront | Passed |

Pattern: small, concrete asks from known artists pass. Event and travel asks over ~1.5 ETH are split.

## 5. GitHub: Yellow-Collective

One public repo: [yellow-collective](https://github.com/Yellow-Collective/yellow-collective).

| Item | Fact |
|---|---|
| What | The whole yellowcollective.art site: auction, bids, props, votes, treasury, Rounds, Nouns metagov, Zora content coins, profiles. |
| Stack | Next.js 15, React 18, wagmi 0.12, viem 2, RainbowKit, Postgres (pg), Farcaster mini app SDK and quick-auth, Zora ZDK, Pinata. Hosted on Vercel, DB on Railway. |
| Base | Forked from neokry/noun-site (Nouns Builder template). |
| License | GPL-3.0 |
| Created / last push | 5 May 2026 / 27 Oct 2026 (vote comments as Markdown). Active weekly. |
| Stars | 0 |

**Reusable for ZAO:**
- The Rounds module (`data/rounds.ts`, `components/rounds/*`): prompts, submissions, image and video uploads, timelines, four voting strategies, snapshot block, per-entry cap. Closest thing to a ready contest engine on Base.
- `.agents/skills/round-voting-audit`: a skill that pulls a Round's votes and flags self-votes and wallet clusters. Useful if ZAO ever runs voted contests.
- Farcaster mini app setup (manifest, quick-auth, notifications).
- Note: GPL-3.0. Copying code means our copy must be GPL too.

**Watch-outs in that repo:** the README and `.env.sample` have unresolved git merge markers. Audit files in `output/audits` publish wallet-to-Farcaster links and their Railway project and host IDs. Do not copy that habit.

## 6. Takeaways for The ZAO

1. **Buy one, it costs less than lunch.** 0.0069 ETH at auction gets ZAO a seat, a DAO vote, and 101 votes in each Round. Do not buy on OpenSea at 0.1235. Zaal places the bid himself from the ZAO wallet.
2. **Enter the Rounds as artists, not as voters.** The prompts (poster, stickers, comic, physical art) fit ZAO artists. Prizes are 0.10 to 0.25 ETH for 1st and a Yellow Noun for 6th to 10th. Rounds are paused right now; watch /yellow for the next one, or request a music Round at /rounds/request.
3. **Copy the format, fix the voting.** Weekly prompt, 1 week submit, 1 week vote, CC0, top 10 paid. But "own 1 token = 100 votes" invited wallet farming. For ZAO, use one vote per verified Farcaster account or a judges plus community split.
4. **A prop is the bigger prize.** Small, specific artist asks pass (0.25 to 1.8 ETH). A ZAO x Yellow music prop, for example a ZAOstock Yellow stage or a "Yellow Sound" Round, needs 4 votes to submit, so it needs a sponsor holder or 4 Nouns (4 auctions at reserve, about 0.028 ETH).
5. **The Lobby link.** Prop #32 funds Yellow trivia in The Lobby, a Farcaster mini app. Same kind of partner ZAO could pitch.

Not confirmed: OpenSea listing count and last secondary sale; past Round winner names and paid amounts (not shown on the site).

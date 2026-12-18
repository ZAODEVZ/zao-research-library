---
topic: dev-workflows
type: research
status: research-complete
last-validated: 2026-10-19
superseded-by:
related-docs: ""
original-query: "Zaal DM: research all of Will Binns repos"
tier: STANDARD
---
# 1901 - Will Binns (wbnns): all 206 repos, read for The ZAO

Zaal, 18 Oct: "Research all his repos". github.com/wbnns, farcaster.xyz/wbnns (fid 12144, 6.9k followers).

**Who:** ran bitcoin.org, led teams at Coinbase, editor of Mastering Bitcoin and Mastering Ethereum, now founder of MRU Space. Lives in the Azores. Builds small tools that do one thing, most of them around Base, Farcaster, Discord and Telegram.

**The count:** 206 repos. 54 his own, 152 forks. Of the forks, almost all are copies of other projects (Bitcoin, Ethereum, Optimism, Uniswap, NASA and remote sensing from older jobs). They show where he worked, not tools to use. The useful part is his own work, plus 3 forks.

## Use now (fits something we are doing this week)

| Repo | What it does | For us |
|---|---|---|
| zensocial (13★, Python) | Post to Bluesky, Farcaster and X from Telegram | ZAO Music socials: Zaal posts from TG once, it lands on three platforms. Answers "what's next for socials" |
| qcaster (11★, Python) | Queue posts and simulcast to Farcaster and X | Same, with a queue: the weekly mix-link drop and newsletter posts on a schedule |
| farcord (Ruby) | Copies Farcaster posts into a Discord channel | ZM Discord gets the /zao and /music casts without anyone copy-pasting |
| no-dm-discord, disable-dm-discord-guild (Python) | Stops members DMing each other in a Discord server | Scam guard for the new ZM Discord before it grows |
| meliora (Python) | Discord server insights | Who is active in ZM Discord, for the Monday review |
| mercury (Python) | Weekly summary of GitHub activity posted to Notion | Zaal's Monday "review of the upcoming week": the week's ZAO DEVZ commits and PRs in one post |
| hearwrite (Python) | Live transcription with speaker names, CPU only | Our call notes: today whisper.cpp gives no speaker names |
| corax (Shell) | Pings you when one of your agents needs you | ZOE and the orchestrator: "Claude is waiting for your input" pings go to one place |

## Worth a look (fits a plan, not this week)

| Repo | What it does | For us |
|---|---|---|
| client (fork) | Snapshot of the Farcaster client, web and mobile, without the wallet | ZAO Social on Hypersnap: a full client to start from instead of building one |
| create-privy-pwa (fork) | Privy sign-in in an installable web app | ZAO Start uses Privy already; shows the install-to-home-screen part |
| openwork, aspire (Solidity) | A todo list kept onchain on Base, so people see what you work on | ZAOcowork cards as a public record of contribution, next to Respect |
| basehub (MDX) | Reference on Base written for AI agents | Context for our bots when they touch Base |
| home (fork) | Open source home for your money on Base | Not now |
| flaskframe, a-frame-in-100-lines, zora-mint-frame | Farcaster frames: polls, galleries, free Zora mints | Mini apps for ZAOstock or WaveWarZ votes on Farcaster |
| cw, cx (Python, TypeScript) | Run several Claude Code sessions side by side; a Claude extender | How we work on many repos at once |
| google-docs-to-markdown (fork) | Google Docs to Markdown | Newsletter drafts from Docs into Paragraph |
| weaver (Python) | Export Telegram chat titles to CSV | A list of every ZAO Telegram group for the bot rollout |

## Skip

- submit-to-hacker-news, ohm, omarchy, fprime, spacearray: his own interests, nothing for us.
- Base and Ethereum scripts (base-indexer, base-scripts, aiwa, meng, voodoo, superchaintokens, base-bridge-validator, base-rank, first-and-based, evm-scripts, web3eth, Ruby wallets): old dev tools, 2023 to 2024.
- 2019 to 2022 forks: Bitcoin Core, bitcoin.org, Optimism, Uniswap, Aave, Solana, Stacks, NASA and remote sensing. Background, not tools.

## If we reach out

He is a fit for ZAO Start and ZAO Social: he has a Farcaster client snapshot, posts across Farcaster, X and Bluesky from Telegram, and has run large public projects. An ask that fits him: a review of ZAO Start's onboarding, or using zensocial for ZAO Music.

Before using any repo: check its licence (not checked here) and when it last ran.

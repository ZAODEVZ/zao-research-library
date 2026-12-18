---
topic: business
type: research
status: research-complete
last-validated: 2026-10-27
superseded-by:
related-docs: "1957"
original-query: "Zaal, DM 22426-22429 (27 Oct): 'Let's build it. Do research on inprocess, it's a Zora fork. And research sweetman'"
tier: STANDARD
---
# 1958 - In Process (a Zora fork) and sweetman: the base for ZAO photo minting

**Verdict: USE In Process as the base for the ZAO photo minting build, instead of Manifold (doc 1957). Who: IMan builds a small ZAO mint page on the In Process API; Zaal owns the ZAO collection wallet. Done when one ZAO photo is minted on Ethereum mainnet through In Process and shows on its collective timeline. First step: ask sweetman how mainnet gas is paid through the API.**

From IMan, Tue 27 Oct 2026. Read from the In Process repos and docs on GitHub (sweetmantech), 27 Oct 2026.

## What In Process is

- **"A timeline for artists"**, by the artist LATASHÁ, built by sweetman. Artists upload work in progress (photos, demos, sketches, video, writing) and mint each one as a "moment" onchain. Every artist's moments also land on one shared Collective Timeline.
- **A Zora fork.** The contracts repo (`in-process-protocol`) is the Zora Protocol monorepo: Zora 1155 contracts, protocol rewards, protocol SDK. So moments are ordinary ERC-1155 tokens that Zora-style tools and marketplaces read.
- **Open source, MIT.** Web app, API, indexers, docs and agent skills are all public on github.com/sweetmantech (repos updated 21 to 23 Oct 2026, so it is actively built).
- **Live:** web at inprocess.world, API at api.inprocess.world/api. Clients for Web, Telegram and SMS.

## Why it fits what Zaal asked for

| Need | In Process |
|---|---|
| Mint photos on **Ethereum mainnet** | Yes. The factory, fixed-price sale and ERC-20 minter are deployed on Ethereum (chain 1), Base and Base Sepolia |
| Low cost | **Mint fee is zero** ("no mint platform fee ... to support artists"). Mainnet gas is about 1 to 2 cents a mint today (doc 1957) |
| Our own collection | Yes: create a collection, then add moments to it |
| Pay the artist | Price per moment, paid straight to the artist's wallet, or **splits** (2+ wallets, must sum to 100%) |
| Build on it | Full API: upload to Arweave, create moment (single or batch), simulate first, collect, airdrop, comments, timeline, payments, stats |
| ZAO style | A shared timeline of artists' process fits the ZAO better than a plain NFT shop |

## How the build would work

1. Zaal signs in on inprocess.world and makes a ZAO API key (Manage, API keys). The key stays in our env files, never in a repo.
2. ZAO mint page: pick a photo, add title and story, set price and edition size.
3. The page uploads the photo to Arweave (`POST /upload`), then creates the moment (`POST /moment/create`) with `chainId: 1` on the ZAO collection. `POST /moment/create/simulate` runs first to check inputs and gas.
4. Splits when a photo has a photographer and the ZAO both earning.
5. The moment shows on the ZAO's timeline and the collective one; collectors mint from there.

## Open questions (ask sweetman before building past step 2)

- **Who pays mainnet gas through the API?** `moment/create` says "no signature is required" and the API has smart wallet endpoints, so In Process may sponsor or route gas through a smart wallet. Default chain is Base; mainnet is a `chainId` option. Not confirmed for mainnet.
- **Auth:** the API intro says creating moments needs an `x-api-key`; the OpenAPI entry for `moment/create` lists no security. Treat it as needing a key.
- **Platform cut on sales:** mint fee is zero; a cut on collects or Zora-style protocol rewards is not stated in the docs read.

## Who sweetman is

- **sweetman.eth / sweetmantech on GitHub**, "full stack software engineer". Builds open tools for creators onchain.
- Past work: Mint Songs V2 rebuilt on Zora V3, Onchain Albums (smart wallets for musicians), a Zora Rewards Leaderboard (self-reported $311k+ creator revenue tracked), npm packages for onchain music metadata, several ETHGlobal Zora projects (zorafm, onchain playlists).
- Now: In Process (with LATASHÁ) and Recoupable (research.recoupable.dev, music industry research).
- **For the ZAO:** a music-first onchain builder whose stack is open and MIT. A good person for Zaal to talk to directly about a ZAO collection, mainnet gas and a ZAO client of In Process.

## Status

Not built yet. Needs: Zaal's In Process sign-in and API key, and sweetman's answer on mainnet gas. IMan can build the mint page against Base Sepolia (the API's dev default) in the meantime.

## Sources

- https://github.com/sweetmantech/in_process_web (README)
- https://github.com/sweetmantech/in_process_docs (protocol/protocol-deployments.mdx, configuration/splits.mdx, api-reference/introduction.mdx, api-reference/openapi.json)
- https://github.com/sweetmantech/in-process-protocol
- https://vote.optimism.io/retropgf/3/application/0xb736895db321cd99558c9b3c039fb03442e2fd2cfa95c95e1dd13a2d611fada7
- https://paragraph.xyz/@sweetman/zora-🤝-mint-songs
- https://www.npmjs.com/~sweetman.eth
- https://ethglobal.com/showcase/in-process-shi42

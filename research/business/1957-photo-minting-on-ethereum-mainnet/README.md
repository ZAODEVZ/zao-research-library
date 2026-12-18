---
topic: business
type: research
status: research-complete
last-validated: 2026-10-27
superseded-by:
related-docs: "142, 147, 407, 1033"
original-query: "Zaal, DM 22403/22404: a photo minting platform for the ZAO, 'I wanna mint photos on eth main net'"
tier: STANDARD
---
# 1957 - Minting ZAO photos on Ethereum mainnet: build or use what exists

**Verdict: TEST Manifold Studio on Ethereum mainnet, with our own ZAO contract. Who: Zaal owns the wallet and signs; IMan prepares photos, titles and metadata and writes the how-to. Done when one ZAO photo is minted on mainnet from the ZAO contract and the real cost is written back into this doc. Do not build our own platform now: it does nothing for a first drop that Manifold doesn't already do for free.**

From IMan, Tue 27 Oct 2026.

## The short answer

- **Mainnet is cheap right now.** Gas read live on 27 Oct 2026 (block 26283842): about 0.053 gwei, ETH about $2,311. One mint costs about one or two US cents in gas.
- **The platform fee is now the bigger cost, not gas.** Pick the tool by fee and by who owns the contract.
- **Manifold gives us our own contract for free** and is still live on mainnet. Zora has moved to coins on its own chain, Rodeo shut down in March 2026, OpenSea takes 10% of primary sales.

## Gas cost per action on mainnet

Gas amounts are typical ranges for these contract types, not measured on our contract. Dollar figures at ETH $2,311.

| Action | Gas used (approx.) | At 0.053 gwei (today) | At 0.5 gwei | At 2 gwei (busy day) |
|---|---|---|---|---|
| Mint one photo (new token) | 100k to 150k | $0.01 to $0.02 | $0.12 to $0.17 | $0.46 to $0.69 |
| Collector mints a copy (1155 edition) | 60k to 100k | under $0.02 | $0.07 to $0.12 | $0.28 to $0.46 |
| Deploy our own contract | 1M to 3M | $0.12 to $0.37 | $1.16 to $3.47 | $4.62 to $13.87 |
| Mint 100 photos one by one | ~12M | ~$1.50 | ~$14 | ~$55 |

Gas moves hour to hour. Check https://etherscan.io/gastracker before a drop and mint on a quiet hour.

## The options

| Option | Mainnet? | Our own contract? | Fee | Status Oct 2026 | Verdict |
|---|---|---|---|---|---|
| **Manifold Studio** | Yes | Yes, owned by Zaal's wallet | Creating contracts and minting 1/1s, batches and airdrops: no Manifold fee. Collectors on claim pages pay a flat fee per token (last published 0.00069 ETH, about $1.59; confirm on the claim page) | Live | **TEST** |
| Highlight | Yes | Yes | Buyer-side fee; current amount not found | Live, generative-art focus | WATCH |
| OpenSea Studio | Yes | Yes | 10% of primary sales; no fee to create a drop | Live | SKIP: 10% is high for a community drop |
| Zora | Unclear for new mainnet NFTs | Yes (1155) | 0.000111 ETH per mint (older figure) | Moved to coins on its own L2; NFT docs now on a legacy subdomain | SKIP for mainnet |
| Rodeo (Foundation) | No, it was on Base | No | n/a | Shut down 27 Jan to 10 Mar 2026; Foundation sold to Blackdove | SKIP |
| Build our own | Yes | Yes | Gas only | We would maintain it | Later, if Manifold limits us |

## Why Manifold

1. **The contract is ours.** Zaal's wallet deploys and owns it, so the collection lives on as "The ZAO" no matter what happens to Manifold. That was the problem with Rodeo and is the risk with any platform contract.
2. **No platform fee for what Zaal described.** Minting his own photos (1/1s or batches) and airdropping them is free apart from gas.
3. **It already handles the hard parts:** image upload and permanent storage, metadata, royalties, claim pages for collectors.
4. **Lowest overhead.** Nothing new to build or host. What does it do that Claude Code or Codex can't? It gives a tested, audited mint contract and a collector page today; writing and auditing our own contract is weeks of work and the risk is ours.

## What IMan would build (only after the test)

Small, and only on top of the Manifold contract:

1. **A photo prep script.** Takes a folder of photos (for example the ZAOstock 3 Oct set), checks size and format, names them, writes title, photographer, date and event into a sheet that matches Manifold's batch upload.
2. **A ZAO mint page.** One page on a ZAO site that shows the collection and links each photo to its Manifold claim page. No wallet code of our own.
3. **A how-to for Zaal**, five steps with screenshots, so he can mint the next set himself.

Building our own platform (own ERC-1155 contract with OpenZeppelin, IPFS or Arweave storage, our own mint page with wallet connect) only makes sense if we need something Manifold can't do, such as minting tied to WaveWarZ or ZABAL. That would be its own doc.

## Before any photo is minted

- **Rights.** Only mint photos where the photographer said yes in writing. For community photos (for example Ed Pinkham's ZAOstock set) we still need his originals and his OK.
- **Full-size files.** Phone and Facebook copies are too small; get the originals.
- **One test first.** One photo, record the real gas and any fee, then the batch.

## Steps for the test (Zaal signs, IMan guides)

1. Zaal opens Manifold Studio with the ZAO wallet and creates an ERC-1155 contract on Ethereum (name: The ZAO, or the name he picks).
2. IMan hands over one photo with title and description.
3. Zaal mints it at a quiet gas hour.
4. IMan records the gas used and the cost here, then preps the full set.

## Sources

- Live gas: Ethereum JSON-RPC eth_gasPrice via https://ethereum-rpc.publicnode.com (27 Oct 2026)
- ETH price: https://api.coingecko.com/api/v3/simple/price?ids=ethereum&vs_currencies=usd (27 Oct 2026)
- Manifold fees: https://forum.manifold.xyz/t/how-does-manifold-make-money/2280
- Manifold Studio: https://docs.manifold.xyz/manifold-studio
- Manifold batch minting: https://docs.manifold.xyz/v/manifold-studio/references/batch-minting
- OpenSea drops fees: https://support.opensea.io/en/articles/8867061-drops-faq
- OpenSea Studio: https://opensea.io/blog/articles/introducing-opensea-studio
- Zora fee and L2 move: https://insights4vc.substack.com/p/zora-redefining-value-in-digital
- Rodeo shutdown: https://www.mexc.com/news/583760
- Highlight on Ethereum: https://www.theblock.co/post/241179/generative-art-platform-highlight-launches-on-ethereum
- Gas tracker: https://etherscan.io/gastracker

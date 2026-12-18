---
topic: hypersnap-snap-token-cassie-bridge
type: research
status: draft
last-validated: 2026-11-04
related-docs: [2414]
original-query: "Zaal 4 Nov 2026: we need to research the $Snap token that cassie made, she made it with cool features like being able to use it to bridge over to other chains too that i dont think others have explored yet"
tier: standard
---
# 2415 - $SNAP (Hypersnap, by Cassie Heart): a token that lives on the Farcaster fork and claims out to any EVM chain
**Verdict:** STUDY and BORROW the design for Sparkz/Embers points (earned per FID for real work, claimed to a wallet by Merkle proof). Do not hold or wire in SNAP itself: thin market, bridge not live past Ethereum yet.
From IMan, 4 Nov 2026

## What it is
- Cassie Heart (ex Merkle Manufactory, built Snapchain, founder of Quilibrium) forked Farcaster's Snapchain into Hypersnap. Token proposed in FIP 19, farcasterorg discussions, 24 Mar 2026. Farcaster said on 15 Apr it issues no token; SNAP is Hypersnap's.
- The token is native to the Hypersnap chain: balances sit per FID in the protocol state, not in an app contract. The Ethereum ERC-20 is the wrapped copy.

## On chain (read live 4 Nov 2026)
| Item | Value |
|---|---|
| Ethereum contract | 0x49b5a631f54927c0007232844f06fe18cbf69786, name "Hypersnap", symbol SNAP, 6 decimals |
| Type | upgradeable proxy; implementation 0xe9a747d64790d3ed0b647455b2f7503636f5e98a, verified as `HypersnapBridge` |
| Supply on Ethereum | 51,813,482 SNAP (the claimed retro tokens) |
| Other chains | none found: no code at that address on Optimism, Base or Arbitrum |
| Market | $0.00196, liquidity $6.2k, 24h volume $1.4k, ~10,146 holders (Uniswap v4 SNAP/ETH) |
- Total supply is not settled in public: hypersnap.org lists 200B fixed with a 200M retro pool; FIP comments float 2B and 37B. Retro claims closed 31 Oct (Cassie cast, ZAOOS doc 2666).

## The bridge, the new part
- Its own design, not LayerZero, Wormhole or Superchain interop. The token contract is the bridge.
| Direction | How |
|---|---|
| Out (Hypersnap to EVM) | user sends `TOKEN_LOCK` with a `destinationChainId`; a Merkle root is posted; user calls `claim(...)` with a proof, wrapped SNAP mints to any wallet |
| In (EVM to Hypersnap) | `burn(amount, hypersnapRecipient)`; credited to the FID after 64 confirmations, no user message needed |
| Fee / minimum | 0 fee, 1 token minimum; proof check is about 30 Keccak hashes on the EVM |
- One contract per chain, same flow on all of them, keyed to the FID not the wallet. That is what Zaal means, and it is new.
- Trust points: roots are signed by an owner key (`ownerSig`), the owner can pause and upgrade. Outbound needs Hypersnap epoch 1, which was not built in the code as of 13 Oct.

## What ZAO can use for Sparkz / Embers points
| SNAP idea | ZAO version |
|---|---|
| "Proof of work" = useful work, not hashing (50% node data, 20% growth, 30% app use) | Embers earned for shows, votes, fractal attendance |
| Reciprocal engagement with credible users, log-capped per pair | stops two friends farming each other |
| 100 receipts per user per app per epoch | daily cap per member |
| Points live per FID, claim to a wallet by Merkle proof on the chain the member picks | members sign their own claim; root posted by the ZAO multisig, no private key in any server |

## Could not verify
- hypersnap.org did not load; supply figures come from search snippets and FIP comments.
- Who holds the owner key; whether any non-Ethereum bridge contract exists; the epoch 1 date.

Sources: https://github.com/orgs/farcasterorg/discussions/19, https://etherscan.io/address/0xe9a747d64790d3ed0b647455b2f7503636f5e98a#code, https://www.geckoterminal.com/eth/pools/0x72a70a747a8390caf1aad3fb1de3564b55871f137539e498d30f02b1167742ea, https://nickysap.substack.com/p/the-first-farcaster-token-isnt-coming, https://www.bitget.com/news/detail/12560605366841, https://github.com/bettercallzaal/ZAOOS/pull/3930

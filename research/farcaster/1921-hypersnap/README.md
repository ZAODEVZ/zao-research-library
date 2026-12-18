---
topic: farcaster
type: research
status: research-complete
last-validated: 2026-10-23
superseded-by:
related-docs: "1905, 1922, 1924"
original-query: "Zaal DM 21604: research hypersnap, what did u learn; DM 21620: research more there"
tier: STANDARD
---
# 1921 - Hypersnap: the community-run Farcaster network

From IMan, Fri 23 Oct 2026. Zaal asked what we learned about Hypersnap, then asked for more. Zaal's own deeper doc is ZAOOS doc 2666 (with the 17 Oct addendum, ZAOOS PR 3988); this doc is the short version plus what is new.

## The short version

- **What:** a fork of Farcaster's Snapchain. It speaks the same wire format, so Farcaster apps and accounts (FIDs) work on it as they are.
- **Who:** no company, no VC, no single owner. Felirami builds and runs hypersnap.org; the code is open at github.com/farcasterorg. Quilibrium (Cassie) runs the public read node.
- **Size:** the public read node haatz.quilibrium.com reports Snapchain version 0.13.5 and 3,349,454 FID registrations.
- **For ZAO:** the same identity works on both sides of the Farcaster split, so Hypersnap is our hedge. Keep Neynar plus the haatz read node, as doc 2666 decided.

## How it works

- **Identity:** every account is an FID made by the IdRegistry contract and owned by a wallet (the custody address). Posts are signed by app keys from the KeyRegistry. So a new user needs a wallet first (see doc 1905, ZAO Normie with Privy).
- **Nodes:** validator nodes take part in consensus and make blocks (MalachiteBFT); read nodes follow the chain and serve the API. Networking is libp2p.
- **Running one:** docker compose. A new node downloads snapshots and catches up in up to about 2 hours. hypersnap.org has a bootstrap script, port map, runbook and live status.
- **API:** HTTP API compatible with Farcaster v2: users, casts, feeds, channels, reactions, follows, notifications, usernames, signers, onchain events, blocks and mutes, batch reads, search. Also webhooks, mini app notifications, and EIP-712 and JSON Farcaster Signatures for signed operations. 44 doc pages, last synced 4 Jun 2026.

## Clients on Hypersnap

| Client | What it is |
|---|---|
| Quilcast (quilcast.com) | Small open client on Quilibrium's Hypersnap network, keys stay in the browser |
| Quorum by Arca (github.com/arcabotai/hypersnap-web) | Browser client; the custody wallet authorizes a scoped Ed25519 app signer through Hypersnap's gasless KEY_ADD |
| fatline (github.com/jpfraneto/fatline) | Your own node and client in three commands, plus a USDC launchpad where apps pay for their own servers. MIT |

## Token

Unclear. hypersnap.org says no token sale, but its navigation links a "$SNAP" page with no details. In April 2026 Farcaster said it will not issue a token and that the market's token talk was about Hypersnap. Recommendation: stay away from any token until it is clear.

## Open questions for Zaal

- Run our own read node (the neutral hedge in doc 2666), or keep using haatz?
- Balaji's $2,048 prize for a Snapchain read node plus client tutorial (from doc 2666): a ZAO DEVZ entry?

## Sources

- hypersnap.org and hypersnap.org/docs
- github.com/farcasterorg/hypersnap, deepwiki.com/farcasterorg/hypersnap
- quilcast.com, github.com/arcabotai/hypersnap-web, github.com/jpfraneto/fatline
- https://www.bitget.com/news/detail/12560605366841 (Farcaster: no token)
- ZAOOS doc 2666 and PR 3988

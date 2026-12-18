---
topic: hats-data-off-ipfs-and-tree-export
type: research
status: draft
last-validated: 2026-11-24
related-docs: [2403, 2412, 2444, 150, 152]
original-query: "Zaal DM 27651-27655 (24 Nov 2026): we should move all this data off ipfs too. Review our zao research and find other tools we can connect up for saving data of hats, or if we should just keep using ipfs but make it so we can actually read the data there. Review how hats protocol imports and exports hats trees."
tier: standard
---
# 2546 - Hats data off IPFS: what tree 226 stores, why names break, and how to keep it readable

**Verdict:** KEEP the IPFS pointers onchain, STOP depending on the Hats team's Pinata account. Three moves, no transactions needed for the first two:
1. **Backup (done 24 Nov):** every name and image of tree 226 (129 details files, 22 images, 0 missing) is saved in zao-hats `data/`, with `data/tree-226.json` as one readable file. It is local for now; it goes on GitHub when zao-hats gets a repo.
2. **Pin the same files ourselves.** The CIDs are content hashes, so the same bytes pinned anywhere give the same CID. The 132 `ipfs://` pointers onchain keep working, and start loading on public gateways too.
3. **New hats skip IPFS for names.** zao-hats already writes the name as plain text onchain (4 hats so far, incl. Zoostr). Images go to an https URL we host.

From IMan, 24 Nov 2026

## What tree 226 stores today (read onchain 24 Nov)

| Item | Count | Where it lives |
|---|---|---|
| Hats | 136 | Hats contract on Optimism, `0x3bc1...d137` |
| Hat details (name, description, roles) | 132 as `ipfs://` JSON, 4 as plain text | IPFS, pinned only by the Hats team |
| Images | 22 unique, all `ipfs://` | same |

Each details file is about 200 bytes of JSON:
`{"type":"1.0","data":{"name":"Performer","description":"","responsibilities":[],"authorities":[],"eligibility":{...},"toggle":{...}}}`

## Why names fail to load

- 12 CIDs tested on 4 gateways: **gateway.pinata.cloud 12 of 12, ipfs.io 0, dweb.link 0, w3s.link 0.** Only the Hats team's Pinata account holds these files. Nobody else on the IPFS network has a copy.
- The Hats app reads through its own Pinata gateway with a private token (`hats-anchor-app` `libs/utils/src/image/ipfs.ts`, `ipfsUrl()`), and pins with Pinata's `pinJSONToIPFS`. The public Pinata gateway we fall back to is rate limited, which is the "names filling in..." stall.
- Risk: the Hats app was last pushed 14 Apr 2026 (doc 2412). If the team stops paying Pinata, the 132 names go blank everywhere. The onchain hats keep working, only the words and pictures vanish.

## How Hats imports and exports trees

- In the Hats app, **Edit Mode > Export** saves a JSON file of your *draft changes*, not the whole tree. Someone else imports it into the *same tree* to see the proposal. (Hats docs, "Drafting, Exporting, and Deploying Tree Changes".)
- **Export call data** gives the transaction to paste into a Safe or DAO proposal. Target is the Hats contract.
- So Hats export is a change-proposal format, not a backup and not a way to move a tree to another chain. For the Base move (doc 2403 plan), the source of truth is our own `tree-226.json`, replayed with `batchCreateHats` on the new chain, then wearers re-minted.

## Options for where the data lives

| Option | Readable without Hats? | Cost | Onchain change? | Call |
|---|---|---|---|---|
| Plain text name onchain | Yes, any explorer | a few cents of extra gas per long name | Only for new or renamed hats | **USE** for all new hats (zao-hats does this) |
| Our own copy (`zao-hats/data`, GitHub once the repo exists) | Yes | free | No | **USE**, copy done, refresh with the tree |
| Pin the same CIDs ourselves (Pinata free tier, Storacha, or a Filebase bucket) | Yes, on public gateways | free at this size (under 1 MB total) | No | **USE**, next step |
| Arweave / Irys, pay once forever (docs 150, 152) | Yes | cents for 1 MB | Yes, new pointers per hat (132 txs or a batch) | **SKIP** for now, the pin move gets the same result without txs |
| Q Storage (doc 2444) | Yes if public bucket | price only inside QConsole | Yes | **SKIP**, same reason |
| Images as https URLs we host | Yes | free | Yes, per image (22) | **USE** for new images; old ones keep their pinned CID |

## Next steps

1. Pin the 132 details files and 22 images from `zao-hats/data` to a pinning service under a ZAO account. Check one CID on ipfs.io afterwards. Needs a ZAO pinning account (IMan sets it up).
2. zao-hats: read names from our own copy first, gateways second, so the editor never stalls.
3. Re-export `tree-226.json` after each round of edits (script in zao-hats).
4. When the tree moves to Base, build the new tree from `tree-226.json` with plain-text names and https images, so the new tree has no IPFS dependency at all.

## Sources
- Onchain read of tree 226 via `viewHat`, Optimism, 24 Nov 2026.
- Hats-Protocol/hats-anchor-app `libs/utils/src/image/ipfs.ts` (pinJson, ipfsUrl).
- Hats-Protocol/docs `using-hats/drafting-exporting-and-deploying-tree-changes.md`.
- ZAO docs: [2403](../2403-hats-protocol-and-the-zao-hats-tree/), [2412](../2412-hats-protocol-who-still-uses-it/), [2444](../../infrastructure/2444-q-storage-quilibrium-tech-tree/), [150](../../_archive/150-arweave-permanent-music-storage/), [152](../../music/152-arweave-ecosystem-deep-dive/).

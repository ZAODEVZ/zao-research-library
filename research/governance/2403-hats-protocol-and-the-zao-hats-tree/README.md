---
topic: hats-protocol-and-the-zao-hats-tree
type: research
status: draft
last-validated: 2026-11-03
related-docs: [942, 975, 1994, 2402]
original-query: "Zaal DM 23543-23545 (3 Nov 2026): Research hats protocol. Check out hats.thezao.com. For each of those projects suggest to me what stage it's at."
tier: standard
---
# 2403 - Hats Protocol: what it is, what the ZAO tree at hats.thezao.com already holds (68 hats, 102 worn, Zaal wears 13, IMan none), and how it plugs into the six Sparks
**Verdict:** USE, it is already ours. hats.thezao.com redirects to the ZAO tree (tree 226 on Optimism), built as an org chart of the whole ZAO: Governance Council, artist roles, regions, ZAO 101, Fractals, WaveWarZ, Festivals, Newsletter, Cards, Student $LOANZ, Calendar, COC ConcertZ, MIDI-ZAO-NKZ, LTAW3 and four "Future Project" placeholders. Three of the six Sparks already have a hat (COC ConcertZ, ZAO Fractals, ZAO FESTIVALS), three do not (ZAO DEVZ, IMan Afrikah, ZABAL). Almost every manager hat is empty or worn by Zaal alone; IMan wears nothing. First moves: mint IMan the Developer hat and the empty ZAO FRACTALS Manager hat, rename two "Future Project" hats to ZAO DEVZ and ZABAL, and let Sparkz read a Spark's team from its hat instead of a Supabase row. The protocol is free; gas on Optimism is cents.
From IMan, 3 Nov 2026

## What Hats Protocol is, in six lines
1. A hat is a role: responsibilities, permissions, pay. Onchain it is a non-transferable ERC-1155 token. Wearing a hat = holding balance 1. You can renounce a hat, never transfer it.
2. Hats sit in a tree. The top hat is the root (here "ZAO"). Every hat above you is your admin and can mint, revoke or edit your hat.
3. Eligibility decides who may wear a hat; toggle decides whether the hat is switched on. Each is an address: a person's wallet ("manual") or a module contract (allowlist, ERC-20 or NFT holding, staking, JokeRace election, and so on).
4. A hat unlocks things outside the protocol through token gates: Telegram and Discord via Collab.Land or Guild.xyz, private GitHub repos and Google Workspace via Guild, Snapshot voting weight, Safe multisig signing via Hats Signer Gate, Charmverse spaces.
5. One contract, same address on every chain (https://optimistic.etherscan.io/address/0x3bc1A0Ad72417f2d411118085256fC53CBdDd137): Ethereum, Optimism, Base, Arbitrum, Polygon, Gnosis, Scroll, Celo. No protocol fee. Hat ids are 256-bit: 4 bytes tree id, then 16 bits per level, so 226.1.1.13 is a real id, not a label.
6. App: app.hatsprotocol.xyz. Docs: docs.hatsprotocol.xyz. A modules registry holds community-built eligibility and toggle contracts.

## The ZAO tree, read from the contract on 3 Nov 2026
Tree 226, Optimism. 68 hats, 102 hat balances in total. "manual" means Zaal's wallet (the Configurator) decides by hand. "module" means a claims or allowlist contract decides (the exact module was not identified; the artist, region and Fractal member hats use one each).

```
226 ZAO (top hat) 1/1, immutable
  226.1 Configurator 2/5
    226.1.1 Governance Council 0/1
      .1 Community 0/0
        .1 Community Manager 1/1 (Zaal)
          .1 Audio Artist 2/1000, module    .2 Visual Artist 3/1000, module (Zaal is one)
          .3 Entrepreneur 67/1000, module   .4 Developer 1/1000, module (Zaal)
      .2 Location 0/0
        .1 Location Manager 1/1 (Zaal)
          ANON 0, North America 0, South America 1, Europe 0, Africa 0, Asia 0, Australia 0 (each /1000, module)
      .3 ZAO 101 0/0
        .1 ZAO 101 Manager 1/1 (Zaal): Quests 0/1, Historian 0/1, Content Creator 3/10 (Zaal is one)
      .4 ZAO Fractals 0/0
        .1 ZAO FRACTALS Manager 0/1: ZAO FRACTAL Community Member 0/1, module
      .5 Wave WarZ DAO 0/0, eligibility Zaal's wallet
        .1 Wave WarZ DAO Manager 1/1: WaveWarZ V1 0/1, V2 0/1, Participants 0/1
        .2 New Hat 0/1 INACTIVE (toggled off by Zaal)
      .6 ZAO FESTIVALS 0/0
        .1 ZAO FESTIVALS Manager 1/1 (Zaal): ZAO-PALOOZA 0/0, ZAO-CHELLA 0/0
      .7 ZTalent Newsletter 0/0
        .1 Manager 0/1: Community Newsletter 0/1, Writer 3/10 (Zaal is one), Editor 0/1
      .8 ZAO Cards 0/0
        .1 Community Manager 0/1: ZAO-PALOOZA Edition Cards 0/1    .2 Creative Director 1/1
      .9 Student $LOANZ 0/0
        .1 $LOANZ Managers 3/3 (Zaal is one): $LOANZ Officer 0/1
      .10 ZAO Calendar 0/0
        .1 Calendar Manager 1/1: Raiding Squad 0/10
      .11 Future Project 3 0/1    .12 Future Project 4 0/1
      .13 COC ConcertZ 1/1
      .14 MIDI-ZAO-NKZ 0/1
        .1 Zen-Sai 1/1: Master Producer 1/1    .2 Zen-Sai 0/1 INACTIVE (duplicate, toggled off)
      .15 Let's Talk about Web 3 0/1
        .1 Season 1 0/1    .2 Season 2 0/1: Hosts 3/3 (Zaal is one), Guests 0/10, S2 Hosts 0/3    .3 Season 3 0/1
      .16 Future Project 1 0/1    .17 Future Project 2 0/1
    226.1.2 Governance Council Members 3/5 (Zaal is one)
```

**Who wears what.** Zaal's wallet (0x7234...E9Af) wears 13 hats: Configurator, Community Manager, Visual Artist, Entrepreneur, Developer, Location Manager, ZAO 101 Manager, ZAO 101 Content Creator, ZAO FESTIVALS Manager, ZTalent Newsletter Writer, $LOANZ Managers, LTAW3 Season 2 Hosts, Governance Council Members. IMan's wallet (0x70d2...A118) wears none. The other wearers (67 Entrepreneurs, 2 Audio Artists, the Governance Council Members, Calendar Manager, Cards Creative Director, COC ConcertZ, Zen-Sai, Master Producer, the other $LOANZ Managers and LTAW3 hosts) are addresses the contract does not list by name; a Transfer-event scan would name them. The Governance Council hat itself (226.1.1) has no wearer; the Members hat (226.1.2) has 3.

**Read of the tree.** It is a 2024 org chart that was never filled: 68 hats, most at 0 wearers, every live manager hat on Zaal. The only hat with real uptake is Entrepreneur (67), which is claimable through a module. Nothing in the tree gates anything yet: no Telegram, Discord, Safe or Snapshot is wired to it. It is a map, not a lock.

## The six Sparks against the tree
| Spark (PR 311) | Hat today | Wearers | Gap |
|---|---|---|---|
| ZAO DEVZ | none | - | Rename Future Project 1 (226.1.1.16, mutable) to ZAO DEVZ, add a member hat under it |
| IMan Afrikah | none (a person, not a project) | - | IMan gets the Developer hat (226.1.1.1.1.4) and an Audio Artist hat; no project hat needed |
| ZABAL | none | - | Rename Future Project 2 (226.1.1.17) to ZABAL; member hat eligible by holding $ZABAL (ERC-20 eligibility module) |
| CoC ConcertZ | 226.1.1.13 COC ConcertZ, 1/1 | 1 (unnamed) | Hat exists, no team under it; add a Team hat 0/10 |
| ZAO Fractals | 226.1.1.4 + Manager 0/1 + Community Member 0/1 | 0 | Manager hat empty: IMan is backup facilitator, mint it to him; Member hat could be eligible by holding Respect |
| ZAO Festivals | 226.1.1.6 + Manager 1/1 (Zaal) + ZAO-PALOOZA, ZAO-CHELLA 0/0 | 1 | Add ZAOstock as a child, team hat 0/20 for the crew |

## What to do with it (calls)
1. **USE, now, gas only.** Zaal, as Configurator, mints IMan: Developer (226.1.1.1.1.4), ZAO FRACTALS Manager (226.1.1.4.1), Audio Artist (226.1.1.1.1.1). Three transactions in the Hats app from the wallet that wears Configurator.
2. **USE.** Rename Future Project 1 and 2 to ZAO DEVZ and ZABAL (mutable hats, edit in the app, no new hat). Future Project 3 and 4 stay placeholders.
3. **TEST, in Sparkz.** A Spark's team = wearers of its hat. The Join the team form (PR 311) writes a Supabase row today; the next step is the form calling a Hats claims module so the wallet claims the Spark's member hat, and the Hearth page reads wearers from the contract (viem isWearerOfHat, no subgraph needed; this doc was built that way). That turns the team list into something Telegram, Discord and Snapshot can read.
4. **TEST.** Gate the ZAO team Telegram with Collab.Land on the Governance Council Members hat, then the DEVZ group on the ZAO DEVZ member hat. Collab.Land is the docs' pick over Guild because one hat can gate several Telegram channels.
5. **SKIP for now.** Hats Signer Gate on a Safe. The ZAO has no Safe that needs hat-based signers yet; revisit when the Sparkz treasury or Fractal payouts move to a multisig.
6. **Clean-up.** Two inactive duplicates (New Hat under Wave WarZ DAO, second Zen-Sai) can stay off; "LTAW3 S2 Hosts" duplicates "LTAW3 Season 2 Hosts".

## Stages suggested to Zaal for the six Sparks (DM 23548-23554)
ZAO DEVZ started. IMan Afrikah started. ZABAL graduated (coin live). CoC ConcertZ started. ZAO Fractals started (Respect is soulbound, not a token graduation). ZAO Festivals started. None ended.

## How this was read
No subgraph: the hosted Hats subgraph endpoints are gone. The tree was walked straight from the contract on https://mainnet.optimism.io with viem (viewHat per id, child ids built from the 16-bits-per-level scheme) and hat names fetched from IPFS through ipfs.raribleuserdata.com (ipfs.io, dweb.link and w3s.link now refuse plain HTTP fetches). Wearers checked with isWearerOfHat for Zaal's and IMan's wallets only.

## Sources
- hats.thezao.com -> https://app.hatsprotocol.xyz/trees/10/226
- Contract on Optimism: https://optimistic.etherscan.io/address/0x3bc1A0Ad72417f2d411118085256fC53CBdDd137
- Docs: https://docs.hatsprotocol.xyz/ , hat ids https://docs.hatsprotocol.xyz/for-developers/hats-protocol-for-developers/hat-ids.md , eligibility https://docs.hatsprotocol.xyz/for-developers/hats-protocol-for-developers/eligibility-modules.md , toggles https://docs.hatsprotocol.xyz/for-developers/hats-protocol-for-developers/toggle-modules.md
- Supported chains: https://docs.hatsprotocol.xyz/using-hats/hats-protocol-supported-chains.md
- Authorities and token gates: https://docs.hatsprotocol.xyz/using-hats/connecting-hats-w-permissions-and-authorities/types-of-hat-powered-authorities.md
- Eligibility modules list: https://docs.hatsprotocol.xyz/hats-integrations/eligibility-and-accountability-criteria.md
- Telegram gating: https://docs.hatsprotocol.xyz/hats-integrations/permissions-and-authorities/telegram.md
- Hats Signer Gate: https://docs.hatsprotocol.xyz/for-developers/hats-signer-gate-v2.md
- Modules registry: https://docs.hatsprotocol.xyz/for-developers/hats-modules/building-hats-modules/modules-registry.md

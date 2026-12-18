---
topic: hats-protocol-who-still-uses-it
type: research
status: draft
last-validated: 2026-11-04
related-docs: [2413]
original-query: "Zaal DM (4 Nov 2026): Find other communities that were using it tho. See if any hats trees are active. Let's research more on here and ask a question to the hats protocol tg chat that I'm in."
tier: standard
---
# 2412 - Who still runs Hats trees, and what ZAO can copy
**Verdict:** KEEP tree 226 on Optimism for roles. Hats is quiet but alive: the contracts work on every chain, Gnosis is the busy chain (5 new trees in the last 3 weeks), and ZAO is one of the most active trees on Optimism. Fix our hat names before blaming the app.
From IMan, 4 Nov 2026

## Onchain check (Hats contract 0x3bc1...d137, read 4 Nov)
| Chain | Trees so far | Last activity | What is moving |
|---|---|---|---|
| Gnosis | 1,826 | 2 Nov 2026 | Raid Guild (1822), 2 garden steward trees (1824, 1825), 2 doc permission trees (1823, 1826) |
| Optimism | 316 | 4 Nov 2026 | ZAO 226 (3 Nov mints), tree 20 "Coders" (to June), tree 25 "ZABAL Season 2" hats (to May), 2 spam trees today |
| Celo | 31 | Feb 2026 | small; tree 31 last touched Feb |
| Ethereum | about 68 | Feb 2026 | tree 64 last; a few new top hats in Oct and Nov 2025 |
| Base | not counted | this week | about 3 Hats events in the last 30 days |
| Arbitrum | not checked | | explorer blocked the read |
- Optimism: 2,367 direct transactions all time, but only about 50 in the last 11 months. Real use, small crowd.
- Hats team code: core contracts last changed July 2024 (finished, not abandoned). App and API last pushed 14 and 15 April 2026. Nothing since.

## Communities using Hats
| Who | Chain | What they do with it |
|---|---|---|
| Raid Guild | Gnosis | Discord admin and role hats; Safe signers gated by hats; new tree 13 Oct 2026 |
| Garden stewards (Tech and Sun, Aiyeloja Family Garden) | Gnosis | one steward hat per garden, mirrored to Arbitrum |
| Hats protoDAO, DAOhaus, MetaCartel (2023 to 2024) | Optimism, Gnosis | council hats tied to a Safe and a DAOhaus DAO |
| Grant Ships (DAO Masons, 2024) | not checked | grant council role hats, revoked by the top hat |
| Proposals that named Hats | various | MakerDAO MIP93, Safe SEP 20 guardians, PushDAO, ENS, ZKsync |

## Workflows ZAO can copy
1. Raid Guild: hat = Discord role and Safe signer. One mint gives the role everywhere; one revoke removes it.
2. Steward per project: one hat per ZAOstock, COC ConcertZ, WaveWarZ lead, with a term.
3. Council hats on a Safe: Sparkz or ZAO treasury signers wear a hat, not a fixed address list.

## The names problem (found today)
- ipfs.io and dweb.link now answer "switching to a service worker gateway only" (HTTP 429). That is why names went blank.
- The same files load fine on gateway.pinata.cloud and ipfs.filebase.io.
- One of our 3 Nov hats in 226 has no file anywhere (never pinned). The other is named "New Hat". Both need renaming.
- Fix on our side: pin every hat file ourselves, show names from Pinata or Filebase, or write the name as plain text in the hat details.

## Question for the Hats Protocol TG chat
1. "Hat names in the app went blank for us since ipfs.io moved to a service worker gateway. Is the Hats app or API switching gateways, or should we pin hat details ourselves?"
2. "Is the team still maintaining the app, the hats-api and the subgraphs (last commits April)? We run tree 226 on Optimism and want to know if we should index it ourselves."

Sources: https://explorer.optimism.io/address/0x3bc1A0Ad72417f2d411118085256fC53CBdDd137, https://gnosis.blockscout.com/address/0x3bc1A0Ad72417f2d411118085256fC53CBdDd137, https://celo.blockscout.com/address/0x3bc1A0Ad72417f2d411118085256fC53CBdDd137, https://github.com/Hats-Protocol, https://handbook-git-staging-raidguild.vercel.app/docs/dao-operations/dao-roles, https://mips-ipfs.makerdao.com/MIP93/MIP93.md, https://gatewaychanges.ipfs.io

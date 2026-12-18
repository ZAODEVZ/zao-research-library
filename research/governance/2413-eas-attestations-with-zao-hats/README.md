---
topic: eas-attestations-with-zao-hats
type: research
status: draft
last-validated: 2026-11-04
related-docs: [2412]
original-query: "Zaal DM (4 Nov 2026): Yesss (to hats for roles plus an attestation per verified action). Research eas."
tier: standard
---
# 2413 - EAS on Optimism: one attestation per show, battle and fractal, read by our hats
**Verdict:** USE EAS on Optimism, next to Hats tree 226. Start with one schema, "ZAO Show Played". Organizers sign from their own wallets, about $0.001 each. No server key.
From IMan, 4 Nov 2026

## What EAS is
- Ethereum Attestation Service: a free, open contract where anyone signs a record about an address ("this wallet played ZAOstock on 3 Oct"). Each record follows a schema, a short list of fields.
- No token and no protocol fee, just gas. Records can be revoked if the schema allows it.
- On Optimism it is built into the chain: EAS 0x4200...0021, SchemaRegistry 0x4200...0020. Same addresses on Base.
- Also live on Ethereum, Arbitrum, Celo and testnets. Optimism Sepolia is there for testing.

## Is it alive (checked 4 Nov)
| Number | Value |
|---|---|
| Attestations on Optimism | 1,319,221 |
| Schemas on Optimism | 845 |
| Wallets that have attested | 20,708 |
| Latest attestation | about 2 hours ago |
| Contract code last pushed | 16 Jul 2026 (SDK 27 Aug 2026); Hats app last pushed April |
| Cost of one attest on Optimism, Oct 2026 | 0.00000002 to 0.00000043 ETH (well under 1 cent) |

## Who uses it
| Who | What |
|---|---|
| Optimism Collective | badgeholders, project sign-ups and RetroFunding records |
| Coinbase Verifications (Base) | "verified account" and "verified country" records |
| Gitcoin Passport | identity stamps |
| Karma GAP | grant milestones, one record per milestone done |
- No music community found doing shows or battles this way. ZAO would be early. Karma GAP is the closest model: one record per finished piece of work.

## How ZAO uses it with Hats
| Action | Who signs | Hat it can unlock |
|---|---|---|
| Show played | the show organizer (COC ConcertZ 226.1.1.13 wearer) | performer hats after 5 shows |
| WaveWarZ battle | the battle host | battler ranks |
| Fractal Respect | none needed | Respect is already a token on Optimism; the existing ERC20 or ERC1155 Eligibility module can read it (check its token type) |
- Hats lists "EAS attestations" as an eligibility type, but no EAS module is in the Hats modules registry (14 modules, none for EAS). We write one small contract.
- That contract asks the EAS Indexer (0x6dd0...f934 on Optimism) how many Show Played records a wallet has, skips revoked ones, and says yes at 5. Hats calls it; no one holds a key for it.
- Optional guard: a schema resolver that only accepts records from a wallet that wears the organizer hat. Fake show records then fail onchain.

## First schema: ZAO Show Played
`uint256 hatId, string showName, uint64 showDate, string venue, string proofUrl`
- Recipient: the performer's wallet. Attester: the organizer's own wallet. Revocable: yes.
- proofUrl: stream clip, poster or zaostock.com/live link.
- Wallet rule: the organizer signs and sends in their own wallet (Coinbase Wallet, Rainbow, MetaMask). No relayer and no server private key. Free offchain records exist, but Hats cannot read them, so use onchain for anything that unlocks a hat.

## Next step
1. IMan registers ZAO Show Played on Optimism Sepolia, tests 5 records and the 5-show check.
2. Zaal or a COC ConcertZ organizer signs the first real record from his own wallet.
3. Then WaveWarZ Battle, same pattern.

Sources: https://optimism.easscan.org, https://github.com/ethereum-attestation-service/eas-contracts, https://explorer.optimism.io/address/0x4200000000000000000000000000000000000021, https://github.com/Hats-Protocol/modules-registry, https://github.com/Hats-Protocol/docs (eligibility criteria page), https://ethereum.org/developers/tools/ethereum-attestation-service-eas/

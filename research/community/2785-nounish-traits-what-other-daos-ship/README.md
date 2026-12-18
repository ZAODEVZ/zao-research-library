---
topic: community
type: market-research
status: research-complete
last-validated: 2026-12-13
superseded-by:
related-docs: 530, 1985, 2481
original-query: "Zaal, 13 Dec 2026, after the ZOUNZ round 2 sheet: 'Go research other nounish traits'. What traits do other Nouns Builder DAOs ship, how many, and where did the art come from?"
tier: STANDARD
---

# 2785 - Nounish traits: what other DAOs ship, and what ZOUNZ should take

> **Read onchain, 13 Dec 2026**, from each DAO's own token and metadata renderer contracts (`propertiesCount`, `itemsCount`, and `tokenURI` on a spread of 25 token ids). Base RPC for ZOUNZ, Collective Nouns and Gnars; Ethereum RPC for Builder and Purple.
> **Short answer:** ZOUNZ has 1 trait with 1 picture. The Nounish DAOs that feel alive ship 300 to 500 trait pictures, and most of that is the free CC0 Nouns library. Their own identity comes from one locked signature trait plus a run of community-made heads.

## What each DAO ships

| DAO | Chain | Minted | Trait groups | Pictures per group | Total pictures |
|---|---|---|---|---|---|
| **ZOUNZ** (ours) | Base | 17 | 1 | 1 | **1** |
| Collective Nouns (Yellow Collective) | Base | 870 | 5 | backgrounds 2, bodies 30, accessories 168, heads 114, glasses 1 | 315 |
| Gnars | Base | 6,006 | 5 | backgrounds 12, bodies 30, accessories 153, heads 235, glasses 68 | 498 |
| Purple | Ethereum | 479 | 8 | abstract layers (1 to 21 each) | 107 |
| Builder DAO | Ethereum | 425 | 10 | abstract generative layers (15 to 77 each) | 646 |

## What the names show

- **Bodies are the Nouns CC0 set in both character DAOs.** Collective Nouns and Gnars bodies carry the original Nouns names: computer-blue, gunk, beige-crt, peachy-b, slime-green, orange-yellow. 30 bodies each, the same 30 Nouns has. Nouns art is CC0, so anyone can reuse it.
- **Accessories and glasses lean on Nouns CC0 too.** Gnars glasses are the Nouns frame colours (focus-, dilated-, standard-, disco- in many colours). Accessories include Nouns originals (wet-money, stripes-blue-med, bling-anvil, checkers).
- **Heads are where each DAO becomes itself.**
  - Collective Nouns heads are its own culture: farcaster-arch, base, zorb, walkman, vhs, crayon-box, gumball-machine, dumpster-fire. Accessories add basepaint and text-noun.
  - Gnars heads mix Nouns originals with its own (bigfoot, bigfoot-yeti, rangefinder, camcorder).
- **Collective Nouns locks one signature trait.** Its glasses group has exactly one item, yellow noggles, so every Collective Noun wears them. That one choice makes the whole collection read as theirs at a glance.
- **Purple and Builder skip characters entirely.** Abstract stacked layers. Cheaper art, weaker identity; not the direction Zaal asked for.

## Where the art came from

- Collective Nouns runs community art rounds; winning traits go into the DAO by proposal ([doc 1985](../1985-yellow-collective-nouns-cost-contests/README.md)).
- Nouns-wide trait contests (Nouns GG trait competition, InternatioNouns, Noundry) judge on three things: fits the Nouns style, original within CC0, and reads clearly at 32x32.

## What ZOUNZ should take

1. **Start from the CC0 Nouns base, not from zero.** 30 bodies, the Nouns accessories and the Nouns glasses frames are free to use. That takes ZOUNZ from 1 picture to a few hundred, so auctions stop looking identical, without drawing any of it.
2. **Lock one ZAO signature trait.** Like the yellow noggles: gold Nouns frames on every ZOUNZ (round 2 already has `glasses-gold-frames`). Every ZOUNZ then reads as ZAO at a glance.
3. **Make the heads ours.** Heads carry identity in every DAO above. Ours: the round 2 set (gold snapback, headphones) plus music heads from [doc 530](../530-zounz-artist-trait-brief/README.md) (cassette, vinyl, mic, turntable, boombox).
4. **Source heads from the community with poidh bounties.** This is what Zaal proposed on 13 Dec, and it is the same pattern Collective Nouns uses with art rounds. Bounty rules to copy from the trait contests: 32x32, same canvas as the Nouns base, CC0, reads at small size.
5. **Add traits in one DAO proposal per batch.** Builder DAOs add new pictures through a proposal to the metadata renderer, so a batch (CC0 base plus the first community heads) is one vote, not one per picture ([doc 2481](../../governance/2481-builder-dao-and-nouns-builder-reviewed-for-zao-and-the-stellar-port/README.md)).

## Contracts read

| DAO | Token |
|---|---|
| ZOUNZ | `0xcb80ef04da68667c9a4450013bdd69269842c883` (Base) |
| Collective Nouns | `0x220e41499cf4d93a3629a5509410cbf9e6e0b109` (Base) |
| Gnars | `0x880fb3cf5c6cc2d7dfc13a993e839a9411200c17` (Base) |
| Builder | `0xdf9b7d26c8fc806b1ae6273684556761ff02d422` (Ethereum) |
| Purple | `0xa45662638e9f3bbb7a6fecb4b17853b7ba0f3a60` (Ethereum) |

Trait names were sampled from 25 tokens per DAO, so the name lists above are examples, not full lists. The counts per group come straight from `itemsCount` and are complete.

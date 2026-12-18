---
topic: farcaster
type: research
status: research-complete
last-validated: 2026-11-16
superseded-by:
related-docs: "2495, 2491, 2483"
original-query: Zaal DM 26380-26382, 16 Nov 2026 - research top 20 yappers and builders in hypersnap; research farcasterorg/hypersnap PR 78
tier: QUICK
---

# 2504 - Hypersnap: top 20 builders and yappers, plus PR 78 (rate limiter)

From IMan, Mon 16 Nov 2026.

> **One line:** Ten people ship Hypersnap (node, clients, tools) and ten people carry the conversation. Cassie, borodutch and Felirami are the three to know first; Felirami is already in a group with Zaal. PR 78 (merged 16 Nov) caps every FID at 1,008 messages per hour, which is a ceiling for any ZAO bot that posts from one FID.

How this list was made: Farcaster cast search for "hypersnap", "$SNAP", "quilcast" and "quorum" (100 casts per term, ranked by casts plus likes), the farcasterorg/hypersnap GitHub contributors and PR authors, and the Hypersnap Telegram activity already mined in doc 2495. Follower counts are from the public Farcaster API on 16 Nov.

## Top 10 builders

| # | Who | Farcaster | What they ship |
|---|---|---|---|
| 1 | Cassandra Heart | @cassie | Lead of Hypersnap and Quilibrium; 21 of the last 60 PRs, wrote PR 78; 3,406 TG messages |
| 2 | Nikita Kolmogorov | @borodutch (38k followers) | Quilcast client (talks to Hypersnap from the browser), upstream hashtag-search PR merged; 17 PRs |
| 3 | Felirami | @felirami.eth | Runs hypersnap.org with Arca, built opencaster.org; already in a Discord group with Zaal |
| 4 | Arca | arcabotai on GitHub | hypersnap-web (browser client with local signing), hypersnapdoctor |
| 5 | Compez | @compez.eth (17.6k) | GC client: switch between Farcaster and Hypersnap on the fly |
| 6 | nick | @nickysap (5.8k) | Juke runs on a self-hosted Hypersnap node; writes the best explainers on the fork |
| 7 | FidCaster | @fidcaster | Independent client moving onto Hypersnap |
| 8 | BFG | @bfg (9k) | Quorum, Quilibrium's mobile client with a Farcaster feed |
| 9 | jp | @jpfraneto (8.4k) | Mapping who runs Hypersnap and Snapchain nodes, and where they host |
| 10 | martinvr (mvr) | martinvr on GitHub | 5 recent PRs; mini app notifications per client (doc 2495) |

Also worth a row in the CRM: Derek Hoiem / bluedrums (music streaming on Hypersnap, doc 2491), Max Jackson (Generant, doc 2483), Duxander @duckfacts.eth (built his own social app), stephancill, hhamud, kasihoky (recent PR authors).

## Top 10 yappers (the voices people read)

| # | Who | Farcaster | Why they matter |
|---|---|---|---|
| 1 | Nounish Prof | @nounishprof (25.7k) | GM Farcaster host; publicly on the "neutral" line between Cassie and Farcaster |
| 2 | Angel | @sayangel (22.6k) | Cast on both networks for 3 years, then resigned; high-reach post on the split |
| 3 | Ael | @0xael.eth | Loudest $SNAP hype, top likes in the sample |
| 4 | Fair VC | @faircaster (4.4k) | $SNAP token overview (node-runner rewards) |
| 5 | Kesha | @0xkesha | "Protect the decentralization of hypersnap", 6 casts |
| 6 | SEH | @samanthaeharvey | Steady Hypersnap fork commentary |
| 7 | Kosiris | @kosiris | Tracks the Hypersnap DEX Screener and token side |
| 8 | eNDurance | @nd10 | Explains $SNAP vs the official protocol after Neynar handed Farcaster to Network School |
| 9 | Karsa | @karsaorlongdong | Daily "GM Hypersnap" community posts |
| 10 | Costi | @costi | "I like the energy on the hypersnap side", follows the TG closely |

Context: the official @farcaster account said Farcaster is not launching a token and the token talk is tied to Hypersnap (604 likes, top cast in the sample). Zaal's own "which clients are you using" cast is in the sample too.

## PR 78: feat: rate limiter (merged 16 Nov 2026, +254 / -2)

- Author Cassandra Heart. Files: src/cfg.rs, src/mempool/mempool.rs, validators.toml.
- Adds a **fixed per-FID quota: 1,008 messages per hour** (0.28 per second, burst 1,008, full refill takes an hour). It does not depend on storage units and ignores the old enable_rate_limits switch.
- Turns on per shard at activation heights set in validators.toml (empty means not scheduled yet). Custody operations keep their own protection; native onboarding without a FID does not share FID 0's bucket.

**For ZAO:** any bot or Sparkz flow that casts, likes or follows from a single FID gets 1,008 messages an hour on Hypersnap once the heights are set. Our bots are far below that today; a bulk follow or backfill job would need to be paced.

## Next steps

1. Add the 10 builders to the CRM, starting with Cassie, borodutch and Felirami.
2. Ask Felirami (already in a group with Zaal) about a ZAO or WaveWarZ slot on the Hypersnap show (doc 2495).
3. Pace any bulk Hypersnap write job under 1,008 messages per FID per hour.

Sources: [farcasterorg/hypersnap PR 78](https://github.com/farcasterorg/hypersnap/pull/78), [hypersnap.org](https://hypersnap.org/), [backmeupplz/quilcast](https://github.com/backmeupplz/quilcast), [arcabotai/hypersnap-web](https://github.com/arcabotai/hypersnap-web), [Nicky Sap on the fork](https://nickysap.substack.com/p/the-deadlock-keeping-farcaster-alive).

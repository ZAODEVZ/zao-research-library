---
topic: business
type: decision
status: research-complete
last-validated: 2026-12-01
superseded-by:
related-docs: "2753"
original-query: "Zaal 2026-12-01 (#28334-35, and the 1 Dec coworking call): deep research the JubJub SDK (jubjubapp.com/developers) and see how it fits into Sparkz."
tier: STANDARD
---

# 2754 - JubJub SDK: how it fits Sparkz

> **Goal:** What JubJub is, what its SDK does, and where it fits in Sparkz. Read-only: jubjubapp.com, /developers, /pricing and the SDK README read. No key requested, nothing installed.

## Verdict (3 lines)

1. **Fit: pay-per-watch video for Sparkz creators.** JubJub adds per-second USDC payments on Base to any video player with one script tag. A ZAO artist's video on Sparkz could earn per view, and collaborators get paid at the same moment.
2. **Easy to try:** free to integrate, a platform key from an email sign-up, works with a plain `<video>` tag. Viewers pay from their own wallet (allowance capped at $500, default $10).
3. **Open questions before we build:** JubJub's fee is not published, and the SDK defaults to mainnet, so a copy-paste test moves real USDC. Ask JubJub for the fee in writing and test on Base Sepolia first.

## What JubJub is

- "Media ownership and payment infrastructure" for video creators. JubJub Platform Pty Ltd, Melbourne, backed by Antler, built on Base.
- Creators publish everywhere (YouTube, TikTok, IG, Facebook, LinkedIn, Vimeo). Each piece gets an onchain ownership record and gets paid when people watch, with split rates for collaborators.
- AI agents can also pay per unlock (x402 on Base, or MPP on Tempo).

## What the SDK does

| | Detail |
|---|---|
| Install | One script tag, then `JubJub.init({ platformKey: 'pk_...' })`. Pinned version 2.4.1 available |
| Players | Plain `<video>`, Video.js, Plyr, Mux, custom React players |
| Per video | Data attributes: `data-jubjub-creator` (email or wallet), `data-jubjub-title`, optional price per minute |
| Video hosting | Stays on our CDN. JubJub handles the money stream, not the video |
| Viewer payment | USDC on Base, charged only for seconds played. Viewer approves an allowance (default $10, max $500), $2 cap per session |
| No wallet | The video stays gated until payment is in place |
| Creator side | Auto-registered by email or wallet. An ownership token per piece is minted on Base at first play, revenue flows to token holders |
| Server option | `POST api.jubjubapp.com/v2/platform/register-content` with the platform key |
| Cost | "Free to integrate", no setup or monthly fees. JubJub takes "a small fee on settled revenue" (no number published) |
| License | SDK is MIT, open on GitHub |

## Where it fits in Sparkz

- **Sparkz creator pages:** a creator's Spark can hold a paid video (set, mix, behind-the-scenes). Watching pays the creator in USDC on Base, the same chain as Sparkz.
- **Splits match the ZAO way:** collaborators (artist, producer, editor) are paid in the same moment, like our existing split thinking.
- **Hearths:** the SongChain hearth idea from the same call (every artist has a hearth, songs are Sparks) could carry pay-per-watch videos per artist.
- **Not a token launcher:** JubJub is about video payments, not coins. It sits next to Empire Builder / Bankr (doc 2753), it doesn't replace them.

## Risks

- **Fee unknown.** Get the percentage before any creator goes live.
- **Mainnet default.** Always pass `network: 'testnet'` (Base Sepolia) while testing.
- **Mixed messages on tokens.** The home page says "No coins that crash on your audience" while the README says an ownership token is minted per piece and pays token holders. Ask what that token is and whether it trades.
- **Viewer friction.** Viewers need a funded wallet or a JubJub card. Web2 fans will hit a gate.
- **Third-party claims unverified.** We did not read the contracts.

## Next steps (proposed)

1. IMan gets a platform key at jubjubapp.com/developers (his sign-up, his email).
2. Test page on Base Sepolia: one ZAO video, one creator wallet, play 30 seconds, check the charge and the payout.
3. Ask JubJub: fee %, what the ownership token is, and withdrawals.
4. If it holds up, add a "paid video" block to Sparkz creator pages.

## Sources

- [jubjubapp.com](https://jubjubapp.com/)
- [jubjubapp.com/developers](https://jubjubapp.com/developers)
- [jubjubapp.com/pricing](https://jubjubapp.com/pricing)
- [JubJub-app/jubjub-sdk on GitHub](https://github.com/JubJub-app/jubjub-sdk)

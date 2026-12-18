---
topic: dev-workflows
type: tool-evaluation
status: research-complete
last-validated: 2026-11-19
related-docs: 2531, 2486
original-query: "deep research lennysnewsletter.com/p/35-premium-tools-free-for-a-yearnow" (Zaal, 19 Nov 04:27Z) + gmclip.com / github.com/aj47/gmclip-video (agent-friendly video editing)
tier: STANDARD
---

# 2532 - Lenny's Product Pass (35 tools free for a year) and gmclip (agent-driven video editor)

> **Goal:** Decide whether the ZAO should pay for Lenny's newsletter to get its free-tool bundle, and whether gmclip fits our clip and reel work.

## Key decisions

| # | Decision | Why |
|---|---|---|
| 1 | **Lenny Pass: buy Annual ($200) only if Zaal is a new customer of Notion and Granola.** Skip Insider ($400). | Free years only go to *new* customers of each product. Notion Business ($240) is the anchor value for us, and the ZAO already runs on Notion. If Notion is already paid, the pass is mostly tools we don't use. |
| 2 | **Insider extras are tools we already cover** (ElevenLabs, Runway, Higgsfield, Lovable, Replit, OpenRouter). Not worth the extra $200. | Lowest-overhead rule (26 Oct): no paid tool unless it beats Claude Code or Codex. Video and image work already runs on fal (ACE-Step, Gemini stills + Remotion). |
| 3 | **gmclip: WATCH now, TRY on Zaal's Mac when a signed build ships.** | It is the first open-source editor built for an agent to drive (MCP server, every feature a command). That matches how we work. But it is pre-release, macOS on Apple silicon only, build-from-source, and 2 days old. |
| 4 | **gmclip does not run on IMan's PC.** | Windows support needs Windows 11, and IMan's PC is Windows 10 (build 18362). IMan's clips stay on the ffmpeg path. |
| 5 | **gmclip passed our security read** even though the gate says BLOCK. | All 5 HIGH findings are false positives: fuzz-test seed files, and logs of its own prompt-injection tests that use `.invalid` canary URLs. Its `.npmrc` turns off install scripts and only takes package versions older than 7 days, which is stricter than most repos. |

## Lenny's Product Pass

**What it is:** with a paid annual subscription to Lenny's Newsletter, you get codes for a free year of partner tools. Claim at lennysproductpass.com; codes are limited and first come, first served. The free year starts when you redeem, not when you subscribe. The subscription is non-refundable. Monthly plans get nothing.

| Plan | Price | Products | Stated value |
|---|---|---|---|
| Annual | $200/yr | 22 | $37,062 |
| Insider | $400/yr | all 36 listed (22 + 14 Insider-only) | $41,428 |

The stated value is mostly PostHog ($16,500) and Fin ($7,140), and neither is a tool we would pay for. The real value to the ZAO is far lower.

### Annual tools, sorted by use to the ZAO

| Tool | Offer | ZAO use | Verdict |
|---|---|---|---|
| Notion | Business, 1 yr ($240) | Our workspace (Thezao, ZAO Brain writes to it) | **Main reason to buy, if not already paid** |
| Granola | Business, 10 seats ($1,680) | Call notes for Zaal's calls. Today: whisper.cpp locally + Craig | Useful for Zaal's Mac. Try it |
| Sentry | Team, 1 yr credits ($360) | Error alerts for the bots and Vercel apps (RewindZ, PlugZ, Sparkz) | Useful. Today the observer pings TG |
| Railway | Hobby, 1 yr ($245) | Could host the TG bots off IMan's PC (PC overheats) | Useful, needs a move plan |
| Warp | Build, 1 yr ($240), **redeem by 30 Nov 2026** | Terminal | Skip, Claude Code covers it |
| Linear | Business, 5 seats ($1,080) | Task board | Skip, we use GitHub desk + Notion |
| Readwise | 1 yr ($120) | Reading highlights | Optional for Zaal |
| Framer, Magic Patterns, Mobbin | Site/design tools | Sites are Next.js on Vercel | Skip |
| Manus, Wispr Flow, Supercut, Jam, Customer.io, Fin, PostHog, Ploy, LangSmith, TextExpander, Brain.fm, Waking Up | various | No current need | Skip |

### Insider-only (the extra $200)

ElevenLabs, Gamma, Google AI Pro, Higgsfield, Lovable, Mercury (2 yr), n8n, OpenRouter, Pangram, Replit, Resend (paused), Runway, Stripe Atlas (40% off), X Premium.
Only **Gamma** (sponsor decks, e.g. desk #214) and **X Premium** are close to useful. Neither is worth $200 more.

## gmclip (aj47/gmclip-video)

**What it is:** a desktop video editor for cutting long recordings into vertical (9:16) and horizontal (16:9) clips. You cut the video by deleting words in its transcript. Open source (MIT or Apache-2.0), Rust core, Tauri app, SolidJS UI.

- **Agent-first:** `gmclip-app mcp` is a built-in MCP server. Claude Code, Codex, pi and opencode can find commands, edit through undoable transactions, and look at rendered frames with `see`. Owner actions (keys, budgets, file access, letting an agent see footage) need a human click.
- **Features:** "Tighten" cuts pauses and filler words; burned-in 1 to 3 word captions with keyword highlights; crop with follow-the-action; blurred fill; loudness at -16 LUFS; Reels and YouTube presets at 1080p and 1440p; a phone review link by QR.
- **Local:** speech-to-text runs on the machine (Parakeet TDT + Silero VAD). It uses the OS codecs, with no ffmpeg.
- **Status:** pre-release. macOS 13+ on Apple silicon; Windows code exists but is unsupported (Windows 11 only). No signed builds; build from source with rustup, Node and pnpm. Repo created 17 Nov 2026, 4 stars.

**Where it fits the ZAO:** Spaces and stream recaps into reels, ohnahji clips, Zaal's call clips, WaveWarZ battle highlights. Today that is ffmpeg frame work on IMan's PC, which runs hot. On Zaal's Mac, gmclip plus Claude Code could make the cuts with captions, and Zaal approves them in the app.

**Security read (gate + manual, 19 Nov):** gate verdict BLOCK, all 5 HIGH findings false positives (see decision 5). The 17 MEDIUM findings are dev scripts and lint test files. Good signs: a published threat model and security requirements, install scripts off, a 7-day minimum package age, and agent keys gated behind an owner click. Not cloned or built here.

## Next actions

| Action | Owner |
|---|---|
| Is the ZAO Notion already on a paid plan? If no, buy Annual and claim Notion + Granola + Sentry first | Zaal |
| Watch aj47/gmclip-video for the first signed macOS build, then a 20-minute test on one Spaces recap | IMan |

## Sources

- [Lenny's Newsletter: 35 premium tools free for a year](https://www.lennysnewsletter.com/p/35-premium-tools-free-for-a-yearnow) `[FULL]`
- [lennysproductpass.com](https://www.lennysproductpass.com/) `[FULL]`: the full list of 36 offers with values
- [gmclip.com](https://gmclip.com) `[FULL]`
- [github.com/aj47/gmclip-video](https://github.com/aj47/gmclip-video) `[FULL]`: README, `.npmrc`, zaowire gate report

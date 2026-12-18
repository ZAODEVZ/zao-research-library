---
topic: agents
type: research
status: research-complete
last-validated: 2026-10-19
superseded-by:
related-docs: "299"
original-query: "Zaal DM: three X posts, research"
tier: STANDARD
---
# 1900 - Three X posts, read for The ZAO

Zaal, 19 Oct DM: "Research", "anything good in here?". Repo stars and last push checked on GitHub 19 Oct.

## 1. Argona: second brain with three bots (USE)

https://x.com/argona0x/status/2111837226006921640. Karpathy's "LLM wiki" idea run as three bots in one group chat:

- **Reader** files every link, PDF and voice note into `raw/`, never edits it.
- **Librarian** rewrites the wiki pages that source touches (10 to 15 per source). Good answers get filed back as pages.
- **Checker** runs nightly: contradictions, stale claims, pages nothing links to. A clash tags you instead of overwriting. 30 days with no fresh source marks a page unconfirmed.
- Every page shows the claim, its source, and the date last confirmed.

Doc [299](../../dev-workflows/299-llm-knowledge-bases-wiki-systems/) covers the Karpathy wiki pattern itself.

**For us:** this is the missing half of testgoogle1zao. It already has ZAO knowledge pages, memory and lessons, and research on links. Add the claim / source / last-confirmed line to each knowledge page, a nightly checker, and file good answers back. Start with one topic (ZAOstock), as the post says. No Grok needed, our bot does it.

## 2. Beaver: "BlackRock leaked 4 repos" (SKIP)

Clickbait title: these are public open-source projects, not BlackRock's. The post is an ad for Jev (a buy/sell signal service).

| Repo | Stars | What |
|---|---|---|
| TauricResearch/TradingAgents | 112k | AI agents act as a trading firm (analysts, risk desk) |
| OpenBB | 74k | Open market-data platform |
| freqtrade | 56k | Crypto trading bot with backtesting |
| OpenByteInc/QuantDinger | 13k | AI trading OS, ships Jev (the post links freqtrade twice by mistake) |

**For us:** nothing ZAO builds. Trading bots lose money without a lot of care; not our lane.

## 3. Xavier: "10 repos that print money" (two worth a look)

| Repo | Stars | For us |
|---|---|---|
| heygen-com/hyperframes | 67k | **Look.** Write HTML, render video, built for agents. Clips, recap videos, the newsletter in video, ZAOstock promos from our own pages |
| AgriciDaniel/claude-ads | 10k | **Look later.** Ad audits across Meta, TikTok, X and more. Only if ZAOstock or ZAO Music runs paid ads |
| BlockRunAI/ClawRouter | 7k | Watch. One router for many AI models, paid in USDC on Base. We use OpenRouter already |
| cloudflare/agentic-inbox | 8k | Watch. Self-hosted email with an AI agent on Cloudflare |
| nowork-studio (Toprank, now notfair-plugin) | 4k | Watch. SEO skills for agents, for thezao.com later |
| Open Higgsfield AI (now Open-Generative-AI) | 31k | Skip. "No content filters" video generation |
| jo-inc/camofox-browser | 12k | Skip. Built to get past bot blockers |
| AutoHedge, Vibe-Trading, Fincept Terminal | 6k to 36k | Skip. Trading, same as post 2 |

## Bottom line

- Do: the second-brain checker in testgoogle1zao, and try Hyperframes on one ZAOstock clip.
- Skip: every trading repo.

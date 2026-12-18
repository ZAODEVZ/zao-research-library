---
topic: community
type: research
status: research-complete
last-validated: 2026-11-09
related-docs: 528, 1956, 2423, 2442, 2448
original-query: Zaal DM 25153 + 25158 (9 Nov) - go to the ohnahji Discord and take the stuff from tech squad, "do a year actually"
tier: STANDARD
---

# 2451 - OhnahjiU #tech-squad, Nov 2025 to Nov 2026: a year of the channel and what ZAO can use

> **One line:** 1,135 messages in a year, almost all from Jan 2026 on (Feb and Mar were the peak, about 600 between them). The channel is a running log of a small group learning personal AI agents from zero: OpenClaw in January, cheap Chinese coding plans in February, GitHub and Claude Code in March, Hermes by May, and now "what makes a good harness". EyeSeeThru is the teacher of the group. For ZAO the useful parts are the lessons they paid for (cron breakage, leaked keys, VPS pain, model costs) and two open threads: the harness talk and the ZAO Streams offer to Ohnahji.

Source: OhnahjiU Discord, #tech-squad, read 9 Nov 2026 from IMan's account (9 Nov 2025 to 9 Nov 2026). Reply previews in the export blur who said what, so names are used only where clear.

## Activity

| Month | Msgs | Month | Msgs |
|---|---|---|---|
| Nov-Dec 2025 | 3 | Jun 2026 | 69 |
| Jan 2026 | 75 | Jul 2026 | 83 |
| Feb 2026 | 326 | Aug 2026 | 23 |
| Mar 2026 | 272 | Sep 2026 | 23 |
| Apr 2026 | 142 | Oct 2026 | 31 |
| May 2026 | 71 | Nov 2026 (to 9th) | 17 |

Regulars: EyeSeeThru (about 450), OhnahjiB, Zaal, Ghyzmo; also javi, Nacho, Metamunahji, IVProducedbot.

## The year in five phases

| When | What happened | Lesson |
|---|---|---|
| **Jan to Feb: OpenClaw** ("Clawdbot", then renamed) | EyeSeeThru brings in a 24/7 assistant you run on a Mac mini, Pi or old laptop and talk to from Telegram. Everyone sets one up; bots name themselves, start side projects, "start a business" | Defaults were locked down (pair to DMs only). **Do not give the bot your money; give it its own.** Avoid the ClawHub skills store (full of traps); write your own skills with a skill-crafter |
| **Feb: model costs** | Anthropic models judged "crazy expensive for this and overkill". The group moves to flat-rate Chinese coding plans: MiniMax (~$100/yr, 100 requests per 5 hours), z.ai GLM ($30/yr, then ~$84), Kimi; DeepSeek cheapest per token; OpenRouter with a one-time $10 for more free-model usage | Flat plans beat per-token for always-on bots: one message can trigger many calls. Zaal picked MiniMax on 20 Feb |
| **Feb 19 to 22: VPS pain** | Zaal gets "the lobster" alive after 3 hours on a VPS. EyeSeeThru drops OpenClaw: updates kept breaking cron jobs; tries Zeroclaw, Picoclaw, Nanobot, comes back, then leaves for good on 1 May | The hard part is not the bot, it is reaching the VPS and dashboard remotely. Hostinger has a 1-click Docker install. **Pick the stack that keeps crons working across updates** |
| **Mar: GitHub and Claude Code** | Zaal starts ZAO OS (14 Mar), updates the whitepaper with Claude Code, hits the weekly limit on the $200 plan (31 Mar). OhnahjiB publishes a first README. Talk of plan-with-Opus, code-with-GPT | **A bot leaked an API key into a script; only GitHub caught it.** Fix: .env in .gitignore, ship .env.example, and a pre-commit hook that blocks secrets. Work on a dev branch, merge to main once tested |
| **Apr to Nov: Hermes and harnesses** | EyeSeeThru: Hermes "a MUCH smoother experience" (5 May); Zaal: "I have transitioned to Hermes bots". Hermes plug-in store (Sep). DeepSeek V4 (Apr). Gemini Spark becomes Task mode (Oct). 9 Nov: harness talk | Coders prefer bare, plug-in harnesses (pi, DeepSeek's); Hermes is trimming toward that |

## Things worth keeping

| Item | Source | Verdict for ZAO |
|---|---|---|
| Secrets: .gitignore, .env.example, a pre-commit secret hook per repo | Mar 14 thread | **Already done** in ZAOresearch (hygiene CI) and zao-harness; doc 1956 for public repos |
| Ask the model to rewrite your prompt as XML first; Anthropic's prompt generator | Feb 20 | **COPY** into the hub tips |
| Markdown in a private GitHub repo as the bot's notes, Obsidian on top for free sync | Feb 20 | **Already our setup** (vault and research in GitHub) |
| Ask "What would you build? What could you build? What should you build?" over full docs | Apr 30 | **COPY** as an ideas prompt |
| Design first with Refero style docs, then the agent only wires it up (one-shot UI) | May 7, Jun 8 | **TEST** on the next ZAO page |
| Stream pipeline: yt-dlp the Twitch VOD, transcribe, summarise, weekly wrapped, "chat with past streams" | javi, 18 Apr | **USE**: same as our RewindZ and ZAO 101 transcript work; offer it to Ohnahji with ZAO Streams |
| Twitch sound alerts priced at 50 to 100 points, with a cooldown | Jun 30 | **Note** for MixZ live sets |
| Education pricing (.edu): free Gemini Pro, Copilot, Cursor | May 29 | **Note** for members who are students |
| Free hosts: neocities, litterbox (3 days), GitHub Pages | Jun to Jul | **Note** |
| Pinokio for one-click local AI installs (Stable Audio 3, theDAW) | May to Sep | **WATCH** for music tools |

## Open threads with ZAO

1. **Harness chat with EyeSeeThru** (9 Nov). Zaal asked; nothing is booked. Bring the zao-harness README and ask what he would cut. Zaal also asked IMan (in channel) to research DeepSeek and pi: separate doc.
2. **ZAO Streams for Ohnahji** (15 Oct offer, custom RTMP confirmed 19 Oct). No follow-up in the channel since. Ask OhnahjiB for a first stream date.
3. **Writing critique of thezao.xyz/papers** (Jul 10 to 20). EyeSeeThru read the papers and the Sparkz repo and offered an evening call. No follow-up in the channel.
4. **EyeSeeThru's AI curation recipes** (7 Nov). Ask to see them when ready; same problem as ZOE's link inbox.

## Verdict

**USE** the channel as a free source of practical lessons from people one step ahead on personal agents, and **close the two open threads** (harness call, Ohnahji stream). Nothing here changes our stack: we already moved past OpenClaw to Hermes and run secret scans in CI.

## Sources

- OhnahjiU Discord #tech-squad, 9 Nov 2025 to 9 Nov 2026 (1,135 messages, read from IMan's account)
- Related: 528 (pi.dev), 1956 (before a repo goes public), 2423 (Orca), 2442 (Claude Code tips), 2448 (agent overwrites)

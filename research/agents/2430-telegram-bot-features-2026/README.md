---
topic: agents
type: research
status: research-complete
last-validated: 2026-11-06
related-docs: 495, 527, 1317, 1472
original-query: "https://core.telegram.org/bots/features Research"
tier: STANDARD
---

# 2430 - Telegram bot features in 2026: what ZAO's bots should pick up

> **One line:** Telegram bots can now talk to other bots, stream AI replies, answer privately inside a group, run checklists and be summoned into any chat. Bot-to-bot alone lets our bots hand work to each other (for example to ZOE) without workarounds.

## The ZAO bots this applies to

ZOE (@zaoclaw_bot), @ZAOstockTeamBot, @ZAOcoworkingBot, RewindZ (@zaorewind_bot), PlugZ and Lwimbo.

## The features that matter for us

| Feature | What it does | Where ZAO uses it | Priority |
|---|---|---|---|
| **Bot-to-bot communication** | Off by default. Turn on "Bot-to-Bot Communication Mode" in BotFather. In groups a bot can address another with `/command@OtherBot` or a reply. In private chats `sendMessage` to the other bot's @username works if both bots have the mode on. Loop safeguards are required (dedupe, rate limit, depth cap) | Today our bots cannot see each other, so a bot cannot ask ZOE to relay something to Zaal or pass a task to the ZAOstock board. With the mode on, the bots can hand work to each other directly | **Do first** |
| **Streaming replies** | `sendMessageDraft` shows the answer as it is written, with a "Thinking" placeholder and a Stop button (`MessageGenerationStopped`). Private chats only | ZOE and RewindZ /recap in DMs: people see progress instead of waiting 30 to 90 seconds | High |
| **Ephemeral messages** | A bot answers inside a group so only one person sees it; commands can be hidden too. `deleteEphemeralMessage` | ZAOstock board `/mytodos`, Cowork `/mine`: personal lists in the team group without spamming everyone | High |
| **Checklists** | Native shared task lists in chat | ZAOstock prep, desk handoffs, moderation queues, in place of long text lists | Medium |
| **Guest bots** | Turn on "Guest Mode"; anyone can @mention the bot in any chat for one reply. It gets no chat history | RewindZ or PlugZ helping in groups we do not own, with no history access (good for privacy) | Medium |
| **Topics in private chats** | Separate threads inside one DM with a bot (`createForumTopic`), enabled in BotFather | ZOE DM split by project: ZAOstock, MixZ, WaveWarZ, desk | Medium |
| **Rich messages** | Tables, media and buttons in one formatted message | Daily digests and the morning report as one clean card | Low |
| **Managed bots** | One bot creates and runs other bots for their owners (`getManagedBotToken`) | Later: a ZAO bot that spins up a bot per artist or per festival | Watch |
| **Stars, paid media, subscriptions** | Sell digital goods in Stars, lock photos or videos, tiered subscriptions; 50% of ad revenue from ads in the bot chat | Paid set recordings, artist subscriptions, ZAOstock extras | Watch, needs Zaal's call on money |
| **Mini Apps (full screen, home screen icon, store)** | Web apps inside Telegram | ZOE mini app (doc 1317), MixZ player inside Telegram | Already planned |

## What to do

1. Turn on Bot-to-Bot Communication Mode on ZOE and the ZAO bots that need to reach her, add dedupe and a rate limit, and route bot-to-bot handoffs (relays, board updates) through it.
2. Add streaming replies to ZOE and RewindZ DMs.
3. Make `/mytodos` and `/mine` ephemeral in group chats.
4. Try one ZAOstock checklist in the team group.

All of this is free and runs on the bots we already have. Nothing to buy.

## Verdict

**USE.** Bot-to-bot first, because it lets the bots work together without workarounds. Streaming and ephemeral replies next. Payments and managed bots wait for Zaal.

## Sources

- https://core.telegram.org/bots/features (read 6 Nov 2026) [FULL]
- Docs 495 (team bot patterns), 527 (multi-bot coordination), 1317 (ZOE mini app), 1472 (ZAO Telegram ops guide)

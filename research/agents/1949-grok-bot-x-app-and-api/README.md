---
topic: agents
type: research
status: research-complete
last-validated: 2026-10-26
superseded-by:
related-docs: "1947"
original-query: "Zaal, DM 22262: 'Research grok bot'"
tier: STANDARD
---
# 1949 - Grok Bot: @bot on X, the Grok Bot app, and the Grok API for our bots

**Verdict: TEST the Grok Bot app on THE ZAO account (Zaal, @thezaodao has X Premium, which includes it). Done when one post tagged @bot comes back with a finished result in the app. SKIP the Grok API for RewindZ, PlugZ and Lwimbo: Gemini already does that job for less.**

From IMan, Mon 26 Oct 2026. "Grok bot" means three different things now. This covers all three.

## 1. Grok Bot, the app (x.ai/bot)

An agent app from xAI. You make Bots, each with one job. They work on a shared cloud computer (browser, command line, files) that keeps running when your laptop is closed.

- Apps: desktop (Mac, Windows, Linux) and phone (iPhone, Android).
- Connect apps: Gmail, Notion, Slack and X are named. Telegram, Discord and GitHub are not named in the docs.
- Skills: saved how-to steps, shared by all your Bots. "Teach a task" records you doing it in the browser (up to 10 minutes).
- Routines: a Bot runs a job on a schedule (at least 5 minutes apart, up to 50 per Bot) or on an event (Slack message, GitHub notification, webhook).
- Passwords, 2FA, captchas and payments: the Bot stops and you take over. It does not see the password.
- Sign-in is a Cursor account (xAI and Cursor share the product).

## 2. Tagging @bot on X

Tag @bot in a post or reply and that post goes to your own Grok Bot as a task. @bot only posts a short "got it" on X. The work and the result stay in the app.

- The Bot gets the tagged post, the post it replies to, and quoted posts, with photos. Not videos or GIFs: a post with video gets no reply.
- Needs: Grok account with X connected (grok.com, Settings, Account, Connect), Grok Bot access, and at least one Bot of your own.
- Uses your weekly Grok Bot usage every time.
- Not available for X accounts based in the EU, UK, Australia, Iceland, Liechtenstein or Norway. US (Zaal) and Zambia (IMan) are fine.
- A post that also tags @grok is ignored by @bot. @grok is the older "ask Grok" reply on X, a separate thing.

## Who can use it

| Plan | Grok Bot |
|---|---|
| X Premium, Premium+, Super, Ultra | Included (bigger weekly pool on Super and Ultra) |
| SuperGrok, SuperGrok Plus, SuperGrok Heavy | Included when linked |
| Cursor Pro, Pro+, Ultra, Teams | Included |
| X Free, X Plus, SuperGrok Lite | Not included |
| Free trial | 7-day usage credit, never turns into a paid plan |

Linking a plan to a Cursor account is permanent. Weekly usage resets weekly. Extra usage is paid from prepaid credit.

## 3. The Grok API, for our own bots

Prices from docs.x.ai, read 26 Oct, per million tokens:

| Model | Context | In | Out |
|---|---|---|---|
| grok-4.7 (top model, out 21 Sept) | 500k | $2.00 | $6.00 |
| grok-4.3 / grok-4.20 | 1M | $1.25 | $2.50 |
| grok-build-0.1 (cheapest) | 256k | $1.00 | $2.00 |

Also: images from $0.02 each, video from $0.02 a second, voice-to-voice $0.08 a minute, speech-to-text $0.10 an hour.

Our bots already have their models (Claude fixes names in RewindZ, Gemini Flash-Lite does quick checks). Grok adds nothing they need, so no reason to switch. Speech-to-text at $0.10 an hour is worth a look only if RewindZ ever needs a paid transcriber.

## What ZAO can do with it

- Zaal tags @bot under a post he wants researched or turned into a draft, from his phone, and picks up the result in the app later.
- A routine that reads Zaal's X mentions each morning and lists the ones to answer.
- Not a replacement for ZOE or the Telegram bots: no Telegram in the app list.

## Open

- Whether X Premium on @thezaodao gives enough weekly usage. Find out on the first test.
- Grok on THE ZAO hit its weekly limit on 25 Oct (resets 1 Nov). Check whether that limit and Grok Bot usage are the same pool.

## Sources

- https://docs.x.ai/grok-bot/tag-on-x
- https://docs.x.ai/grok-bot/get-started
- https://docs.x.ai/grok-bot/computer-and-apps
- https://docs.x.ai/grok-bot/skills-routines-and-automations
- https://cursor.com/help/grok-bot/plans
- https://docs.x.ai/docs/models

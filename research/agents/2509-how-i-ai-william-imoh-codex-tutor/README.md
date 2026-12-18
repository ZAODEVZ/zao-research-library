---
topic: agents
type: research
status: research-complete
last-validated: 2026-11-16
superseded-by:
related-docs: "2503"
original-query: Zaal DM 26338-26341, 15 Nov 2026 - Spotify episode 0VUmfb7k8f9QCpN1p1MzIt, listen, then a media repo built off the tools
tier: STANDARD
---

# 2509 - How I AI: William Imoh built a better Duolingo with Codex, and the media repo it points to

From IMan, Mon 16 Nov 2026.

> **One line:** On Claire Vo's How I AI (Lenny's network, 9 Nov 2026), William Imoh (founder of Hackmamba) built Mural, a voice tutor that will not switch to English, with Codex in native Swift and Kotlin on OpenAI's realtime voice model, and runs his company through role agents named after Lord of the Rings. Two things to take for ZAO media: the kickoff prompt shape and the role-agent layout with a Sunday brief.

The Spotify page is region-blocked here; the episode was identified from Telegram's link preview and read through the ChatPRD write-up and Lenny's show notes.

## The episode

- **Show:** How I AI, host Claire Vo (founder of ChatPRD). **Guest:** William Imoh, Hackmamba (developer marketing).
- **Problem:** a 1,000-day Duolingo streak but no real conversation; in Norway locals switch to English when you struggle.
- **Product:** Mural (also spelled Muro): talk to a pulsing orb like a phone call, the tutor corrects grammar inside the conversation and refuses English. Later: vocabulary tracking, flashcards, themes, live web topics. Open-sourced.
- **Stack:** Codex wrote native Swift (iOS) and Kotlin (Android); OpenAI realtime voice model; about $3-5 per 30 minutes of talk, $1,000 budget.

## His method, step by step

1. **Kickoff prompt:** the user and problem, the one central interaction (the orb), visual references (warm fall palette, minimal UI, elements appear only when needed), and "act as a senior designer".
2. **Correct with design words:** the first pass was dark mode; he asked for light mode, warm gradients, liquid glass. Claire's tip: specific design vocabulary gets better fixes.
3. **Constrain the behavior on purpose** (never English) instead of hoping the model behaves.
4. **When an agent is stuck:** restart, then give explicit order (do this first, test this, review that), or have a second agent review.

## How he runs the company

- One ChatGPT/Codex project per area (operations, growth, sales, website, podcast).
- **Role agents:** Gandalf (chief of staff), Elrond (engineering), Legolas (marketing), Gimli (accounts), Aragorn (sales and recruiting), Sam (customer success), Frodo (product).
- Connected to Linear, Google, QuickBooks, calendar and meeting notes through MCP, browser use only when MCP can't.
- **Sunday-night operator brief:** what to start, stop and keep doing.

## The media repo it points to (built 16 Nov 2026)

A ZAO media-creation repo built on the same shape:
- **Role agents for media:** a producer (plans the week), an editor (clips Spaces and battles), a writer (recaps in the ZAO voice), a publisher (queues posts).
- **Kickoff prompt template** per format (recap, reel, show notes) using his four-part shape.
- **Sunday brief** for ZAO media: what shipped, what to cut, what to try.
- **Reuse what we have:** RewindZ recaps, the newsletter recap voice, ZAO 101 reels, Postiz queue. No new paid tools.

Built: [ZAODEVZ/zao-media-studio](https://github.com/ZAODEVZ/zao-media-studio) (private). Four agents in .claude/agents, four kickoffs, `npm run brief` pulls the live ZM CRM and WaveWarZ stats. First brief (16 Nov) found ZM quiet for 26 days and ZAOstock 2026 missing from the archive. Transfer to bettercallzaal later if Zaal wants it.

Sources: [ChatPRD episode write-up](https://www.chatprd.ai/how-i-ai/william-imoh-built-a-norwegian-tutor-that-refuses-to-speak-english), [Lenny's show notes](https://www.lennysnewsletter.com/p/how-this-founder-built-a-better-duolingo), [How I AI on Apple Podcasts](https://podcasts.apple.com/podcast/how-i-ai/id1809663079).

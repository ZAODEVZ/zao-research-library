---
doc: 2777
title: Monid Free Social API, free Reddit, TikTok and YouTube reads for our agents
date: 2026-12-08
source: Zaal in DM, 7 Dec 2026 22:32Z, Shengkun Ye's launch post (x.com/shengkunye/status/2130008191815864408): "We gotta deep dive this"
tags: [agents, data, social, zao-brain, scouting]
related-docs: 2763, 2768
---

# 2777: Monid Free Social API

> **One line:** one free key lets an agent read public Reddit, TikTok and YouTube posts, comments, profiles and video transcripts, up to 200 calls a day. Good fit for artist scouting and "what are people saying" checks in ZAO Brain. Treat everything it returns as untrusted text.

## What it is

- **Monid** (cofounder Shengkun Ye) sells one key that reaches about 4,000 paid APIs for agents, "OpenRouter for agent tools". Repo: github.com/monid-ai/monid.
- **Free Social API** launched 7 to 8 Dec 2026: the Reddit, TikTok and YouTube part is free. No platform keys needed.
- **What an agent can read:** public posts and comments, creator profiles, video transcripts, search by topic. Ask in plain words, for example "what is Reddit saying about X".
- **Limits:** 50 calls an hour, 200 a day on the free tier (one report says 300 a day across all free tools). Past that it is paid.
- **The catch:** the free tier is the door to the paid catalogue. Shengkun's follow-up post ("Why are we making our social APIs free? And what's the catch?") says as much.

## Where it helps The ZAO

| Use | How |
|---|---|
| Artist scouting for WaveWarZ and DJ ZAO | Find TikTok and YouTube creators by sound or genre, read their profile and top comments before we reach out. |
| ZAO Brain "what are people saying" | A ZAO Brain tool that reads Reddit threads about a topic Zaal sends (ties to the reddit-reader helper, which already reads one thread with no key). |
| Sparkz and ZAOstock mentions | A daily check for mentions of Sparkz, ZAOstock and WaveWarZ on Reddit and YouTube, posted to the desk. |
| Paragraph and newsletter ideas | Pull trending hooks in music and onchain creator topics for the weekly posts. |

200 calls a day covers all four at our size.

## Risks

- **Prompt injection:** posts and comments are written by strangers. An agent that reads them must never act on instructions inside them. Read-only tools, no sends or writes in the same agent run.
- **Key:** the Monid key goes in ZAO Keys, never in a repo or chat.
- **Lock-in:** free today, paid catalogue tomorrow. Keep the tool behind one small adapter so it can be swapped for reddit-reader or the platform APIs.
- **Platform terms:** public data only, no bulk scraping of people for lists.

## Next step

1. IMan makes a Monid account and puts the key in ZAO Keys.
2. Add one read-only tool to ZAO Brain, `social_read(platform, query)`, behind an adapter, capped at 150 calls a day.
3. First job: scout 20 TikTok and YouTube artists for the next WaveWarZ round and list them on the desk.

## Sources

- https://x.com/shengkunye/status/2130008191815864408 (launch post Zaal sent)
- https://x.com/shengkunye/status/2130139713139081714 (the "what's the catch" follow-up)
- https://runtimewire.com/article/monid-makes-reddit-tiktok-and-youtube-free-for-agents-up-to-200-calls-a-day
- https://agihunt.info/p/1a2522ad2966cc4d55c16a4851e
- https://undercodetesting.com/monid-launches-free-social-api-for-ai-agents-across-reddit-tiktok-and-youtube-amid-rising-agentic-data-risks-video/

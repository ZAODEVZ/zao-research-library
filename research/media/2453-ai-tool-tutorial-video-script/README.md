---
topic: media
type: research
status: research-complete
last-validated: 2026-11-09
related-docs: 2423, 2452
original-query: Zaal DM 25197-202 (9 Nov) - "make a video too, or prep me a script to make one for next week. Look at all tutorial videos for ai tools and let's optimize. This is how I wanna make my YouTube: show the tools we are using and how others can use them"
tier: STANDARD
---

# 2453 - AI tool tutorial videos: what works, and Zaal's first script

> **One line:** the AI tutorials that get big views do four things: a clear promise in the first 15 seconds, a numbered ladder, every step typed live on screen, and real work instead of a toy app. The script below is a 10-minute first video, "How I run The ZAO with AI agents", built on those four, ready to record next week.

## What we watched (YouTube, 9 Nov 2026)

| Video | Channel | Views | Length | Why it works |
|---|---|---|---|---|
| Learn 80% of Claude Code in 10 Minutes | Sajjaad Khader | 442K | 9:56 | Promise in the title and first line, then a "7-level pyramid". Each level is one command typed live |
| Claude Code - Full Tutorial for Beginners | Tech With Tim | 1.97M | 35:49 | Plain step by step, beginner can follow along |
| I Have Spent 1000+ Hours With Claude Code | The Coding Sloth | 1.14M | 22:31 | Lessons from real use, not a feature list |
| My NEW AI Terminal and Code Editor // Orca Review | Christian Lempa | 132K | 26:04 | "You saw me use it in my last video": credibility from daily use. Asks "all-in-one or just hype?" and answers it honestly |
| Parallel Agent Orchestration with Orca | Joe Maddalone | 26K | 6:36 | No intro. One real project, one feature shown end to end |
| Ten short Orca clips (1 to 4 min) | various | 0.2K to 3K | under 4 min | Feature lists with no real work. Low views |

Pattern: on the same tool (Orca), the 26-minute review of real daily use got about 40 times the views of the 3-minute feature clips. Depth on real work wins.

## The four rules for Zaal's channel

1. **Promise first.** The first sentence says what the viewer can do by the end. No logo, no "hey guys".
2. **A numbered ladder.** "5 tools", "3 levels". Viewers know where they are, chapters write themselves.
3. **Type it live.** Every claim is shown on screen: the command, the result. Cut the waiting, keep the mistakes that teach.
4. **Real work, not a to-do app.** Zaal runs a real music community. That is the edge no tutorial channel has.

Plus, for "how others can use it": end every tool with **what it costs and the first step to copy it**.

## Optimise list (do from video 1)

- Title formula: number + outcome + "2026". Example below.
- Chapters in the description (YouTube timestamps), one per tool.
- Links to every tool and to our public repo in the description.
- Thumbnail: Zaal's face + the tool's screen + 3 words max.
- Cut a 60-second short from each tool section (5 shorts per video).
- One series, same shape every week: one workflow, start to finish.

## Script: video 1 (about 10 minutes)

**Title:** How I Run a Music Community With 5 AI Tools (2026)
**Alt:** I Gave My Music Community an AI Team. Here's the Setup.

### 0:00 Hook (15 s)
*Screen: Zaal on camera, then fast cuts of each tool running.*
> "I run The ZAO, a music community, with a team of AI agents. In the next 10 minutes I'll show you the 5 tools we use every day, what they cost, and how you can set up the same thing tonight."

### 0:15 Why this channel (30 s)
*Screen: Zaal on camera.*
> "Most AI tutorials build a to-do app. I'll show you real work: our research library, our events, our music. Every tool here is one we actually use. If something breaks, you'll see it."

### 0:45 Tool 1: Claude Code, the worker (2 min)
*Screen: terminal, type `claude` in a real ZAO folder.*
- Say what it is: an AI that works inside your computer's folders, reads files, writes code, runs commands.
- Live: ask it one real task, e.g. "summarise the open tasks in this folder". Show the answer.
- Line: "This is the one tool I'd keep if I could only keep one."
- **Cost and first step:** comes with a Claude paid plan. Install command from claude.ai/code, then type `claude` in any folder.

### 2:45 Tool 2: Orca, many workers at once (2 min)
*Screen: Orca app, 2 or 3 agent panes side by side.*
- Say what it is: one window that runs several AI agents at the same time, each in its own copy of the project so they never overwrite each other.
- Live: give two agents two different small tasks, show both working, show the changes in the side panel.
- Line: "One agent is an assistant. Three agents at once is a team."
- **Cost and first step:** free, open source (stablyai/orca). Works with the AI plan you already pay for. Download from onorca.dev.

### 4:45 Tool 3: GitHub, the memory (1.5 min)
*Screen: our research library on GitHub, scroll the topics.*
- Say what it is: every piece of research the agents do lands here as a page, so nothing gets lost in a chat.
- Live: open one recent doc, show the one-line summary at the top.
- Line: "AI forgets. GitHub doesn't."
- **Cost and first step:** free. Make one repo, tell your agent "save every answer as a page here".

### 6:15 Tool 4: a Telegram bot, the assistant on my phone (1.5 min)
*Screen: phone screen recording of ZOE in Telegram.*
- Say what it is: a bot that sends my daily list and takes notes from the team, so I don't open a laptop to stay on top.
- Live: show the morning list arriving, send it one note.
- Line: "My phone is the dashboard, the agents do the work."
- **Cost and first step:** Telegram bots are free to make (@BotFather). The brain behind it uses the same AI plan.

### 7:45 Tool 5: Codex, the second opinion (1 min)
*Screen: same task given to Codex.*
- Say what it is: a second AI coder. When one gets stuck, the other often doesn't.
- Line: "Two different brains beat one brain twice."
- **Cost and first step:** comes with a ChatGPT paid plan.

### 8:45 The whole loop (45 s)
*Screen: simple drawing: phone (Telegram) -> agents (Claude Code / Codex in Orca) -> GitHub -> back to phone.*
> "I send an idea from my phone. The agents research and build it in Orca. The result lands in GitHub. I get the link back on my phone."

### 9:30 What it costs + call to action (30 s)
*Screen: on camera, cost list on screen.*
> "Orca, GitHub and Telegram are free. You need one AI plan to start. Links to everything are below. Next week: I'll set this up from zero on a fresh laptop. Subscribe so you catch it."

## Before recording (checklist)

- [ ] Orca installed and tested on the recording machine (worker-start, 2 panes)
- [ ] One real task picked per tool, done once before so it runs clean on camera
- [ ] Nothing private on screen: no keys, no .env, no private chats, no money figures
- [ ] Description written: chapters + links (claude.ai/code, onorca.dev, github.com/stablyai/orca, core.telegram.org/bots, chatgpt.com/codex)
- [ ] Short cut list: 5 x 60 s, one per tool

## Sources

- YouTube search and auto-transcripts, 9 Nov 2026: 3aKVArutiIU (Sajjaad Khader), tzDDNWU21uQ (Christian Lempa), vZUUHMCBoQg (Joe Maddalone); view counts from the same search for ntDIxaeo3Wg (Tech With Tim) and YAsxyoTWFDA (The Coding Sloth)
- Orca: github.com/stablyai/orca, onorca.dev

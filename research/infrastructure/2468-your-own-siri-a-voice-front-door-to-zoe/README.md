---
topic: infrastructure
type: research
status: research-complete
last-validated: 2026-11-11
related-docs: 2467
original-query: "Can u find me a way to make my own siri" (Zaal, 11 Nov 2026)
tier: STANDARD
---

# 2468 - Your own Siri: a voice front door to ZOE

> **One line:** You do not need to build an assistant. ZOE is already the brain. What is missing is ears and a mouth: a way to start talking, speech turned to text, ZOE's answer, and text turned back to speech. The fastest version is a phone button that does exactly that, and it can exist in a day.

Read on 11 Nov 2026 from guides and project pages. Most sources are third-party guides, so the steps below are a plan to test, not a tested build. Source numbers like [S1] point to the list at the end.

## The four parts of any voice assistant

| Part | What it does | Options |
|---|---|---|
| 1. Trigger | Starts listening | A phone button, or a wake word ("hey ZOE") |
| 2. Speech to text | Turns your voice into words | The phone's own dictation, or Whisper |
| 3. Brain | Decides and acts | ZOE, as she is today |
| 4. Text to speech | Says the answer | The phone's voice, Piper (free, local), or a paid voice |

Siri is weak at part 3. ZOE already has part 3, with your vault, tasks and repos behind it. So the work is parts 1, 2 and 4.

## Three ways to do it, smallest first

### A. Phone button (start here)

An iPhone Shortcut on the Action Button: press, speak, the shortcut dictates your words, sends them to ZOE, and reads her answer aloud. [S1][S2]

- **Needs:** an iPhone 15 Pro or newer for the Action Button (older phones can use Back Tap or a Home Screen icon), and one web address on ZOE that takes text and returns text.
- **Work on our side:** one small endpoint on ZOE with a secret in the header, locked to you. The shortcut itself is about five steps.
- **Limits:** press to talk, no wake word. One question, one answer, unless the shortcut loops.
- **Cost:** nothing new.

### B. Always listening on the Mac

A small program on the Mac that waits for a wake word, then records, transcribes, asks ZOE and speaks. The common free stack is openWakeWord for the wake word, Whisper for speech to text and Piper for the voice. [S3]

- **Why a wake word matters:** running Whisper on everything the mic hears eats the whole CPU. The wake word is a tiny model that gates it. [S3]
- **Work:** a day or two, plus training or picking a wake word.
- **Limits:** only where the Mac can hear you.

### C. A speaker in the room

Home Assistant's Voice Preview Edition is an open smart speaker. Its voice pipeline lets you choose the "conversation agent", which can be your own model or service instead of the built-in one. [S4][S5] Home Assistant's Assist can also sit on the iPhone Action Button. [S6]

- **Work:** a Home Assistant install, the device, and a bridge from its conversation agent to ZOE.
- **Worth it only if** you also want it to control things in the house.

## If it should be a real conversation

A and B are turn by turn. For talking over each other, interruptions and low delay, the open frameworks are Pipecat and LiveKit Agents. Both are open source, Python, and self-hostable. [S7] This is a bigger build and the right second step, not the first.

## What I would do

1. Build A this week: the ZOE text endpoint plus a shortcut you install from a link.
2. Use it for a week and note what you actually ask.
3. If you want hands-free at the desk, add B on the Mac, reusing the same endpoint.

## Rules it must keep

- The endpoint answers only with your secret. No one else can talk to ZOE through it.
- Voice never moves money, signs or sends as you without a confirm step on screen.
- No private keys anywhere in it.

## Not checked

- Which iPhone Zaal uses.
- Whether ZOE already exposes a text-in, text-out web address that could be reused.
- Apple's current rules on replacing the Side button assistant. One report says third-party assistants may be allowed in the EU; no date found. [S2]
- Delay from end of speech to start of answer. To be measured on the first build.

## Sources

- [S1] The Rundown, "How to replace Siri with a free local model" (30 Apr 2026): https://www.rundown.ai/guides/how-to-replace-siri-with-a-free-local-model-9c547
- [S2] TechRadar, alternative assistants on iPhone and the Action Button route: https://www.techradar.com/computing/artificial-intelligence/apple-could-soon-let-iphone-owners-use-alternative-voice-assistants-to-siri-but-you-can-call-up-gemini-or-chatgpt-right-now-with-this-simple-hack
- [S3] Platypush, "Build a fully local voice assistant in 2026": https://blog.platypush.tech/article/Local-voice-assistant.md ; Kunal Ganglani, Whisper, Piper and Ollama wired together: https://dev.to/kunal_d6a8fea2309e1571ee7/local-ai-voice-assistant-stack-2026-whisper-piper-ollama-wired-together-572l
- [S4] Home Assistant, Voice Preview Edition launch: https://home-assistant.io/blog/2024/12/19/voice-Preview-edition-the-era-of-open-voice
- [S5] Custom Conversation integration for Home Assistant: https://github.com/michelle-avery/custom-conversation
- [S6] Home Assistant, Assist on Apple devices: https://www.home-assistant.io/voice_control/apple
- [S7] Fora Soft, Pipecat vs LiveKit Agents: https://www.forasoft.com/blog/article/pipecat-vs-livekit-agents

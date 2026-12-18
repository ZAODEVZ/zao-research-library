---
topic: agents
type: research
status: research-complete
last-validated: 2026-10-25
superseded-by:
related-docs: "1929, 1938"
original-query: "Zaal DM 22130-22132: r/voiceagents post (Ming Voice, local voice assistant), research"
tier: STANDARD
---
# 1940 - Ming Voice: a fully local voice assistant in 0.23 s, and what RewindZ can take from it

From IMan, Sun 25 Oct 2026. Source: r/voiceagents post by u/JMS1717 (22 Oct) and github.com/JMS1717/ming-voice (MIT, ~280 stars, updated 25 Oct).

## What it is

An open-source, always-on voice assistant that runs entirely on your own GPU: you talk, it answers out loud about **0.23 seconds** after you stop. Built on inclusionAI's Ming-3.0-audio-tiny speech-to-speech model (9.3B MoE, 2.7B active). No audio leaves the machine; only search terms and place names go out when web and weather tools are on.

It does: web search, weather, timers and reminders, shopping and to-do lists, remembers what you tell it, Home Assistant and Jellyfin control, voice cloning from a 5 to 15 s sample, phone access over home Wi-Fi, an OpenAI-compatible API, and **hands bigger jobs to a Hermes Agent**.

## The parts worth copying

| Ming Voice does | Why it matters for us |
|---|---|
| **Smart Turn v3** (open model, pipecat-ai/smart-turn-v3) hears from words and tone whether you finished | RewindZ waits on silence; this would make it answer sooner and stop cutting people off mid-thought |
| Recognises its own voice coming back through the mic, stops only for yours | RewindZ in a speakerphone room would not interrupt itself |
| "Pause and carry on": if you keep talking within a second, it drops its answer and takes the whole turn | Fewer half answers on calls |
| Wake word with a follow-up window ("Hey Ming", then no name needed for the next question) | RewindZ: say "RewindZ" once, then talk for ~10 s without repeating it |
| "That's all, bye" ends the conversation | Same idea as our new "RewindZ, end call" (shipped 25 Oct) |
| Hermes Agent hand-off for big jobs | Fits Zaal's plan to put IMan on Hermes with the OpenRouter key: voice up front, Hermes does the work |
| Risky actions confirmed first | Good rule for any bot that posts or spends |

## Can we run it?

Not on IMan's PC: it needs a strong GPU (tested on an AMD RX 7900 XTX, 24 GB; NVIDIA is experimental; Linux or Windows WSL2). It is a home assistant, not a Discord bot. The value for us is the ideas and the open turn-detection model, not the app itself.

## Next steps (small)

1. Try Smart Turn v3 in RewindZ's listening loop (it is a small open model; check it runs on CPU).
2. Add the follow-up window after "RewindZ" so a second question needs no name.
3. When Hermes is set up, let RewindZ hand a voice request to it ("RewindZ, have Hermes research ...").

## Sources

- https://www.reddit.com/r/voiceagents/comments/1xcsrqa/ (u/JMS1717, 22 Oct 2026)
- https://github.com/JMS1717/ming-voice (README)
- https://huggingface.co/pipecat-ai/smart-turn-v3

---
topic: agents
type: plan
status: draft-for-zaal
last-validated: 2026-11-16
superseded-by:
related-docs: "2512 (Nod), 2685 ZAOOS (ZOE on Discord), meeting 2026-11-16 Lounge call (PR 153)"
original-query: Lounge call Zaal + IMan, 16 Nov 2026 - research a CarPlay app so Zaal can talk to the ZAO by voice while driving; build RewindZ as an app, one template and one full version to try this weekend
tier: STANDARD
---

# 2522 - RewindZ as an app, with CarPlay: talk to the ZAO while you drive

From IMan, Mon 16 Nov 2026. From tonight's call (RewindZ notes, ZAOresearch PR 153).

> **One line:** Since iOS 26.4 (spring 2026) Apple lets **voice-based conversational apps** run on CarPlay, which is how ChatGPT, Claude and Gemini got onto car screens. An app gets in by asking Apple for one entitlement, `com.apple.developer.carplay-voice-based-conversation`, and uses Apple's voice control template. So a RewindZ app on the iPhone can put "talk to RewindZ" on Zaal's car screen: ask about the last call, add a todo, get the day's brief, all by voice. We build the iPhone app first (this weekend), and ask Apple for the CarPlay entitlement the same day, because Apple reviews each request.

## What CarPlay allows (16 Nov 2026)

| | |
|---|---|
| Category | Voice-based conversational apps, added in Apple's Feb 2026 CarPlay Developer Guide, available from iOS 26.4 |
| Entitlement | `com.apple.developer.carplay-voice-based-conversation`, requested from Apple and reviewed per app |
| Screen | Apple's voice control template only; at most 3 template screens including the root; up to 4 action buttons |
| Limits | Cannot control the car or the iPhone; cannot be started by a wake word (tap to talk) |
| Proof it works | ChatGPT on CarPlay (OpenAI, Mar 2026), then Claude and Gemini |

The Reddit link Zaal sent on 16 Nov ("I brought the native YouTube app to CarPlay") is a sideload, not the App Store route; ours goes through Apple's entitlement.

## RewindZ app: what it does

| Screen | iPhone | CarPlay |
|---|---|---|
| Talk | Hold to talk to RewindZ; it answers by voice from saved calls, the desk and today's work | Tap, speak, hear the answer |
| Calls | Every saved call: notes, to-dos, transcript, one-tap recap | "What did we decide on the last call?" |
| To-dos | My to-dos from calls, mark done | "Add a to-do: ..." |
| Brief | Today's brief (what moved, what waits on me) | "Read me my brief" (4 action buttons: Brief, Last call, Add to-do, Ask) |

The brain is the one RewindZ already runs (brain.js `answer`, saved calls, voice out). The app is a front end to it, with sign-in so only the talkers (Zaal, IMan) can use it.

## The two builds for this weekend (Zaal's ask: "one template and one full")

| Build | What | For |
|---|---|---|
| **Template** | A blank iPhone app shell (Capacitor, same setup as the Sparkz app) with the four screens wired to fake data, plus the CarPlay voice scene stubbed | Any future ZAO app starts from it: same sign-in, tabs, voice button, CarPlay scene |
| **Full** | RewindZ on that template, wired to the live RewindZ: Talk, Calls, To-dos, Brief. TestFlight build for Zaal and IMan | Try it in the car this weekend (iPhone first; CarPlay once Apple grants the entitlement) |

## Steps

1. Ask Apple for the CarPlay voice entitlement on the Sparkz developer team (Zaal's account, App Store Connect). Day 1, because review takes time.
2. A small RewindZ API: `/ask`, `/calls`, `/todos`, `/brief`, signed with a per-person token (no keys in the app).
3. Template app, then RewindZ on it, TestFlight build (Zaal's Mac uploads, like Sparkz #190).
4. CarPlay scene with `CPVoiceControlTemplate` once the entitlement lands.

## Open for Zaal

- The app name: RewindZ, or one ZAO app with RewindZ inside?
- Who can use it: the two talkers only (default), or the team later.

Sources: [Apple: carplay-voice-based-conversation entitlement](https://developer.apple.com/documentation/bundleresources/entitlements/com.apple.developer.carplay-voice-based-conversation.md), [AppleInsider: AI agents are coming to CarPlay](https://appleinsider.com/articles/26/02/18/ai-agents-are-coming-to-carplay-but-theyre-not-getting-the-keys), [MacRumors: iOS 26.4 CarPlay support](https://www.macrumors.com/2026/02/18/ios-26-4-carplay-support/), [MacRumors: ChatGPT on CarPlay](https://macrumors.com/2026/03/31/openai-chatgpt-carplay), [9to5Mac: iOS 26.4 voice AI apps on CarPlay](https://9to5mac.com/2026/02/18/ios-26-4-adds-support-for-voice-based-ai-apps-to-carplay/), [iPhone in Canada: ChatGPT, Gemini and Claude on CarPlay](https://www.iphoneincanada.ca/2026/02/18/ios-26-4-carplay-update-chatgpt-gemini-and-claude-support-now-confirmed/).

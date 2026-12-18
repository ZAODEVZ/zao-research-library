---
topic: technology
type: research
status: research-complete
last-validated: 2026-11-11
related-docs: 2439, 2460
original-query: two links sent by Zaal with no note, 10 and 11 Nov 2026 - x.com/naometzger/status/2120269096574939254 and reddit.com/r/hackrf/s/SxgrD3Zspk
tier: STANDARD
---

# 2461 - Two links: Naomi Metzger's AI documentary method, and All Radio Tools

> **One line:** Naomi Metzger's three habits for making a video in an AI chat are worth copying into our recap and movie work today, at no cost. All Radio Tools is a free Android app that shows every radio signal around a phone; the useful part for us is the phone-only half (Wi-Fi and Bluetooth checks at an event), and the rest needs a HackRF radio we do not have.

Read on 11 Nov 2026. Source numbers like [S1] point to the list at the end. Nothing was installed or built.

## 1. Naomi Metzger: a documentary made fully in chat

Posted 10 Nov 2026. About 21,000 views, 376 likes and 709 bookmarks when read. [S1] She is the author of the cookbook in doc 2439.

She made a 49-second, Vox-style documentary about a Binance hack without After Effects or any editing software, and lists three things she learned:

| Habit | What it means | Where we use it |
|---|---|---|
| Study the reference frame by frame | Give the AI one large frame every quarter second of a reference video, so it sees the real pacing and layout and does not skim | Before a recap video or the BetterCallZaal movie, feed frames of a video we like in that style |
| A project manager chat | One chat only turns rough thoughts into a clear brief, then a fresh chat does the build from that brief. Fewer rebuilds and less usage | Same split we use for research: one session plans, a clean one builds |
| A numbered fix list | Turn feedback into numbered fixes so only those items change and the rest is left alone | Any review round on a video, deck or page |

She shares her prompt with anyone who comments "heist" on the post. The video itself was not watched here, only its details.

**Verdict: COPY.** These are working habits, not a tool. Nothing to buy or install.

## 2. All Radio Tools: every signal around a phone in one app

Posted on r/hackrf about 9 Nov 2026 by its author. [S2] The repo is 6 weeks old (created 28 Sept 2026), has 51 stars, licence GPL-3.0, written in Kotlin, and released version 1.10.4 today. [S3] Free, no ads, no account, no tracking. Android 12 or newer, installed from a file on GitHub, not from the Play store.

What it does, by what you need:

| You need | You get |
|---|---|
| Only the phone | Wi-Fi scanner with channel crowding, speed test, coverage map, list of devices on the network, network safety check, fake access point detection. Bluetooth scanner, and a detector for unknown trackers (AirTag, SmartTag, Tile). NFC tag read and write. A hidden camera detector and a drone detector |
| The phone plus a HackRF radio on USB | More than 30 receive-only tools: aircraft and ship maps, Meshtastic and MeshCore messages, LoRa, emergency beacons, weather satellite images, pagers, walkie-talkie channels, and a spectrum view from 1 MHz to 6 GHz |

A HackRF is a separate radio board that costs money. We do not own one.

**Where it could help us:**

- **Event Wi-Fi.** At a venue, the Wi-Fi half shows which channels are crowded and how fast the line is before a stream starts. This needs only a phone.
- **Off-grid messaging at a festival.** It can read Meshtastic traffic, which is the common way to message without mobile signal. It only listens; sending needs Meshtastic devices of our own.

**Cautions:**

- **The licence is GPL-3.0.** We can use the app freely. If we copied its code into a product of ours, that product would have to be GPL too.
- **Young and lightly tested.** The author says only one decoder was checked against a real recording; the rest were tested on made-up signals.
- **The law.** The author's own notes: receive only; use the Wi-Fi security tools on your own networks; in many countries you may not pass on what you hear on pagers and walkie-talkies; uploads to WiGLE become public. [S3]
- **Installing from a file** outside the Play store means trusting the author. The code is open, which helps, but nobody here has read it.

**Verdict: WATCH.** Worth one try of the phone-only Wi-Fi tools at the next live event. No reason to buy a radio for it.

## Open questions

1. Was the radio app sent for an event use (Wi-Fi checks, mesh messaging at a festival) or as general interest?
2. Do we want Naomi's prompt? It means commenting "heist" from one of our accounts.

## Sources

- [S1] Naomi Metzger on X, 10 Nov 2026: https://x.com/naometzger/status/2120269096574939254
- [S2] r/hackrf post by the author, read 11 Nov 2026: https://www.reddit.com/r/hackrf/s/SxgrD3Zspk
- [S3] ToftMalone/All-Radio-Tools, repo and README, read 11 Nov 2026: https://github.com/ToftMalone/All-Radio-Tools

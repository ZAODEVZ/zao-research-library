---
doc: 2772
title: EyeTeaJohnny's repos and woWebcast, a P2P streaming stack pitched as a mediasoup alternative
date: 2026-12-07
source: https://github.com/EyeTeaJohnny (sent by Zaal 6 Dec 2026, "deep dive all repos")
tags: [technology, streaming, webrtc, mediasoup, security-gate]
related-docs: 2486, 1030
---

# 2772: EyeTeaJohnny's repos and woWebcast

> **One line:** Of 4 public repos only one is real and new: **woWebcast** (created 6 Dec 2026), a browser-to-browser WebRTC streaming page plus a small signaling server, written for his WOSTR geo-verification platform and pitched in its README as a mediasoup replacement. It is honest that it caps at 5 to 10 viewers, and its signaling server has no authentication, so anyone with a session id can take the host's place. **Verdict: not for ZAO streams or events (hundreds of viewers). Worth a small test for 6-person rooms like Fractal breakouts, only after the host-takeover hole is fixed.** Zaal's open mediasoup research (ZAOresearch PR 21, doc 2604) stays the plan for scale.

## Gate

`node scripts/gate.mjs` (ZAODEVZ/zaowire, doc [2486](../../security/2486-the-gate-what-gets-checked-on-a-strangers-repo-before-review/)):

| Repo | Gate | Notes |
|---|---|---|
| EyeTeaJohnny/woWebcast | REVIEW, 1 MEDIUM (repo under two weeks old), 1 LOW (one contributor) | Read over the API only, nothing cloned or run |
| EyeTeaJohnny/ETJ-MoonBeam | empty repo (0 KB, 2021) | nothing to review |
| polygonjs-vue3-example | 2022 fork, untouched | not his code |
| microverse-builder | 2022 fork of Croquet Microverse, untouched | not his code |

Account: "BeWell Meshed", on GitHub since May 2021, 4 public repos.

## What woWebcast is

Three files that matter: `index.html` (one 180 KB self-contained page, no framework), `signaling-server.js` (300 lines, Node `ws`) and a 37 KB README. Apache 2.0.

- Host streams camera, screen or a media file; viewers connect straight to the host over WebRTC. The server only passes connection messages.
- Same-browser testing uses BroadcastChannel, cross-device uses the WebSocket server.
- The host can relay a viewer's stream to other viewers.
- STUN from Google, TURN from the free public `openrelay.metered.ca` relay.

## What it gets right

- Its own README says where it stops: mesh P2P, best for 2 to 10 people, no server recording, no transcoding, "DON'T use when you need 50+ participants". That honesty is a good sign.
- Near zero running cost: one tiny Node process, no media server.
- Streaming a pre-recorded file to a small room is simple and could suit listening parties.

## What is wrong with it today

| Problem | Where | Why it matters |
|---|---|---|
| **Anyone can become the host** | `join-session`: peer id and role come from the client (`message.peerId`, `message.role`) and overwrite the session map entry | Knowing a session id is enough to replace the host's connection or impersonate any peer |
| No authentication, no origin check, no rate limit | the whole server (its own header says "add rate limiting and authentication") | Open to anyone who finds the URL; easy to flood |
| No message size limit | `new WebSocket.Server({ server })` with defaults | One client can push very large messages |
| Free public TURN relay | `index.html` ICE config | No uptime promise, shared with strangers; real use needs our own TURN |
| Mesh upload cost | architecture | Host uploads one copy per viewer; on a phone or home line 5 to 10 viewers is the real ceiling |
| Recording client side only | README | RewindZ-style recaps and replays would need extra work |

## Fit for The ZAO

| Use | Fit |
|---|---|
| ZAO streams, ZAOstock, WaveWarZ battles (hundreds to 1,000 viewers) | No. Needs an SFU (mediasoup, LiveKit) or a CDN stream |
| Fractal breakout rooms (about 6 people) | Possible, after the host-takeover fix, our own TURN and a sign-in check |
| Small listening parties from a file | Possible, same conditions |

## If we test it

1. Fork, never run his server as is. Fix `join-session` so the server assigns peer ids and only the session creator holds the host role (a signed host token).
2. Add `verifyClient` with an origin allowlist, `maxPayload`, and a per-IP join limit.
3. Run our own TURN (coturn) instead of the public relay.
4. Test one 6-person room on phones before anything else.

Related: doc [1030](../../events/1030-zaostock-livestream-media-production/) (how ZAOstock actually streamed).

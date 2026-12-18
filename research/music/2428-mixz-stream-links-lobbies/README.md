---
topic: music
type: research
status: research-complete
last-validated: 2026-11-06
related-docs:
original-query: "Zaal DM 24681-24691: stream still glitchy, each stream needs its own slug tied to its lobby (mixz.com/stream73822762), lobbies are trash, research what's out there on GitHub before implementing"
tier: STANDARD
---

# 2428 - MixZ per-stream links, lobbies and live audio: what already exists

> **One line:** The unique link is the easy part. The glitches come from how MixZ carries the set today (free public relays plus laptop-to-listener audio). The closest ready-made fix is LiveKit's livestream example; the cheapest at scale is Cloudflare's Realtime SFU with one small server per room.

Nothing was built or changed. Stars and last-push dates are from the GitHub API on 6 Nov 2026. Anything not checked in the repo itself is marked **(unverified)**.

## Why /stream glitches today (from the MixZ repo)

- `web/dj/LiveMix.js` and `RemoteLink.js` send the set state through two free public MQTT brokers (`broker.emqx.io`, `broker.hivemq.com`). The code itself says these "promise nothing about how long they keep a message", and anyone can overwrite the retained message.
- Listener audio is a PeerJS peer-to-peer WebRTC call with Google STUN only and no TURN server. Every listener is a separate upload from the host's laptop. Listeners behind strict NAT or on mobile data often never connect.
- A lobby is a fixed name (`/stream/zaal`, `mix.html#lobby=zaal`), held by a signed claim on that same public relay.

## Candidates

| # | Project | Stars / last push / licence | Rooms and links | How listeners hear it | Fit for MixZ |
|---|---|---|---|---|---|
| 1 | [LiveKit](https://github.com/livekit/livekit) + [livekit-examples/livestream](https://github.com/livekit-examples/livestream) | 22,068 / 2026-11-06 / Apache-2.0 (example: 255 / 2026-10-29 / no licence file) | `/host` and `/watch/[roomName]`; `generateRoomId()` then `createRoom`, signed viewer tokens, host enforced by JWT | WebRTC SFU, the host sends once and the server fans out; README claims sub-100 ms | Site stays static; 2-3 Vercel functions mint tokens; desk publishes the master bus via `MediaStreamDestination` |
| 2 | [Cloudflare Realtime SFU](https://github.com/cloudflare/realtime-examples) + [PartyKit](https://github.com/partykit/partykit) | 160 / 2026-10-15; PartyKit 5,744, MIT | One Durable Object per room id: state, host claim, expiry alarm on a server we own | WebRTC SFU (WHIP/WHEP), under a second | More custom code than LiveKit, no ready DJ-room app; a second platform beside Vercel |
| 3 | [Beatsync](https://github.com/freeman-jiang/beatsync) | 3,217 / 2026-06-12 / MIT | `/room/[roomId]`, 6-digit id, admin-only controls, liveness reaper (15 s ping, 60 s drop), cleanup when empty | Same file played at the same moment on every device, NTP-style clock sync | Good room/admin/expiry pattern; does NOT carry the live mix (no crossfades, FX); needs a Bun WebSocket server |
| 4 | [üWave](https://github.com/u-wave/core) | 36 / 2026-11-02 / MIT | One community per server, DJ waitlist | Synced YouTube/SoundCloud playback | Wrong model for a live two-deck mix |
| 5 | [Owncast](https://github.com/owncast/owncast) | 11,650 / 2026-10-26 / MIT | One stream per server, no rooms | RTMP in, HLS out, 5-30 s **(general HLS figure)** | Radio station, not per-set lobbies; VPS + OBS |
| 6 | [AzuraCast](https://github.com/AzuraCast/AzuraCast) | 4,086 / 2026-11-06 / AGPL-3.0 | Stations made by an admin | Icecast, 3-15 s; browser "Web DJ" **(docs, unverified)** | Docker VPS, ~2 GB RAM |

Checked and rejected: CyTube (calzoneman/sync) and howardchung/watchparty (synced video rooms, no live audio); plug.dj/turntable clones (tiny or dead); JMPerez/c (Spotify only, 2020); Clubhouse clones (unmaintained demos); Janus and mediasoup (solid engines with no room app, more work than LiveKit for the same result).

## Cost (audio only, 128 kbps is about 58 MB per listener-hour)

- **LiveKit Cloud Build (free):** 5,000 participant-minutes a month, 100 at once. About 83 listener-hours a month, one big set can use it up. Paid "Ship" includes 150,000 minutes; its price is **unverified**. Self-host is free software on a VPS with open UDP ports.
- **Cloudflare Realtime:** 1,000 GB egress free a month (SFU and TURN share it), then $0.05/GB. About 17,000 listener-hours a month free.

## Recommendation

1. **LiveKit, copying the livestream example.** GO LIVE calls a Vercel function that makes a random id, creates the room with the lobby and host in its metadata, and returns `mixz.com/stream/<id>` plus a host token. Listeners open the link and hear the real mix in under a second. A lobby becomes a page that points at its current live id. Least new code; the free tier is small.
2. **Cloudflare Realtime SFU + one PartyKit room per stream.** Cheapest at scale, real host ownership and expiry on our own server. More code and a second platform.
3. **Keep it free with Beatsync-style rooms.** Random id, admin role, reaper expiry, synced playback instead of live audio. Listeners do not hear the mix itself, and it still needs a socket server outside Vercel.

Whichever way: the free MQTT brokers and the STUN-only peer-to-peer call should go. They are the most likely cause of the glitches. The server-side key in options 1 and 2 belongs to the app, never to a user.

Sources: [LiveKit pricing](https://livekit.io/pricing), [LiveKit quotas](https://docs.livekit.io/deploy/admin/quotas-and-limits/), [Cloudflare Realtime SFU pricing](https://developers.cloudflare.com/realtime/sfu/pricing), the repos linked above via `gh api`, and the MixZ source at bettercallzaal/ZAOMixZ main.

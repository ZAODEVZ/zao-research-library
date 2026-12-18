---
topic: media
type: research
status: research-complete
last-validated: 2026-11-12
related-docs: 1030, 1346, 2141, 2153, 2474, 2477
original-query: "Research this and Plex and let's think thru how we make this for the zao media" (Zaal, DM 12 Nov 2026, with the r/coolgithubprojects post "700 GitHub stars in 24 hours: my free, open-source Netflix-style app for your media server", which is HolyArrs)
tier: STANDARD
---

# 2480 - A media server for ZAO Media: Plex, the open alternatives, and how ZM would run one

> **One line:** Plex is a closed media server whose remote-watch features sit behind a pass that tripled its lifetime price to $749.99 on 1 July 2026. For ZAO Media (ZM, doc 2153) the open ones are better and free: **Jellyfin** for the recordings and shows, **Navidrome** for the music catalogue, **PeerTube** if the public video channel should federate, **Owncast** for a self-run live stream. Verdict: **TEST Jellyfin plus Navidrome on the ZAO VPS with the Space recordings and the MixZ catalogue as the first library, SKIP Plex, TRY PeerTube only when the public channel needs to live outside YouTube.** The Reddit post Zaal sent is **HolyArrs** (948 stars in 3 days): a Netflix-style front end that runs your downloads and requests and hands the files to Plex, Jellyfin or Emby. It is great for a home movie library, but it does not fit ZM, because our library is recordings we make ourselves, not titles we fetch.

Read on 12 Nov 2026: GitHub for each project (stars, licence, last push), Plex's own pricing post and the May 2026 coverage, our docs 2153 (ZM) and 2141 (recordings triage). Source tags like [S2] point to the list at the end.

## What ZM has to hold

From doc 2153 and this autumn's work, the media ZAO makes or gets:

| Kind | Where it is now | Volume |
|---|---|---|
| X Space recordings and transcripts (WaveWarZ, Wave Wednesday) | spaces-recap on IMan's PC, RewindZ | 3 a week, 1 to 3 hours each |
| Discord call recordings (RewindZ, Craig) | zao-craig, ZAOresearch meeting notes | several a week |
| Show recordings: ZAOstock, COC Concertz, ZABAL | Drive, YouTube, phones | a few a month, large |
| Songs: WaveWarZ battle songs, MixZ sets, IMIX makes | wavewarz.info, MixZ local, Drive | 1,706 battle songs on the API alone |
| Reels, promos, the BetterCallZaal movie | Drive, Postiz queue | daily |
| Earned media: podcast appearances | nowhere (doc 2153's gap) | rare |

Today it is scattered across Drive, YouTube, two bots and a PC. A media server is one home with one login, searchable, playable on a phone, with a record of what exists.

## Plex, in numbers

- Closed source. The server is free; Plex Pass is $6.99 a month or $69.99 a year; a Remote Watch Pass for people who only watch remotely is $1.99 a month or $19.99 a year. [S1]
- The Lifetime Plex Pass went from $120 to $250 in March 2025 and to **$749.99 on 1 July 2026**; a 5-year pass at $249.99 was added. [S1]
- Remote streaming, hardware transcoding, downloads and server management sit behind the pass. [S1]
- For a community: every member who watches remotely needs their own pass or ours; no control over the client; no federation; the company has moved the goalposts twice in 16 months. **SKIP.**

## The open alternatives

| Project | Stars, licence, last push | What it is | Fits ZM for |
|---|---|---|---|
| **Jellyfin** | 59k, GPL-2.0, 12 Nov 2026 | The free Plex: movies, shows, music, live TV, apps on every platform, user accounts, no pass | Recordings, shows, the movie, reels: the general library |
| **Navidrome** | 25k, GPL-3.0, 12 Nov 2026 | A music server with the Subsonic API, so any Subsonic app plays it; playlists, scrobbling, multi-user | The song catalogue: battle songs, MixZ sets, IMIX |
| **PeerTube** | 15k, AGPL-3.0, 10 Nov 2026 | Federated video (ActivityPub), P2P playback, live streaming, channels people can follow from Mastodon | A public ZM channel that is not YouTube |
| **Owncast** | 12k, MIT, 11 Nov 2026 | Self-hosted live stream with chat | The ZM Farcaster show or WaveWarZ nights streamed from our own box |
| **Audiobookshelf** | 15k, GPL-3.0, 12 Nov 2026 | Audiobook and podcast server with its own apps | If the Space recordings are published as a podcast feed |
| **Immich** | 119k, AGPL-3.0, 12 Nov 2026 | Photos and video, the Google Photos replacement | Show photos; not a player for the catalogue |
| HolyArrs (the Reddit post) | 948, AGPL-3.0, 12 Nov 2026 (created 9 Nov) | One 15 MB Go app replacing Sonarr, Radarr, Lidarr, Bazarr, Prowlarr and Seerr: browse like a streaming app, request a title, it finds and downloads it via qBittorrent or SABnzbd, then hands it to Plex, Jellyfin or Emby | Not ZM: it fetches outside titles from indexers; our catalogue is our own Spaces, shows and songs. Worth a look only if ZM ever runs a members film night library |
| Kyoo | 2.6k, GPL-3.0 | Movies, series, anime, low maintenance | Thin for us |
| Lunarr | 386, Apache-2.0 | Headless movie and TV manager | Thin |
| gabenunez/MEDIA | 0 stars, no licence, Jul 2026 | A Node Plex alternative with a one-command VPS installer | Too new, no licence |

The starwire-style read (doc 2477): pick one bottleneck. Ours is "where is the recording of that Space", so the library comes before the channel.

## The ZM version

```
ZAO VPS (where ZOE runs)
  |-- Jellyfin      recordings, shows, movie, reels      members sign in, apps on phone and TV
  |-- Navidrome     songs: WaveWarZ, MixZ, IMIX           Subsonic apps, playlists per battle night
  |-- a sync job    spaces-recap and zao-craig drop files straight into the library folders
  |-- (later) PeerTube or Owncast for the public channel and the live show
```

- **Accounts:** Jellyfin and Navidrome both have local users. Tie them to the ZAO member list by hand first; a Farcaster or Respect-gated login is a later plugin.
- **Ingest:** RewindZ already writes the Space audio and transcript to a folder; point it at the Jellyfin library and the recording is playable the morning after. Same for zao-craig and the newsletter audio.
- **Metadata:** Jellyfin reads NFO files; Navidrome reads ID3 tags. The spaces-recap meta.json already has title, host, date; a 20-line script writes the NFO.
- **Storage:** Space recordings are small (AAC); shows are not. Budget 500 GB on the VPS or an attached volume before the first ZAOstock upload.
- **Cost:** zero in licences. The VPS disk and a domain. Plex would be $70 a year for one pass and still not ours.
- **What stays on YouTube and Drive:** the public reach. ZM is the archive and the member player, not a replacement for distribution.

## Build, in order

1. IMan: Jellyfin and Navidrome in Docker on the VPS, one shared `media/` volume, two subfolders. One evening.
2. Seed: the last month of Space recordings (spaces-recap data) and the MixZ set folder.
3. Sync: RewindZ copies each finished recording into `media/spaces/<date>-<title>/` with an NFO; Navidrome watches `media/music/`.
4. Accounts for Zaal and IMan, then the fractal members who ask.
5. After a month: decide on PeerTube (public, federated) or Owncast (live) based on what people actually open.

## Verdict

**SKIP** Plex. **TEST** Jellyfin plus Navidrome on the VPS with the Space recordings and MixZ as the seed library. **TRY** PeerTube or Owncast later for the public and live side. **SKIP** HolyArrs for ZM (the Reddit post): it is a download-and-request front end for outside titles, not a home for our own recordings. Two calls for Zaal: does ZM live on the ZOE VPS or its own box, and who gets accounts first.

## Sources

- [S1] plex.tv blog "New Lifetime Plex Pass Pricing" and May 2026 coverage (9to5mac, MacRumors, Neowin, AlternativeTo). Read 12 Nov 2026.
- [S2] GitHub API, 12 Nov 2026: jellyfin/jellyfin, navidrome/navidrome, Chocobozzz/PeerTube, owncast/owncast, advplyr/audiobookshelf, immich-app/immich, zoriya/Kyoo, lunarr-app/lunarr-go, gabenunez/MEDIA, HolyArrs/HolyArrs (README read 12 Nov 2026: about 15 MB download, 140 MB RAM idle with 10,000 titles, replaces six apps).
- Related ZAOresearch: 2153 (ZM, the media aggregation system), 2141 (downloads and recordings triage), 1030 and 1346 (ZAOstock livestream), 2474 (ZM Farcaster), 2477 (starwire, pick one bottleneck).

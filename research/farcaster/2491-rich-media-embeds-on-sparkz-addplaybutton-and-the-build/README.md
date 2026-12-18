---
topic: farcaster
type: research
status: research-complete
last-validated: 2026-11-13
related-docs: 2476, 2485, 2486
original-query: "Research for sparkz. Try a different approach... Use my codebase! https://github.com/bluedrums/AddPlayButton" (Zaal, DM, 13 Nov 2026)
tier: STANDARD
---

# 2491 - Rich media embeds on Sparkz: what AddPlayButton does, why it broke, and the build

From IMan, Fri 13 Nov 2026.

> **One line:** AddPlayButton turns a music or video link into the platform's own embed player (an iframe URL built from the link) and opens it full screen inside the mini app. Sparkz should do the same: a link on a Hearth or Spark becomes a playable embed from an allowlist of about ten hosts, and anything else falls back to an Open Graph card. The "break" is most likely browser permissions, not the embed codes: the host iframe and AddPlayButton's own headers block autoplay, DRM and fullscreen for the nested player. **Verdict: BUILD in three PRs. LIFT AddPlayButton's URL-to-embed table (MIT, with credit). Do NOT lift its open proxy routes or its Permissions-Policy header.**

Read on 13 Nov 2026: bluedrums/AddPlayButton through the GitHub API only (tree, 18 files, 60 commits, 45 issues and PRs; never cloned, installed or run; gate result REVIEW, doc 2486). bettercallzaal/sparkz main at b30ebd8 through the API. The Farcaster Mini Apps spec and sharing guide. The farcasterxyz/client snapshot (30 Oct 2026) and backmeupplz/quilcast through the API. Live checks with curl: the oEmbed endpoints below, and response headers on addplaybutton.xyz and trysparkz.com. Single-source claims are marked [U].

## 1. What AddPlayButton does

| | |
|---|---|
| What it is | A Farcaster mini app (live at addplaybutton.xyz). Paste a link, get a "play button" card, cast it. Tapping the card opens the mini app and plays the track or video in the mini app window. Playlists with auto-advance. Built by Rain On Me Productions. MIT since 26 Oct 2026 (PR #45). Next.js, Neon Postgres, Neynar notifications. Repo description now reads "Hypersnap mini app for doing rich media embeddings and cross platform playlists" |
| Platforms | Spotify (track, album, playlist, episode, show), Apple Music, YouTube (watch, youtu.be, Shorts), Vimeo, SoundCloud, Mixcloud, Suno, Bandcamp. Code: `app/ClientPage.tsx` `detectPlatform()`, lines 330 to 411 |
| Last code change | 21 Feb 2026 (`88337e1`, `a4cdf6b`: "fix embedded player not loading on farcaster", "improve bandcamp playback"). No issue in the repo says what Farcaster broke |

### How a URL becomes a player

1. **Match the host by string.** `detectPlatform(url)` checks `url.includes("spotify.com")` and similar, pulls the id with a regex, and builds the platform's embed URL. Examples:
   - Spotify: `open.spotify.com/track/ID` becomes `https://open.spotify.com/embed/track/ID`
   - YouTube: `https://www.youtube.com/embed/ID?autoplay=1`
   - Vimeo: `https://player.vimeo.com/video/ID?autoplay=1`
   - SoundCloud: `https://w.soundcloud.com/player/?url=<encoded>&auto_play=true&visual=true`
   - Mixcloud: `https://www.mixcloud.com/widget/iframe/?feed=<encoded>`
   - Apple Music: swap `music.apple.com` for `embed.music.apple.com`
   - Suno: `https://suno.com/embed/UUID` (short `suno.com/s/` links are followed to find the UUID)
   - Bandcamp: `https://bandcamp.com/EmbeddedPlayer/?url=<encoded>&size=large`
2. **Get title and cover.** It calls the platform oEmbed endpoint through its own `/api/oembed` proxy (Spotify, YouTube, Vimeo, SoundCloud, Bandcamp). For Apple Music, Mixcloud and Suno it scrapes `og:image` and `og:title` with regexes in `/api/metadata` (Mixcloud through `api.mixcloud.com`).
3. **Store it.** A row with `url`, `platform`, `embedUrl`, `title`, `artist`, `coverImage` in Postgres.
4. **Cast it.** `sdk.actions.composeCast({ embeds: ["/share/<id>"] })`. The share page `app/share/[id]/page.tsx` sets `fc:miniapp` and `fc:frame` (cover as image, track title as button, cut to 32 characters), plus old Open Frames `of:` tags.
5. **Play it.** The button launches the mini app at the **home URL**, not at the track. `hooks/use-cast-deep-link.ts` polls `sdk.context.location`, reads which cast embed was tapped (`cast_embed` or `cast_share`), finds the play button id, and opens `components/embedded-player-modal.tsx`: a full-screen `<iframe src={embedUrl} allow="autoplay; clipboard-write; encrypted-media; fullscreen; picture-in-picture">`, with a referrer tweak for Bandcamp and Suno.

So the approach is not oEmbed HTML. It is "known host, build the iframe URL yourself", with oEmbed only for metadata. That is the right shape for Sparkz too, because it never puts third-party HTML on the page.

### What "Farcaster broke it" most likely means

No commit or issue names the cause, so this is a ranked guess from the code and the clients.

1. **The host iframe does not pass media permissions down (likely, web).** A mini app on the web runs inside the client's iframe. A player nested inside it only gets the browser features the outer frames allow. The Farcaster web client's mini app iframe is `allow="microphone; camera; clipboard-write"` with `sandbox="allow-forms allow-scripts allow-same-origin allow-popups"` (`apps/farcaster-web/src/components/miniApp/MiniApp.tsx`, line 1475, snapshot 30 Oct 2026). Quilcast, the Hypersnap client doc 2485 picked, is the same: `allow="clipboard-write; web-share"` (`src/miniapp.tsx`, line 1024). Neither grants `autoplay`, `encrypted-media` or `fullscreen`. Spotify's docs say that without `encrypted-media` the embed "will only allow users to listen to previews" (under 30 seconds). YouTube cannot autoplay or go full screen. The mobile Farcaster app is looser: its WebView sets `allowsInlineMediaPlayback` and `mediaPlaybackRequiresUserAction={false}` (`apps/farcaster-mobile/src/components/MiniApp/MiniApp.tsx`, lines 2766 to 2770).
2. **AddPlayButton blocks the same features itself (verified in code and live).** `next.config.mjs` sends `Permissions-Policy: encrypted-media=(), fullscreen=(), autoplay=()` on every page, added 25 Jul 2025 (`79d619b`). addplaybutton.xyz still sends it today. That header turns those features off for the page and every iframe in it, whatever the iframe's `allow` says. In browsers and Android WebView that honour Permissions-Policy, Spotify plays previews only and video cannot go full screen. Whether iOS WKWebView enforces it is not checked [U].
3. **The launch depends on location context.** The card always launches the home URL and the app works out the track from `sdk.context.location`. A client or a launch path that sends no `cast_embed` context (opening from a link, a share sheet, another client) opens the home screen with no player. The spec allows `action.url` with query params ("params declared here win on conflict"), so the track id can ride in the URL instead.
4. **Frames v1 is gone.** The share page still carries `of:` Open Frames v1 tags. The Farcaster client shows "Frames v1 have been deprecated" on old frames (`DeprecatedFrameBanner.tsx`). This is harmless while `fc:miniapp` is present, but anything that read only v1 tags stopped working.
5. **Ownership churn.** Neynar bought Farcaster on 21 Jan 2026, then Network School bought it from Neynar on 15 Oct 2026 (The Block). Client changes in that window are not documented anywhere I found [U].

## 2. The rich-embed landscape

### oEmbed in one paragraph

oEmbed (oembed.com, spec 1.0) is a simple JSON contract: GET `endpoint?url=<page>&format=json` and get back `type` (`photo`, `video`, `link` or `rich`), `title`, `author_name`, `thumbnail_url`, and for video and rich an `html` string to paste. Discovery: the page carries `<link rel="alternate" type="application/json+oembed" href="...">`. The public registry at oembed.com/providers.json lists 400 providers today. The `html` is the risk: it is third-party markup, often a `<blockquote>` plus a `<script>`. Sparkz should read oEmbed for title and thumbnail, and pull only the iframe `src` out of `html` when the host is on the allowlist. Never paste `html` into the page.

### Platform by platform (checked live on 13 Nov 2026 unless marked)

| Platform | Public oEmbed | Key needed | Player to embed | Notes |
|---|---|---|---|---|
| YouTube | Yes, `youtube.com/oembed`, discovery | No | iframe `youtube.com/embed/ID` (or `youtube-nocookie.com`) | oEmbed type `video`, gives title and thumbnail |
| Spotify | Yes, `open.spotify.com/oembed`, discovery | No | iframe `open.spotify.com/embed/{type}/ID` | oEmbed `html` already carries `allow="autoplay; clipboard-write; encrypted-media; fullscreen; picture-in-picture"`. Full tracks need `encrypted-media`; logged-out listeners may get previews [U] |
| SoundCloud | Yes, `soundcloud.com/oembed` | No | iframe `w.soundcloud.com/player/?url=` | type `rich` |
| Audius | Yes, `audius.co/oembed`, discovery | No | iframe `audius.co/embed/track/ID?flavor=card` | oEmbed returns the iframe with `allow="encrypted-media"`, 480 px tall. Sparkz already has an Audius spoke (`src/lib/plugins/community/audius/`) |
| Vimeo | Yes, `vimeo.com/api/oembed.json`, discovery | No | iframe `player.vimeo.com/video/ID` | |
| Mixcloud | Yes, `mixcloud.com/oembed/` (redirects) | No | iframe `mixcloud.com/widget/iframe/?feed=` | |
| TikTok | Yes, `tiktok.com/oembed` | No | iframe `tiktok.com/player/v1/ID` | the oEmbed `html` now returns that iframe |
| X | Yes, `publish.x.com/oembed` (`publish.twitter.com` redirects) | No | No iframe: `blockquote` plus `widgets.js` | Card only on Sparkz. Quilcast reads posts through fxtwitter's public API instead (`server/unfurl.mjs`) |
| Instagram | `graph.facebook.com/vXX/instagram_oembed` | Meta's docs require an app access token. It answered without one today [U] | No iframe: `blockquote` plus `embed.js` | Card only. Do not build on the tokenless answer |
| Facebook | `graph.facebook.com/vXX/oembed_post`, `oembed_video` | App access token (registry, Meta docs) | script | Card only |
| Apple Music | No (not in the registry; AddPlayButton's own comment agrees) | No | iframe `embed.music.apple.com/...` (same path as the page) | Title and art from Open Graph |
| Apple Podcasts | Yes, `podcasts.apple.com/api/oembed` | No | iframe `embed.podcasts.apple.com` | |
| Bandcamp | **No.** `bandcamp.com/oembed` returns 404 today, so AddPlayButton's call always falls back to scraping | No | iframe `bandcamp.com/EmbeddedPlayer/...` needs the numeric album or track id, which sits in the page's meta tags [U] | AddPlayButton passes `?url=`; whether Bandcamp accepts that form is not checked [U] |
| Suno | No | No | iframe `suno.com/embed/UUID` | per AddPlayButton's code [U] |
| Zora | No (`zora.co/oembed` 404) | No | No documented player | Open Graph card |
| Sound.xyz | No | No | none | the site now describes "listening parties for new releases"; Open Graph card |
| Paragraph | No oEmbed link on post pages | No | none | Posts carry `og:type article` and a `.md` alternate; Open Graph card |

Read: about ten hosts give a real player with no key. Everything social (X, Instagram, Facebook) is script-based or keyed, so on Sparkz those are cards, not players.

### iframe rules that matter

- `allow` on the iframe grants features to the embed: `autoplay`, `encrypted-media` (Spotify, Apple Music, Audius full tracks), `fullscreen`, `picture-in-picture`. The default for these is the page's own origin, so a page that sends no Permissions-Policy header (Sparkz today) can delegate them with `allow` alone. A restrictive header, like AddPlayButton's, wins over `allow`.
- `sandbox="allow-scripts allow-same-origin allow-popups allow-popups-to-escape-sandbox allow-presentation"` is the usual set for players. Players need scripts and their own origin's storage. Never add `allow-top-navigation`.
- CSP `frame-src` lists the player hosts the page may load. Sparkz sends no CSP today (checked: only `Strict-Transport-Security` on trysparkz.com), so adding a `frame-src` allowlist is a pure gain.
- Inside a mini app host the outer iframe caps everything (section 1). On the Farcaster web and Quilcast, assume no autoplay, no DRM, no fullscreen: show a "tap to play" facade and an "Open in Spotify" link through `sdk.actions.openUrl`.

### Open libraries

| Library | Licence (file) | Stars, last push | Use for Sparkz |
|---|---|---|---|
| itteco/iframely | MIT ("Copyright (c) 2013-2022 Itteco Software Corp."; GitHub shows NOASSERTION) | 1,656, 12 Nov 2026 | Self-hosted Node unfurl server, many hosts. Too heavy for a Vercel app; read its domain plugins for edge cases |
| extractus/oembed-extractor | MIT | 131, 6 Aug 2026 | Small: provider list plus fetch. Possible, but our allowlist is ten entries, so a 100-line table is less code to trust |
| cookpete/react-player | MIT | 10,292, 3 Oct 2026 | One React component for YouTube, Vimeo, SoundCloud, Mixcloud and more. Big bundle; not needed if we only render iframes |
| paulirish/lite-youtube-embed | Apache-2.0 | 6,360, 10 Nov 2025 | Click-to-load YouTube facade. Same licence as Sparkz |
| justinribeiro/lite-youtube | MIT | 1,378, 21 Apr 2026 | Web component version of the same idea |

Any new dependency needs Zaal's OK under the Sparkz CLAUDE.md (doc 2485). The plan below needs none.

## 3. How Sparkz should do it

### Today in Sparkz (main at b30ebd8)

- A Hearth page is `src/app/c/[slug]/page.tsx`. It sets a correct `fc:miniapp` embed with `launch_miniapp`, an OG image from `/api/og?slug=`, and a `links` row (website, GitHub, docs, X, Farcaster, Discord) from `metadata.links`.
- URLs are validated as https only (`src/lib/validation/schemas.ts`, `updateHearthSchema`).
- No media field, no embed code, no iframe anywhere in `src/`. The only player-like piece is the Audius spoke, which reads the Audius API and links out.
- "Spark" is still a Hearth status (`create-spark` inserts a `hearths` row). There is no Sparks-as-events table yet (doc 2485, PR 3). So media goes on the Hearth first, and the same component is reused on a Spark later.
- Bug found on the way: `src/app/hearth/page.tsx` still sets Frames v1 tags (`"fc:frame": "vNext"`, `fc:frame:button:1`) and `"fc:miniapp": "true"`. That page will not render a card in current clients. One-line fix in PR 3.

### The design

1. **Allowlist, not a scraper.** `src/lib/embeds/providers.ts` holds about ten entries: host pattern, id regex, embed URL builder, oEmbed endpoint (or none), iframe height, `allow` list. Start with YouTube, Spotify, SoundCloud, Audius, Vimeo, Mixcloud, Apple Music, Bandcamp, TikTok, Suno. Match on `new URL(u).hostname` against exact hosts, not `url.includes()` (AddPlayButton's `includes("spotify.com")` also matches `evil.com/?spotify.com`).
2. **Resolve once, at save time.** When an owner adds a link, the server resolves it to `{ provider, embedUrl, title, author, image }` and stores that snapshot in `metadata.media`. The page renders from the snapshot. No fetch on page view.
3. **Fallback is an Open Graph card.** A link that is not on the allowlist becomes a card: `og:title`, `og:description`, `og:image`, the link. Same order Quilcast uses (`server/unfurl.mjs`: `fc:miniapp` image first, then `og:image`, then `twitter:image`).
4. **Facade first.** The page shows the cover art with a play glyph. Tapping swaps in the iframe. This keeps the page fast, avoids loading ten trackers, and works when autoplay is blocked.
5. **Inside Farcaster and Hypersnap clients.** A cast of a Hearth link shows the Sparkz card from `fc:miniapp`. Point the button's `action.url` at the media itself (`/c/<slug>?play=<n>`), so the right player opens with or without location context. On mobile Farcaster the player works inline. On web hosts and Quilcast, where the outer iframe blocks DRM and autoplay, keep the facade and add "Open in Spotify" (or the platform) through `sdk.actions.openUrl`. When Sparkz posts a Spark as a cast (doc 2485 PR 3), add the raw media URL as the second embed, so every client can unfurl the platform's own card next to the Sparkz card.
6. **Security.**
   - Only allowlisted hosts get an iframe, and only on an embed URL Sparkz built. Never paste oEmbed `html`. Never accept embed code from users.
   - iframe: `sandbox` set above, per-provider `allow`, `referrerPolicy="strict-origin-when-cross-origin"` (Bandcamp: `no-referrer`, from AddPlayButton), `loading="lazy"` outside mini apps.
   - Headers in `next.config.ts`: CSP `frame-src` with the provider hosts; no Permissions-Policy that turns media features off.
   - The resolver fetches only https, only allowlisted oEmbed endpoints or the submitted page for OG, with a 5 second timeout, a 1.5 MB cap, no redirects to private IPs. AddPlayButton's `/api/oembed` and `/api/metadata` are public and fetch any URL they are given (`middleware.ts` lists both as public): an open proxy and an SSRF hole. Do not copy them.
   - Owner or admin only, behind the existing session and `forbidCrossSite` checks, with the existing rate limit.
7. **No keys.** Nothing here needs a user's key or wallet. Instagram and Facebook stay cards, so Sparkz never needs a Meta app token.

### What to lift from AddPlayButton (MIT, Copyright (c) 2025-2026 Rain On Me Productions)

| Lift | From | Change |
|---|---|---|
| The URL-to-embed patterns for all eight platforms | `app/ClientPage.tsx` `detectPlatform()` | Rewrite as a table with hostname matching |
| Suno short-link to UUID step | `app/api/metadata/route.ts` | Behind the allowlist only |
| Referrer policy per host, the iframe `allow` string, the safe-area padding | `components/embedded-player-modal.tsx` | As is |
| Button title cut at 32 characters | `app/share/[id]/page.tsx` | As is (spec limit) |
| Playlist auto-advance idea | `embedded-player-modal.tsx` | Later, for a Hearth "set" |

Do not lift: `/api/oembed` and `/api/metadata` (open proxies), the `Permissions-Policy` header, the launch-home-then-guess deep link, `of:` v1 tags. Credit line in NOTICE and on each file that carries lifted code: "Portions derived from Add Play Button (https://github.com/bluedrums/AddPlayButton), Copyright (c) 2025-2026 Rain On Me Productions, MIT License." The README adds that the Add Play Button name and logo are not licensed and that each provider's own terms still apply.

### The build, three PRs

1. **PR 1: the embed engine (no UI change on live pages).**
   - `src/lib/embeds/providers.ts`: the allowlist table.
   - `src/lib/embeds/resolve.ts`: URL to snapshot; oEmbed for title and art, OG fallback; safe fetch (https, timeout, size cap, private IP block).
   - `src/lib/embeds/resolve.test.ts`: one case per provider plus the `evil.com/?spotify.com` and private-IP cases, on recorded answers.
   - `src/app/api/embeds/resolve/route.ts`: POST, owner or admin only, rate limited.
   - `src/app/_components/MediaEmbed.tsx`: facade, then sandboxed iframe; card mode for non-allowlisted links.
   - `next.config.ts`: `headers()` with CSP `frame-src` for the provider hosts.
   - NOTICE: the credit line.
2. **PR 2: media on the Hearth.**
   - `src/lib/validation/schemas.ts`: `media: z.array(httpsUrl).max(6)` on `updateHearthSchema`.
   - `src/app/api/capsules/update/route.ts`: resolve each new link and store `metadata.media` snapshots.
   - `src/app/_components/EditHearthForm.tsx`: "Music and video" field, paste a link, see the preview.
   - `src/app/c/[slug]/page.tsx`: a "Listen and watch" section above the integrations grid, rendering `MediaEmbed`.
   - `src/lib/plugins/community/audius/`: let the Audius spoke hand its tracks to `MediaEmbed`.
3. **PR 3: sharing in Farcaster and Hypersnap clients.**
   - `src/app/c/[slug]/page.tsx` `generateMetadata`: when `?play=n` is present, the `fc:miniapp` image is that item's cover and `action.url` is `/c/<slug>?play=n`.
   - `src/app/api/og/route.tsx`: a `media=n` variant with cover art and a play glyph, 3:2, PNG, `Cache-Control: public, immutable, no-transform, max-age=300` (sharing guide).
   - `src/app/_components/MediaEmbed.tsx`: inside a mini app (`sdk.isInMiniApp()`), keep the facade and add "Open in <platform>" through `sdk.actions.openUrl`.
   - `src/app/hearth/page.tsx`: replace the Frames v1 tags with a proper `fc:miniapp` object.
   - Share button: cast text plus two embeds, the Hearth link and the raw media URL.

Test plan for each PR: the Farcaster Mini App Embed Tool for the card; mobile Farcaster, farcaster.xyz on the web and quilcast.com for playback; Spotify full track versus preview noted per host.

## What is not verified

- What exactly "Farcaster broke". Zaal's words; no commit, issue or changelog says it. Section 1 is a ranked guess from code.
- Whether the Farcaster web mini app iframe ever granted `autoplay` or `encrypted-media` earlier. The client repo is a snapshot with no history [U].
- Whether iOS WKWebView enforces the Permissions-Policy header [U].
- Spotify full tracks for logged-out listeners in a WebView [U].
- Instagram oEmbed working without a token today; Meta's docs say a token is required [U].
- Bandcamp's `EmbeddedPlayer/?url=` form and Suno's `/embed/UUID`: taken from AddPlayButton's code, not tested [U].
- Nothing was played in a real Farcaster or Quilcast session. The PRs above include that test.

## Verdict

**BUILD.** Three PRs: the allowlisted embed engine, media on the Hearth, then sharing that opens the right player in Farcaster and Hypersnap clients. **USE** AddPlayButton's URL patterns and iframe details, MIT, with credit. **SKIP** its proxy routes, its Permissions-Policy header and its home-launch deep link. **SKIP** iframely, react-player and oEmbed `html` injection. **TEST** playback on mobile Farcaster, farcaster.xyz and Quilcast before calling it done.

## Sources

- [S1] github.com/bluedrums/AddPlayButton, read through the GitHub API on 13 Nov 2026: README, LICENSE, `app/ClientPage.tsx`, `app/api/oembed/route.ts`, `app/api/metadata/route.ts`, `app/share/[id]/page.tsx`, `app/layout.tsx`, `app/open/route.ts`, `components/embedded-player-modal.tsx`, `hooks/use-cast-deep-link.ts`, `middleware.ts`, `next.config.mjs`, `public/.well-known/farcaster.json`; commits `79d619b`, `888317c`, `d2e95ee`, `caab080`, `0bd76ba`, `88337e1`, `a4cdf6b`, `6ae343f`, `7ff41a4`; issues and PRs #16 to #45.
- [S2] Farcaster Mini Apps specification, miniapps.farcaster.xyz/docs/specification, and sharing guide, miniapps.farcaster.xyz/docs/guides/sharing, read 13 Nov 2026.
- [S3] github.com/farcasterxyz/client (MIT snapshot, last commit 30 Oct 2026): `apps/farcaster-web/src/components/miniApp/MiniApp.tsx`, `apps/farcaster-mobile/src/components/MiniApp/MiniApp.tsx`, `apps/farcaster-mobile/src/components/casts/CastAttachments/DeprecatedFrameBanner.tsx`.
- [S4] github.com/backmeupplz/quilcast: `src/miniapp.tsx`, `server/unfurl.mjs`, read 13 Nov 2026.
- [S5] Live checks, 13 Nov 2026: oEmbed answers from YouTube, Spotify, SoundCloud, Audius, Vimeo, TikTok, X, Instagram; 404 from `bandcamp.com/oembed` and `zora.co/oembed`; headers on addplaybutton.xyz (`Permissions-Policy: encrypted-media=(), fullscreen=(), autoplay=()`) and trysparkz.com (HSTS only).
- [S6] oembed.com spec and providers.json (400 providers), fetched 13 Nov 2026.
- [S7] Spotify for Developers, Embeds troubleshooting: "the Embed will only allow users to listen to previews" without `encrypted-media`.
- [S8] The Block, 21 Jan 2026 (Neynar acquires Farcaster) and 15 Oct 2026 (Network School acquires Farcaster from Neynar).
- [S9] GitHub API for itteco/iframely, extractus/oembed-extractor, cookpete/react-player, paulirish/lite-youtube-embed, justinribeiro/lite-youtube: licence files, stars, last push, 13 Nov 2026.
- [S10] github.com/bettercallzaal/sparkz main at b30ebd8: `src/app/c/[slug]/page.tsx`, `src/app/hearth/page.tsx`, `src/app/layout.tsx`, `next.config.ts`, `src/lib/validation/schemas.ts`, `src/app/api/capsules/create-spark/route.ts`, `src/lib/plugins/community/audius/`, `src/app/.well-known/farcaster.json/route.ts`.
- Related ZAOresearch: 2476 (Sparkz on iPhone), 2485 (Sparkz as a Hypersnap client), 2486 (the security gate).

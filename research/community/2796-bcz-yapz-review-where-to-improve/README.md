# 2796 - BCZ YapZ review: where the site can improve

**Reviewed:** 2026-12-17, live bczyapz.com and bettercallzaal/bcz-yapz main
**Asked by:** Zaal, 16 Dec call ("take a look at that repo and tell me where we could improve")
**Shipped alongside:** the admin panel, PR #68 (sign-in, comments, admins and guest admins)

## One-line answer

The archive works: all 338 sitemap links load, every episode has a YouTube link and a summary, and the structured data is there. The biggest gaps are that the podcast feed has no audio, so Spotify and Apple can't list the show, and the newest two episodes aren't up yet.

## What was checked

- Every page in the sitemap: 336 of 338 answer 200. The other two, `/22` and `/25`, are number redirects (see 6).
- The main pages: home, feed, sitemap, guests, topics, live, press, media and subscribe all load.
- All 33 episode files, field by field.
- Each episode page's title, description, share image and structured data.

## What to fix, most useful first

| # | Finding | Why it matters | Fix |
|---|---|---|---|
| 1 | **The feed has 33 episodes and 0 audio files.** No episode has an `audio_url`. | Spotify, Apple and every podcast app need an audio file per episode, so right now the show can't be listed as a podcast. | The repo already has it: `npm run rip:audio -- --slug <slug>` rips the MP3 and uploads to Cloudflare R2. It needs the `AUDIO_HOST_*` keys (scripts/PODCAST-SETUP.md) and one pass over the 33 episodes. |
| 2 | **Paper (15 Dec) and ThyRevolution (16 Dec) are not in the archive.** The newest is ep 33, Tom (Jub Jub), 8 Dec. | The two most recent shows are missing. | Run the new-episode steps for both (`npm run new-ep`, transcript, description). |
| 3 | **No episode has chapters.** 0 of 33. | Chapters let people jump to a topic and help search. | Open PR #64 (transcript anchors) is the base for this. Generate chapters from the transcripts after it merges. |
| 4 | **10 episodes share with the generic image.** Deepa, Rich, Yoni, RockOpera, Daya, Sven, Yerbearserker, Dank Phart, Moses, Tom. | Links posted to X and Farcaster show the same default card. | Add a `thumbnail_override` for each, or fall back to the YouTube thumbnail. Every episode has `youtube_video_id`, but the tests pin the default on purpose, so that is Zaal's call. |
| 5 | **7 transcripts are under 1,500 words.** Dank Phart, Gabriel, Krem Beats, Moses, Gneric, IMan Afrikah, Tom. | Likely partial transcripts. A full hour is usually 8,000 words or more. | Re-transcribe from the recording. |
| 6 | **Two "upcoming" files are already out.** `content/upcoming/22-gigi.md` and `25-alaskan-magpie.md`, both published. | The sitemap lists `/22` and `/25`, which only redirect. | Delete the two upcoming files. |
| 7 | **7 episodes have no guest links.** Daya, Danny, Gabriel, Slava, Krem Beats, Gneric, IMan Afrikah. | Guests can't be found or tagged from their page. | Add their X or Farcaster handles. |
| 8 | **Episode numbers are out of date order.** Dank Phart (26 Aug) is ep 32; 9 and 10 are swapped; 22 sits after 25. | Confusing in the list, and in a podcast app once audio is on. | Leave old numbers, since links depend on them, but check each new number against the date. |
| 9 | **7 open PRs (#61 to #67)**, including Zaal's own upgrades 1 to 4 (checks, content, discovery, Live redesign). | Work done but not live. | Merge order: #63 (checks) first, then #64, #66, #65. |
| 10 | **One test fails on main:** `src/app/__tests__/home-list.test.tsx` (watch_url frontmatter). | CI shows red on every PR, which hides real failures. | Upgrade 1, PR #63, says it fixes the checks. |

## What is already good

- Every episode has a summary, topics, entities and a YouTube link.
- Episode pages carry PodcastEpisode, PodcastSeries and Person structured data, a canonical link and a description.
- The pages load quickly, apart from the home page's first load (about 4 s, 236 KB).

## Next

With the R2 keys, IMan can run item 1 for all 33 episodes in one go, and items 2, 6 and 7 need no keys at all.

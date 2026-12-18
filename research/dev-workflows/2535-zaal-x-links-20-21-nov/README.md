---
topic: dev-workflows
type: tool-evaluation
status: research-complete
last-validated: 2026-11-21
related-docs: 1966, 2477, 2532
original-query: "Zaal DM, 20-21 Nov: four X posts (TubeLab YouTube skills, ffmpeg-skill 4.0, PageIndex, a vibecoding skills list)"
tier: STANDARD
---

# 2535 - Zaal's four X links, 20-21 Nov: TubeLab YouTube skills, ffmpeg-skill 4, PageIndex, a skills list

> **Goal:** say for each link whether The ZAO should use it, and where.

From IMan, Sat 21 Nov 2026. Read from the posts, the GitHub repos and npm on 21 Nov.

## Key decisions

| # | Link | Call | Why |
|---|---|---|---|
| 1 | **PageIndex** (VectifyAI/PageIndex) | **TRY** on ZAO Brain search over ZAOresearch | No vector DB, no embeddings, no chunking: builds a table-of-contents tree of a document and lets the model reason down it. 40.6k stars, MIT, pushed today. Fits long single docs (reports, PDFs). Our library is ~2,000 short docs, so it helps inside a long doc more than across the library. |
| 2 | **ffmpeg-skill 4** (kajisho5/ffmpeg-skill, npm 4.3.6, MIT) | **UPGRADE** if we use it; first look was doc 1966 | New: a local review page (clips, captions, audio on a timeline, phone-frame preview) where you click a clip and write the fix, auto loudness for Reels/Shorts/TikTok, 16:9 to 9:16 crop that reports what fell off screen. Local only, no keys. Matches our reel and clip work on IMan's PC. Run the security gate before `npx ffmpeg-skill setup`. |
| 3 | **TubeLab YouTube research skills** (TubeLabHQ/youtube-research-skills, MIT) | **SKIP for now** | The skills are free but they run on the TubeLab MCP and a TubeLab account for channel search, audience and income data. Without it the report only covers channels you already know. Lowest-overhead rule: no paid tool unless it beats what we have. Revisit if ZAO Media Studio starts a YouTube channel. |
| 4 | **Vibecoding skills list** (Matt Pocock skills, impeccable, Sentry find-bugs, superpowers TDD, Vercel and Supabase skills) | **Mostly covered**; one new pick | impeccable and the public skills repos were in doc 2477; Superpowers in docs 054 and 1966. New and worth a try: Matt Pocock's `grill-with-docs` (it questions you against the docs before building), for Sparkz specs. |

## What to do next

1. ZAO Brain: test PageIndex on one long doc (a ZAOstock report) and compare answers with the current search. Owner: IMan.
2. Next reel or clip job: run ffmpeg-skill 4 through the security gate (doc 2486), then use its review page.
3. Sparkz: try `grill-with-docs` on the next spec.

## Sources

- https://x.com/byteonai/status/2123815246464790863 and https://github.com/VectifyAI/PageIndex
- https://x.com/kebura_p/status/2123674493541646397 and https://github.com/kajisho5/ffmpeg-skill
- https://x.com/tubelabniches/status/2123846519317311776 and https://github.com/TubeLabHQ/youtube-research-skills
- https://x.com/saurav_tweets/status/2123724003781255599 and https://github.com/mattpocock/skills

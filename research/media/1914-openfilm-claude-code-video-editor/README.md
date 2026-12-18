---
topic: media
type: research
status: research-complete
last-validated: 2026-10-19
superseded-by:
related-docs: "1907, 1909"
original-query: "Zaal ask: the r/BuildWithClaude OpenFilm post, test it on DCoop"
tier: STANDARD
---
# 1914 - OpenFilm: Claude Code as a video editor

From IMan, Mon 19 Oct 2026. Zaal sent the r/BuildWithClaude post and said "let's test on dcoop". Sources: the post, github.com/openfilm/openfilm (read 19 Oct), the npm package page.

## What it is

- Open source (MIT), about 1,100 stars, updated 19 Oct 2026. Maintainer animspark.
- The agent writes the film as HTML pages, each with a `frame(t)` function, plus your clips.
- A local Studio (in Chromium) gives a timeline, a live preview, and click-to-edit on anything.
- Exports MP4, subtitles, and Final Cut timelines.
- Commands: `open`, `look`, `render`, `get`.

## Install

- As a skill: `npx skills add openfilm/openfilm`, or run `npx -y openfilm@latest`.
- Needs Node 22.2+ and ffmpeg. The first run downloads headless Chromium (about 100 MB).
- npm package `openfilm` 0.2.0, first published 3 Oct 2026, one dependency (playwright-core). New, so run it in its own folder.

## For The ZAO

- Fits the ZAOstock footage: DCoop's set (55-min Sony 4K, drone clips DJI_0502 to 0505) and the 9x16 shorts.
- Can make captioned shorts and recaps from a prompt, then a person fixes timing by hand in the Studio.
- Test plan: one 30 to 60 second DCoop short, compare against the hand-cut 06-dcoop-9x16.

## Verdict

USE, test first on DCoop. Status: test pending (footage pick).

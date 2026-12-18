---
topic: media
type: research
status: research-complete
last-validated: 2026-10-26
superseded-by:
related-docs: "1934, 1939"
original-query: "Zaal DM 22195: https://x.com/oliviscusai/status/2114309145939640810 (12 repos for better-looking UI from Claude Code and Codex)"
tier: STANDARD
---
# 1946 - Twelve UI repos for coding agents, and the two ZAO should use

From IMan, Mon 26 Oct 2026. @oliviscusai (25 Oct) listed 12 repos that make Claude Code and Codex build better-looking UI. Checked each on GitHub today. Two were already in doc [1934](../1934-ten-design-and-motion-repos/) (impeccable, ui-ux-pro-max).

| # | Repo | Stars | Licence | What it is |
|---|---|---|---|---|
| 1 | nextlevelbuilder/ui-ux-pro-max-skill | 140.7K | MIT | Design rulebook (also in 1934) |
| 2 | VoltAgent/awesome-design-md | 123.6K | MIT | DESIGN.md files based on known brands' design systems |
| 3 | nexu-io/open-design | 104.1K | Apache-2.0 | Local workspace for prototypes, sites and decks with an agent |
| 4 | Leonxlnx/taste-skill | 102.7K | MIT | Art direction, reference images and a browser check |
| 5 | pbakaus/impeccable | 88.5K | Apache-2.0 | Checks that catch generic AI styling (also in 1934) |
| 6 | DavidHDev/react-bits | 50.2K | own terms | Animated React components |
| 7 | emilkowalski/skills | 49.8K | MIT | Motion and small UI detail skills |
| 8 | Nutlope/hallmark | 35.1K | MIT | Anti-generic design skill with themes and checks |
| 9 | google-labs-code/design.md | 28.5K | Apache-2.0 | A file format for a design system the agent follows |
| 10 | greensock/gsap-skills | 17.2K | MIT | Official GSAP animation skills |
| 11 | oso95/scroll-world | 10.5K | MIT | Scroll-driven 3D landing pages |
| 12 | DavidHDev/canvas-ui | 5.1K | own terms | WebGL effects over real HTML |

Post errors: #6 links to emilkowalski/skills; the real React Bits repo is DavidHDev/react-bits. React Bits and Canvas UI have no standard licence on GitHub, so read their terms before shipping them.

## The two for ZAO

1. **A ZAO DESIGN.md (9, using 2 as examples).** One file with ZAO colours, type, spacing and voice, dropped into ZAO MixZ, zaostock.com and the desk site. Every agent then builds in the same style instead of each PR inventing its own. Cheapest win.
2. **taste-skill or hallmark (4 or 8) as the check.** Run one before a UI PR goes to Zaal, so "too many buttons" and "looks AI" get caught first. impeccable from 1934 does the same job: test the three on one page and keep the best.

Later: gsap-skills and scroll-world for a ZAOstock or WaveWarZ landing page. Skip open-design (we don't keep design files) and canvas-ui (licence).

## Source

- https://x.com/oliviscusai/status/2114309145939640810

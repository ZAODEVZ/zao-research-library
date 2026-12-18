---
topic: dev-workflows
type: research
status: research-complete
last-validated: 2026-11-12
related-docs: 054, 297, 420, 537, 829, 1944, 1966, 2448, 2454, 2476
original-query: "Five Reddit links and one Spotify episode (Zaal DM 25700-25705, 12 Nov 2026 morning), with 'make this for zao' on the starwire post"
tier: STANDARD
---

# 2477 - Zaal's five Reddit links, 12 Nov: ten agent repos, iOS Shortcuts as code, a seven-mind prompt, the public skills repos, and starwire (now ZAOwire)

> **One line:** Five posts, eighteen repos. One became a build on the spot: starwire, "a list that updates itself", is now **ZAOwire**, every repo The ZAO has looked at, refreshed every two days. Two are worth a try this week: **impeccable** (design commands for a coding agent, pointed at the Sparkz phone screens) and the **Google Workspace CLI** (Drive and Gmail from the terminal, which would retire the Chrome upload dance). The skills repos are mostly already in use. The rest is SKIP, with one small TEST on iOS Shortcuts for Zaal's phone.

Read on 12 Nov 2026 from the posts IMan pasted (Reddit blocks fetches) plus the GitHub API for stars, licence and dates. The Spotify episode (#25703) is not read yet; see the end.

## The five at a glance

| # | Post | What it is | Verdict |
|---|---|---|---|
| 1 | r/SATNA_PROJECT: 10 public GitHub repos that give AI agents more than a chat box | A list: Blender, design, video, browser, Google Workspace | **TRY** impeccable and googleworkspace/cli; the rest covered or SKIP |
| 2 | r/shortcuts: AI can now build very large, working iOS Shortcuts | unqforge: Python to Shortcut, compiler rejects anything invalid | **TEST** one Shortcut for Zaal |
| 3 | r/ChatGPTPromptGenius: a 7-mind prompt framework | Role-play prompt (Einstein, Tesla, Jobs, Musk...) | **SKIP** |
| 4 | r/SATNA_PROJECT: Anthropic, Vercel, OpenAI, Google and Hugging Face public skill repos | Five skills repos | **USE** two (already in), **SKIP** three |
| 5 | r/coolgithubprojects: a list of repos that updates itself every 2 days (starwire) | Zaal: "make this for zao" | **BUILT**: ZAOwire |

## 1. Ten repos that give agents more than a chat box

| Repo | Stars, licence | What it does | For ZAO |
|---|---|---|---|
| pbakaus/impeccable | 109k, Apache-2.0, Rust | Design vocabulary for a coding agent: `critique`, `audit`, `polish`, `bolder`, `quieter`, plus deterministic checks for repeat design faults | **TRY this week** on Sparkz: run `critique` and `audit` against the phone screens before the native-chrome build (doc 2476). This is the tool for "the app looks bad" |
| googleworkspace/cli | 32k, Apache-2.0, Rust | One CLI for Drive, Gmail, Calendar, Sheets, Docs, JSON out, agent skills. README says not an official Google product | **TRY**: Drive uploads today go through Chrome by hand (ZAO account, under 10 MB a file). With this CLI the desk uploads from the terminal. Needs an OAuth client set up by IMan, once |
| nexu-io/open-design | 107k, Apache-2.0, TypeScript | Local-first design workspace for coding agents: previews, design systems, prototypes, decks | **TEST later** for the zao-website redesign and decks; cloud model calls still go to the provider |
| heygen-com/hyperframes | 83k, Apache-2.0 | HTML to MP4 | Covered: doc 420, doc 2448 (TRY stands, compare with Remotion) |
| obra/superpowers | 317k, MIT | A process for coding agents: brainstorm, plan, TDD, debug, review | Covered: docs 054, 537, 1966 |
| Graphify-Labs/graphify | 146k, Apache-2.0 | Code, docs, SQL, PDFs into a queryable knowledge graph | Covered: docs 297, 1944 |
| browser-use/browser-use | 121k, MIT, Python | An agent that drives a browser, local or hosted | **SKIP**: ZAOscout reads Reddit, X and Farcaster keyless, and the Chrome extension covers the rest |
| achimala/dream-loop | 2.0k, MIT | Target image, build, critic compares, iterate, optional Blender | **SKIP** (no 3D work), but the build-and-critic loop is the same idea as impeccable's `critique` |
| EL4CTEO/blender-skills | 1.0k, MIT | Blender workflows as agent skills | **SKIP** |
| microsoft/TRELLIS.2 | 13k, MIT | Image to textured 3D asset, needs Linux and a 24 GB NVIDIA GPU | **SKIP** |

The post's own advice is the right one: "Don't install all 10. Pick one bottleneck." Ours is the phone UI, so impeccable first.

## 2. iOS Shortcuts written as code

- anupml/unqforge: 30 stars, MIT, Python, pushed 11 Nov. The AI writes the Shortcut as Python, the library builds the `.shortcut` and refuses any action or parameter it has not seen in a real iPhone shortcut. The showcase: ShortSQL, a SQL database in 4,824 actions, built with Claude in one evening; a clipboard manager (1,654 actions); a tiny CPU (788); an on-device classifier (574). No Mac needed: paste the code at unqx.site/sclib and it builds and signs on the iPhone.
- electrikmilk/cherri: 1.7k stars, GPL-2.0, Go, since 2022. A language that compiles to Shortcuts, with an MCP and a TestFlight app (Cherri Shortcuts) that lets Claude build Shortcuts on the phone.
- The point the thread makes: the quality comes from the loop (model writes, checker rejects, model fixes), not from the model. Same reason our research pushes go through a guard.
- **TEST**, small: one Shortcut for Zaal's iPhone, "Tell IMan", that takes dictated text and posts it to the desk inbox (or a Telegram bot) in one tap from the Action Button. Half a day, no Mac. If it sticks, a second one: "New Spark" straight into Sparkz once Sparks exist (doc 2476, brief item E2).

## 3. The seven-mind prompt

A long system prompt that asks the model to reason as Einstein, Tesla, Freud, Jobs, Musk, Branson and da Vinci, then merge. The one reusable idea is "diverge in independent passes, then converge into three steps", which our research docs already do with USE / TEST / SKIP. The top comment on the post says the da Vinci part is "overstuffed". **SKIP.**

## 4. The public skills repos

| Repo | Stars, licence | What | For ZAO |
|---|---|---|---|
| anthropics/skills | 194k, no licence file | The docx, pdf, pptx, xlsx skills behind Claude's document tools, plus examples | **USE**, already installed here (the anthropic-skills set in this desk's Claude Code) |
| vercel-labs/agent-skills | 34k, no licence file | 40+ React and Next.js performance rules ranked by impact, 100+ UI checks, a deploy skill | **USE** on zao-website and Sparkz (both Next.js); the react-best-practices reviewer is already in the Vercel plugin here |
| openai/skills | 29k | Codex skills catalogue, README says deprecated, points to the Plugins repo | **SKIP** |
| google/skills | 24k, Apache-2.0 | BigQuery, Cloud Run, Firebase, GKE | **SKIP**, we are not on Google Cloud |
| huggingface/skills | 11k, Apache-2.0 | Models, datasets, training, Spaces demos | **SKIP** for now; revisit if IMIX (ACE-Step on fal) moves to self-hosting |

**ADD** one row to zao-harness README ("skills worth installing": anthropics/skills, vercel-labs/agent-skills, impeccable) so a new ZAO dev gets them on day one. Small PR, after this doc.

## 5. starwire, and what we built from it

boffti/starwire: 210 stars, CC0, JavaScript, created 6 Nov 2026. Pulls repos from Hacker News, GitHub Trending and social posts, verifies each on GitHub, files it into 15 areas, rebuilds a README and a site every two days. 3,688 repos on 11 Nov. Trending is stars gained per week scaled by size, so a small repo taking off beats a giant one. "Picked more than once" (a repo seen in several unrelated places) is, in the author's words, the best filter. The pipeline code is not public; the repo holds the generated README, the data and the site.

Zaal: "make this for zao." Built today as **ZAOwire** (github.com/ZAODEVZ/zaowire):

- **Sources:** every `github.com/owner/repo` link inside the ZAO research library (only the repo name, doc number and topic are kept, never the research text), the public repos of the ZAODEVZ and bettercallzaal accounts, and an `inbox.md` plus an issue form for links dropped by hand. Zaal's eighteen repos from today are the first inbox entries.
- **Each repo** is checked on GitHub (stars, language, licence, last push, archived) and its star count is recorded daily, so Trending is measured.
- **Output:** a README with Trending, New on the list, Picked more than once, The ZAO estate and By area, plus a one-page site (search, area and language filters, tabs) on GitHub Pages. Data is CC0 as `data/repos.json`.
- **Runs itself:** a GitHub Action every two days, or on any push to `inbox.md`. The research source needs a read token (`ZAOWIRE_TOKEN`) since the library is private; without it the estate and inbox still refresh.
- Written from scratch in Node with no dependencies (the starwire pipeline is not published), shape and credit to starwire.

## Still to read

- Spotify episode #25703 (open.spotify.com/episode/5q56jTdMeBtFl2Wse0ohKs): not available in this region in any form (web player, embed, oEmbed all return nothing, 12 Nov), so the title is unknown. Ask Zaal for the show name when the question count allows.

## Verdict

**BUILT** ZAOwire. **TRY** impeccable on the Sparkz phone screens and the Google Workspace CLI for Drive uploads. **TEST** one unqforge Shortcut ("Tell IMan") for Zaal's Action Button. **USE** anthropics/skills and vercel-labs/agent-skills, add them to zao-harness. **SKIP** the seven-mind prompt, browser-use, the 3D repos, openai, google and huggingface skills.

## Sources

- Zaal DM #25700 to #25705, 12 Nov 2026, the five Reddit posts as pasted by IMan at 13:35Z.
- GitHub API, 12 Nov 2026: stars, licence, language and dates for the eighteen repos above.
- github.com/boffti/starwire README and CONTRIBUTING, 12 Nov 2026.
- Related ZAOresearch: 054, 537, 1966 (superpowers), 297, 1944 (graphify), 420, 2448 (hyperframes), 829 (agent skills), 2454 (five links of 10 Nov), 2476 (Sparkz on iPhone).

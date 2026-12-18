---
topic: githubprojects-full-scrape
type: research
status: draft
last-validated: 2026-10-31
related-docs: [1988]
original-query: "Keep finding more. Scrape that whole account" (Zaal DM 23086-23087, 31 Oct 2026)
tier: standard
---
# 1990 - @githubprojects, the full scrape

**Verdict:** 300 repos in 5 weeks, about 1 in 6 matters to ZAO; start with cc-connect, anti-slop and plannotator.

From IMan, 31 Oct 2026

**How it was collected:** every @githubprojects post links (via osp.fyi) to their own site, opensourceprojects.dev, which lists each post with its GitHub link. Pulled pages 1-25 of that site: 300 unique repos posted 23 Sept to 30 Oct 2026. Stars and push dates from `gh api repos/<owner>/<repo>` on 31 Oct. Below are the 48 worth naming, minus the 11 already in doc 1988. The full raw list of 300 can be dumped on request.

Side note: the site's analytics run on cosmicstack.org, the same name as cosmicstack-labs, whose mercury-agent was posted 3 times in 2 days (doc 1988). Likely the same people, so treat their own repos as self-promotion.

| repo | stars | what it does | call | why, for ZAO |
|---|---|---|---|---|
| [miqdadbadjuber/anti-slop](https://github.com/miqdadbadjuber/anti-slop) | 7,737 | Rules that stop a coding agent writing generic UI, text and code | **USE** | Drop into CLAUDE.md; matches Zaal's no-generic-copy rule |
| [usebruno/bruno](https://github.com/usebruno/bruno) | 47,963 | API client, Postman alternative, requests saved as files in the repo | **USE** | Test Empire Builder and bot APIs, tracked in git |
| [ai/nanoid](https://github.com/ai/nanoid) | 27,117 | Tiny secure unique ID generator for JavaScript | **USE** | Short IDs for bot records and MixZ sessions |
| [motiondivision/motion](https://github.com/motiondivision/motion) | 34,709 | Animation library for React and plain JS | **USE** | Smooth motion for MixZ and ZAOstock React pages |
| [composio-community/awesome-codex-skills](https://github.com/composio-community/awesome-codex-skills) | 17,150 | Curated list of agent skills for automating workflows | **USE** | Reference list only, steal skill ideas for ZOE |
| [musicinformationretrieval/musicinformationretrieval.com](https://github.com/musicinformationretrieval/musicinformationretrieval.com) | 1,299 | Notebooks teaching beat, tempo, key and onset detection | **USE** | Learning base for MixZ BPM and key features |
| [chenhg5/cc-connect](https://github.com/chenhg5/cc-connect) | 16,182 | Bridges local Claude Code, Codex, Cursor, Gemini CLI to Telegram, Discord, Slack | **TEST** | Drive coding sessions from Telegram; no licence file yet |
| [backnotprop/plannotator](https://github.com/backnotprop/plannotator) | 9,792 | Annotate agent plans and code diffs visually, share with a team | **TEST** | Zaal reviews plans in a browser, not a terminal |
| [handy-computer/transcribe.cpp](https://github.com/handy-computer/transcribe.cpp) | 2,117 | ggml speech-to-text runner for 16+ model families | **TEST** | Possible upgrade over whisper.cpp for call transcripts |
| [lemomo-ai/lemo-opuscar](https://github.com/lemomo-ai/lemo-opuscar) | 10,053 | 66 film looks written as code, usable from Claude Code | **TEST** | Film looks for "The Call" movie edits |
| [tt-a1i/archify](https://github.com/tt-a1i/archify) | 92,070 | Agent skill that turns an idea, plan or codebase into an interactive diagram | **TEST** | Diagrams for research docs; 92k stars in 6 months, check |
| [Manavarya09/design-extract](https://github.com/Manavarya09/design-extract) | 4,435 | One command pulls a website's full design system as tokens | **TEST** | Fast brand tokens for ZAOstock and BCZ sites |
| [asheshgoplani/agent-deck](https://github.com/asheshgoplani/agent-deck) | 1,190 | One terminal screen to manage many Claude/Codex/Gemini sessions | **TEST** | IMan runs many sessions; needs WSL on Windows |
| [openziti/zrok](https://github.com/openziti/zrok) | 4,797 | Share a local app or folder over the internet securely | **TEST** | Show local MixZ builds to Zaal without deploying |
| [geekplux/markvis](https://github.com/geekplux/markvis) | 1,596 | Charts written as text inside Markdown, table fallback | **TEST** | Charts in vault docs without image files |
| [codse/animata](https://github.com/codse/animata) | 2,990 | Copy-paste animation and interaction components | **TEST** | Quick motion pieces for ZAOstock and MixZ |
| [dagucloud/dagu](https://github.com/dagucloud/dagu) | 4,514 | Self-hosted workflow scheduler, jobs declared in YAML, web UI | **WATCH** | Could replace Task Scheduler for autopilot jobs |
| [yincongcyincong/MuseBot](https://github.com/yincongcyincong/MuseBot) | 1,763 | One model-backed bot across Telegram, Discord, Slack and more | **WATCH** | Overlaps our TG and Discord bots; compare features |
| [sourcebot-dev/sourcebot](https://github.com/sourcebot-dev/sourcebot) | 4,015 | Self-hosted code search for people and agents | **WATCH** | Search all ZAODEVZ repos in one place |
| [CodeGraphContext/CodeGraphContext](https://github.com/CodeGraphContext/CodeGraphContext) | 4,369 | MCP server that indexes code into a graph for agents | **WATCH** | Agent context across 100+ ZAO repos, maybe |
| [cocoindex-io/cocoindex-code](https://github.com/cocoindex-io/cocoindex-code) | 2,954 | Lightweight AST-based code search CLI | **WATCH** | Lighter version of the same code-search idea |
| [langfuse/langfuse](https://github.com/langfuse/langfuse) | 36,797 | Tracing and evals for model-powered apps | **WATCH** | Worth it once ZOE and bots call models at volume |
| [HKUDS/VideoRAG](https://github.com/HKUDS/VideoRAG) | 3,499 | Ask questions across long videos | **WATCH** | Search ZAOstock and stream archives by question |
| [mediago-dev/mediago](https://github.com/mediago-dev/mediago) | 9,343 | Grabs HLS/m3u8 streams and video from many sites | **WATCH** | Save stream replays for RewindZ clips |
| [antiwork/gumroad](https://github.com/antiwork/gumroad) | 10,064 | Gumroad's own codebase, open-sourced | **WATCH** | Reference for selling music, packs and merch |
| [vercel-labs/agent-desktop](https://github.com/vercel-labs/agent-desktop) | 3,737 | Gives agents reliable control of desktop apps | **WATCH** | Chrome extension covers us; keep for desktop apps |
| [boxlite-ai/boxlite](https://github.com/boxlite-ai/boxlite) | 2,645 | Small sandbox VM for running agents safely | **WATCH** | Safe box for untrusted repos from feeds like this |
| [superdesigndev/treg](https://github.com/superdesigndev/treg) | 6,820 | Router for agent tools, "OpenRouter for tools" | **WATCH** | Young, custom licence; check before any use |
| [unbrowse-ai/unbrowse](https://github.com/unbrowse-ai/unbrowse) | 824 | Finds a website's hidden APIs so agents skip the browser | **WATCH** | Could speed scraping jobs; small and new |
| [kdlbs/kandev](https://github.com/kdlbs/kandev) | 1,042 | Kanban board that runs agents per card and opens PRs | **WATCH** | Desk-style board, but our desk already works |
| [eneskirca/nodeterm](https://github.com/eneskirca/nodeterm) | 2,250 | Node-graph terminal manager for parallel coding agents | **WATCH** | Same job as agent-deck, try one only |
| [Natively-AI-assistant/natively-cluely-ai-assistant](https://github.com/Natively-AI-assistant/natively-cluely-ai-assistant) | 3,137 | Meeting assistant and note taker | **WATCH** | Call notes; check where audio is sent first |
| [exa-labs/company-researcher](https://github.com/exa-labs/company-researcher) | 1,535 | Instant profile of any company from its URL | **WATCH** | Sponsor prospect research for ZAOstock; needs Exa key |
| [QwenLM/Qwen-Image](https://github.com/QwenLM/Qwen-Image) | 8,435 | Open image model strong at rendering text | **WATCH** | Posters with clean text; needs a GPU host |
| [css-doodle/css-doodle](https://github.com/css-doodle/css-doodle) | 6,076 | Web component for generative art patterns | **WATCH** | Generative backdrops for MixZ visuals |
| [yihui-dev/awesome-opus5-5-videos](https://github.com/yihui-dev/awesome-opus5-5-videos) | 12,871 | Collection of viral generated videos with their prompts | **WATCH** | Prompt ideas for BCZ reels, no labels baked in |
| [hashgraph-online/awesome-ai-plugins](https://github.com/hashgraph-online/awesome-ai-plugins) | 942 | List of plugins and skills for Claude Code and others | **WATCH** | Second reference list, smaller than composio's |
| [mikeroyal/Self-Hosting-Guide](https://github.com/mikeroyal/Self-Hosting-Guide) | 23,418 | Big guide to self-hosting apps and servers | **WATCH** | Reference if bots move off laptops to a server |
| [outray-platform/outray](https://github.com/outray-platform/outray) | 1,275 | Open-source ngrok alternative | **WATCH** | Same job as zrok, younger project |
| [dbeaver/dbeaver](https://github.com/dbeaver/dbeaver) | 52,253 | Universal database client | **WATCH** | Only needed if we run our own database |
| [codewhale-hq/Codewhale](https://github.com/codewhale-hq/Codewhale) | 41,159 | Rust terminal coding agent, any model | **SKIP** | Claude Code is our base; no switch reason |
| [siyuan-note/siyuan](https://github.com/siyuan-note/siyuan) | 47,019 | Self-hosted notes workspace for people and agents | **SKIP** | Markdown vault in GitHub already does this |
| [nathom/streamrip](https://github.com/nathom/streamrip) | 5,106 | Downloads music from Qobuz, Tidal, SoundCloud, Deezer | **SKIP** | Ripping risk for public sets and artists |
| [jely2002/youtube-dl-gui](https://github.com/jely2002/youtube-dl-gui) | 9,617 | Desktop GUI for youtube-dl/yt-dlp | **SKIP** | yt-dlp on the command line already covers it |
| [btcpayserver/btcpayserver](https://github.com/btcpayserver/btcpayserver) | 7,874 | Self-hosted Bitcoin payment processor | **SKIP** | Bitcoin only; ZAO pays and trades on Base |
| [unslothai/unsloth](https://github.com/unslothai/unsloth) | 78,863 | Local UI to run and fine-tune open models | **SKIP** | No GPU box and no training need now |
| [Jellify-Music/App](https://github.com/Jellify-Music/App) | 1,864 | Music player app for Jellyfin servers | **SKIP** | Listener app, not artist or DJ tooling |
| [zhaoxuya520/reverse-skill](https://github.com/zhaoxuya520/reverse-skill) | 43,865 | Security and reverse-engineering skill pack | **SKIP** | Off mission; 43k stars in 5 months, suspect |

The other ~250 were off-mission: Mac-only apps, Kubernetes and infra tools, security scanners, Android utilities, Chinese-market agent stacks, and "awesome" lists for React, Swift and Rust.

## Top 5 for ZAO

1. **cc-connect** - run Claude Code from Telegram, where Zaal and IMan already live. Test on one bot repo; confirm the licence first.
2. **anti-slop** - one rules file in CLAUDE.md, cuts generic copy and UI across every ZAO repo. Ten minutes to try.
3. **plannotator** - Zaal sees and marks up an agent's plan in a browser before work starts. Fits "verify before done".
4. **transcribe.cpp** - local speech-to-text with newer models; run it beside whisper.cpp on one of Zaal's call recordings.
5. **lemo-opuscar** - ready film looks for "The Call" movie, no new paid tool.

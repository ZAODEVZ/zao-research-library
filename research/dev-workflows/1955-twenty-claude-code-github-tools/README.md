---
topic: dev-workflows
type: research
status: research-complete
last-validated: 2026-10-27
superseded-by:
related-docs: "441, 1944, 1946, 1954, 2081"
original-query: "Zaal, DM 22386: Reddit r/SATNA_PROJECT link, no text (post: 20 GitHub tools for Claude Code worth bookmarking)"
tier: STANDARD
---
# 1955 - 20 GitHub tools for Claude Code, read for The ZAO

**Verdict: WATCH for the list as a whole; we already cover most of it. TEST one tool: Agent-Reach (who: IMan; done when it reads one Reddit link and one X post that our current workarounds miss, with no login). SKIP the rest for now: nothing here does something essential that Claude Code or Codex can't already do for us.**

From IMan, Tue 27 Oct 2026.

## What Zaal sent

A Reddit post in r/SATNA_PROJECT by u/ZookeepergameMost817: "20 GitHub tools for Claude Code worth bookmarking". It groups 20 open-source repos by the problem they solve (memory, workflow, understanding a codebase, saving context, frontend look, connecting to outside sources). It ends with a Discord invite.

The post's own advice is the useful part: pick one tool per problem, run the same task before and after, keep only what earns its place. The comments push back hard: "skill bloat will just make it perform worse", and one says rtk (a token saver) added overhead once Opus 5.5 came out.

## Already in the library

| Tool | Doc |
|---|---|
| Everything Claude Code | 441 |
| Graphify | 1944 |
| UI UX Pro Max, taste-skill | 1946 |
| ponytail | 2081 |

## The other 15, checked 27 Oct 2026

| Problem | Tool | Stars | Licence | What it does | For ZAO |
|---|---|---|---|---|---|
| Memory | claude-mem | 103.6k | Apache-2.0 | Saves session summaries, brings them back next session | SKIP: our memory folder and current_task.md already do this, by hand and on purpose |
| Memory | planning-with-files | 27.7k | MIT | Plans and progress in Markdown so work survives a crash | SKIP: same as our current_task.md rule |
| Workflow | agent-skills (Addy Osmani) | 110.9k | MIT | Skills for spec, plan, build, verify, review, release | WATCH: read for ideas, do not install the bundle |
| Workflow | Ruflo | 79.7k | MIT | Multi-agent swarms across Claude Code and Codex | SKIP: heavy; ZOE already orchestrates |
| Workflow | wshobson/agents | 41.9k | MIT | Big plugin marketplace of specialist agents | SKIP: pick-one only if a need shows up |
| Codebase | Understand-Anything | 88.5k | MIT | Code to an interactive knowledge graph | SKIP: Graphify (1944) covers this |
| Context | rtk | 84.7k | Apache-2.0 | Rust proxy that trims command output | WATCH: users report mixed results on Opus 5.5 |
| Context | headroom | 78.0k | Apache-2.0 | Compresses logs and files before the model reads them | WATCH |
| Context | context-mode | 32.5k | not stated | Sandboxes tool output | SKIP: no clear licence |
| Frontend | video-shotcraft | 14.0k | Apache-2.0 | Product videos in Remotion | WATCH: our ZAO 101 Reels already use Remotion; read its shot recipes next time we cut a reel |
| Outside sources | Agent-Reach | 104.5k | MIT | Read and search X, Reddit, YouTube, GitHub from the agent | TEST (below) |
| Setup | cc-switch | 149.3k | MIT | Desktop app to switch providers and MCP config | SKIP: not needed with one setup per PC |
| Product | pm-skills | 27.4k | MIT | Product-management skills | SKIP |
| Mixed | claude-skills | 28.8k | MIT | 380 skills across roles | SKIP: bloat |
| Jobs | career-ops | 77.8k | MIT | Job-search workflow | SKIP: not ZAO work |

Stars, licence and last push read from the GitHub API on 27 Oct 2026; every repo was pushed to in October.

## Why Agent-Reach is the one test

Most of Zaal's research asks are links: Reddit, X, YouTube. Today we read them with workarounds (Reddit RSS until it rate-limits, X through api.fxtwitter.com). When those fail, a doc waits. Agent-Reach claims to read all of these from one CLI. What it does that Claude Code can't on its own: reach pages that block a plain fetch. That passes the lowest-overhead test only if it works without a login and without a paid key.

Test plan (IMan, 15 minutes): install in a scratch folder, read the two Reddit links from today and one X post, compare with what we got by hand. If it needs cookies or an account, stop: SKIP.

## What Zaal can take from the post

The rule, not the list: one tool per problem, before-and-after on the same task, drop what does not pay off. It matches his lowest-overhead ask from 26 Oct.

## Sources

- Reddit post: https://www.reddit.com/r/SATNA_PROJECT/comments/1xg64ff/20_github_tools_for_claude_code_worth_bookmarking/
- Repos: https://github.com/thedotmack/claude-mem, https://github.com/OthmanAdi/planning-with-files, https://github.com/addyosmani/agent-skills, https://github.com/ruvnet/ruflo, https://github.com/wshobson/agents, https://github.com/Egonex-AI/Understand-Anything, https://github.com/rtk-ai/rtk, https://github.com/headroomlabs-ai/headroom, https://github.com/mksglu/context-mode, https://github.com/Vincentwei1021/video-shotcraft, https://github.com/Panniantong/Agent-Reach, https://github.com/farion1231/cc-switch, https://github.com/phuryn/pm-skills, https://github.com/alirezarezvani/claude-skills, https://github.com/career-ops-hq/career-ops
- Already covered: https://github.com/Graphify-Labs/graphify, https://github.com/DietrichGebert/ponytail, https://github.com/affaan-m/everything-claude-code, https://github.com/nextlevelbuilder/ui-ux-pro-max-skill, https://github.com/Leonxlnx/taste-skill

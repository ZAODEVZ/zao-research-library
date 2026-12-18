---
topic: zaal-reddit-links-30-oct-1-nov
type: research
status: draft
last-validated: 2026-11-01
related-docs: [1988, 1990]
original-query: "Reddit links in Zaal's DM, 30 Oct to 1 Nov (23029, 23054, 23056, 23060, 23061, 23069, 23089, 23106, 23108-23110, 23127, 23139)"
tier: standard
---
# 1991 - Zaal's Reddit links, 30 Oct to 1 Nov
**Verdict:** 7 distinct posts; test foreman and cheap-ag on one repo, keep the Microsoft agents course as the team reference, skip the rest.
From IMan, 1 Nov 2026

## What came in

10 pasted pages, 7 distinct posts. The Microsoft course post was pasted 4 times. Stats pulled with `gh api` on 1 Nov 2026.

| Post | Repo | Stars | What it does | Call | Why for ZAO |
|---|---|---|---|---|---|
| r/claudeskills, "two Claude Code skills/plugins: one makes the main session delegate its work, the other shows the agents in a pixel-art office" (u/ilkemerol) | [ilkemerol/foreman](https://github.com/ilkemerol/foreman), [ilkemerol/foreman-vision-pub](https://github.com/ilkemerol/foreman-vision-pub) | 15 / 14 | foreman: main session only plans and delegates, checks each agent's diff before accepting "done", hook stops subagents spawning agents. foreman-vision: local browser view of every session and subagent | TEST | Matches how we run Claude Code agents all day. MIT, pushed 31 Oct, Windows (Git Bash) named as used. Needs bash, jq, Node 22.18+. 3 days old, so trial on one folder first |
| r/ClaudeCoding, "Made Opus the principal dev and DeepSeek its team. 63% fewer Opus tokens" (u/memers_meme123) | [muaaz9329/cheap-ag](https://github.com/muaaz9329/cheap-ag) | 171 | MCP server for Claude Code: Opus plans, a cheap model (DeepSeek via OpenRouter) writes code in a git worktree, only work whose own failing-then-passing test runs lands | TEST | Could stretch our Claude plan on bot and MixZ work. MIT, pushed 31 Oct. Limits: savings need a test command (most of our bot repos have none), code goes to the provider, Windows "not yet tested by a Windows user", small paid API key. Lowest-overhead rule: keep only if it clearly beats plain Claude Code |
| r/BestGitHubRepos, "AI Agents for Beginners: 18 Lessons" (u/amootiranian, pasted 4 times) | [microsoft/ai-agents-for-beginners](https://github.com/microsoft/ai-agents-for-beginners) | 78,566 | Free course: tool use, agentic RAG, multi-agent, MCP and A2A, context engineering, securing agents | USE | Reference for whoever builds or explains our bots (RewindZ, PlugZ, ZOE). MIT, active, Microsoft-run. Read the MCP, context and security lessons only |
| r/BestGitHubRepos, "AI Engineering Hub" (u/amootiranian) | [patchy631/ai-engineering-hub](https://github.com/patchy631/ai-engineering-hub) | 39,769 | 93+ notebook projects on LLMs, RAG and agents | WATCH | Good recipe shelf if we add search over the research vault. Mostly Python notebooks, not our stack. MIT, pushed 1 Nov |
| r/LovingOpenSourceAI, "Someone packed ~930,000 Wikipedia articles... into one free app" (u/Future_AGI) | [anonnerdfrenzy/survival-llm](https://github.com/anonnerdfrenzy/survival-llm) | 1,179 | Offline assistant plus 9 GB library on a 16 GB laptop; every answer links the passage it read | SKIP | No ZAO use. One idea worth keeping: show only sources the model actually read, which suits research doc citations. MIT. Comment flags unsigned binaries and an updater with no signature |
| r/vibecoding, "I coded terminal manager for ADHD brains. 100% Opensource." (u/ottasilver) | [eneskirca/nodeterm](https://github.com/eneskirca/nodeterm) | 2,289 | Canvas of persistent terminals and agent sessions, SSH, built-in git, one terminal can orchestrate others | SKIP | Windows is beta and has no tmux, so session persistence (its main point) is still landing on our PCs. Licence is BUSL-1.1, not open source as the title says |
| r/secondbrain, "What if your second brain actually built itself" (u/louislubin) | none, closed app [stillcloud.app](https://www.stillcloud.app/) | n/a | Talk about your life, app builds a graph of habits, goals and patterns | SKIP | Personal journaling product with free tier and paid pro. Our vault is markdown in GitHub, and private life data should not go to a third-party app |

## Self-promotion and star flags

- **nodeterm:** author's own post, asks for GitHub stars, title says "100% Opensource" but the licence is Business Source License 1.1. 122 downvotes. Stars look organic for its age (created June 2026).
- **cheap-ag:** author's own post, pushes r/CheapAgent. README claims "50x your Claude usage", the post's own benchmark says 55 to 63% fewer Opus tokens. Created 28 Oct, 171 stars in 4 days.
- **foreman / foreman-vision:** author's own post, plainly stated, small and fresh (created 28 Oct).
- **Still Cloud:** founder's post framed as a question, ends with a free tier and trial pitch.
- **survival-llm:** posted by a brand account (u/Future_AGI), not the repo owner; a commenter asks "Is this someone you?". 1,179 stars in 8 days on a 667-upvote post is plausible.
- **r/BestGitHubRepos (2 posts):** a newsletter account; every post ends with a subscribe pitch. Star counts quoted match GitHub.
- No star inflation could be proven: the GitHub stargazers list returned 404 for these repos, so account ages were not sampled.

## Top 3 for ZAO

1. **foreman (+ foreman-vision)**: try on one ZAO folder. Its rule that an agent's "done" is a claim until the diff is checked is our own verify-before-done rule, enforced by a hook.
2. **cheap-ag**: one trial on a repo that has a test command, with a few dollars on OpenRouter. Compare Opus usage against a normal session before keeping it.
3. **microsoft/ai-agents-for-beginners**: the lessons on MCP, context engineering and securing agents, as the shared reference for our bot work.

## Gaps

- 13 message IDs in the query, 10 pasted pages, 7 distinct posts. Up to 3 links may not have been pasted (or were repeats).
- "AI Engineering from Scratch" (63k stars) shows only in a sidebar, not as a pasted post; not reviewed.

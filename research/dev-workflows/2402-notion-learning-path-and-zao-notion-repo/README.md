---
topic: notion-learning-path-and-zao-notion-repo
type: research
status: draft
last-validated: 2026-11-02
related-docs: [1992, 1998, 1999]
original-query: "Zaal DM 23482-23486 (2 Nov 2026): add all these to research; prep a repo for ZAO-Notion for all things we learn about Notion and also managing our notion page"
tier: standard
---
# 2402 - Notion learning path: Thomas Frank's databases course, Notion Academy 101 and 201, the developer platform, and the ZAO-Notion repo
**Verdict:** Watch in this order: Notion Academy 101 Essentials (short, official), then Thomas Frank's Notion Databases course (the one skill the ZAO wiki needs), then Academy 201 Workflows. The developer platform (API, MCP) is what connects Notion to the ZAO repos and to Muse; it goes in the ZAO-Notion repo as the first build. The repo is a new public repo on ZAODEVZ, created by IMan (repo creation is blocked for the agent).
From IMan, 2 Nov 2026

Titles from YouTube's oEmbed on 2 Nov 2026. Calls: USE, TEST, WATCH, SKIP, as in docs 1991, 1992 and 1999.

## The three links

| Link | What it is | Call |
|---|---|---|
| https://youtu.be/mAJOpO73d8Y | **Notion Databases - Full Course for Beginners**, Thomas Frank Explains. One long course: tables, properties, relations, rollups, views, templates. | **USE.** This is the skill the ZAO wiki and the task boards need. Also the first video for the video-to-skill test (doc 1999). |
| https://www.youtube.com/playlist?list=PLzaYMdbJMZW046IWToTk-uwUNMQzfPJUS | **Notion Academy: 101 Essentials**, Notion's own channel. Short official lessons: pages, blocks, sharing, basics of databases. | **WATCH first.** 30 to 60 minutes, then nothing in the Frank course is new vocabulary. |
| https://www.youtube.com/playlist?list=PLzaYMdbJMZW1HRqsXPN9cIv_c4EF5SkRa | **Notion Academy: 201 Workflows**, Notion's own channel. How teams run projects, docs and wikis in Notion. | **WATCH after the databases course.** This is the "managing our Notion page" half of Zaal's ask. |
| https://www.youtube.com/results?search_query=notion+developer+platform | A search, not a video. The results are Notion's developer platform: the public API, integrations and the Notion MCP server. | **USE the platform, not the search.** The record below says what to build. |

## Where we stand (from doc 1999, 2 Nov)
- Zaal's Notion workspace, with Muse paired to it, is the record of the ZAO. 27 Oct: "we should make a ZAO Wiki in Notion", "I'll have Muse take over once repo is up and it's paired with Notion".
- info@thezao.com already has a Notion login. The invite Zaal sent on 1 Nov still needs the workspace named.
- The ZAO Wiki repo is up on GitHub; the wiki content flows to Notion through Muse.

## The ZAO-Notion repo (Zaal, DM 23485-23486)
"Prep a repo for ZAO-Notion, for all things we learn about Notion and also managing our Notion page."

Name: `ZAODEVZ/ZAO-Notion`, public, MIT. Layout, ready to push the moment the repo exists:

```
README.md          what the repo is, the learning order above, how the workspace is laid out
learn/             one note per lesson watched: what it taught, what we use, what we skip
workspace/         the map of the ZAO Notion workspace: top pages, databases, who owns what
api/               the developer-platform work: the integration token setup (never the token),
                   the MCP server config, scripts that read or write ZAO pages
scripts/           sync-from-github.mjs: pushes research doc titles and the desk status into Notion
```

First build in `api/`: a read-only script that lists the workspace's top pages and databases with the official SDK, so the map in `workspace/` is generated, not typed. Second: the Notion MCP server in Claude Code so research docs can be filed to Notion in the same step they land on GitHub. Nothing writes to Notion until Zaal names the workspace and OKs the integration.

**Blocked on:** IMan runs `gh repo create ZAODEVZ/ZAO-Notion --public` (the agent's repo creation is refused). Zaal names the workspace the invite is for.

## Sources
- YouTube oEmbed for the three links, 2 Nov 2026.
- Zaal DM 23482-23486, 2 Nov 2026; DM 22454-22461, 27 Oct 2026; doc 1999.

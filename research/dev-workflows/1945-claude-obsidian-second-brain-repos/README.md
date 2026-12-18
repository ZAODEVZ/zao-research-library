---
topic: dev-workflows
type: research
status: research-complete
last-validated: 2026-10-26
superseded-by:
related-docs: "299, 1031, 1900, 2247"
original-query: "Zaal DM 22194: https://x.com/danikkk_wqs/status/2114344135415021632 (4 repos for a Claude + Obsidian second brain)"
tier: STANDARD
---
# 1945 - Four repos for a Claude + Obsidian second brain

From IMan, Mon 26 Oct 2026. @danikkk_wqs (25 Oct) listed four repos that set up an Obsidian second brain for Claude instead of building it by hand. All four exist; numbers checked on GitHub today.

| Repo | Stars | Licence | What it does |
|---|---|---|---|
| kepano/obsidian-skills | 50.1K | MIT | By Obsidian's CEO. Skills that teach the agent Obsidian's own formats (Markdown, Bases, JSON Canvas) and the Obsidian CLI |
| AgriciDaniel/claude-obsidian | 15.8K | MIT | Drop a source in; Claude reads it, links it and files it. Wiki, ingest, query and lint commands |
| eugeniughelbur/obsidian-second-brain | 4.9K | MIT | Memory for Claude Code, Codex and others, kept as plain Markdown in the vault. 48 commands |
| coleam00/second-brain-starter | 837 | none listed | A skill that interviews you and writes a build plan for your own setup |

The post's star counts are right. The starter has no licence file, so read-only for us.

## For ZAO

Zaal already runs his decisions out of a vault, and ZOE builds his daily file from it. So this is about improving his setup, not starting a new one:

1. **obsidian-skills (USE).** Official and small. Lets Claude edit Zaal's vault in the formats Obsidian expects (Bases tables, Canvas boards) instead of guessing. Lowest risk.
2. **claude-obsidian (LOOK).** Its ingest is the "Reader" bot from doc [1900](../../agents/1900-three-x-posts-second-brain-trading-repos/): every link Zaal sends gets filed and linked. That is what the digest skill and these research docs do by hand today.
3. **obsidian-second-brain (SKIP for now).** Overlaps with the memory ZOE and the desk already keep; a third memory store would split the record.
4. **second-brain-starter (SKIP).** For people starting from zero.

Earlier work: [299](../299-llm-knowledge-bases-wiki-systems/) (Karpathy wiki pattern), [1031](../1031-second-brain-system-design/), [2247](../2247-obsidian-contra-loop/).

## Question for Zaal

Add obsidian-skills to the vault setup ZOE reads from? It is one install and changes nothing else.

## Source

- https://x.com/danikkk_wqs/status/2114344135415021632

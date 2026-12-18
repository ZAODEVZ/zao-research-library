---
topic: agents
type: decision
status: research-complete
last-validated: 2026-12-13
related-docs: 271, 568, 665, 2201
original-query: "ZOE week review + Bonfires deep dive (bonfires-sdk, bonfire-networks, our chat history) -> plan for our own ZAO knowledge graph, and the tooling to add to ZOE" (ORD-1565)
tier: STANDARD
---

# 2605 - ZOE week review (28 Nov to 5 Dec 2026) and the ZAO knowledge graph plan

> **Goal:** Say what ZOE shipped this week, what Bonfires offers now, and pick one path for a ZAO-wide knowledge graph plus the ZOE tooling it needs. Written for ORD-1565, Zaal's weekend main focus.

## Key Decisions (recommendations first)

| # | Decision | Why |
|---|----------|-----|
| 1 | Keep Bonfires as the ZABAL graph only, for now. | ZOE's code turns Bonfire off by default since 2026-11-28 because the service was down: `bot/src/zoe/recall.ts` on origin/main, "Bonfire is DISABLED unless ZOE_BONFIRE_DISABLED is exactly '0' or 'false'" (Zaal 2026-11-28, ORD-967 item 3). A graph we cannot write to is not a home for ZAO-wide memory. |
| 2 | Build the ZAO graph as our own store behind ONE write path, with Bonfires as one sink. | This reverses doc 2201 decision 1 ("Bonfire IS ZOE's memory map ... NOT a new store"), which was right while Bonfire was live (2026-08-05). The service state changed, so the decision is re-taken, not ignored. |
| 3 | Recommended store, phased: Phase 1 Supabase tables (nodes, edges, a source ledger, a public/private split column from day one); Phase 2 self-hosted Graphiti only when bulk ingestion starts and extraction quality is the bottleneck. Zaal's call, one question on Waiting on Zaal. | Three candidates were on the table (see "Store comparison"): a SQLite file under ZOE's home (the 4 Dec deep dive pick), Graphiti with FalkorDB (Antigravity's 4 Dec research pick), and Supabase. Supabase is the only one that both the Mac and the VPS can reach with no new service, and ZOE already holds a Supabase client for the cowork tracker (doc 2201 decision 3). Doc 271 designed this shape. |
| 4 | Every new tool extends an existing file; nothing new is a separate service. | `recall.ts` is already the one Bonfire bridge (read `/delve`, write `/knowledge_graph/episode/create`). See the tooling table. |

## Part 1 - ZOE week review

14 commits on origin/main touched `bot/src/zoe`, `bot/src/hermes` or `bot/src/devz` since 2026-11-28 (`git log origin/main --since=2026-11-28 -- bot/src/zoe bot/src/hermes bot/src/devz`, run 2026-12-05).

| Theme | PRs (ZAOOS) | What changed |
|---|---|---|
| Bonfire reliability | #4340, #4343, #4341 | Bonfire fails loud while down (ORD-950); failures logged, not swallowed; `/resume` says "+ the graph" only when the write landed |
| Swallowed errors (ORD-962) | #4345, #4347, #4348, #4342 | The first ~90 silent catches in `index.ts` now log; retired farscout dropped from fleet self-heal |
| Bot loop guard and group prompts | #4355, #4356, #4357, #4358, #4359 | Bot senders dropped and group replies capped (ORD-1564); core brief in every group prompt (ORD-1566); IMan and DJ ZAO facts (ORD-1570); loop guard on devz, helper and ZAOstock |
| Notion and Discord | #4351, #4354 | ZOE works the Notion Agent orders board; Discord feedback can become Agent orders rows |

Built but flagged off (quoted from origin/main):

| Flag | Line | Reads as |
|---|---|---|
| `ZOE_AGENT_ORDERS` | `bot/src/zoe/agent-orders.ts:66` | `return env.ZOE_AGENT_ORDERS === '1';` |
| `ZOE_DISCORD_FEEDBACK_TO_ORDERS` | `bot/src/zoe/discord-feedback.ts:81` | `return env.ZOE_DISCORD_FEEDBACK_TO_ORDERS === '1';` |
| `ZOE_BONFIRE_DISABLED` | `bot/src/zoe/recall.ts` (`bonfireServiceEnabled`) | `return v === '0' \|\| v === 'false';` - off unless set exactly |

Whether each flag is set on the VPS was not checked here (BUILT and FLAGGED are measured; LIVE is not).

## Part 2 - Bonfires: what exists

Ours (read on origin/main):

- `bot/src/zoe/recall.ts` - the one HTTP bridge, gated by `bonfireServiceEnabled()`.
- `bot/src/zoe/bonfire-queue.ts` - drains the ZABAL Gamez submission queue into the graph on steward approval.
- `bot/src/zoe/bonfire-retry.ts` - retry queue for Bonfire writes.
- `bot/src/zoe/recall-carry.ts`, `resume.ts` - carry context; `/resume` files into the graph.
- `scripts/bonfire-ingest/` - Python ingest with a secret gate, a PII gate and a manifest.
- The `/bonfire` skill (post and recall scripts).
- Prior docs: [665](../665-bonfires-deep-dive-zao-integration/), [2201](../2201-zoe-bonfire-memory-board-understanding/), and the identity docs 542 to 549.

Public repos (fetched 2026-12-05 with `gh api`):

| Repo | What it is | License | Last push |
|---|---|---|---|
| NERDDAO/bonfires-sdk | Python client for bonfires.ai: kg.search, kg.create_entity, kg.create_edge, agents.chat, agents.sync, kEngrams, ontology profiles | MIT (GitHub API spdx) | 2026-04-16 |
| Bonfires-ai/claude-code-plugin | Bonfires group memory (Graphiti) and a notepad in Claude Code via a bridge MCP | not reported by the API | 2026-12-02 |
| bonfire-networks/bonfire | Elixir extension for the Bonfire Networks social platform, unrelated to bonfires.ai | none reported | 2025-02-12 |

bonfire-networks is a name clash, not a fit. "Our chat history" was covered only through the repo docs above; raw chats were not read (ORD-1477).

## Store comparison (reconciles three earlier picks, ORD-1583)

| | SQLite file under ZOE's home | Supabase tables | Graphiti + FalkorDB, self-hosted |
|---|---|---|---|
| Effort to first write | small (one file, one module) | small (one migration, extend `recall.ts`) | large (two services, Python ingestors) |
| Running cost | none | inside the existing project's plan (not measured here) | VPS memory for FalkorDB, plus an LLM call per ingested episode for extraction |
| Reachable from Mac and VPS | VPS only; the Mac needs ssh or a copy | both, over HTTPS | VPS only unless exposed |
| MCP | none built in | a Supabase MCP already exists | Graphiti ships an MCP server |
| Entity extraction | ours to write | ours to write | built in |
| Path to grow | migrate later | Phase 2 can feed Graphiti from the same source ledger | already the end state |
| Gate | none | the migration is Zaal's merge | new service: Zaal's word (no new bots or services without a doc) |

Antigravity's research also names three risks that hold for every option: unbatched ingestion, mixing public and private data in one group, and entity drift without an alias glossary. Phase 1 takes the split column and the source ledger from day one; the alias glossary is a Phase 1 table.

Unverified: whether the VPS Node version has built-in SQLite; the Supabase plan's storage headroom; Graphiti's memory use on the VPS.

## Update 2026-12-13: the no-Supabase paths (ORD-1675)

Zaal, Max chat, Sat 5 Dec: option A (Supabase now) is OFF unless nothing else works. Key Decision 3 and Next Action 1 above are superseded by this section.

### Pick: B, one SQLite file under ZOE's home on the VPS, shaped so it can feed Graphiti later

| | B: SQLite file (ZOE's home) | C: Graphiti + FalkorDB, self-hosted | D: Kuzu (embedded graph) | E: plain files in the vault |
|---|---|---|---|---|
| New services to run | none (a file inside the ZOE process) | two: FalkorDB plus the Graphiti MCP server (Docker; the MCP README's default is one combined FalkorDB + MCP container) | none (embedded) | none |
| Cost | none | VPS memory for FalkorDB, plus model calls per episode | none | none |
| Model calls per ingest | zero unless we add extraction | several per episode: Graphiti extracts entities and edges, resolves duplicates and embeds with a model it calls (the MCP README lists an OpenAI key, or keys for Anthropic, Gemini, Groq or Azure, as a prerequisite) | zero | zero |
| How the Mac and the VPS both reach it | the VPS writes; the Mac reads via a ZOE `/graph` command or a nightly read-only copy | the VPS only, unless the MCP endpoint (HTTP at `/mcp/`) is exposed behind auth | same as B | the vault syncs to both machines already |
| Backup | copy one file (SQLite `.backup` or `VACUUM INTO`) from cron | a FalkorDB dump plus the Graphiti config | copy one directory | git |
| Private/public split | a `visibility` column from day one, plus a separate public export file | one Graphiti group per side (`group_id`) | a column | separate folders |
| How close to what Bonfires did | storage and recall yes; automatic entity extraction no (ours to add) | closest: the Bonfires engine is a Graphiti fork | storage only | notes only, no graph queries |
| Licence | SQLite is public domain | Graphiti Apache-2.0; FalkorDB ships LICENSE, LICENSE-AGPL and LICENSE-SSPL (GitHub reports NOASSERTION), so the server-side licence needs reading before any hosted use | MIT, but the repo is ARCHIVED (GitHub `archived=true`, last push 2025-10-10) | n/a |
| Gate | a PR, graded | a new service: Zaal's word plus a doc | out: archived | none |

Why B: it is the only option with no new service, no model cost per write and a one-file backup, and it keeps every write inside ZOE, which is already the one write path (Key Decision 2). The gap against Bonfires is entity extraction; B closes it later without a migration by keeping Graphiti's own episode shape (below), so Phase 2 can replay the ledger into Graphiti if extraction quality becomes the bottleneck. D is out because Kuzu is archived and Graphiti's current drivers are FalkorDB, Neo4j, Neptune and Relate (`graphiti_core/driver` on main, read 2026-12-13), so Kuzu would also not be a Graphiti backend. E stays as the human-readable export, not the store.

Node check: ZAOOS pins Node 22 in `.nvmrc` (read 2026-12-13). Built-in `node:sqlite` arrives in the Node 22 line (unflagged from 22.13, still marked experimental there). The VPS's exact Node version was NOT read: `ssh vps` from the Desktop was refused (`Permission denied (publickey,password)`). If the VPS Node is older than 22.13, use `better-sqlite3` (MIT) instead; the schema is the same.

### What we can copy from Bonfires (read 2026-12-13 with `gh api`)

| Source | What | Copy it? |
|---|---|---|
| NERDDAO/bonfires-sdk `bonfires/kengram/hashing.py` (MIT) | content-addressed provenance: `hash_node` = SHA-256 of uuid, name, summary and sorted labels; `hash_edge` = SHA-256 of source, target, name and fact; an order-independent merkle root over sorted leaves | yes: a `content_hash` column on nodes and edges, and a merkle root per export, so a copy can be checked against the VPS file |
| bonfires-sdk `bonfires/sdk/kg.py` | the API surface: search (`/delve`), entity get, batch get, create and update, edge create, latest episodes per agent, node episodes, ontology ingest and label match | yes, as the shape of ZOE's `/graph` commands, so `recall.ts` can switch sinks without renaming |
| bonfires-sdk ontology profile files | ontology-guided label matching | later: the alias glossary table covers the entity drift risk first |
| getzep/graphiti (Apache-2.0) | the episode model: an episode is a raw input with a source and a timestamp; entities and facts are derived from episodes and point back to them | yes: tables `episodes` (the source ledger), `nodes`, `edges`, `edge_episodes`, `aliases`, each with `visibility` and `content_hash` |
| getzep/graphiti `mcp_server` | a ready MCP server (HTTP transport, FalkorDB default, Neo4j optional) | only in Phase 2 (C) |

### One question for Zaal

Graph store: B, one SQLite file under ZOE's home, no new service, Graphiti later only if extraction quality needs it (recommended); or C, Graphiti plus FalkorDB now (two new services and model calls per write). Yes means B.

## Part 3 - Tooling to add to ZOE

| # | Tool | Extend |
|---|---|---|
| 1 | Health probe for bonfires.ai (retry with backoff, per liveness-probe-guard) so Bonfire state is measured, not assumed | `bot/src/zoe/recall.ts` |
| 2 | One provider-neutral write entry point; Supabase graph and Bonfires as sinks | `recall.ts` `remember()` |
| 3 | Secret and PII gate before any graph write | reuse `scripts/bonfire-ingest/` scanners |
| 4 | `/graph` recall command | `recall.ts` read path, surfaced in the concierge |
| 5 | Write verified by read-back | `recall-carry.ts` |

## Next Actions

| # | Action | Owner | Gate |
|---|---|---|---|
| 1 | Pick the graph store (updated 2026-12-13, A is off): B SQLite file under ZOE's home, Graphiti later (recommended); C Graphiti plus FalkorDB now | Zaal | his decision |
| 2 | Probe bonfires.ai live before any flag flip | Mac orchestrator | read-only |
| 3 | Add the health probe and the single write path to `recall.ts`, with a red-control test | builder lane | PR, graded |
| 4 | Schema for the store (doc 271 shape) | builder lane | migration is Zaal's merge |
| 5 | Wire the ingest gates and `/graph` | builder lane | PR, graded |

## Sources

- origin/main of bettercallzaal/ZAOOS at e979ae50d: `git log`, `git show origin/main:<path>` (FULL, local).
- `gh pr list -R bettercallzaal/ZAOOS --search zoe` (FULL).
- `gh api repos/NERDDAO/bonfires-sdk/readme` and repo metadata (FULL, raw API).
- `gh api repos/Bonfires-ai/claude-code-plugin/readme` (FULL, raw API).
- `gh api repos/bonfire-networks/bonfire/readme` (FULL, raw API).
- Library docs 271, 568, 2201 headers read via `gh api` (PARTIAL, first 30 lines).
- License text files were not fetched; licenses are from GitHub API metadata only.
- 2026-12-13 update: `gh api repos/<r>` metadata for getzep/graphiti, FalkorDB/FalkorDB, kuzudb/kuzu, NERDDAO/bonfires-sdk (licence, archived, last push); `gh api` contents of graphiti `graphiti_core/driver`, `graphiti_core/llm_client`, `mcp_server/README.md` and `mcp_server/docker`; bonfires-sdk `bonfires/sdk/kg.py` and `bonfires/kengram/hashing.py` (FULL, raw API); FalkorDB root file list (LICENSE files named, text not read); ZAOOS `.nvmrc` (FULL). The Node `node:sqlite` version line is from Node release notes as known to the writer, not fetched (PARTIAL).
- The 4 Dec deep dive (SQLite pick) and Antigravity's 4 Dec knowledge-graph research (Graphiti + FalkorDB pick), both as summarised on the ORD-1583 order; Antigravity's file itself was not re-read here (PARTIAL).

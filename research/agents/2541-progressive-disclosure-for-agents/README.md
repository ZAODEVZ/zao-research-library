---
topic: agents
type: research
status: research-complete
last-validated: 2026-11-22
superseded-by:
related-docs: "161, 701, 2127, 2198"
original-query: "Zaal DM 27410, 22 Nov 2026: research progressive disclosure (after the 'code mode' MCP post, DM 27403)"
tier: STANDARD
---
# 2541 - Progressive disclosure for agents: load only what the task needs

**Verdict: We already get most of it for free. Claude Code loads MCP tools on demand and our skills load in layers. The two real wins left are (1) ZOE and any bot that calls the Claude API directly should turn on Tool Search with `defer_loading`, and (2) ZAO Brain should filter big results in code and hand back a short answer, not dump whole pages.**

From IMan, Sun 22 Nov 2026.

## What it is, in plain words
An agent has a small desk. Every tool description, instruction file and search result put on that desk takes space before any work starts. Progressive disclosure means the agent sees a short list first ("these exist"), opens the full thing only when the task needs it, and keeps big data off the desk.

## The three ways Anthropic does it
| Layer | How it works | Saving Anthropic reports |
|---|---|---|
| **Agent Skills** | At start only each skill's name and one-line description load. The full SKILL.md loads when the task matches, extra files only when SKILL.md points to them. Scripts run without their code entering context. | Unbounded skills for the cost of a list |
| **Tool Search (`defer_loading`)** | Tools marked deferred are not sent up front. The model calls a search tool (regex or BM25) and only the matched tools load. A whole MCP server can be deferred while 1 or 2 hot tools stay loaded. Launched on the Claude platform Nov 2025. | Search tool costs about 500 tokens |
| **Code execution with MCP ("code mode")** | Each MCP tool becomes a file. The agent lists the folder, opens what it needs, and writes code that calls the tools. Big results are filtered in the sandbox; the model sees only the answer. | 150,000 tokens to 2,000 (98.7%) in their example |

## Where the ZAO stands
| Our piece | Today | Gap |
|---|---|---|
| Claude Code sessions (IMan, Zaal) | MCP tools already arrive deferred and load by search (ZAO Brain's 18 tools, Chrome, Gmail, Drive all load on demand) | none |
| Our skills (empire-builder, digest, whatsapp, website-office) | SKILL.md plus a references folder, loaded in layers | keep new skills the same shape: short SKILL.md, detail in references |
| ZAO Brain | 18 tools; search and read_doc return long text (read_doc cuts at 14,000 characters) | return a short answer first plus "ask for more", filter Notion/GitHub results server side |
| ZOE and the bots (RewindZ, PlugZ) | call Claude directly with their tool lists | turn on Tool Search with `defer_loading` once they pass about 10 tools |
| Overnight loop / harness (docs 2127, 2198) | progress lives in files, not the chat | already the same idea for memory: state on disk, read on demand |

## What to do, in order
1. **ZAO Brain v0.3:** `zao_read_doc` returns the verdict and section list first, with a `section` argument to open one part. `zao_search` returns top 5 with one line each. Cheap, same tools, smaller answers.
2. **ZOE:** when her tool list grows past about 10, mark the rarely used ones `defer_loading: true` and add the Tool Search tool. Keep the 2 or 3 she uses every message loaded.
3. **Skills rule:** every new skill gets a SKILL.md under about 100 lines; long how-tos go in references/.
4. **Code mode:** wait. Our tool counts are small, and running agent-written code needs a sandbox we would have to secure (doc 699b). Revisit if a bot hits 30+ tools or keeps pulling big sheets.

## Watch out
- Skills and tool files can carry scripts and outside text, so a skill from outside the ZAO goes through the security gate (zaowire scripts/gate.mjs) before install.
- Deferring a tool the agent needs every turn costs an extra search each time. Keep hot tools loaded.

## Sources
- https://www.anthropic.com/engineering/code-execution-with-mcp
- https://www.anthropic.com/engineering/advanced-tool-use
- https://www.anthropic.com/engineering/equipping-agents-for-the-real-world-with-agent-skills
- https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview
- https://dev.to/michaeltuszynski/loading-tool-schemas-on-demand-is-how-agents-scale-363o
- https://dzone.com/articles/progressive-disclosure-ai-agents

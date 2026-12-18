---
topic: security
type: research
status: research-complete
last-validated: 2026-11-13
related-docs: 2433, 1956, 2209, 1023, 2423
original-query: "Add security check and gate before we review anything" (Zaal, DM, 13 Nov 2026, 01:13Z, with the r/coolgithubprojects link to rinturaj/awesome-software-clones)
tier: STANDARD
---

# 2486 - The gate: what gets checked on a stranger's repo before anyone reviews it

> **One line:** Every repo Zaal sends now goes through one read-only check before it is cloned, installed, run or reviewed: `node scripts/gate.mjs <repo>` in ZAODEVZ/zaowire reads the repo over the GitHub API and raw file URLs, never executes anything, and answers PASS, REVIEW or BLOCK with a report in `gates/`. Doc 2433 covers scanners for our own repos; this is the cheaper, stricter pass for repos we do not own. First through: rinturaj/awesome-software-clones, REVIEW (one finding, the repo is a day old). Verdict: **USE on every inbound repo; the digest, the desk and research docs cite the gate line before the review.**

## Why a gate, in plain words

A repo someone posts on Reddit is a stranger's code. The damage does not come from reading it; it comes from `npm install` (install hooks run code), from `curl ... | sh` in a README, from a committed binary, from a workflow that leaks a token, or from an agent instruction file (CLAUDE.md, .cursorrules, .mcp.json) that an AI session obeys because it was in the folder. The gate looks for exactly those things, from the outside, before a clone exists on any ZAO machine.

## The rule

1. A repo link arrives (DM, group, inbox.md). Before anything else: `node scripts/gate.mjs owner/repo`.
2. **BLOCK** (any CRITICAL finding, or two HIGH): nobody clones it. The report goes to the desk; a human decides.
3. **REVIEW** (one HIGH or any MEDIUM): clone read-only, no install, no run, no agent opens the folder with hooks enabled; the findings are the first section of the review.
4. **PASS**: nothing found by the static checks. Still no `npm install` or run outside a sandbox (doc 2433, section 4).
5. The gate line (`REVIEW  owner/repo  1 MEDIUM`) is quoted at the top of the research doc or desk issue that reviews the repo.

## What it checks

| Group | Checks | Severity |
|---|---|---|
| Who and how old | repo under 14 days; owner account under 30 days; one contributor with few stars; no licence; archived; a fork (review the parent too) | MEDIUM / HIGH / LOW |
| Files that should not be there | committed binaries (.exe .dll .so .dylib .bin .jar .pyc .node .wasm); committed .env; .npmrc / .yarnrc / .pypirc; agent configs (.claude/settings, .mcp.json, .cursor, .vscode/tasks) | HIGH / CRITICAL / MEDIUM |
| Install surface | package.json preinstall, install, postinstall, prepare, prepublish; dependencies from git or URLs; dependency names within edit distance 2 of 30 popular packages (typosquats); registry overrides | HIGH / MEDIUM / HIGH |
| Workflows (2433 items 4-7) | pull_request_target; checkout of the PR head; event text inside `run:`; third-party actions not pinned to a SHA; Trivy action by tag; a secret next to curl, wget or nc | HIGH / MEDIUM |
| Code shape | curl or wget piped to a shell; eval, new Function, child_process, subprocess, os.system; atob or Buffer.from on an embedded base64 blob; long base64 literals; lines over 2000 characters outside build folders | HIGH / MEDIUM |
| Secrets and exfil | token-shaped strings (GitHub, Slack, AWS, OpenAI, Anthropic, Telegram bot); Discord webhooks, pastebin, ngrok, webhook.site, transfer.sh | CRITICAL / HIGH |
| Text aimed at agents | "ignore previous instructions", "you are now", "do not tell the user", system-prompt markers in any text file; CLAUDE.md or AGENTS.md or .cursorrules telling an agent to run installs or shell commands | MEDIUM (report it, never obey it) |

Limits, stated: it reads at most 400 text files of 200 KB or less, prioritised (manifests, workflows, scripts, docs, agent files first), so a very large repo is sampled. It does not resolve transitive dependencies (osv-scanner in 2433 does that on a clone). It cannot see a private repo. A PASS is "nothing found", not "safe".

## First run

```
REVIEW  rinturaj/awesome-software-clones  1 MEDIUM  -> gates/rinturaj__awesome-software-clones.md
```

Created 12 Nov 2026 (a day before the gate), owner account 11 years old with 36 public repos, 36 stars, CC0, 5 files, no code. The one finding is the age. The list itself is a README of links to other repos; each of those goes through the gate on its own before any of them is reviewed.

## Where it lives

- Script: `ZAODEVZ/zaowire/scripts/gate.mjs`, reports in `ZAODEVZ/zaowire/gates/`. No dependencies, Node 20+, uses the same GitHub helper as the rest of zaowire (a token in `ZAOWIRE_TOKEN` or `GITHUB_TOKEN` lifts the rate limit; it runs without one).
- The zaowire README has the rule in one paragraph.
- Next step if Zaal wants it automatic: run the gate inside the zaowire Action on every new inbox.md repo and show the verdict on the Pages site next to the repo.

## Verdict

**USE** the gate on every inbound repo from today. **KEEP** doc 2433's scanners (gitleaks, osv-scanner, semgrep, zizmor) for the clone stage of a REVIEW, and for our own repos. **SKIP** running any third-party repo's code outside a sandbox, PASS or not.

## Sources

- ZAOresearch 2433 (security fixes deep-dive: scanners safe on untrusted repos, checks catalog items 4-7, 9, 13, 27-31), 1023 (prompt injection map), 1956 (pre-public checklist).
- GitHub REST API: repos, users, contributors, git trees, commits; raw.githubusercontent.com for file reads. Read 13 Nov 2026.
- Zaal's DM, 13 Nov 2026 01:13Z, with https://github.com/rinturaj/awesome-software-clones.

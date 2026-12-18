---
doc: 2774
title: Levelrail, git-push deploys on our own box (for the bots, not the sites)
date: 2026-12-07
source: https://github.com/glincker/levelrail (via r/coolgithubprojects, sent by Zaal 7 Dec 2026)
tags: [infrastructure, self-hosting, deploys, bots, arm64, security-gate]
related-docs: 2486, 543
---

# 2774: Levelrail

> **One line:** Levelrail is an open source, self-hosted Heroku/Vercel workflow in one Go binary (Apache 2.0, about 220 MB RAM idle, amd64 and arm64, git push to deploy with HTTPS, rollbacks, previews and databases). It is a lighter Coolify or Dokploy. **Verdict: not for our websites (they stay on Vercel and GitHub Pages, free and working). A good candidate for the always-on bots (RewindZ, PlugZ, Lwimbo) once the VPS or Pi box is picked: one `git push` per bot instead of hand restarts. Trial on that box only, after the release checksum check, never from a clone of the repo.**

## Gate

`BLOCK  glincker/levelrail  21 HIGH, 7 MEDIUM, 8 LOW` (doc [2486](../../security/2486-the-gate-what-gets-checked-on-a-strangers-repo-before-review/)). Read over the API only, nothing cloned.

What the findings are: almost all sit in the project's own GitHub workflows (`pull_request_target` used to label and assign fork PRs, a test fixture with an injectable `run:` line, actions pinned to tags instead of SHAs) and in a docs-check script. Those are risks to the project's own maintainers and secrets, not code that runs on a server that installs the release. So: **no clone, no build from source on any ZAO machine** (the gate rule), but the signed release binary is a separate question, covered below.

## The facts

| Thing | Value |
|---|---|
| First commit | 14 Aug 2026 (under 4 months old) |
| Activity | pushed today, frequent releases, 7 contributors, 311 stars, 26 forks |
| Maker | GLINR Studios |
| License | Apache 2.0 |
| Runs on | Linux with systemd, amd64 or arm64, Docker or Podman |
| Single server | labelled production ready |
| Multi-node | beta |
| Install | `install.sh` from the release, saved to disk before it runs; `checksums.txt` signed with cosign keyless |
| Interfaces | web dashboard, CLI, HTTP API (bearer token), mobile API (beta, off by default) |

## Where it would fit for The ZAO

| Workload | Today | With Levelrail |
|---|---|---|
| Websites (thezao.com, Sparkz, desk site) | Vercel and GitHub Pages, deploy on push | No change. Moving gains nothing and adds a server to patch |
| Always-on bots | one PC, an observer script restarts them | `git push` deploys each bot, health-check rollback, logs in one dashboard, survives a PC shutdown |
| Bots image on arm64 | builds on GitHub Actions, proven to run on arm64 | Levelrail runs on arm64, so a Pi box works |

The real win is getting the bots off a PC that overheats and shuts down.

## Risks

- Young project (under 4 months). Single-server is labelled stable, but expect breaking changes; pin a release.
- One more internet-facing admin dashboard: put it behind the box's firewall or a tunnel, strong admin password, no public sign-up.
- Its CI hygiene (above) means a compromised maintainer account is the main supply-chain risk; verifying the cosign-signed checksums on every upgrade covers tampered downloads, not a bad release.
- Coolify is the older, larger alternative if Levelrail stalls; same workflow.

## If we trial it

1. Only after the box is chosen (VPS or Pi).
2. Download `install.sh` and `checksums.txt` from a pinned release, verify the checksum, read the script, then run it.
3. Move one bot first (the least critical), keep the observer running the others for a week, compare.
4. Write down restart, rollback and upgrade steps in the bots repo.

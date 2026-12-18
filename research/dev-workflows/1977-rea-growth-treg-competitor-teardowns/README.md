---
topic: dev-workflows
type: decision
status: research-complete
last-validated: 2026-10-30
superseded-by:
related-docs: "1967, 1968, 1972"
original-query: "Zaal, DM 22906 (30 Oct 2026): Shaw (@shawmakesmagic) quoting Jason Zhou's /REA-growth skill, 'Pretty sick'"
tier: STANDARD
---
# 1977 - REA-growth (treg): reverse-engineer how any company grew

**Verdict: TEST. One run on the free $1 credit: tear down how Audius (or Sound.xyz) grew, and copy the plays that fit ZAO MixZ and WaveWarZ. Do not build it into a ZAO product: the licence forbids offering it as a service.**

From IMan, Fri 30 Oct 2026.

## What it is
- [Shaw's post](https://x.com/shawmakesmagic/status/2116132922348741020) ("Pretty sick") quotes [Jason Zhou](https://x.com/jasonzhou1993/status/2116122945605222637) (Superdesign, 41k followers) launching **/REA-growth**: name a company and a time window, get its growth blueprint.
- It runs on **treg** ([superdesigndev/treg](https://github.com/superdesigndev/treg), 6.5k stars), "OpenRouter for agent tools": one account and token reach paid data tools (SEO, backlinks, ads libraries, social, AI-answer checks, hiring).
- Page: [treg.to/rea-growth](https://treg.to/rea-growth). Works in Claude Code, Codex, OpenClaw and Hermes (`/plugin marketplace add superdesigndev/treg`).

## How it works
1. Company + time window in.
2. treg pulls every signal: traffic, search keywords, AI answers, ads on 4 networks, X / YouTube / Reddit posts, backlinks, job openings.
3. Out comes a timeline of what they did and when, plus 10 plays with copyable prompts.

## Cost
- Their example (Lovable, Sep 2024 to Oct 2026) cost **$0.58** in data. Pay per call from a prepaid balance; **$1 free** on a new team. Your own provider keys are never metered.
- US search data only.

## Fit for ZAO
- **Good for:** BCZ Strategies client work (a growth teardown as a deliverable), and learning how music platforms we compete with got their users: Audius, Sound.xyz, Restream-style tools.
- **Licence catch:** Apache 2.0 plus extra terms. Free inside our own org, including commercial use, but **no hosted or embedded service for third parties** without Superdesign's written OK. So: use it for our own research and client reports, never as a ZAO feature.
- **Account:** needs a treg sign-in (GitHub, Google or email). IMan or Zaal makes it; agents don't open accounts.

## Next step
IMan signs in to treg, runs one teardown of Audius on the $1 credit, and we write up the 3 plays worth copying for ZAO MixZ.

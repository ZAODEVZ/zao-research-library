---
topic: dev-workflows
type: research
status: research-complete
last-validated: 2026-11-07
related-docs: 2434, 2433
original-query: "https://x.com/shawmakesmagic/status/2118852400379273373 Research"
tier: QUICK
---

# 2438 - Quint and LemmaScript: specs that check AI-written TypeScript (Shaw post)

> **One line:** Shaw (elizaOS) says writing an app's flows as a Quint spec, then adding LemmaScript contracts to the TypeScript, finds bugs that AI-written unit tests miss. Both are free. Worth one trial on the MixZ stream flow, which keeps breaking.

## The post

| Field | Value |
|---|---|
| Author | @shawmakesmagic, 7 Nov 2026 |
| Claim | Formal specs turn hidden state machines into checked ones, and agents can iterate against them fast |
| Tools named | Quint (high level flows) and LemmaScript (contracts inside TypeScript) |

## The two tools

| | Quint | LemmaScript |
|---|---|---|
| What | A spec language based on TLA+ with modern tooling: you describe states and moves, it checks every path | TypeScript with contract syntax: say what a function needs and promises, and it gets checked |
| Repo | github.com/informalsystems/quint (quint-co/quint points here) | github.com/midspiral/LemmaScript, npm `lemmascript` |
| Size | about 2,000 stars, pushed 3 Nov 2026 | about 100 stars, by Midspiral |
| Licence | Apache 2.0 | Free (check the repo licence before use) |
| Use it for | Modelling a user journey before or beside the code | Guarding the code in the build phase |

## Why it fits ZAO

ZAO's worst bugs this month were state bugs, not typos:

- **MixZ stream** (PRs 88 to 92): no sound on /stream, OFF AIR shown while live, ended links opening empty rooms. That is a state machine (idle, live, ended, lobby claimed) that nobody wrote down.
- **Claims and hats**: who can claim, when a hat is worn, what happens when a claim fails halfway (the P2E xDG claim failed exactly like that on 31 Oct).

A short Quint spec of the stream lifecycle lists every state and move, and the checker finds paths like "link opened after the stream ended" before a user does.

## How to trial it (one afternoon)

1. Write `specs/stream.qnt` in ZAOMixZ: states idle, live, ended; moves start, stop, open link, claim lobby.
2. Add two rules: "a listener never lands in an ended room" and "one lobby, one live stream".
3. Run `quint verify` and fix any path it finds.
4. Only if that helps, add LemmaScript contracts to the `api/live.js` ticket code.

## Verdict

**TRY Quint on the MixZ stream flow.** Hold LemmaScript until Quint proves useful. No cost, no new service.

## Sources

- https://x.com/shawmakesmagic/status/2118852400379273373 (text read via the fxtwitter API, 7 Nov 2026) [FULL]
- https://github.com/informalsystems/quint (repo metadata, 7 Nov 2026) [REFERENCED]
- https://lemmascript.org (home page, 7 Nov 2026) [REFERENCED]

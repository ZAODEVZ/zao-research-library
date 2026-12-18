---
topic: governance
type: research
status: research-complete
last-validated: 2026-11-05
related-docs: 1772, 056, 285, 306, 1423
original-query: "https://codeberg.org/sim31/legit Research. This I wanna send to Timo next week"
tier: STANDARD
---

# 2424 - LeGit (sim31 / Tadas): organisations as folders in one shared git repo

> **One line:** LeGit is an early draft by Tadas (sim31, the ORDAO developer) for a single git repo where each fractal org keeps its constitution in its own folder, and a commit only counts if every org in the repo approves it. ZAO could be one of those folders.

## What it is

Repo: https://codeberg.org/sim31/legit (default branch `dev`, created 4 Nov 2026, 4 commits, 0 stars). Author: sim31 = Tadas Vaitiekunas, who also wrote [ORDAO](https://github.com/sim31/ordao) and [frapps](https://github.com/sim31/frapps), the tools ZAO's Respect runs on (doc 056).

It is three markdown files, no code yet:

| File | What it says |
|---|---|
| `CONSTITUTION.md` | The rules of the platform (5 rules, below) |
| `meta/q-and-a.md` | Why orgs would join, and what happens when they disagree |
| `orgs/eden-fractal/CONSTITUTION.md` | First org: Eden Fractal's constitution (first draft) |

## The five rules

1. Each organisation gets a folder under `orgs/`.
2. The top of that folder is human-readable files in plain language.
3. Each folder has a `CONSTITUTION.md` saying what the org is and how it decides. A decision is any clear output the org as a whole can be said to have made.
4. A commit is valid only if **every** organisation in the repo supports it with a decision.
5. `meta/` holds info about the platform; `witness/` holds the evidence that orgs supported the last commit.

## How disagreement works

- If an org will not approve a commit, the others commit without it (remove it from the repo). An inactive org can be added back later.
- That creates forks. The author accepts this on purpose: "liveness at the expense of multiplicity".
- Why orgs would still want one shared chain: **legitimacy** (other orgs confirm you follow your own rules), **visibility** (your members see the other orgs), **collaboration** (common ground).
- If one org splits into two conflicting versions, the other orgs decide which one followed its constitution. The repo becomes a court of peers.

## Eden Fractal's constitution (the first org)

- Respect is a reputation number, owned by nobody.
- Respect Game: groups of 3 to 6, 4 to 5 minutes each, rank by consensus, Level 6 down to 1 earns 55 / 34 / 21 / 13 / 8 / 5 Respect, each group picks a delegate.
- Eden+Fractal decisions: one 1-hour meeting per period. Delegates from one game form a council. The last 4 councils are active. A council approves at 2/3 of its members; a proposal passes when 3 of 4 active councils approve.

Same Respect numbers ZAO uses, so a ZAO folder would look very close to this.

## What this means for ZAO

| Question | Answer |
|---|---|
| Can ZAO join? | Yes, it is just a folder plus a constitution. Nothing to install. |
| What would ZAO write? | `orgs/zao/CONSTITUTION.md`: the ZAO Respect Game, ZOR Respect on Base / OP, and how ZAO makes a decision (OREC on ORDAO, doc 056). |
| What does ZAO get? | ZAO named next to Eden Fractal as a peer fractal with a written constitution; fits ZAO being the most active Optimism-lineage fractal (doc 1772). |
| Cost | Writing one markdown file and agreeing it on a fractal call. |
| Risk | Very early: no `witness/` folder yet, no tooling, typos in the rules. Rule 4 means every later change needs ZAO's sign-off too, so ZAO needs a named person to approve commits. |
| Open questions for Tadas | How is support proven in `witness/` (signed message, OREC tx, Respect vote)? Who merges on Codeberg? Is this tied to ORDAO later? |

## Verdict

**WATCH and offer a ZAO folder.** No tool to adopt yet, nothing paid. Good thing to send to Timo with a draft `orgs/zao/CONSTITUTION.md` attached, so the talk starts from something concrete. Wait for Tadas's answer on how `witness/` proves approval before ZAO commits to rule 4.

## Sources

- https://codeberg.org/sim31/legit (CONSTITUTION.md, meta/q-and-a.md, orgs/eden-fractal/CONSTITUTION.md, commit history, read 5 Nov 2026) [FULL]
- https://github.com/sim31 (Tadas; ordao, frapps, orfrapps, fractalgram) [FULL]
- Docs 056 (ORDAO), 1772 (Eden Fractal lineage) in this library

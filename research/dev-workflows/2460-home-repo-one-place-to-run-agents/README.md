---
topic: dev-workflows
type: research
status: research-complete
last-validated: 2026-11-11
related-docs: 971, 946, 843
original-query: "Research" + x.com/mattpocockuk/status/2120260969750540327 (Zaal, 11 Nov 2026)
tier: STANDARD
---

# 2460 - The Home Repo: one place to run agents across many repos

> **One line:** Matt Pocock keeps one repo, the "home", that holds his skills, rules and notes, runs every agent from there, and lists his other repos in `AGENTS.md` with where to clone them. We already have two thirds of this: the private dotfiles brain (doc 971) and the 103-repo index the digest skill uses. The missing third is one folder to start every agent in, with a pointer list. It is a text file, costs nothing, and can be tried in an hour.

Read on 11 Nov 2026 from the post, the two repos it names and our own docs. Source numbers like [S2] point to the list at the end. Nothing was built.

## What the post says

Posted 10 Nov 2026, 21:03 UTC. About 114,000 views and 2,100 likes when read. [S1]

1. One repo is the home. Skills, steering files (the rules an agent reads first) and a wiki live there.
2. The agent is always started inside the home repo.
3. `AGENTS.md` in the home repo has plain pointers to the other repos, for example: "For skills, clone mattpocock/skills to ~/repos/skills."
4. He names three gains: rules and tools in one place, one spot to run every agent, and changes that sweep over many repos in one go.

The post has one image that could not be read here, and no thread under it by the author.

The two repos he points to:

| Repo | What it is | Size | Licence |
|---|---|---|---|
| mattpocock/skills | His own agent skills, published from his `.agents` folder. Folders: engineering, productivity, misc, in-progress, deprecated | about 321,000 stars | MIT [S2] |
| mattpocock/sandcastle | A TypeScript library that runs coding agents in sandboxes on separate branches and merges their commits back | about 9,000 stars | MIT [S3] |

## What we already have

| Piece of the idea | Ours | Gap |
|---|---|---|
| Skills and rules in one place | `zaal-dotfiles` (private), linked into `~/.claude` on each machine (doc 971) [S4] | Covers Zaal's machines. IMan's PC has its own separate copy |
| A list of every repo | The 103-repo index the digest skill reads to route links | It is used to route links, not as the place agents start |
| One spot to run agents | None. Each agent starts inside one repo and sees only that repo's `CLAUDE.md` | This is the missing part |
| Changes across many repos | Done by hand, repo by repo | Follows from the missing part |

On IMan's PC the work folder already acts like a home by accident: about 40 project folders side by side, with the rules and memory kept above them. It is not a repo, so nothing in it is shared or versioned.

## How it differs from the dotfiles brain

They solve different things and work together.

- **Dotfiles brain (doc 971):** makes every machine start with the same skills, rules and memory. It is about the machine.
- **Home repo:** makes every session start in the same folder, one level above the code, with a map of where everything is. It is about the session.

An agent in a home repo still uses the brain. The home repo adds the map and the cross-repo reach.

## What a ZAO home repo would hold

1. `AGENTS.md`: ten to twenty lines, one per active repo. "For research, clone ZAODEVZ/ZAOresearch to ~/repos/ZAOresearch." Only repos in active use, not all 103.
2. The rules that apply everywhere: no private keys, research goes in ZAOresearch, one research PR at a time, plain hyphens, brand spellings.
3. Links to the two things that already exist, the dotfiles brain and the repo index, not copies of them.

It must stay private if it carries anything from memory, the same rule as the dotfiles repo. A version with only the pointer list and the public rules could be public and would let a new contributor set up in one step.

## Risks

- **Two sources of rules.** If the home repo repeats what each repo's `CLAUDE.md` says, the two drift. Keep repo-specific rules in the repo and only shared rules in the home.
- **Wider reach.** An agent started above every repo can change every repo. Today a session is fenced to one. Sweeping changes should go out as one PR per repo, never direct pushes.
- **Cloned code is not ours to trust blindly.** Skills pulled from someone else's repo run with our access. Read a skill before using it.
- **Sandcastle is a separate decision.** It runs agents in sandboxes on Linux, macOS, Docker or cloud providers. Its native mode needs WSL2 on Windows. It is not needed to try the home repo.

## Recommendation

Try it small: add an `AGENTS.md` pointer list for the six or so repos in daily use to the existing dotfiles repo, and start sessions there for a week. If it helps, split it out. Do not make a new repo for it yet. Look through mattpocock/skills for skills worth copying as a separate, later step.

## Open questions

1. Is the home the dotfiles repo with a pointer list added, or a new repo?
2. Which repos go on the first list?
3. One home for the team, or one per person with a shared pointer list?

## Sources

- [S1] Matt Pocock on X, 10 Nov 2026: https://x.com/mattpocockuk/status/2120260969750540327
- [S2] mattpocock/skills, read 11 Nov 2026: https://github.com/mattpocock/skills
- [S3] mattpocock/sandcastle README, read 11 Nov 2026: https://github.com/mattpocock/sandcastle
- [S4] Doc 971, Portable Claude Brain: ../971-portable-claude-brain-multi-machine/

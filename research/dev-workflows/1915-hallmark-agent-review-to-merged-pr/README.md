---
topic: dev-workflows
type: research
status: research-complete
last-validated: 2026-10-19
superseded-by:
related-docs: "1901"
original-query: "Zaal ask: the r/claudeskills post 'My coding agent writes code faster than I can'"
tier: STANDARD
---
# 1915 - Hallmark: from agent code to a merged PR

From IMan, Mon 19 Oct 2026. Zaal sent the r/claudeskills post. Sources: the post and comments (read 19 Oct), hallmark.colombo.dev, github.com/tiagocolombo/hallmark.

## What it is

- A local "software factory" for Claude Code, by tiagocolombo. Open source (MIT), written in Rust.
- Very new: repo created 9 Oct 2026, 3 stars, last push 18 Oct.
- Each task gets its own branch and worktree. Your checks run, then a separate reviewer agent (fresh context, tests first) reviews the commit, and a fixer agent works through what the review finds until it is approved.
- Then it opens the PR, watches CI and conflicts, and merges through a queue in order.
- A person is pulled in only for real decisions. Everything it does is written down.
- Only works with Claude Code for now.

## Others from the comments

- openthink.dev/stamp: a headless review system; a git pre-receive hook refuses a push without a review. MIT.
- github.com/tap222/assay-evals: regression checks on agent behaviour, not just tests.

## For The ZAO

- The problem it solves is ours: Zaal wants PRs pushed and checked, ready to use, not waiting on him.
- MixZ already has CI on every PR (PR 51), so Hallmark's review and merge queue would sit on top.

## Verdict

WATCH, test on one MixZ branch. Too new to trust with main.

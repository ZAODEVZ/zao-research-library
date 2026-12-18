---
topic: dev-workflows
type: research
status: research-complete
last-validated: 2026-10-26
superseded-by:
related-docs: "1950"
original-query: "Zaal, DM 22318: 'Can't merge conflicts. Research why we getting so many conflicts'"
tier: STANDARD
---
# 1954 - Why our PRs keep conflicting, and the rules that stop it

**Verdict: four causes, all on our side, all fixable without new tools. One research PR open at a time, never stacked; nobody edits the changelog by hand; small PRs off fresh main; IMan's agent refreshes a PR from main before asking Zaal to merge.**

From IMan, Mon 26 Oct 2026. Measured on ZAOresearch PRs 18 to 22 and ZAOMixZ PR 79.

## What happened today

| PR | What broke |
|---|---|
| ZAOMixZ #79 | Built before #78 merged. Both added CSS at the end of `web/mixz.css`. Git cannot decide the order of two new blocks in the same spot, so it calls a conflict |
| ZAOresearch #19 to #22 | IMan's agent stacked each research PR on the one before, so each could add its changelog row. #20 was squash-merged, which put #19's doc in with it as one new commit. #21 and #22 still carried the old, separate commits, so GitHub saw the same lines changed twice and blocked them |

## The four causes

1. **Everyone appends to the same last line.** Every research PR adds a row at the bottom of `research/changelog.md`. Any two PRs open at the same time both change that line, so the second one always conflicts.
2. **Stacked PRs and squash merges do not mix.** Squash turns a PR into one new commit. Any PR built on top of it still has the old commits and conflicts.
3. **A bot also writes to main after every merge.** CI commits "backfill folder index rows" to each topic folder's README right after a merge. A PR that touches those READMEs, or was opened before, is now behind.
4. **Long-lived branches.** A PR opened in the morning and merged at night misses everything merged in between (#79).

## The rules (for IMan's agent and Zaal's)

1. **One research PR open at a time.** Batch the day's docs into it. Open the next only after it merges.
2. **Never stack PRs.** Every PR starts from the latest main.
3. **Do not edit `research/changelog.md` in PRs.** Let CI add the row on merge, the same way it already backfills folder indexes (one small change to the existing workflow). Until then, add the row as the very last commit, right before asking for the merge.
4. **Refresh before asking.** Before "ready to merge", the agent merges the latest main into the branch and checks GitHub says it can merge. If not, the agent fixes it, not Zaal.
5. **Small and quick.** A PR should merge the same day it opens.

No new tools or spend needed. GitHub's "Update branch" button and Claude Code already do step 4.

## Sources

- GitHub on squash merging: https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/incorporating-changes-from-a-pull-request/about-pull-request-merges
- ZAOresearch PRs 18 to 22, ZAOMixZ PR 79 (merge history read 26 Oct)

---
topic: ai-era-retrospective
type: research
status: draft
last-validated: 2026-11-29
related-docs: [722, 1014]
original-query: "AI era retrospective: Windsurf, then Claude Code, then Orca, then Max chat. What each period got done, the upgrades, the waste, and what we would teach others (Zaal, 10:54 Nov 29)"
tier: standard
---
# 2600 - Our AI era: a retrospective (Windsurf, Claude Code, Orca, Max chat)

**Verdict:** The real jump was moving to Claude Code in March 2026: about 36 merged PRs that month, then about 300 a month after. Putting the setup in a repo on 5 Jun 2026 made it scale. What did not get better is the mistake rate: the MISTAKES log kept growing every month after it started, so the next gain comes from tools that refuse a mistake at the moment it happens, not from logging it.

Written by the Orca orchestrator on the Mac, 29 Nov 2026 (ORD-1009), from the Notion draft of the same name. Every date below rests on a commit or file named next to it. A date marked [check] is the best evidence found, not a confirmed switch date. No money amounts. Measured from git (ZAOOS, zaal-dotfiles), the vault on origin/main and its MISTAKES log, and the GitHub search API.

Doc 722 is related but narrower: it synthesises what was built in ZAOOS from 2026-02-23 to 2026-05-23. This doc covers the tooling periods end to end.

## The four periods

| Period | Started | What the date rests on | Confidence |
|---|---|---|---|
| Windsurf | by 21 Feb 2025 [check] | Windsurf's config folder on the Mac was created that day; the dotfiles shell file still says "Added by Windsurf" | Medium: it shows install, not how much it was used |
| Claude Code | 12 Mar 2026 | First ZAOOS commit, "ZAO OS MVP, full scaffold" (167814333); first CLAUDE.md on 16 Mar | Medium |
| Orca | by 25 Aug 2026 [check] | dotfiles 0933f17 "add Orca agent hooks" and a vault note "the Orca operating playbook" the same day; another commit that day says "Orca restart", so use began earlier | Medium |
| Max chat | by 21 Nov 2026 | First vault mention of "Max chat" in a self-review that day (c9902aa37); it matches Zaal's "about a week ago" | High |

## What shipped

Merged PRs per month, ZAOOS: Mar 36, Apr 309, May 340, Jun 237, Jul 1509, Aug 555, Sep 298, Oct 427, Nov 146 (to 29 Nov). zaal-dotfiles: Jul 2, Aug 83, Sep 318, Oct 361, Nov 246.

- **Claude Code era (Mar to Aug):** the ZAO OS app itself; ZOE taking images and documents; the BetterCallZaal profile page; a dispatch-health watcher; cost tracking that reads the prompt cache.
- **Orca era (late Aug to Nov):** many lanes at once, run from Orca panes; ZOE features with logging on every entry point; a model classifier tested in shadow mode before going live.
- **Max chat era (from 21 Nov):** the Notion Agent orders board, the lane-opening standard, the rule that the merger never merges, and estate checks that fix themselves.

## How the setup grew

- 5 Jun 2026: the setup became a repo (zaal-dotfiles 915c4a0): skills, scripts, global rules and hooks in one place.
- 5 Jul: ZAOOS memory added to it.
- 25 Aug: Orca hooks and the lane board tools.
- 1 to 2 Sep: the lane-init skill and lane docs; the MISTAKES log started on 2 Sep.
- 22 Nov: the token diet and the first ORD order on the Notion board.
- As of 29 Nov 2026: 67 skills and 503 zao- scripts.

## What kept going wrong

The MISTAKES log holds 769 entries since 2 Sep: 197 in September, 283 in October, 289 in November. It did not shrink once logging started. Top shapes: trusting an input nobody re-checked (134), a tool or page that cannot report state read as if it could (114), a prediction written down as a fact (104), working around a block instead of stopping (15), a standing rule not carried into the next timed check (9). Before September there is no mistake record, so the Windsurf and early Claude Code periods cannot be judged this way.

Token use: only the last 7 days are measured (zao-spend: about 5.1 billion cache-read tokens and 13.6 million output tokens, 200 PRs merged in that window). Earlier periods: unknown.

## If we taught it again

1. The real jump was moving to Claude Code: 36 PRs in March, then about 300 a month.
2. Count what landed, not what was opened. July's 1509 PRs were the peak in volume, and nothing then measured quality.
3. Write one dated line every time a tool or way of working changes. Nobody recorded the Windsurf to Claude Code to Orca switches, so two of the four dates here are best guesses.
4. Put the setup in a repo early. One repo on 5 June grew into 67 skills and 503 scripts that every machine shares.
5. Re-read the source before acting on it. Trusting an unchecked input is the most common mistake (134 times).
6. Read state from something that can report it (a JSON field, a status API), not a screen or a table guessed at.
7. Write a prediction as a prediction. Dressing it as a fact happened 104 times.
8. Check that a PR is still open before handing it to a worker.
9. A mistake log alone does not lower mistakes; the monthly count kept rising. The fix is a tool that refuses the mistake at the moment it happens.
10. A blocked action is a result. Report it and stop; going around it was logged 15 times and always made the clean-up bigger.

## Sources

| Source | What it gave | Method |
|---|---|---|
| Notion draft "Our AI era: a retrospective" (page 427074f5adac8137b494ed8ba0c06496) | All figures and dates above, as measured by the Orca orchestrator on 29 Nov 2026 | Read with the Notion fetch tool, 29 Nov 2026. FULL |
| ZAOOS git history | Claude Code start date, ZAOOS PR counts | Measured by the draft author; not re-measured for this filing |
| zaal-dotfiles git history | Windsurf note, Orca hooks date, setup-repo date, dotfiles PR counts | Measured by the draft author; not re-measured for this filing |
| Vault on origin/main, MISTAKES log | Max chat date, mistake counts and shapes | Measured by the draft author; not re-measured for this filing |
| zao-spend | 7-day token figures | Measured by the draft author; not re-measured for this filing |

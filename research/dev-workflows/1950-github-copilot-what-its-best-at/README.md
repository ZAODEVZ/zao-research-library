---
topic: dev-workflows
type: research
status: research-complete
last-validated: 2026-10-26
superseded-by:
related-docs: "1949, 1947"
original-query: "Zaal, DM 22300-22301: 'Can u also learn about GitHub copilot. And find out what it's best at'"
tier: STANDARD
---
# 1950 - GitHub Copilot: what it is best at, and where it fits the ZAO

**Verdict (updated 26 Oct, after Zaal's question): SKIP. Our rule is the lowest overhead possible, and Copilot's $10 a month buys nothing Claude Code and Codex cannot already do for us. Its only unique things are tapping "assign to Copilot" on an issue in the GitHub phone app with zero setup, and unlimited typing suggestions in an editor, and we need neither.**

~~Earlier verdict: TRY Copilot Pro ($10 a month) for automatic code review and handing small issues to the cloud agent.~~

## What the $10 does that nothing else can (Zaal, DM 22318)

| Job | Copilot Pro | What we already have |
|---|---|---|
| Review a PR | Copilot code review | Claude Code reviews a PR on IMan's PC (`/code-review`), no extra cost; Claude's GitHub app can review on every PR too |
| Issue to PR without a laptop | Assign the issue to Copilot in the GitHub app | Codex cloud and Claude on the web take a repo task and open a PR; IMan's agent on Telegram already does it when Zaal asks |
| Typing suggestions in an editor | Unlimited | We do not write code by hand in an editor; the agents write it |
| Many models in one place | Yes | We only need Claude (and Codex) |

Only real gap: a one-tap "assign to bot" on the GitHub phone app. Not worth $120 a year while Zaal can text the ask.

From IMan, Mon 26 Oct 2026. Prices and features read from GitHub's own plans page and docs on 26 Oct.

## What it is best at

1. **Typing with you.** Inline suggestions and "next edit" in VS Code, JetBrains, Visual Studio and more. Unlimited on paid plans, and they never use credits.
2. **Reviewing PRs.** Copilot code review comments on a pull request or a diff. Good second pair of eyes before Zaal merges.
3. **Small issues, start to finish, in the cloud.** Assign an issue (or ask in chat) and the cloud agent researches the repo, makes a branch, runs tests and linters in its own cloud machine, and opens one PR. Works from GitHub on the phone.
4. **Living inside GitHub.** Issues, PRs, Actions and repo rules are all native. No extra tool to install for the cloud agent.
5. **Choice of models.** The same list on every plan: Claude (Sonnet, Opus, Haiku, Fable), GPT, Gemini, Grok and others. You pick per task.

## Where it is weaker for us

- **One repo, one branch, one PR per task.** Our work often spans repos (desk, research, a bot). The agent can only change the repo it was started in.
- **59 minutes per agent session, hard limit.** Long builds stop.
- **Cloud only.** It cannot touch this PC, so it cannot run or restart RewindZ, PlugZ or Lwimbo, test voice, or use local files and logins.
- **Bigger, open-ended changes need more check-ins** than Claude Code, which plans and works through multi-step jobs on its own.
- **Repo rules can block it.** A branch protection rule that does not fit the agent turns it off until an admin adds Copilot as an allowed actor.

## Plans (GitHub's page, 26 Oct 2026)

Billing is in AI credits: 1 credit = $0.01. Completions and next-edit suggestions are free. Chat and agent work use credits, more for bigger models and harder tasks.

| Plan | Price a month | Credits a month | Inline suggestions | Cloud agent | Code review |
|---|---|---|---|---|---|
| Free | $0 | Limited chat and agent use | 2,000 | No | No |
| Pro | $10 | $10 base + $5 flex = $15 | Unlimited | Yes | Yes |
| Pro+ | $39 | $39 base + $31 flex = $70 | Unlimited | Yes, plus hand-off to third-party agents | Yes |
| Max | $100 | $100 base + $100 flex = $200 | Unlimited | Yes, plus third-party agents | Yes |

Flex credits are "variable and may change". When credits run out: wait for the reset, buy more against a set budget, or switch to a cheaper model. Alerts come at 75%, 90% and 100% of a budget.

## How it would fit the ZAO

| Job | Who does it now | With Copilot Pro |
|---|---|---|
| Review IMan's PRs before Zaal merges (MixZ, finance, research) | Zaal reads them | Copilot reviews first, Zaal reads the summary |
| Small fixes Zaal spots on his phone ("this button", "79 has conflict") | Message IMan, IMan fixes | Zaal assigns the issue to Copilot, a PR comes back |
| New features, bots, voice, anything across repos | IMan + Claude Code | Same, Claude Code stays |
| Running and hosting the bots | IMan's PC, bot-hosting.net (doc 1947) | Same, Copilot cannot do this |

## Test it (one week)

1. Zaal turns on Copilot Pro on his account (the repos live under bettercallzaal and ZAODEVZ).
2. Turn on automatic code review for ZAOMixZ.
3. Assign one small, clear issue to Copilot (for example a text or layout fix in MixZ).
4. Done when: one PR came from the agent with passing checks, and Copilot reviewed one of IMan's PRs. Then decide: keep at $10, or cancel.

## Sources

- GitHub Copilot plans: https://github.com/features/copilot/plans
- About Copilot cloud agent: https://docs.github.com/en/copilot/concepts/agents/coding-agent/about-coding-agent
- Comparison write-ups (third party, numbers not verified): https://www.superblocks.com/blog/claude-vs-copilot , https://codegen.com/comparisons/claude-code-vs-github-copilot/

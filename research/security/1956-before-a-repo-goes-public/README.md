---
topic: security
type: research
status: research-complete
last-validated: 2026-10-27
superseded-by:
related-docs: "494, 926, 1954"
original-query: "Zaal, DM 22387: 'Research' + Reddit r/github post: On GitHub, what shouldn't you forget before releasing a project to the public?"
tier: STANDARD
---
# 1956 - Before a repo goes public: the ZAO checklist

**Verdict: USE. Who: IMan (with his agent), then any ZAO builder. Done when every public ZAODEVZ repo has passed the six checks below once, and the checklist runs before any repo flips from private to public.**

From IMan, Tue 27 Oct 2026.

## What Zaal sent

A Reddit thread in r/github: a learner asks what to check before making a project public. The answers, ranked by how often they came up:

1. **Secrets in the history.** Keys, `.env` files and passwords in any old commit, not only the latest one. Bots scrape new public repos within minutes, and a leaked cloud key can run up a big bill.
2. **Your email in commits.** Every commit carries an email. Use GitHub's private noreply address. Squashing does not remove old emails; rewriting history (git filter-repo) does.
3. **A LICENSE file.** Without one, nobody may legally reuse the code.
4. **Machine leftovers.** Local paths, usernames, debug files.
5. **GitHub Actions minutes.** Tests on every commit can eat the free minutes; keep workflows tight.
6. **Nice to have.** README, CONTRIBUTING, issue and PR templates, turn off issues or PRs if nobody will answer them.

## Why it matters to the ZAO

We have been bitten already: a Gemini key committed to a public repo had to be killed and replaced, and a planning branch stayed public longer than intended. Deleting the file later does not help; the key stays in the history and must be treated as burned.

## The ZAO checklist (run before going public, and once on every public repo now)

| # | Check | How | Free? |
|---|---|---|---|
| 1 | No secrets anywhere in history | `gitleaks git` on the full clone (MIT, one binary). Any hit: revoke the key first, then clean history | Yes |
| 2 | GitHub secret scanning and push protection on | Repo or org Settings, Code security. Push protection blocks a commit that carries a known key type | Yes for public repos |
| 3 | No personal emails in commits | `git log --format='%ae' \| sort -u`. Set `user.email` to the GitHub noreply address in each repo's local config | Yes |
| 4 | `.env`, session and token files ignored | `.gitignore` covers `.env*`, `session*`, `*.key`; check with `git ls-files` | Yes |
| 5 | LICENSE, README with what it is and who to contact | MIT unless Zaal picks another | Yes |
| 6 | Actions limited | Run tests on PRs to main only; add `concurrency` so old runs cancel | Yes |

If a secret is found: revoke it at the provider first (that is the real fix), then rewrite history with `git filter-repo`, force-push, and tell everyone with a clone to re-clone. Making the repo private again does not un-leak it.

## What we skip from the thread

- "Prismor" (a secret redaction tool one comment plugs): gitleaks plus GitHub push protection already cover it for free.
- Kinhin (self-hosted macOS runners): we do not run macOS builds.
- "Remake the repo clean at the end": fine for small repos, but losing history hurts the bigger ZAO apps. Scan instead.

## Next step for IMan

Run checks 1 to 4 on the public ZAODEVZ repos in one pass, list any hits privately to Zaal (never paste a key into a chat or issue), then keep this doc as the pre-public gate.

## Sources

- Reddit thread: https://www.reddit.com/r/github/comments/1xgeusr/on_github_what_shouldnt_you_forget_before/
- GitHub, push protection: https://docs.github.com/en/code-security/secret-scanning/introduction/about-push-protection
- GitHub, commit email privacy: https://docs.github.com/en/account-and-profile/setting-up-and-managing-your-personal-account-on-github/managing-email-preferences/setting-your-commit-email-address
- gitleaks: https://github.com/gitleaks/gitleaks
- git filter-repo: https://github.com/newren/git-filter-repo

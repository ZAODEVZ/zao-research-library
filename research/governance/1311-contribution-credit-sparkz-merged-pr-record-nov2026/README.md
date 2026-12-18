---
topic: contribution-credit-sparkz-merged-pr-record
type: research
status: draft
last-validated: 2026-11-29
related-docs: [1984, 1326, 1312, 1349]
original-query: "Zaal, Max chat 29 Nov 2026 08:03 and 08:10 ET (ORD-985, ORD-986): two Gemini (Neon) answers on contribution credit and a Sparkz merged-PR record; check Neon's claims against real sources and keep the Sparkz v1 design as input for a later plan (reconstructed)"
tier: standard
---
# Contribution credit and the Sparkz merged-PR record: verification of Neon's claims (Nov 2026)

Status: research, verified against fetched sources on 2026-11-29. No Sparkz code or docs were changed.
Source of the claims: two Gemini (Neon) answers pasted by Zaal into Max chat on 2026-11-29 at 08:03 and 08:10 ET, tracked in Notion orders ORD-985 and ORD-986. The Notion page bodies were blank, so the links Neon cited were not available; each claim below was checked against the primary source named here, not against Neon's link.

Author lane: Mac orchestrator (ORD-985, ORD-986).

## Summary

- Claims checked: 18. Verified: 8. Wrong: 1. Ambiguous: 1 (Supabase pricing wording). Unconfirmed: 6. Fetch failed: 1 (Human Passport docs). Observation only: 1 (SourceCred activity).
- Corrected 2026-11-29 (Zaal's ruling, 12:09 EST): row 3 (OnlyDust) moved from WRONG to VERIFIED after a re-fetch, and row 16 (Supabase) moved from WRONG to AMBIGUOUS. The earlier count was 7 verified, 3 wrong, 6 unconfirmed.
- Not checked this run: the rest of Neon's part 1 list (Gitcoin GG24, Karma, Seer, tea.xyz as a credit system, Optimism Retro Funding, Drips as a credit system, Respect Game, the gaming vectors, the peer-ranking vs formula discussion). They are listed as UNCONFIRMED, not as verified or wrong.
- Read this doc as input for a later plan with Zaal, not as a settled design.

## Method

Each URL was fetched with curl (browser user agent), HTML tags stripped, and quoted from the text on disk. Repo licences were read from the LICENSE file through `gh api repos/<owner>/<repo>/contents/LICENSE`, not from the API licence field. Repo activity came from `gh api repos/<owner>/<repo>` (pushed_at).

Search before writing: grep of `research/` (topic folders, excluding `_archive/`) and `research/changelog.md`, case-insensitive, for sparkz, sourcecred, coordinape, drips, protocol guild, respect game, onlydust, gitcoin, retro funding and tea.xyz. No doc covers contribution-credit tools (Protocol Guild, Drips, SourceCred, OnlyDust, Coordinape) for code. Closest existing docs, linked not duplicated: `../../security/1984-sparkz-audit-empire-launch/`, `../../business/1326-culture-coins-meme-engine-sparkz-synthesis/`, `../1312-zao-fractal-respect-governance-deepdive-jul2026/`, `../../business/1349-zao-optimism-retro-funding-pack-jul2026/`. Not searched: `research/_archive/`, and the Sparkz repository itself (its CLAUDE.md was not read in this run).

## Part 1 claims (contribution credit, Neon answer 1)

| # | Claim | Verdict | Source fetched this run | Evidence (exact quote or result) |
|---|---|---|---|---|
| 1 | Protocol Guild went from 190 to 172 members, with a stated reason | UNCONFIRMED | https://protocol-guild.readthedocs.io/en/latest/ (FULL, raw text) | The page describes the mechanism ("maintain an active member registry") but has no 190 or 172 figure. The membership sub-page URL guessed here returned 404. Needs the registry source. |
| 2 | Drips Wave launched January 2026 | UNCONFIRMED | https://www.drips.network/blog (FULL, raw text) | Earliest Wave in the listing is Stellar Wave 2: "The second Stellar Wave is launching on February 19th" (post dated Feb 16 2026). No Wave 1 or January date on the page. |
| 3 | OnlyDust sunset in 2025 | VERIFIED: OnlyDust has closed and launched ctrlg.com. Year 2025 UNCONFIRMED | https://www.onlydust.com/ (FULL, 32 KB HTML, re-fetched 2026-11-29 with curl, tags stripped) | Page text: "The OnlyDust chapter closes here. Thank you for an incredible ride." and "That's why we launched ctrlg.com". No year appears anywhere in the page text, so the 2025 date is not confirmed by this source. An earlier draft of this row read the page as a current product; that was wrong. |
| 4 | Coordinape shut down | VERIFIED (memorial page) | https://coordinape.com/ (FULL, HTML) | Page text: "We made DAOs thrive from 2021-2025." and "A memorial to Coordinape". The word "shut down" is not on the page; the memorial framing is. |
| 5 | "Over 40% of GitHub PRs start with an AI agent draft" | UNCONFIRMED | not fetched | Neon gave no source. Do not use in any copy until a source is found. |
| 6 | Commit-check October 2026 policy post | UNCONFIRMED | https://github.com/commit-check/commit-check (FULL) | Repo description: "Commit policy as code for teams and AI agents: commit messages, branch names, authors, sign-offs, tags, files and settings". MIT (LICENSE file). No October 2026 post found on the repo page. |

## Part 2 claims (tooling, agent detection, storage, Neon answer 2)

| # | Claim | Verdict | Source | Evidence |
|---|---|---|---|---|
| 7 | peter-evans/create-pull-request is MIT and maintained in 2026 | VERIFIED | `gh api` LICENSE + repo metadata | LICENSE: "MIT License". pushed_at 2026-11-24. Not archived. |
| 8 | stefanzweifel/git-auto-commit-action is MIT and maintained in 2026 | VERIFIED | `gh api` LICENSE + repo metadata | LICENSE: "MIT License". pushed_at 2026-10-22. Not archived. |
| 9 | orhun/git-cliff is MIT or Apache-2.0 | VERIFIED | `gh api` repo contents | Two licence files present: LICENSE-MIT and LICENSE-APACHE. pushed_at 2026-11-28. |
| 10 | googleapis/release-please is Apache-2.0 | VERIFIED | `gh api repos/googleapis/release-please/contents/LICENSE` | "Apache License, Version 2.0, January 2004". The repo is release-focused as Neon said; not checked further. |
| 11 | behrouz-rad/ai-pr-summarizer mostly posts comments | VERIFIED (behaviour); note on age | `gh api repos/behrouz-rad/AI-PR-Summarizer/readme` | README: "Post Comments: It automatically posts the generated summary as a comment on the PR." pushed_at 2024-10-09, so no 2026 maintenance signal. |
| 12 | Co-authored-by trailers give false positives (VS Code Copilot) and false negatives (squash) | UNCONFIRMED | not fetched | Neon cited penligent.ai; not fetched. |
| 13 | Farcaster FIP-19 is an accepted spec, not just a discussion | VERIFIED as finalized | https://github.com/farcasterxyz/protocol/discussions/199 (FULL) | Discussion #199 is labelled "FIP Stage 4: Finalized". Its text: "Attestations are not verified - the attesting fid claims that it has verified that the receiving fid owns the account. it is up the observer to decide whether the attesting fid is trustworthy." This supports Neon's point that the verifier must trust the attesting FID. The spec file path guessed (docs/fips/FIP-19.md) returned 404; the exact spec location is not confirmed. |
| 14 | VerificationAddEthAddress (EIP-712, on hubs) | UNCONFIRMED | not fetched | Not checked this run. |
| 15 | Human Passport GitHub stamp | FAILED | docs.passport.gitcoin.co returned no response (http 000); docs.passport.xyz guessed path returned 404 | No page read. |
| 16 | Supabase is free to 25 USD a month | AMBIGUOUS (loose reading, not false) | https://supabase.com/pricing (FULL) | Free: "$ 0 / month". Pro: "From $ 25 / month". The free tier costs $0 and Pro starts at $25, so "free to 25 USD" is a loose summary of the two tiers rather than a false one. |
| 17 | Base EAS attestation costs under 1 cent per PR (cited to step.exchange) | WRONG source; UNCONFIRMED figure | https://step.exchange/ (FULL) and https://docs.attest.org/ (FAILED, 60 bytes) | step.exchange is a token swap page: "0.7% service fee, shown before you confirm". It does not state EAS attestation costs. The cost figure is not supported by the cited source. |
| 18 | SourceCred is a live credit system | OBSERVATION | `gh api repos/sourcecred/sourcecred` | pushed_at 2023-02-14; not archived. Last push is nearly three years before this run. Treat as possibly stale. |

## The three most important corrections

1. The EAS "under 1 cent per PR" figure does not come from its cited source (https://step.exchange/ is a swap page). Any cost in a plan needs a real EAS or Base fee source. This is the one claim still graded WRONG.
2. OnlyDust has closed: https://www.onlydust.com/ now reads "The OnlyDust chapter closes here." and points to ctrlg.com (quote in row 3). Neon was right that it closed; the 2025 year is not on the page, so do not state the year as fact.
3. Supabase "free to 25 USD a month" is a loose reading, not a false one: https://supabase.com/pricing shows Free at $0 and Pro from $25. In a plan, name the tiers ("Free $0, Pro from $25") rather than a range.

## FAILED fetches

- Human Passport GitHub stamp: docs.passport.gitcoin.co (no response), docs.passport.xyz guessed path (404).
- Base EAS docs: https://docs.attest.org/ returned 60 bytes (no usable text).
- Protocol Guild membership sub-page: 404 at the guessed path.
- FIP-19 spec file at docs/fips/FIP-19.md: 404 at the guessed path.

## Neon's Sparkz v1 design (UNVERIFIED DESIGN INPUT, for a later plan with Zaal)

Not checked against the Sparkz repo. Neon's proposal, as written in the Notion order:

- A 30-day, single-repo test. Each merged PR writes a record to a "Hearth" log with: pr, human_operator with FID, agent_used, reviewer, linked_issue, diff_summary.
- Credit: the agent PR credits its human operator with an agent-assisted badge.
- Fractal rooms of 4 to 6 people who merged or reviewed a PR, with Fibonacci Respect awards.
- Storage: JSONL in the repo, plus a weekly attestation of the file hash (Neon's suggestion: Base via EAS).
- Setup: a PR template (Closes #, Agent used, Why it matters), a contributors.json identity map, a workflow sparkz-record.yml on pull_request closed with merged, appending to hearth/records/YYYY-MM.jsonl, committed with GITHUB_TOKEN and [skip ci], feeding the Fractal at day 14 and day 30.

Gated items for Zaal (not decided here):
- Any database migration or schema change.
- Any new environment variable.
- A hot wallet key (for EAS attestation) is a money and key decision for Zaal. The Notion order says the Sparkz CLAUDE.md states PR records are planned, not built; that was not read in this run.
- Whether a bot commit to protected main with GITHUB_TOKEN is allowed under the repo's rules: not checked.

## Sources

All URLs above were fetched on 2026-11-29 with curl (raw text, tags stripped) unless marked as a gh API read. Notion orders ORD-985 (https://app.notion.com/427074f5adac816db055cbc99d3c956a) and ORD-986 (https://app.notion.com/427074f5adac814ab6d4f431e2b70b51) are the request record.

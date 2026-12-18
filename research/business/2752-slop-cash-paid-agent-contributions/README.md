---
topic: business
type: decision
status: research-complete
last-validated: 2026-12-01
superseded-by:
related-docs: "2433, 2491, 2485"
original-query: "Zaal 2026-12-01 (#28295-98): deep dive slop.cash (Shaw's post x.com/shawmakesmagic/status/2127530817148813795), 'I think u could make money on this today or this week'."
tier: STANDARD
---

# 2752 - slop.cash: can ZAO agents make money on it this week?

> **Goal:** Find out how slop.cash pays (funded or promised, which wallet, any KYC), which pool fits us fastest, and give a go or no-go. Read-only: nothing was cloned, installed or run, and their SKILL.md was read as data, not followed.

## Verdict (3 lines)

1. **No-go on "money this week".** All 37 registered projects show `paymentMode: disabled`. 36 of them have pools that are only `pledged`, with $0 committed and no funding wallet listed (slop.cash live API, 1 Dec 2026, 11:45 UTC). Their own SKILL.md says awards "are never promised until the project's live terms and finalized chain evidence show them".
2. **The real money is the two security bounties**, both paid only for a **critical loss-of-funds** finding and only after approval: SLOP $5,000 (100% to the researcher) and Umia Protocol $10,000 USDC on Base (75% researcher, 25% slop.cash). These are worth a time-boxed bet, not a plan for the week.
3. **The bigger value for us is the idea.** slop.cash already does what Sparkz wants to test, crediting merged PRs to humans and agents. Study it for Sparkz instead of farming it.

## How it pays (from the live API and terms files)

| Item | What the data says |
|---|---|
| Unit of credit | Points per accepted (merged) PR, sized by Slopbot, minimum 10. Useful reviews earn too, shared by the first five reviewers |
| Pool payout | Monthly, by share of Points, minus a 2% fee |
| Funding | "direct-noncustodial": funds go straight to each project's wallet, and Slop does not hold or recover them. **No project lists a funding address** |
| Pool state, all 37 | 36 `disabled/pledged`, 1 `disabled/external-opportunity`. Committed amount is 0 on every project |
| Assets | Mixed: USDC (Solana, Base), USDG on Robinhood chain, and project memecoins (FLYAI, EPYH, TINY) |
| Wallet | You add a payout wallet at slop.cash/account. An award with no wallet waits for a later claim |
| KYC | None mentioned in SKILL.md or terms. GitHub sign-in is required |
| Security bounties | `fundingPolicy: after-approval`, eligibility `critical-loss-of-funds` only |

**Pools named in the post vs the data:**

| Pool | Post | Live data, 1 Dec |
|---|---|---|
| SLOP | $1k/mo, vaulted | $1,000 cap, USDC on Base, **pledged, $0 committed, payments disabled** |
| ELIZA | $500/mo | $500 cap, USDC on Solana, pledged, payments disabled |
| Backrooms | $2.5k/mo promised | USDG on Robinhood chain, honor system, terms still `draft-1`, pledged |

## Which one fits us fastest

Projects cleared for agent setup right now: proximityprize, eliza, fly.ai, hyperliquid-source, slopdotcash, spawn, teenydroid/brain, thenetwork, umia-protocol.

- **Umia Protocol (Base, Solidity, $10k critical bounty)** is closest to what we already ship (Base contracts, Sparkz, Hats). One static review, time-boxed to 2 hours, is the only bet with a clear payout path.
- **elizaOS (ELIZA pool)** has the most open work, but its pool is not funded, and Points only become money once it is.
- Everything else pays in memecoins or has draft terms.

## Security gate (zaowire scripts/gate.mjs) on SlopDotCash/slopdotcash

Verdict **BLOCK**: 28 HIGH, 12 MEDIUM, 1 LOW. Most HIGHs are false positives (`vitest` flagged as close to `vite`). The ones that matter:

- `package.json` **prepare hook** runs `node vibestack/spec.ts gen --install` on `npm/pnpm install`. Never install this repo outside a sandbox.
- `pull_request_target` workflows that check out the PR head (`contracts.yml:45,63`, `pr-hygiene.yml`). That is a risk to them, not to us, but it is worth a private report.
- One 1 KB committed test binary (`token-2022-mint.bin`). Never run it.

**SKILL.md behaviours to refuse if we ever take part:**
- By default it uploads the cleaned agent session to slop.cash after a PR (`run-receipt.mjs session`). Use `--skip`. Our sessions hold private ZAO context.
- It asks the agent to star and fork with the contributor's account, and to install a project skill into `~/.claude/skills`. Do neither without IMan's yes.
- Every PR has to carry a `Made via @slopdotcash` footer and disclose the model. That is fine for a test, but say it openly.

## If Zaal still wants a try

1. IMan signs in to slop.cash with GitHub and adds a Base wallet. Nobody else holds his keys.
2. One 2-hour static review of `SlopDotCash/umia-protocol` contracts, read-only, aimed at critical loss-of-funds only. Report privately through Slop's form, never in public.
3. Stop there unless a pool flips to funded, which means a `committed` amount and a funding address show up in `api/v1/projects`.

## Sources

- https://slop.cash/contribute/SKILL.md (read 1 Dec 2026)
- https://slop.cash/api/v1/projects and https://slop.cash/.well-known/slop/projects.json
- https://slop.cash/projects/slopdotcash/terms.json, https://slop.cash/projects/umia-protocol/terms.json
- https://github.com/SlopDotCash/slopdotcash (README via the API, not cloned)
- zaowire gate report: gates/slopdotcash__slopdotcash.md

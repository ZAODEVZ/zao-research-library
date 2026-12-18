---
topic: sparkz-app-basics-and-outside-users
type: research
status: draft
last-validated: 2026-11-29
related-docs: [1225, 2515, 2538]
original-query: "Since sparkz is on app store let's deep dive how we can find users outside of the zao to come and try it. Did we integrate non farcaster logins? ... Deep dive basic not dapp needs but app needs sparkz needs, focus on that now asap. (Zaal, 14:19 and 14:24 Nov 29)"
tier: standard
---
# 2601 - Sparkz: the basics any normal app needs, and how to reach people outside The ZAO

**Verdict:** Sparkz is live on the App Store ("Sparkz App" 1.0, released 25 Nov 2026, 0 ratings). Of the seven basics Max chat found missing at f1126ff, four are now merged (first-run intro, help/FAQ, search, and sign-in without crypto: sparkz #462 merged 29 Nov 2026 at 2eeab43, after this doc was first written, with every provider off until its keys are set), one is built but not opened as a PR (usage analytics), and two are not started (push notifications, crash and error tracking). The order to finish them is: analytics, then sign-in with Sign in with Apple switched on first, then crash tracking, then push. Until analytics is on, nothing below can be measured.

Written by the Desktop coordinator, 29 Nov 2026 (ORD-1044). Plan only: every new sign-in, dependency or env var is a product and env change that needs Zaal's yes. No code PRs to sparkz from this doc. Measured from sparkz main at 1c16d76, the open sparkz PRs, the Agent orders rows ORD-1045 and ORD-1048, Apple's App Store Review Guidelines (fetched 29 Nov) and the iTunes lookup API.

Doc 1225 covers the Farcaster-first access gate. This doc covers what a person who has never heard of Farcaster needs.

## 1. App basics: status on main 1c16d76

| Basic | Status | Where |
|---|---|---|
| Privacy, terms, support pages | Has | `src/app/privacy`, `terms`, `support` |
| Account deletion, report and block | Has | `src/app/api/account`, `api/reports`, `api/blocks` |
| Share, universal links, profile, explore, waitlist | Has | Max chat audit 14:25 |
| First-run onboarding | MERGED | sparkz #463 (three screens, once per device) |
| Help / FAQ | MERGED | sparkz #464 (`/help`) |
| Search | MERGED | sparkz #464 (`/search`, server-side Hearth search) |
| Sign-in without crypto | MERGED, off until keys are set | sparkz #462, merged 29 Nov 2026 at 2eeab43 (it was open at 09956c12 when this doc was written); carries migration 0011 |
| Usage analytics | BUILT, no PR | branch `ws/usage-analytics` (c7c01663), waits for #462 because both touch package.json |
| Crash and error tracking | NOT STARTED | ORD-1045 item 4 |
| Push notifications | NOT STARTED | ORD-1045 item 5 |

The remaining work is four items, all already ordered on the Mac under ORD-1045 with Zaal's 14:25 yes. This doc does not reorder that build. It sets what each one needs and checks the Apple rule.

### Sign-in without crypto (sparkz #462)

- **Why a normal user needs it:** today the only ways in are Farcaster (SIWF, Quick Auth), a wallet (SIWE) and the App Review sign-in. Someone arriving from GitHub or the App Store has neither.
- **What #462 adds:** Sign in with Apple, Google, GitHub and a six-digit email code. All four land on the same session cookie, and one account can hold several sign-ins. Every provider ships off until its env vars are set.
- **Apple guideline 4.8 (Login Services):** an app that uses "a third-party or social login service" for the user's primary account must also offer an equivalent login that limits data to name and email, lets the user keep their email private, and does not collect interactions for advertising without consent. Sign in with Apple meets all three. Source: developer.apple.com/app-store/review/guidelines, section 4.8, fetched 29 Nov 2026.
- **What that means for Sparkz (our reading, not Apple's text):** we read Farcaster and wallet sign-in as third-party logins under 4.8 on the iOS app; Apple's guideline does not name them, and Google and GitHub would add two more. Turn on Sign in with Apple at the same time as, or before, Google or GitHub on iOS, so a review never sees them without it. The email code is Sparkz's own sign-in system, but Apple is the safe pick.
- **Effort:** merged 29 Nov 2026 at 2eeab43. Left: the keys per provider, and migration 0011 on the database if it has not run yet (not checked here).
- **Needs Zaal:** yes. Env vars per provider (Apple Services ID and key, Google client, GitHub OAuth app, an email sender).

### Usage analytics

- **Why:** without it no number in section 3 can be read.
- **Simplest on this stack:** Vercel Web Analytics, already built on `ws/usage-analytics`, off until `NEXT_PUBLIC_SPARKZ_ANALYTICS=1`, no personal data.
- **Effort:** small. #462 has merged, so the package.json overlap is gone; rebase on main and open the PR.
- **Needs Zaal:** yes. One new dependency and one env var.

### Crash and error tracking

- **Why:** a user who hits an error on iOS leaves without telling anyone. Today nobody would know.
- **Option A, no new dependency (first):** Next.js `instrumentation.ts` `onRequestError` for server errors, plus a `window.onerror` and `unhandledrejection` handler that posts to a small `/api/errors` route writing to a Neon table.
- **Option B, Sentry:** `@sentry/nextjs` plus `@sentry/capacitor` gives stack traces and native iOS crash reports. Two new dependencies and a DSN env var.
- **Effort:** small for A, medium for B.
- **Needs Zaal:** A needs a migration and his merge; B needs his yes for the dependencies, the account and the env var.

### Push notifications

- **Why:** the reason to come back ("your Hearth got a boost"). Without it, return visits depend on the person remembering.
- **Simplest on this stack:** `@capacitor/push-notifications` on iOS with an APNs auth key, a `push_tokens` table in Neon, and one server route that sends through APNs. Start with one notification only, for example a boost on your Hearth.
- **Effort:** medium. Native capability change, a new App Store build and review.
- **Needs Zaal:** yes. New dependency, an APNs key, env vars, and a new build submission.

## 2. Reaching people outside The ZAO (short)

Per the Sparkz CLAUDE.md, the first people are open-source builders, human or agent, who want credit for their PRs. Five places, one first action each:

1. **GitHub:** label 3 to 5 sparkz issues `good first issue`, and add repo topics so the repo shows in topic search.
2. **Farcaster dev channels outside The ZAO:** one cast in the builder channels showing a merged PR being credited, with the App Store link.
3. **Agent builder groups:** Sparkz has an MCP route (`src/app/mcp`). List it in one public MCP server directory with a two-line description.
4. **Open-source bounty boards:** post one Sparkz issue where contributors already look for credited work. Check the board's terms first; no money moves without Zaal.
5. **Hackathons or local meetups:** offer "ship a merged PR to Sparkz, get it credited" as a side track at one event.

**The hook:** Sparkz as its own first Hearth, with merged PRs credited through the Respect Game. Gaps before an outsider shows up:

- They must be able to sign in without Farcaster (#462 plus keys).
- The first-run intro and `/help` must explain credit and Respect in plain words, never as something you can buy. Checked on sparkz main 2eeab43: neither the intro (src/lib/onboarding.ts) nor `/help` (src/app/help/page.tsx) mentions credit or Respect yet. Their tests only guard that Respect is never offered for sale. So this gap is still open.
- The repo README must link the App Store page and say how a PR gets credited.
- Whether a "Sparkz" Hearth exists and is open to outsiders is UNVERIFIED here; opening a Hearth is still allowlist-only.

## 3. How to measure it: 3 numbers for the first 30 days

All three need analytics or the `accounts` table from #462.

1. **New accounts per week, by sign-in method** (from `account_identities`). Shows whether non-Farcaster sign-in brings anyone.
2. **New people who boost or open a Hearth within 7 days of first sign-in** (a count). Shows whether onboarding works.
3. **People who come back in week 2** (from analytics). Shows whether there is a reason to return before push exists.

App Store Connect installs are the number to compare these against.

## 4. Questions for Zaal (each with a guess)

1. Turn on Sign in with Apple and the email code first, and Google and GitHub after? Guess: yes.
2. Crash tracking: option A (no dependency, logs to Neon) first, Sentry later? Guess: yes.
3. First push notification: a boost on your Hearth? Guess: yes.
4. Make a public "Sparkz" Hearth for outside contributors? Guess: yes, once sign-in is live.
5. Which outside channel first? Guess: GitHub `good first issue` labels, since it needs no account or money.

## Sources

- sparkz main 1c16d76; PRs #462 (open at 09956c12 when written; merged 29 Nov 2026 at 2eeab43), #463 and #464 (merged), #466, #468, #469.
- Agent orders ORD-1044, ORD-1045 (Mac orchestrator Result), ORD-1048.
- Apple App Store Review Guidelines, section 4.8 Login Services, fetched 29 Nov 2026.
- iTunes lookup for bundle id com.trysparkz.app: "Sparkz App" 1.0, released 2026-11-25, 0 ratings, apps.apple.com/us/app/sparkz-app/id6833889320.

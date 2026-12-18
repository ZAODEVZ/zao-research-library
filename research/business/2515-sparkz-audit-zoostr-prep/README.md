---
topic: business
type: audit
status: in-progress
last-validated: 2026-11-16
superseded-by:
related-docs: "1098 (Sparkz), 2121 + 2513 (Zoostr), Sparkz CLAUDE.md"
original-query: Zaal DM 26512-26535, 16 Nov 2026 - fix this (Manage ZAO Festivals), clean up all the UI, can't find WW Africa, admin dashboard doesn't work, too many buttons, two claims, audit sparkz with all our rules, prep zoostr also
tier: STANDARD
---

# 2515 - Sparkz audit against our rules, plus Zoostr prep (pass 1)

From IMan, Mon 16 Nov 2026. Live site trysparkz.com and repo bettercallzaal/sparkz at main 3541393.

## The rules it was checked against

| # | Rule | Source |
|---|---|---|
| R1 | Back the album, not a coin: no raise / invest / price language; token optional and last | Sparkz CLAUDE.md, hat ladder (Zaal 3 Nov) |
| R2 | Never private keys: people sign with their own wallet | Zaal 4 Nov |
| R3 | 2 buttons max on a screen ("too many buttons") | Zaal |
| R4 | No em dashes in UI text | house rule |
| R5 | Mobile first: nothing under the status bar or the tab bar | Sparkz CLAUDE.md |
| R6 | Every visible thing works: no dead "soon" cards, no buttons into closed features | Zaal 16 Nov |
| R7 | Admin actions say when they fail | Zaal 16 Nov |
| R8 | PR-only, branch ws/<slug>, Zod on all API input, no secrets in the browser | Sparkz CLAUDE.md |

## Findings

| # | Where | Rule | Finding | Status |
|---|---|---|---|---|
| 1 | Every page, iPhone | R5 | Sticky header slid under the status bar on scroll | **Fixed, PR 393** |
| 2 | Hearth Integrations | R6 | Bounties read "POIDH - soon" though ZAOstock has live bounties | **Fixed, PR 393**: Bounties (poidh link) field, card reads live |
| 3 | /admin/pending | R7 | Approve / Reject hid the card even when the call failed, so it looked approved | **Fixed, PR 393**: error shown, card stays |
| 4 | /c/wavewarz-africa | R6 | Still "pending review", so it is out of Explore (why Zaal could not find it) | Approve after 393 merges |
| 5 | Hearth page action row | R3 | Share, Boost, Edit, plus Claim (admin, ownerless) and a separate Manage link in Integrations: up to 5 actions for the same person | **Next PR**: Share + Boost only; Edit / Claim / Manage fold into one owner menu |
| 6 | Hearth page Boost | R6 | The Boost button jumps to a box that says Boost is closed (private testing, waitlist) | **Next PR**: while closed, the button reads "Join waitlist" and the box shows one field |
| 7 | Footer | R6 | "Wallet connection: Portions (c) 2025 Reown, Inc." shows on every page | **Next PR**: move to the wallet modal / licenses page |
| 8 | Whole UI | R1 | No raise / invest / price wording found | Pass |
| 9 | Whole UI | R4 | No em dashes in UI text | Pass |
| 10 | "Two claims" | R3 | Not reproduced from code alone; needs Zaal's screenshot of where he sees two | Open |

## Zoostr prep (the social ZAO boostr)

Live Hearth copy still says "ZABAL x Boostr ... a token only if and when it makes sense". Zaal's 16 Nov design (DM 26493-26531):

- One boosted post a day, boosted through Empire Builder.
- Booster holders stake their booster to vote on which post it is.
- Everyone who likes or recasts it shares 50% of that day's Zoostr fees; ZAO members get a multiplier.
- The other 50% goes to the ZAO.
- Anyone can join; one payout per person per day, real accounts only, a cap per wallet.

New copy for the Hearth (to set on its Manage page):

- **One-line bio:** The social ZAO boostr. One post a day, picked by the crew, and everyone who lifts it gets paid.
- **About:** Every day Zoostr boosts one post. Booster holders vote on which one. Like or recast it, and you share half of that day's Zoostr fees; ZAO members earn a multiplier. The other half goes to The ZAO. One payout per person per day, real accounts only.
- **Where it is:** stage "building". Needs help with: the daily vote, engagement tracking, the payout run.

Build order once Zaal OKs: (1) the copy, (2) a daily "post of the day" card on the Hearth, (3) the vote from booster stakes via Empire Builder, (4) the payout run from the Empire Builder vault. The token launch (doc 2513) feeds the vault.

## Next pass

Logged-in screens (Me, admin dashboard, Manage) on a phone, then a second PR for findings 5 to 7.

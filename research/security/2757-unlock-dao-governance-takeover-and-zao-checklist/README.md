---
topic: security
type: decision
status: research-complete
last-validated: 2026-12-01
superseded-by:
related-docs: "2433, 2752"
original-query: "Zaal 2026-12-01 (ZAO DEVZ #2735-36): 'deep dive unlock and what happened here because this is something we gotta prep for too any kinda malicious hacks' (attached: Unlock DAO 'Final Governance Announcement, November 2026 Contributors Compensation')."
tier: STANDARD
---

# 2757 - The Unlock DAO takeover on Base, and what The ZAO does so it can't happen to us

> **Goal:** Explain what happened to Unlock Protocol's DAO on Base (Nov 19 to Dec 1, 2026), how the attack worked, and give a checklist for every ZAO contract and vote. Reported outcomes differ between sources; where they do, this doc says so.

## Verdict (3 lines)

1. **It was not a code bug. It was a governance proposal that lied about what it did.** It was titled an "AI & automation plan", but its on-chain calls handed ownership of the DAO's upgrade keys (three ProxyAdmin contracts: UP token, timelock, governor) to the proposer. Nobody decoded the calls in time. It passed on 29 Nov and could be executed from 1 Dec 02:27 UTC.
2. **Unlock had no emergency brake.** Its timelock had no cancel or guardian role, so once the vote passed nobody could stop it on-chain. The only defence left was users revoking their USDC approvals.
3. **The ZAO's biggest exposure is the same pattern on OREC:** an optimistic Respect vote with a friendly title and hidden calls, which goes through unless someone vetoes it in the 72-hour window. The fix is cheap: decode every proposal's calls into plain words, post them where people vote, and have someone watching the veto window.

## What happened (timeline, UTC)

| When | What |
|---|---|
| 19 Nov 2026 | A proposal on Unlock's Base governor, titled an "AI & automation plan" for the DAO |
| 19 to 29 Nov | Voting. Reports say a large block of votes came in about two minutes before the close (a "vote snipe") |
| 29 Nov | Passed, with about 12.8M UP for and 8.2M against (about 61% of votes cast) |
| 1 Dec, 02:27 | Executable after the timelock delay. One report says the proposer executed it at 02:28:37 and took the three ProxyAdmins. Other reports only say "executable". **Not confirmed by two independent sources or by Unlock's own channel at the time of writing** |

**The calls inside it:** three `transferOwnership` calls moving the ProxyAdmin contracts behind the UP token, the timelock and the governor to the proposer's address.

**Why that matters:** whoever owns a ProxyAdmin can swap the code behind the contract (an "upgrade"). Reports warn the new owner could upgrade Unlock's locks on Base and pull USDC from members who had approved recurring membership payments. Revoke.cash added it to its exploit list and told users to revoke approvals to Unlock contracts on Base.

**How the votes were won:** not established in what we read (bought, borrowed or delegated UP). The pattern is the known one: low turnout plus a late block of votes beats a community that wasn't watching.

> The attachment Zaal shared ("Final Governance Announcement, November 2026 Contributors Compensation") was not available to us. If it's Unlock's own statement, add its facts here and fix the "not confirmed" row.

## The attack path in one picture

```
friendly title + hidden admin calls  ->  low attention, late vote block  ->  passes
      -> timelock with no cancel role  ->  executes  ->  attacker owns the upgrade keys
      -> upgrades contracts  ->  reaches funds and user approvals
```

Each arrow is a place to stop it. The checklist below puts a stop at each one.

## ZAO checklist

### A. Respect and the fractal (OREC on Optimism): highest priority

OREC runs optimistic execution: a 72-hour vote, then a 72-hour veto window, and a passed proposal executes unless it's vetoed.

1. **Decode every OREC proposal into plain words** (target contract, function, amounts, new owners) and post that next to the vote in Discord and Telegram. A bot can do this: read new proposals, decode the calldata against known ABIs, and post "this proposal calls X on Y".
2. **Flag dangerous calls automatically:** `transferOwnership`, `upgradeTo`, `upgradeToAndCall`, `changeAdmin`, `grantRole`, `setApprovalForAll`, any `approve`, and any transfer above a set size. A flagged proposal pings Zaal and IMan straight away.
3. **Always have someone watching the veto window.** Name two vetoers per week. Unlock's failure was that nobody acted in time.
4. **Title must match the calls.** A proposal whose description doesn't match its decoded calls gets vetoed. Write that rule down where the fractal can see it.

### B. Hats on Base (#226)

5. Keep the **top hat in a Safe**, not in one wallet. Any hat that can mint or transfer admin hats sits under that Safe.
6. Decode every Safe transaction before signing (Safe shows the calls). Never sign "batch" or "multisend" transactions without reading each call.

### C. The SNAPBACK hat contract (zaodevz.github.io/snapback-hat)

7. **Already safe from this pattern:** it has no owner, no admin, no proxy and no upgrade path, and it holds no funds. Keep it that way. Don't add an owner "for later".

### D. Sparkz and coin launches (Empire Builder / Clanker)

8. Launches already show every fee recipient and the exact call, and run a dry run before the owner's wallet signs. Keep that as a hard rule, and never launch from a page that hides the call.
9. No Sparkz route ever holds a private key (rule from 4 Nov). Users sign with their own wallets.

### E. Any multisig or treasury The ZAO controls

10. At least 2 of 3 signers, held by different people on different devices.
11. If The ZAO ever runs a Governor and timelock, give it a **guardian or cancel role** held by a Safe, so a malicious proposal that passes can still be cancelled during the delay.
12. Use a quorum and a late-vote extension (a big swing near the close extends voting) so a vote snipe doesn't decide the outcome.

### F. Members

13. Revoke unused approvals now and then (revoke.cash). Never grant unlimited USDC approvals for recurring payments. Approve a set amount.
14. Treat "AI plan", "automation", "upgrade" and "migration" proposals as high-risk until the calls are decoded.

## What to do this week

| # | Action | Owner |
|---|---|---|
| 1 | Check whether any ZAO wallet or member approved Unlock contracts on Base. If so, revoke | IMan |
| 2 | Write the OREC "decode and flag" bot spec (read proposal, decode, post, flag dangerous calls) | IMan |
| 3 | Name the two vetoers for this week's fractal proposals | Zaal |
| 4 | Move the Hats top hat into a Safe before the Hats on Base launch | Zaal (signs) |

## Sources

- Revoke.cash exploit-list issue #326, "Unlock Protocol DAO governance takeover on Base (executes 2026-12-01 02:27 UTC)": https://github.com/RevokeCash/revoke.cash/issues/326
- Crypto Briefing, "Unlock Protocol warns malicious governance proposal threatens its Base treasury": https://cryptobriefing.com/unlock-protocol-malicious-governance-proposal-base/
- Crypto Capital News, 1 Dec 2026: https://cryptocapitalnews.com/2026/12/01/unlock-dao-ai-automation-proposal-base-treasury-december-1/
- CoinGabbar, "Malicious Proposal Passes on Base, Executable Dec 1": https://www.coingabbar.com/en/unlock-protocol-malicious-proposal-base-executable-dec-1
- The Industry Spread, "Unlock Protocol Base vote transferred three proxy admins" (the only source reporting execution at 02:28:37): https://theindustryspread.com/unlock-protocol-base-vote-transferred-proxy-admins/
- Coin Insider, "Unlock Warns Base Users to Revoke Approvals": https://www.coininsider.org/news/unlock-base-revoke-approvals-malicious-governance-proposal/
- OREC 72-hour vote + 72-hour veto: ZAO research knowledge base (search index, ZAO governance entries)

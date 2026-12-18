---
topic: farcaster
type: recap
status: final
last-validated: 2026-12-16
superseded-by:
related-docs: 2433, 2486
original-query: "Zaal 15 Dec: lets review and recap from minutes around 15 to 30 (GM Farcaster ep405)"
tier: QUICK
---

# 2790 - GM Farcaster ep405 (9 Dec 2026), minutes 15 to 30

Source: [GM Farcaster ep405, Wednesday 9 Dec 2026](https://www.youtube.com/live/YA3UaLuixI0), hosts Nounish Prof and Adrian. Read from the YouTube transcript, 14:45 to 30:35.

## The four parts

| Time | Topic | The point |
|---|---|---|
| 14:45 to 17:55 | Basic security after last week's panic | Most people still reuse passwords and skip 2FA. Start there. Solo devs and vibe coders: ask your agent to check your stack, cap the spend on every API key, keep little in hot wallets, spread things out. More panics are coming, some real, some fake, some market games. |
| 18:00 to 23:30 | Avi's article on the crypto panic | AI may break elliptic curves before quantum computers do. Quantum is brute force done fast (target was about 2030). AI is a smarter shortcut to the same math. Both threaten every key ever made ("PQAI"). Covers the NSA call for post-quantum migration and Justin Drake's "bunker mode". |
| 23:30 to 25:00 | Farcaster post-quantum FIPs | Two FIPs are open for comment: a new way to manage custody keys, and a new quantum-resistant signing key. Leaning ML-DSA, partly because AWS KMS supports it. "Move methodically, the sky is not falling." |
| 25:00 to 30:35 | How Farcaster's devs now build | "Dry dock" is where agents work on the repos. "Ship in a bottle" is a repeatable test copy of the whole network where agents prove a fix works, with screenshots of the full flow, instead of piling up mocked unit tests. The bottleneck is now review, not writing code. Supply-chain attacks through dependencies are the big risk. |

## What it means for us

1. **Supply chain:** our security gate (zaowire `scripts/gate.mjs`, docs 2433 and 2486) already checks every inbound repo before anyone clones it. Same worry the show raised.
2. **Spend caps:** every API key we hold should have a hard monthly cap, so a leak costs a small, known amount.
3. **Ship in a bottle:** our end-to-end checks on live pages (screenshots of the real flow) are the same idea. Worth making it the standard proof on every PR.
4. **Review is the bottleneck:** matches Zaal grading PRs with his agent. Smaller PRs with screenshot proof make that faster.
5. **Farcaster keys:** watch the two post-quantum FIPs. When they ship, anything we run that signs casts (ZOL, bots, mini apps) needs the new signing key.

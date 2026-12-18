---
topic: business
type: research
status: research-complete
last-validated: 2026-10-30
superseded-by:
related-docs: "1978, 1979, 1980"
original-query: "Zaal, Zao empirez 22982-22983 (30 Oct 2026): 'research home launch and all @lucciano did', 'research at least the different primitives... the method he used was great'"
tier: STANDARD
---
# 1983 - $HOME and SeedMe: the primitives Luciano used, and how ZAO can copy them

**Verdict: STEAL the method, not the volume. Four primitives fit ZAO coins as-is: lock to qualify, relock multiplier, creator fees to a named cause, and a gift lock. All of them reward commitment (what people do), which is the patronage frame from doc 1980.**

From IMan, Fri 30 Oct 2026. Sources: [seedme.xyz](https://seedme.xyz/), [seedme.xyz/lock](https://seedme.xyz/lock), Luciano's Farcaster casts ([@luciano](https://farcaster.xyz/luciano), fid 838, X @lucianodeangeIo, building [kismet.art](https://kismet.art)), the verified lock contract on Basescan. Several lock numbers render only in the browser, so tier sizes and multipliers are not confirmed here.

## Who and what
- **Luciano** is the Base / Farcaster builder Yerbearserker offered to intro (Zao empirez 22989); he is at Devcon now. Zaal: reach out after Devcon, once our formal plan is ready (22990-22991).
- **$HOME** is a token on Base whose **creator fees go 100% to Based House** (Base's community house). SeedMe shows **5.40 ETH raised for Based House** (5.10 ETH from $home fees + 0.30 ETH donations) against a **10 ETH target**.
- **SeedMe** ("onchain capital formation") is the lock-and-claim app around it: lock $home now to qualify for a future **$seed** claim.

## The primitives
| # | Primitive | How $HOME/SeedMe does it | ZAO version |
|---|---|---|---|
| 1 | **Fees to a named cause** | 100% of $home creator fees go to Based House, with a live "raised" counter and target | IMan's coin: creator fees (80% via Empire, doc 1978) to a named ZAO cause with a live counter, e.g. WaveWarZ Zambia artist fund |
| 2 | **Lock to qualify** | Lock $home to be eligible for the next token's claim; early lockers get priority | Lock IMan's coin (or ZABAL) to qualify for ZAO Cardz drops and the next coin; Empire's StakingLocker + leaderboard does this |
| 3 | **Relock multiplier** | Relock after your term ends and the locked amount earns a multiplier | Empire staking boosters (up to 5x, doc 1978): longer and repeated locks rank higher |
| 4 | **Love lock (gift a lock)** | Lock $home for someone else (`lockFor`) | Fans lock coins for an artist or a friend: a gift that also counts as backing (Sparkz boost) |
| 5 | **Tiers** | Lock size sets a tier (contract has 3 upper tiers with their own durations) | Bronze / silver / gold backer tiers on the leaderboard |
| 6 | **Next-token claim split** | $seed: 55% claimers, 30% LP, 10% founder, 5% protocol | Template for a ZAO Cardz token: most to committed members, a real share to the pool (doc 1979), small founder slice |
| 7 | **Donate in ETH or SOL** | Small preset buttons (0.001 / 0.01 / 0.1 ETH), Solana wallets too | Straight donations to the cause counter, no token promised |
| 8 | **Safety switches** | Contract has a guardian, an admin timelock for changes, and an emergency unlock | Any ZAO lock contract needs the same: timelocked admin, emergency unlock |

Contract facts (Base): lock contract `SeedGateLock` at `0x78599690326c7BB0cEe5e7F3f7589F56aF06db2a`, verified, created about 22 Sept 2026, 131 transactions (Lock / Lock For) by 30 Oct, minimum lock 10,000 $HOME. $HOME token `0xb9a1e52f3ed678b01ff5e256fde43f26f9c01ba3`; the lock contract holds about 34.09 billion HOME. Luciano's casts claim about 30% of supply locked (not checked onchain).

## Why it worked (without Base's backing we won't match the volume)
- A **cause people already love** (Based House) gives the coin a reason beyond price.
- **Commitment is the product**: locking, relocking and gifting are things people do, not just hold.
- **The next thing is promised only to the committed** (lock now, claim $seed later), so attention compounds.

## Careful (doc 1980)
- "More commitment potentially means better allocations" and a future claim can read like a promise of value. Our version: rewards are for activity and backing, no talk of price or returns, and donations get nothing promised back.
- SeedMe shows no builder name and no legal text on the site. We put both on ours.

## Next
1. Pick the cause for IMan's coin fees (one question to IMan + Zaal).
2. Map primitives 2-4 onto Empire staking + boosters (no custom contract needed).
3. After Devcon: send Luciano our one-pager via Yerbearserker and ask what he'd change.

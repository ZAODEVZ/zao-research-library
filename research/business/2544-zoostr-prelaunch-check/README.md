---
topic: business
type: checklist
status: research-complete
last-validated: 2026-11-23
superseded-by:
related-docs: "2536, 2513, 2121, 2463"
original-query: "Zaal DM 27565, 23 Nov: do research on anything we might be missing before we launch"
tier: STANDARD
---
# 2544 - Zoostr token: what we could miss before launch

**Verdict: Nothing blocks a launch today, but four things are set once at deploy and cannot be changed after: the fee split address, the 30% creator vault and its 1-month lock, the token image, and the deployer wallet. Get those four right first; the rest can follow on the day.**

From IMan, Mon 23 Nov 2026. Read live on 23 Nov: Empire Builder API (empire zoostr6071a1), Boostr stats API, trysparkz.com/c/zoostr, DexScreener.

## Live today
| What | State |
|---|---|
| Zoostr Empire | tokenless, owner 0x7cc4...71a1, co-emperor zaal.eth, split address empty, 0 distributed |
| Boostr crew | 78 active, 95 all time, 23,385 likes |
| Hearth /c/zoostr | up |
| Ticker ZOOSTR | no token with that name on any chain (DexScreener) |

## Set once at deploy (can't fix later)
| # | Item | Why it matters |
|---|---|---|
| 1 | **Fee split address** (40 Zoostr rewards / 40 ZAO / 20 Empire) | The Empire's split address is empty today. Fees go where the deploy says; make the 0xSplits contract first and put it in the deploy |
| 2 | **30% creator vault, 1-month lock** | Clanker holds the vault share and its lock time in the deploy itself. 30% and 30 days must be typed in at deploy, holders then vote on its use |
| 3 | **Token image** | The Empire still shows the old logo. Use the new Sparkz-style logo (zoostr-snap/assets/zoostr-logo.png) |
| 4 | **Deployer wallet** | zaal.eth deploys. A token launch makes a new Empire, so the deployer becomes its owner |

## Do on the day
1. **New Empire, not the old one.** A token launch makes a fresh Empire. Re-add IMan as co-emperor, then re-link /c/zoostr to it.
2. **Leaderboard** for the 40% Zoostr rewards: Boostr crew points, so the first distribution has somewhere to go.
3. **Airdrop list:** snapshot the 78 active Boostr crew on launch day (API answers today), for the airdrop a week after.
4. **cashlessman** (built Boostr): confirm his share before the split is made.
5. **Sparkz test:** lift the "$ZOOSTR" ban in zoostr-claims.test.ts once the token exists.
6. **Launch moment:** one cast from /zao, the Zoostr snap launch page, "first token launched on Sparkz" on the site.

## Easy to miss
- **Anti-snipe on** at deploy, so bots don't buy the first block.
- **No price talk** from us or the bot (doc 2542 guard).
- **Base gas** in zaal.eth before the deploy.
- **The free hat** (zao-hats.vercel.app) can go out before the token, so the crew has something to claim on launch day.

## Sources
- https://www.empirebuilder.world/api/empires/zoostr6071a1 (read 23 Nov)
- https://boostr.sahban.dev/api/zabal/stats (read 23 Nov)
- https://api.dexscreener.com/latest/dex/search?q=ZOOSTR (read 23 Nov)
- Docs 2536, 2513, 2121

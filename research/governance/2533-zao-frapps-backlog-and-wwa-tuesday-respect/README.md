---
topic: zao-frapps-backlog-and-wwa-tuesday-respect
type: research
status: draft
last-validated: 2026-11-20
related-docs: [1994, 056, 285, 1072]
original-query: "Deep research sim31/ordao, write how we backlog past fractals on zao.frapps.xyz, and a plan to make Tuesday a Respect game for WaveWarZ Africa that onboards normies" (Zaal, 1 Nov; desk #128)
tier: standard
---
# 2533 - zao.frapps.xyz backlog (live, 20 Nov) and the WaveWarZ Africa Tuesday Respect game

**Verdict:** The ZAO's onchain fractal record is one meeting behind. Fractal 123 is in its vote window now, and IMan can execute it on Mon 23 Nov after 17:19 UTC. No other proposal can or needs to be executed. Fractal 124 is not onchain; if it ran, its rankings are the only backlog left. The WaveWarZ Africa Tuesday game can start before any new contract exists: record each Tuesday, then backlog it.

From IMan, 20 Nov 2026

This updates [doc 1994](../1994-ordao-respect-wavewarz-africa/) (1 Nov), which explains ORDAO part by part, how a frapp is deployed and how a backlog works. That is not repeated here. New in this doc: the live state on 20 Nov, the exact steps left, and a one-page plan that takes in the 17 Nov ruling (ZAO Africa Fractal), the WaveWarZ Africa Empire and the musician hat (desk #123).

Sources, read live 20 Nov 2026 ~09:30 UTC: `zao-ornode.frapps.xyz` (`/v1/getPeriodNum`, `/v1/getProposals`), the ZAO OREC on Optimism through `optimism-rpc.publicnode.com` (`getStage`, `getVoteStatus`, `voteLen`, `vetoLen`, `minWeight`, `maxLiveYesVotes`), stage labels from `bettercallzaal/zao-fractal-bot` `src/lib/governance.ts`.

## 1. ORDAO in one paragraph, and how zao.frapps.xyz uses it

ORDAO (sim31/ordao) is the toolkit behind zao.frapps.xyz. A room ranks its members, one person submits the ranking as a proposal, ZAO OG Respect holders vote, and after a vote window and a veto window anyone presses Execute. The OREC contract then mints soulbound ZOR Respect to the ranked wallets. The ornode server keeps the text of each proposal (the chain stores only a hash), plus the meeting counter.

Live ZAO settings, 20 Nov (unchanged since doc 1994):

| Setting | Value |
|---|---|
| OREC | `0xcB05F9254765CA521F7698e61E0A6CA6456Be532` (Optimism) |
| Vote weight | OG Respect `0x34cE89baA7E4a4B00E17F7E4C0cb97105C216957` |
| Minted token | ZOR `0x9885CCeEf7E8371Bf8d6f2413723D25917E7445c` |
| Vote window / veto window | 3 days / 3 days |
| Pass needs | 1,000 OG Respect voting yes, and yes more than twice no |
| Live yes votes per account | 9 |
| Breakout scale | `respectBreakoutX2`: 110 / 68 / 42 / 26 / 16 / 10 |
| ornode meeting counter | period 122, so the next result defaults to meeting 123 |

## 2. Backlog state, live 20 Nov

Every proposal the ornode lists that has not been executed:

| Created (UTC) | What | Stage now | What to do |
|---|---|---|---|
| 17 Nov 17:19 | Fractal 123 room 1 (9 Nov): N3M 110, MetaMu 68, IMan 42, Zaal 26, tagged meeting 123 | Voting, passing | Execute on Mon 23 Nov after 17:19 UTC, when the veto window ends |
| 11 Nov 11:23 | Same Fractal 123 room, but tagged meeting 120 | Expired, failed | Nothing. The 17 Nov one replaced it |
| 6 Oct 16:30 | Unknown: the ornode holds no content, only a vote tx from Zaal | Execution (passed) | Cannot be executed without its content. Leave it |
| 7 Sep 23:47 | Old breakout, meeting 113 | Expired, failed | Nothing |

Breakouts executed onchain, by meeting (award period + 1): 110, 111 (both rooms), 113 (room 2), 115, 117, 118, 119 (both rooms), 120, 121, 122, plus intro awards along the way. Earlier gaps (double ticks on 14 Sep and 28 Sep) were deliberate catch-ups and are covered in doc 1994.

**Still to confirm:** did a Fractal 124 run on Mon 16 Nov? Nothing for it is onchain or in the ornode. If it ran, its room rankings are the whole remaining backlog. If not, the record is complete once Fractal 123 executes.

**Lesson from the 11 Nov submit:** with the counter left behind, a submit without an explicit meeting number lands on the wrong week. Always set the meeting number, or tick first.

## 3. Steps for IMan (these need his wallet signature, nothing else)

All on zao.frapps.xyz, logged in with the MetaMask wallet he used on 11 Nov.

1. **Mon 23 Nov, after 17:19 UTC (19:19 CAT, 12:19 ET):** Proposals, open the Fractal 123 breakout created 17 Nov, press Execute, sign. Check that N3M, MetaMu, IMan and Zaal show the new ZOR on their profiles.
2. **If Fractal 124 ran on 16 Nov:** get the room order from the fractal bot thread. Submit it with meeting number 124: Submit Breakout Results, or in the browser console `c.proposeBreakoutResultX2({ meetingNum: 124, groupNum: 1, rankings: [...] })`. Then Zaal and one more holder vote yes. Execute 6 days later.
3. **Counter:** submit one `tick` (period 122 to 123) so the next default is meeting 124. If 124 is backlogged by hand, add a second tick so Fractal 125 defaults correctly. Ticks also take 6 days, so send them the same day as the backlog.
4. **After each execute:** run `scripts/verify-awards.ts` in zao-fractal-bot, or look at the wallet on zao.frapps.xyz.

Zaal's part: one yes vote on each new proposal (his OG Respect carries the 1,000 threshold).

## 4. One-page plan: WaveWarZ Africa Tuesday Respect game

This is the first session format of the ZAO Africa Fractal (17 Nov call: a regional fractal, open to anyone in the community who supports Africa, not only music).

**What it is.** A weekly Respect game on Tuesdays. People share what they did that week for onchain artists, builders and creators in Africa, rank each other in small rooms, and earn Respect for it.

**When and where.** Tuesday 18:00 CAT (16:00 UTC, 11:00 ET), 45 minutes. Voice room in the ZAO Discord, rooms split by the fractal bot. For members with low data, a WhatsApp voice call per room works the same; the host types the result.

**Who plays.**
- WaveWarZ Africa performers. Wearing the musician hat (desk #123) marks them as performers; it is not required to play.
- Battle voters and fans, battle hosts, people who onboard someone onto a wallet, builders of tools for African creators.
- Anyone in the ZAO who supports Africa. No wallet needed to join; an address is needed only to receive Respect.

**How one Tuesday runs.**
1. Arrive, the host collects any new names and addresses (one time, in a private sheet).
2. Rooms of 3 to 6. Each person gets 3 minutes: what did I do for African artists and creators this week (a battle run or entered, a song released onchain, a fan brought in, a guide written, someone onboarded).
3. The room agrees an order, first to last. Everyone must agree.
4. One person types the order in chat. The host submits it.
5. Respect shows on profiles after the vote and veto windows (about a week). It cannot be sold or moved. It shows what the community thinks of your work.

**How Respect is given.** Two stages, so play starts right away.
- **From week 1:** the host records every Tuesday (room, order, addresses) in the fractal bot or a private sheet. Nothing onchain yet.
- **When the frapp exists:** each recorded Tuesday is submitted with its own meeting number (the backlog method in section 3), then ticks catch the counter up. Nobody loses a week.
- Which contract it mints to is Zaal's call (see open calls). Default from doc 1994: its own frapp and token, with ZAO OG Respect as vote weight, so nothing mints unless ZAO holders let it pass. Scale `respectBreakout` (55 / 34 / 21 / 13 / 8 / 5).

**What it links to.**
- **WaveWarZ Africa Empire** (`wavewarzafricawavewarzaff9a8ea` on Empire Builder, Base). The Empire can rank its leaderboard by a token. If Africa Respect lives on Base, an Empire booster or leaderboard can read it, so the people the room ranks highest also rise on the Empire. Empire Builder does not list Optimism, so a Respect token on Optimism cannot plug in directly (the same open question as desk #154).
- **Musician hat** (desk #123, Hats tree 226 on Optimism). Wearing the hat says "I perform in WaveWarZ Africa". Later, a second hat (for example "WaveWarZ Africa Respected") can be claimed automatically once a wallet holds enough Africa Respect. Hats has an ERC-1155 balance eligibility module for exactly this, but it only works if the Respect token is on Optimism, where the tree is.
- So the chain choice decides the link: **Optimism** puts Respect next to the hats and the ZAO's own Respect; **Base** puts it next to the Empire. That is the one technical decision Zaal needs to make before deploying.

**Onboarding normies.** Login by email, SMS or Google through Privy makes the wallet behind the scenes (already how zao.frapps.xyz works). Members sign nothing; only the host signs submissions. Plain-words script for the first session: doc 1994, section 3.

**Open calls for Zaal** (the 4 from 17 Nov, plus the chain):
1. Name: ZAO Africa Fractal or WaveWarZ Africa Fractal.
2. Respect: its own token guarded by OG Respect, or a tag inside ZOR.
3. Day and time: Tuesday 18:00 CAT proposed.
4. Co-host from the Africa side.
5. Chain for the Africa Respect token: Optimism (hats) or Base (Empire).

**First steps once those are answered.**
1. IMan opens the voice room and posts the first invite (comethru event, like the ZAO Fractal).
2. Run Tuesday 1 and record it.
3. Request the frapp: a `fractals/<id>/frapp.json` PR on sim31/orfrapps, or self-host (doc 1994, section 1).
4. Backlog the recorded Tuesdays the day it goes live. Review after four sessions.

## Sources
- sim31/ordao, sim31/orfrapps (via doc 1994, read at `4a10ee5` and `f863ddf`).
- Live: zao-ornode.frapps.xyz, ZAO OREC on Optimism, 20 Nov 2026.
- Desk #128, #123, #154; 17 Nov call notes (ZAO Africa Fractal).

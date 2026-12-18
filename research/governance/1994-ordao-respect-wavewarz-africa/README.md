---
topic: ordao-respect-wavewarz-africa
type: research
status: draft
last-validated: 2026-11-01
related-docs: []
original-query: "deepresearch sim31/ordao ... make Tuesday a respect game for WaveWarZ Africa and start Respect earning ... onboard normies" (Zaal DM 23185-23194, 1 Nov 2026)
tier: deep
---
# 1994 - ORDAO, and Respect for WaveWarZ Africa

**Verdict:** ORDAO is reusable as-is. Give WaveWarZ Africa its own frapp and its own Respect token, guarded by ZAO's existing Respect, and start earning this Tuesday by recording results and backlogging them once the frapp is live.

From IMan, 1 Nov 2026

Sources read: [sim31/ordao](https://github.com/sim31/ordao) at `4a10ee5`, [sim31/orfrapps](https://github.com/sim31/orfrapps) at `f863ddf`, [zao-fractal-bot](https://github.com/bettercallzaal/zao-fractal-bot), plus live reads of ZAO's contracts on Optimism and of `zao-ornode.frapps.xyz` on 1 Nov 2026.

## 1. What ORDAO is, part by part

ORDAO = "Optimistic Respect-based DAO" (`README.md`). Five parts:

| Part | Path | What it does |
|---|---|---|
| OREC | `contracts/packages/orec/` | The executive contract. Holds the power to act for the group. Proposals go through vote, then veto, then anyone can press execute. It owns itself, so its own rules only change by a passed proposal. |
| Respect1155 | `contracts/packages/respect1155/` | The Respect token. Each award is a soulbound NFT with a value; your Respect balance (token id 0) is the sum of your awards. Transfers revert. Owned by OREC, so only OREC can mint or burn. |
| SolidRespect | `contracts/packages/solid-respect/` | Fixed, non-transferable ERC-20 snapshot. For copying an old distribution to a new chain. |
| ornode | `services/ornode/` | Backend (Node + MongoDB). Only proposal hashes go onchain; ornode keeps the full proposal text, award titles, votes and the meeting counter (`/v1/getPeriodNum`). |
| orclient + gui | `libs/orclient/`, `apps/gui/` | Client library and the web app you see at zao.frapps.xyz. React + Chakra, login through Privy (`libs/privy-react-orclient/`). API docs: https://orclient-docs.frapps.xyz/ |

**Parent and child Respect.** Each frapp has two tokens (`orfrapps/fractals/zaof/userGuide.md`). Votes are weighted by the *parent* token. The *child* token is what OREC mints. For ZAO, live onchain today:
- OREC `0xcB05F9254765CA521F7698e61E0A6CA6456Be532`, owner = itself.
- Vote weight (`respectContract()`) = OG Respect `0x34cE89baA7E4a4B00E17F7E4C0cb97105C216957` (ERC-20, 38,484 total).
- Child token ZOR `0x9885CCeEf7E8371Bf8d6f2413723D25917E7445c`, owner = OREC, 19,764 Respect minted.
- Vote 3 days, veto 3 days, pass needs 1,000 OG Respect voting yes, max 9 live yes votes per account. (The repo config `orfrapps/fractals/zaof/frapp.json` still says 500 and 6; the chain was changed since.)

### How one Respect game runs, end to end
1. **Rooms.** People split into breakout rooms of 3 to 6 (`docs/OF2-CONCEPT.md`; code enforces `.min(3).max(6)` in `libs/ortypes/src/fractal.ts`).
2. **Share.** Each person gets a few minutes: "what did I do this week".
3. **Rank by consensus.** The room agrees an order, level 6 down to level 1.
4. **Submit.** One person enters the ranked wallets in "Submit Breakout Results". This creates a `respectBreakout` proposal and votes yes in one step (`orclient.proposeBreakoutResult`, `libs/orclient/src/orclient.ts`). Others in the room can add yes votes.
5. **Amounts are automatic.** `respectBreakout` = 55 / 34 / 21 / 13 / 8 / 5. `respectBreakoutX2` = 110 / 68 / 42 / 26 / 16 / 10 (`libs/ortypes/src/fractal.ts`). ZAO uses X2.
6. **Vote window, then veto window.** In the veto window only "no" counts. Pass rule: yes weight at least the threshold, and yes more than twice no (`docs/OREC.md`, Specification).
7. **Execute.** Anyone presses Execute. OREC mints the awards. Each award NFT carries recipient, meeting number, group and level.
8. **Tick.** A `tick` proposal moves the meeting counter to the next week. Award ids store period, and meeting = period + 1.

Other proposal types: mint to one account (`respectAccount`, used for intros), batch mint, burn, custom signal, custom call, change periods or threshold.

### How a community gets its own frapp
From `orfrapps/README.md` and `docs/CONFIGURATION.md`:
- Write a `fractals/<id>/frapp.json` (or fill the Google form linked in the README) and open a PR on sim31/orfrapps.
- Ask for deployment in the biweekly Synchronous Respect Tree game (https://hackmd.io/@sim31/srt-1). sim31 then runs `orfrapps contracts`, `orfrapps ornode`, `orfrapps gui` and serves it at `<name>.frapps.xyz` with `<name>-ornode.frapps.xyz`.
- Or self-host: Linux + nginx, MongoDB (Atlas free tier works), a Privy app id, a domain.
- `module: "OrdaoNew"` deploys fresh OREC + Respect1155 with a chosen parent token (`oldRespectAddr`). Networks: optimism, base, and their testnets. KFMEDIA did exactly this on Base (`fractals/kfmedia/frapp.json`). `OrdaoExisting` points a new site at contracts that already exist (`fractals/oh/frapp.json`).

### Costs on Optimism (measured)
- Gas price on 1 Nov: about 0.001 gwei.
- ZAO's 27 Oct batch proposal tx: 263,866 gas, total fee about 0.000000032 ETH.
- ZAO's 12 Oct execute that minted a room's awards: 204,088 gas, about 0.0000000064 ETH.
- So each step is a tiny fraction of one US cent. A new deployment is a few contracts; estimate well under 1 USD at today's gas (not measured).
- Real costs are people and hosting: ornode server + MongoDB, a Privy app (free tier to start).

### Reusable as-is
Contracts, ornode, gui, orclient, Privy login, Fibonacci tables, the orfrapps deploy CLI. Also from our side: `zao-fractal-bot` vote math (`src/lib/voteThreshold.ts`), OREC reads (`src/lib/governance.ts`) and award checks (`src/lib/awardVerification.ts`). The bot is Discord only, so it does not reach WhatsApp members.

## 2. Plan: WaveWarZ Africa Respect

**Option (a): own frapp + own token.** New OREC + Respect1155 ("WaveWarZ Africa Respect", symbol e.g. WWZA), site at e.g. `wavewarzafrica.frapps.xyz`. Parent (vote weight) = ZAO's OG Respect, the same token that governs zao.frapps.xyz.
- Africa members earn their own visible score; ZOR is not diluted.
- ZAO stays the guard: nothing mints unless ZAO Respect holders let it pass. Same "child guarded by parent" pattern Optimism Fractal used (`docs/UPGRADE_PATH.md`).
- Threshold can be set low (example: 100 OG) so IMan plus one ZAO member can pass a Tuesday on their own.
- Later, once Africa has months of history, it can switch the parent to its own token.
- Cost: one PR, a deploy request, a wait of days to weeks.

**Option (b): sub-game inside ZOR.** Tuesday results go into ZAO's own OREC on zao.frapps.xyz as `respectAccountBatch` with titles like "WaveWarZ Africa Tuesday 1".
- Works this week, nothing to deploy.
- But every Tuesday then competes with Monday for the 1,000 OG yes weight, shares the meeting counter, and mixes Africa scores into ZOR. No separate Africa identity.

**Recommendation: (a).** Zaal asked for Respect earning *for WaveWarZ Africa*; that needs its own score. (b) is the bridge only if Zaal wants Africa awards counted in ZOR.

**Who does what**
- Mints: nobody by hand. OREC mints after a proposal passes. Anyone presses Execute.
- Submits: one host per room (IMan or a trained room lead) with a funded login.
- Passes: ZAO OG Respect holders vote yes (or simply do not veto).
- Runs the ornode: sim31 if under frapps.xyz; otherwise us, on a small server.
- Bootstrap: Tuesday 1 has no Africa Respect yet, which is fine, because voting uses ZAO's token. Play from week 1. First awards: the Tuesday rooms plus a one-time "founding member" intro award per person (`respectAccount`).

**Tuesday format.** WaveWarZ Africa session as the "share": each person says what they did for WaveWarZ Africa this week (a battle entered, a song, a fan brought in, a stream helped). Rooms of 3 to 6, 20 to 30 minutes, rank, submit. Use `respectBreakout` (55 to 5) so it reads as Africa's own scale.

## 3. Normie onboarding

- **Wallet-free start.** Receiving Respect needs only an address; members sign nothing. Only the room host signs.
- **Login.** The gui already runs Privy with `createOnLogin: "users-without-wallets"` (`apps/gui/src/main.tsx`): email, SMS or Google login makes a wallet behind the scenes. Turn on SMS and Google in the Privy dashboard for the Africa app.
- **Gas.** No gas sponsorship is wired in the gui. Put about 1 USD of ETH on Optimism in each host's wallet; that covers hundreds of submissions.
- **Coinbase Smart Wallet** (passkey on the phone) also works as an address; useful later for members who want to vote.
- **Phone first, low data.** Members only need a voice call and a chat. The app is opened by the host only. Collect wallet addresses once, on day one, in a sheet.
- **Chat flow.** WhatsApp group for the community and voice rooms; Telegram has Fractalgram, a Respect game client listed at `fractalgram-tg.frapps.xyz` (`orfrapps/fractals/fgram-tg/frapp.json`). Results are typed in chat as 1st to 6th, then the host submits.

**First Tuesday script (plain words)**
1. "Tap this link and log in with your phone number or email. That makes your WaveWarZ Africa account. Send me the code it shows." (Host saves name + address.)
2. "We split into small groups of 3 to 6. Each person has 3 minutes: what did you do for WaveWarZ Africa this week?"
3. "Now as a group, agree who did the most, then next, down to the last. Everyone must agree."
4. "One person types the order in the chat. The host puts it in the app. You do not pay anything."
5. "In about a week your Respect shows on your profile: 55 for first, then 34, 21, 13, 8, 5. It cannot be sold. It shows what the community thinks of your work."

## 4. "Backlog fractals on zao.frapps.xyz"

In ORDAO terms: submit the results of meetings that already happened, tagged with their old meeting number, then catch the counter up with tick proposals, then execute everything once it passes. `meetingNum` is optional on every breakout and award request (`libs/ortypes/src/orclient.ts`); left empty it takes the ornode's current period, which is why ticks must run first or old results get the wrong week. ZAO has done this before: double ticks on 14 Sept (114 to 116) and 28 Sept (116 to 118).

**ZAO's backlog right now (live read, 1 Nov):**
- Passed, waiting for someone to press Execute: meeting 120 breakout (19 Oct), ReNaiSsAnCe intro 119 (13 Oct), one 6 Oct proposal.
- In veto, passing: meeting 121 breakout (26 Oct, veto ends about 22:45 UTC 1 Nov); ticks 120 to 121 and 121 to 122 plus intros 121 (27 Oct, veto ends about 16:35 UTC 2 Nov).
- ornode period = 119, so the counter still says meeting 120.

**Steps**
1. Execute the three passed proposals now on zao.frapps.xyz (Proposals, open each, Execute).
2. After 16:35 UTC Monday 2 Nov, execute both ticks *before* Fractal 122 at 22:00 UTC, so Monday's results land as 122.
3. Execute meeting 121 breakout and intros once their veto ends.
4. For any older missed week: gather the room rankings, submit each with its meeting number (console object `c` in the browser, e.g. `c.proposeBreakoutResultX2({meetingNum, groupNum, rankings})`), then tick to catch up.
5. Check with `zao-fractal-bot` `scripts/verify-awards.ts` that each award landed.

For WaveWarZ Africa the same method applies: record every Tuesday from week 1 (room, order, addresses), then backlog them on the new frapp the day it goes live.

## 5. Risks and open questions for Zaal

1. Parent token for the Africa frapp: ZAO OG Respect (as recommended) or ZOR?
2. Who in ZAO commits to voting yes or pressing Execute on Africa proposals each week, so they do not sit unexecuted like ZAO's 19 Oct result?
3. Do we ask sim31 to host at `*.frapps.xyz` (needs a PR and a vote in the SRT game), or self-host with our own ornode?
4. Is Africa Respect ever meant to count toward ZAO (ZOR) or WaveWarZ prizes, or stay a separate score?
5. Who funds the host wallets with ETH on Optimism (about 1 USD each) and owns the Privy app?

Main risks: unexecuted proposals pile up (already happening on ZAO), lost phone logins (Privy recovery must be explained), and members reading Respect as money. Late ticks are not a labelling risk as long as each proposal sets its meeting number in its metadata, which ZAO does (Zaal, 1 Nov); only a proposal sent with `meetingNum` empty falls back to the current period.

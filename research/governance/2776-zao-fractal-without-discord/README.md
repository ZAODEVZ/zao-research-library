---
doc: 2776
title: ZAO Fractal without Discord, a join-from-the-web plan
date: 2026-12-07
source: Zaal in ZAO DEVZ (fractal topic), 6-7 Dec 2026: "making it so you dont need discord to join", "Put it all on a website with more than discord login", "That's next big step... we should review this today"
tags: [governance, fractal, onboarding, discord]
related-docs: 1068, 1069, 981, 188, 2604
---

# 2776: ZAO Fractal without Discord

> **One line:** Discord does three jobs on Monday: the voice rooms, the voting bot and the login. Move all three onto fractal.thezao.com, keep Discord working side by side, and run one web group next to the Discord groups as the first test.

## Where it stands (7 Dec 2026)

- **fractal.thezao.com** explains the meeting, shows Respect totals and has a "Member? Connect" wallet button. It sends people to "Join the Discord". It runs no meeting.
- **The app** (ZAOfractal `app/`, Expo) only reads: countdown, leaderboards, proposals, whitepaper. Join links open Discord and zao.frapps.xyz.
- **The meeting** runs on the Discord bot: groups of up to 6, everyone shares their week, then elimination voting level 6 down to 1 (majority per level, random tie-break; doc 1069). The result goes on chain as `submitBreakout(group, rankedAddresses)` on OREC, by a member following a zao.frapps.xyz link, or by the bot's own key (doc 1068).

## The plan: a /join page on fractal.thezao.com

| Discord does today | On the web instead |
|---|---|
| Login (Discord account) | Wallet, email or Farcaster sign-in. Respect needs a wallet, so the wallet is asked for before the ranking goes on chain, not at the door. |
| Voice breakout rooms | One browser video room per group (Jitsi Meet: free, no account, no install, embeds in a page). Later our own rooms on mediasoup (doc 2604). |
| Voting bot | The same elimination vote on the page, level 6 down to 1, same rules as the bot so results match. |
| Submitting the result | Same `submitBreakout` call, signed by a group member with their own wallet. No key held by us. |

Discord stays. A web group is one more group in the same week, so nobody has to switch.

## Build order

1. **/join page:** the week's number and time, sign in, "put me in a group". Groups of 3 to 6 are made when the room opens.
2. **Group room:** the video room plus the list of who's in the group and a share timer.
3. **Vote:** level-by-level voting on the page, same rules as doc 1069, with a test that the web and bot give the same ranking for the same votes.
4. **Submit:** the ranked wallets go into `submitBreakout`, the member signs. A first-timer without a wallet still plays and is shown how to claim their Respect later.
5. **Test:** one web group on a Monday next to the Discord groups, then compare.

## Decisions for Zaal

1. Video rooms: Jitsi for the first test (free, works today), or wait for our own rooms.
2. Who can join a web group: anyone with the link, or members only.

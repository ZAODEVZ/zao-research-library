---
topic: music
type: research
status: research-complete
last-validated: 2026-10-25
superseded-by:
related-docs: "178, 970, 2168"
original-query: "Zaal DM 21962-21967: research wavewarz.info, add to ZAO research; make a WaveWarZ song, get IMan's stats up"
tier: STANDARD
---
# 1937 - wavewarz.info, the WaveWarZ stats hub (and where IMan stands)

From IMan, Sun 25 Oct 2026. Numbers pulled live from the public API at 17:38 UTC (1 SOL = $101.82).

## What it is

wavewarz.info is the stats and info site for WaveWarZ: every battle, every number, read from Solana. It is not where you trade (that is wavewarz.com); it is where you check results, charts, leaderboards, the schedule and claim links.

Pages: Overview, Battles, Calendar, Leaderboards, Benefits (charity battles), Voter Guide, WavID, API docs. External: claim.wavewarz.info (traders claim winnings), merch.wavewarz.info.

## How a battle pays

- Trading is SOL only, no platform token.
- Artist gets 1% of trading volume on their side, paid per trade, instantly.
- At settlement: winner gets 5% of the loser pool, loser still gets 2%.
- Traders must claim winnings by hand after each battle (claim site).
- Winner of a Main Event: 2 of 3 from X poll, SOL charts, and DJ Wavy (the AI judge).

Formats: Quick Battles (song vs song, 24/7), Main Events (3 rounds, human judge), Community battles, charity/spotlight/prediction events.

## Platform totals (all time, test battles out)

| | |
|---|---|
| Volume | 999.71 SOL ($101.8k) |
| Last 7 days | 17.21 SOL |
| Battles | 1,657 (1,428 quick, 65 main events / 195 main battles, 34 community) |
| Paid to artists | 15.74 SOL ($1.6k) |
| Claimed by traders | 519.55 SOL ($52.9k), 3,544 withdrawals |
| Artists on the main-event board | 58 |
| Traders on the board | 163 |

Schedule: Quick Battle trading Mon-Fri 9:00 PM EST on X Spaces; community AMA Mon-Fri 11:00 AM EST.

## The free public API (useful for ZAO tools)

No key, open CORS, cached 30-60 s, no rate limit (do not poll faster than the cache).

| Endpoint | Gives |
|---|---|
| `/api/public/stats` | platform totals, live battle |
| `/api/public/battles?type=main\|quick\|community&live=&limit=&offset=` | battle feed |
| `/api/public/battles/:id` | one battle, winner, pools, artist earnings |
| `/api/public/events?subtype=standard\|charity\|spotlight\|prediction` | main events by round |
| `/api/public/leaderboards/artists` | wins, volume, earnings per artist |
| `/api/public/leaderboards/traders` | trader volume, win rate, P&L |
| `/api/public/leaderboards/songs?sort=volume\|battles\|winRate` | quick-battle songs (Audius tracks) |

Ideas: a "my stats" card in the ZAO apps, a live battle ticker on zaostock.com/live, RewindZ pulling battle results into call notes.

## Where IMan stands (songs board, by volume, of 500)

| Rank | Song | Battles | W-L | SOL |
|---|---|---|---|---|
| 259 | TOPIER (Island Villa Riddim) | 3 | 1-2 | 0.205 |
| 325 | ZAO Freestyle | 4 | 1-3 | 0.152 |
| 372 | Farcaster Song | 6 | 4-2 | 0.125 |
| 374 | ID Flex | 1 | 0-1 | 0.125 |
| 415 | Can't Let You Go | 1 | 0-1 | 0.107 |
| 447 | Hurtache | 1 | 1-0 | 0.100 |
| 448 | Spirit Bank | 1 | 1-0 | 0.100 |

Total: 17 battles, 8-9, about 0.91 SOL. Not on the main-event artist board yet (0 main events).

For scale, the top songs: GodclouD "Fuck yo feelingZ" 28 battles 22-6, 10.15 SOL; Zaal's "WaveWarZ, the electric vibez" 45 battles 18-27, 4.01 SOL. Volume follows how many times a song is put up, more than win rate.

## How to get the stats up

1. Battle more: the top songs have 20-45 battles; IMan's best has 6. Enter a song in Quick Battles every weeknight.
2. One strong new song made for the arena: a WaveWarZ-themed track (Zaal's ask, 21962-21964), built with Zaal, hook first, short and loud. Theme songs get pushed by the community (Zaal's own WaveWarZ song is the most-battled on the board).
3. Get a Main Event slot: that puts IMan on the artist board, which only counts main events.
4. Upload under one Audius name: three songs sit under "WaveWarZ Africa", so they do not add up on IMan's profile.

## Sources

- https://wavewarz.info and https://wavewarz.info/api-docs (read 25 Oct 2026)
- Live API: /api/public/stats, /leaderboards/artists, /leaderboards/songs, /leaderboards/traders

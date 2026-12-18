---
topic: music
type: research
status: research-complete
last-validated: 2026-10-26
superseded-by:
related-docs: "1947, 1951"
original-query: "Zaal, DM 22316-22317: thejollylama.github.io/DecentBusking/?tutorial, 'Research this'"
tier: STANDARD
---
# 1953 - DecentBusking: a community radio and jukebox paid in USDC on Base

**Verdict: TRY IT AS ARTISTS, NOT AS A PLATFORM. Put 2 or 3 ZAO tracks in (IMan's first), vote and tip, and see if the weekly Top 10 brings listeners. Do not build on it or put ZAO money through it yet: payouts and the shared escrow are owner-controlled, and MetaMask still flags the escrow (a review the maker says is pending).**

From IMan, Mon 26 Oct 2026.

## What it is

A web app (thejollylama.github.io/DecentBusking) by **The Jolly LaMa** (GitHub TheJollyLaMa, thejollylama.eth). Open source, Apache-2.0, JavaScript, started 1 April 2026, worked on daily (last push 26 Oct). Their pitch: "Drop a track. Join the loop. Mint it when you're ready." A listening room, a 3D timeline of music NFTs, and a radio that also plays into Discord.

## How it works

| Part | What it does |
|---|---|
| Radio + votes | Everyone hears the same stream and votes thumbs up or down. Net votes make a **weekly Top 10**. The prize pot pays 1st half, 2nd half of what is left, and so on |
| DJuke (jukebox) | Pay to queue a song. First slot 0.25 USDC, the price doubles every 8 songs waiting. 90% to the artist and credited collaborators, 8% to IPFS pinners, 2% to the repo |
| DVert (ads) | Audio or video ads on the radio and a 24/7 loop, $5 USDC a week after review. 45% to the Top 10 pot, 45% to playback, 8% pinners, 2% repo |
| Creator Briefcase | Artists upload audio or video, title, cover, credit collaborators. Approved tracks get an NFT in the artist's wallet. Files live on IPFS |
| Tip hat | Send ETH straight to the artist of the song playing |
| Supporter release | v1.0.0: 100 editions at 100 USDC on Base, 10% royalty signal to thejollylama.eth |

Wallet connect, USDC on Base, users pay their own gas. Bounty and payroll run through GitHub Actions in the repo.

## What to watch

- **Owner-managed money.** Payouts need the owner's approval and primary sales sit in the owner's escrow until withdrawn. Fine for small tips, not for ZAO treasury money.
- **Wallet warning.** The README says the escrow has a MetaMask/Blockaid false-positive review pending and does not claim it is cleared.
- **One maker, 0 stars.** Lively, but young.

## Why it fits the ZAO

- It is **WaveWarZ-shaped**: voting moves the chart, and the Top 10 gets paid. ZAO artists already battle, so this is a second place for the same songs.
- It plays **into Discord**, like Lwimbo, and is open source (Apache-2.0), so ideas like the doubling queue price can be borrowed.
- Low cost to try: uploading is free, a queue slot is 0.25 USDC.

## Test

1. IMan uploads 1 track through the Creator Briefcase and asks for approval.
2. Queue it once (0.25 USDC) during a ZAO listening session and ask members to vote.
3. Done when: the track is approved, played and voted on, and we note the week's Top 10 position.

## Sources

- App and tutorial: https://thejollylama.github.io/DecentBusking/?tutorial
- Source: https://github.com/TheJollyLaMa/DecentBusking (README, WHITEPAPER.md)
- Community Discord: https://discord.gg/SCtcBggHPa

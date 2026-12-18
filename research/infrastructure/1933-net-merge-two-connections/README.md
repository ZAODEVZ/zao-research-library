---
topic: infrastructure
type: research
status: research-complete
last-validated: 2026-10-24
superseded-by:
related-docs:
original-query: "Zaal DM 21759: reddit.com/r/BestGitHubRepos 'NetMerge: use all your internet connections at the same time', research"
tier: STANDARD
---
# 1933 - net-merge: use Wi-Fi and a phone hotspot at once

From IMan, Sat 24 Oct 2026. Zaal shared it from r/BestGitHubRepos and asked for research.

## What it is

- **Repo:** github.com/rohit267/net-merge. MIT, open source, made 12 Oct 2026, about 2,050 stars by 24 Oct.
- **Does:** spreads your internet traffic across every connection you have (Wi-Fi, Ethernet, phone tether, mobile data). No account, no server, no VPN service.
- **Runs on:** Windows, macOS, Linux (tray app), Android 8+ (beta, no root).
- **How:** each new connection an app opens goes to one of your links; faster links get more. A link with no internet gets nothing new.

## The catch

**One connection never gets faster.** It only helps apps that open many connections at once.

| Helps | Doesn't help |
|---|---|
| Steam and big downloads with many parts | A single big file on one connection |
| Browsers loading many things | A live stream (Twitch, X Space) is mostly one connection |
| Cloud uploads like Drive, GitHub | Two connections through the same router |
| System updates | Anything when a VPN runs on the PC |

Also: mobile data keeps burning while it's on (watch the bundle), some sites log you out because your IP changes, and the builds aren't code-signed yet, so Windows shows a warning.

## For us

- **Good for:** Drive uploads of call recordings, music pack downloads, the MixZ library, catch-up after a storm cut the main line.
- **Not for the live set.** It won't make a stream steadier, and touching the network mid-live breaks the rule of not touching what carries sound.
- **Test plan:** off-air only. Install on this PC, add the phone hotspot, time one Drive upload with and without it, check the mobile data used.

## Source

- https://github.com/rohit267/net-merge
- Post: https://www.reddit.com/r/BestGitHubRepos/comments/1xcbm55/

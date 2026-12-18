---
topic: media
type: research
status: research-complete
last-validated: 2026-11-12
related-docs: 599b, 969, 1310, 1425, 2153, 2189, 2453, 2454, 2470
original-query: "Research gm farcaster. Make a zm farcaster where we opensource and review the gm farcaster toolkit and everything they have done for media" (Zaal, DM, 12 Nov 2026, after watching GM Farcaster ep400)
tier: STANDARD
---

# 2474 - GM Farcaster reviewed, and ZM Farcaster: the ZAO version, open source

> **One line:** GM Farcaster is two people, a Google Meet and OBS, three mornings a week since September 2023, now at 400 episodes with 18k channel followers. The toolkit they open sourced is a playbook (free to remix), a pay-per-call knowledge API over their transcripts (MIT, x402, $0.02 a query) and a $20 "read my line on air" API. Everything else is paid tools glued together. Verdict: **USE the playbook as our checklist, COPY the knowledge API and the on-air shoutout on top of what ZAO already records, SKIP the token, and launch ZM Farcaster as a 21 minute show in the slot we already hold.** ZM is already our media brand (doc 2153), so the show is ZM, on Farcaster.

Read on 12 Nov 2026: gmfarcaster.com (home, apis, warpee, shoutout, network, cef, ep400), the media kit, Adrienne's playbook and FAQ and GMFC101 build post on Paragraph, npm for the two MCP packages, the bankrbot skill. Numbers are theirs unless marked. Source tags like [S3] point to the list at the end.

## What GM Farcaster is, in numbers

| | |
|---|---|
| Started | September 2023, "the first and longest-running Farcaster podcast" [S4] |
| Episodes | 400 as of 10 Nov 2026 (ep400, "400 Episodes, ZeroShadow and One Very Purple Goodbye") [S7] |
| Format | Live news show, Mon Wed Fri 8:30 AM Eastern; started at 21 minutes ("one cup of coffee"), the nav now says 29 Minutes of News [S2][S1] |
| Hosts | Adrienne (ex enterprise SaaS developer) and Nounish Prof (entrepreneurship professor, full time on the show) [S2] |
| Audience | 18k+ channel followers, 1.5k to 2k viewers a typical episode, 1.5k+ podcast subscribers, 1k+ newsletter subscribers (media kit, March 2026) [S4] |
| Reality check | Zaal's screenshot of ep400 on YouTube: 60 views, 1 like, one day after air. The live room and the Farcaster miniapp carry the audience, not YouTube. |
| Stack at launch | Google Meet for the call, OBS to stream, Unlonely.app for the stream and chat, Zora to mint each episode, Spotify for the podcast RSS [S2] |
| Stack now | Live on YouTube, X, their own Farcaster miniapp and Spotify; episodes collectible on Pods.media; newsletters on Paragraph; membership on Hypersub [S4] |
| Money | Sponsor tiers: Premier Network 2 ETH a month (3 month minimum), Spotlight 1 ETH a month, single show from 0.16 ETH, event from 1 ETH, On-Air Shoutout $20 USDC by API [S4] |
| Side job | Steward of the Clanker Ecosystem Fund: $112,000 over 42 projects in 3 rounds, paid from a 20 percent cut of Clanker protocol fees [S8] |

## Everything they have done for media (the inventory)

| Piece | What it is | Open? |
|---|---|---|
| The show | 400 live episodes, Farcaster news, three mornings a week | Episodes are CC-BY: reuse and remix with a link back [S1] |
| Network shows | The Hub, Vibe Check, Here for the Art, special events (DevConnect, FarCon Rome and NYC, Farcaster Batches builder days) [S4][S9] | No |
| Newsletters | GM Farcaster Weekly and 29 Seconds of Farcaster, both on Paragraph, pushed into the Farcaster feed [S3] | No |
| Channel | /gmfarcaster, their home page before they had a website; links, follower count, who may post [S3] | n/a |
| Private group chat | The inner circle; previews and early feedback [S3] | No |
| Miniapp | Watch the live stream inside Farcaster, push notifications for new episodes, a "cast that you're watching" button. Live viewership up about 25 percent after launch [S3] | No code published |
| AI bot | GMFC101 (2025): Deepgram transcripts, 500 character chunks, OpenAI embeddings, Pinecone, Neynar webhook, GPT-4 answers, hosted on Render, about $60 a month all in. Now Warpee.eth, trained on every transcript in the network [S5][S1] | Build post is public; the code link in the playbook (atenger/Farcaster-101-API, Apache-2.0) did not resolve on 12 Nov [S3] |
| Knowledge API | Warpee: one endpoint, POST /v1/query on api.gmfarcaster.com, citation-backed answers with timestamps. $0.02 USDC a call, paid by x402 on Base or MPP on Tempo, no API key. MCP server `npx -y gmfarcaster-mcp`, plus a Claude skill [S6] | Yes: MIT, github.com/atenger/gmfarcaster-api, npm gmfarcaster-mcp 0.3.0 updated 10 Nov 2026 [S10] |
| On-Air Shoutout | POST /v1/shoutout, 280 characters, $20 USDC, read live on the next show or refunded. MCP `gmfarcaster-shoutout-mcp`, skill onair-shoutout [S11] | Yes: same repo, MIT, npm 0.3.0 [S10] |
| Claude skill | bankrbot/openclaw-skills/gmfarcaster: a Python x402 buyer that only pays when the 402 challenge matches Base, canonical USDC, their wallet and a max price [S12] | Yes |
| Mints | Pods.media since season 3; Zora, Highlight and Rodeo tried for episodes, clips, art and sponsor receipts [S3] | n/a |
| Membership | Hypersub "Cup o' GMFC" [S1] | n/a |
| Token | $CastOut via Clanker, for the CastOut game. Positioned as engagement, not revenue [S3] | n/a |
| Games | CastOut (survivor style, May 2025, nine episodes), Lil Poker Fridays, weekly live trivia [S4][S9] | No |
| Farcaster 101 | A 12 part onboarding course for brands and new users [S4] | Transcripts public |
| Events | ETHDenver karaoke brunch, FarCon meetups [S4] | n/a |
| The playbook | "The Farcaster Playbook for Media Companies": four building blocks (channel, group chat, miniapp, AI assistant), the tools, the lessons [S3] | Yes, "use, remix, or reach out" |
| Media kit | Audience numbers, sponsor prices, guest prep guide, contact [S4] | Public |
| Shop | gmfarcaster.shop: mugs, tees, caps [S1] | n/a |

Read: the "toolkit" Zaal heard about is three things, the playbook, the knowledge API and the shoutout API. The FAQ promised "a toolkit or playbook so others can host their own shows" [S2]; the playbook is that promise kept, the APIs are the only code.

## The review: what holds and what is thin

**Holds**
- Cadence beat production. Same three mornings for three years, a call and OBS. Nobody waited for a studio. [S2]
- The archive became a product. 300+ transcripts fed a bot, then an API people pay for by the call. The back catalogue is the moat, not the live numbers. [S5][S6]
- The miniapp was the growth move: notifications straight into the feed, plus 25 percent on live views. [S3]
- Pay-per-call with no accounts. x402 means an agent can buy an answer or a sponsor read with no sales call. The shoutout is $20 and refunds itself if it never airs. [S11]
- Lessons in their own words: own the channel, build for return visits, go easy on notifications, depth over size, make audio searchable, move early. [S3]

**Thin**
- Open source is mostly the write-up. No miniapp code, no bot code we could pull today (the Farcaster-101-API link is dead), no stream or production kit. [S3]
- YouTube is weak (60 views on ep400 a day in, per Zaal's screenshot) against 1.5k to 2k claimed per live episode. The audience is inside Farcaster.
- The token did what tokens do. $CastOut was a game chip; Zaal's own token from the Clawd larva experiment "dumped to oblivion" (DM, 12 Nov). Nothing here argues for a show token.
- The API numbers disagree with themselves: the site says $0.02 a query, the skill says about $0.005. Fine for them, a warning for us: pin the price in the client, as their skill does. [S6][S12]

## ZM Farcaster: the ZAO version

ZM is ZAO Media (doc 2153): one home for everything ZAO puts out and gets featured on. ZM Farcaster is the show. Map each GM piece onto what ZAO already has:

| GM piece | ZAO already has | ZM Farcaster move |
|---|---|---|
| Three mornings a week, 21 minutes | WaveWarZ Quick BattleZ Mon Wed Fri 9 PM Eastern on X Spaces, Sunday main events | A 21 minute ZM show on the same three days, morning Eastern, Farcaster news through the ZAO lens: music, battles, onchain |
| Channel as home | /zao (and the WaveWarZ channel) | Pin the show schedule and the newsletter in /zao; membership setting so only hosts post episodes |
| Private group chat | ZAO + IMAN, the fractal groups, Discord | A Farcaster group chat for the people who show up every episode |
| Miniapp with live stream + notifications | WaveWarZ miniapp spec (doc 1425), Snap builder contact (doc 2470) | TEST a ZM miniapp: watch live, "I'm watching" cast, one notification per episode |
| AI bot on transcripts | RewindZ already records and recaps X Spaces (spaces-recap), ZOE reads the vault, ZAOresearch has about 2,400 docs | COPY Warpee: index Space transcripts + ZAOresearch, answer with timestamps as @zm or through ZOE |
| Knowledge API, x402 | Paragraph x402 research (doc 352), Empire Builder, Base wallets | COPY: one POST endpoint over the same index, $0.02 a call, MCP server published on npm; the first paying customer is our own agents |
| On-Air Shoutout | WaveWarZ already reads sponsor lines live (LitStudio on 11 Nov) | COPY: $20 USDC read on the next WaveWarZ Space or ZM show, refund if it never airs; the Sparkz free hat as the receipt (doc 2410 ladder) |
| Newsletter on Paragraph | zaoonparagraph, Year of the ZABAL daily, WaveWednesday recap | Already there; add the show's recap as a section, not a new letter |
| Mints on Pods | Nothing live | TEST one episode on Pods.media; skip if under 10 collects |
| Hypersub membership | Sparkz hats, Respect | SKIP Hypersub; a paid Sparkz hat is the membership |
| Token | Zaal's rule: no new token before the hat ladder (doc 2410) | SKIP |
| Games | WaveWarZ is the game; ZABAL Gamez | Nothing new |
| Farcaster 101 | ZAO101 exists as a folder and a site | Record it as a 12 part series on the show, one lesson per Friday |
| Media kit | Press kit (doc 1296), outreach playbook (doc 1310) | Publish a one page ZM media kit with the same four sponsor tiers, priced in USDC |
| Clanker fund steward | Nothing | SKIP, that is their lane |

**The open source part Zaal asked for.** One repo under ZAODEVZ, `zm-farcaster`, with:
1. `docs/review-of-gm-farcaster.md`: this doc, cut to the inventory and the lessons, with the links.
2. `playbook/`: our version of their playbook, written for a music DAO: the channel, the chat, the miniapp, the bot, the show rundown, the sponsor read.
3. `api/`: the knowledge endpoint and the shoutout endpoint, x402 on Base, MIT, with the MCP server and a Claude skill, mirroring their shape so anyone who integrated theirs can point at ours.
4. `recap/`: the Space recorder and recap that RewindZ already runs, cleaned for release.
5. `miniapp/`: the live watch page, once it passes the test.

What stays private: the vault, ZOE's prompts, keys, the sponsor list.

## The show, one page

- **Name:** ZM (ZAO Media), the Farcaster morning show. "zm" is already how Zaal says good morning.
- **When:** Mon Wed Fri, 21 minutes, a morning Eastern slot that does not fight the 9 PM battles.
- **Where:** live on a Farcaster stream surfaced by the miniapp, mirrored to X and YouTube by OBS. If Farcaster-native streaming is not ready on day one, start on an X Space the way WaveWarZ does and move when the miniapp is live.
- **Rundown:** 3 minutes Farcaster news, 5 minutes music onchain (battles, drops, Sparkz), 5 minutes one builder or artist, 5 minutes the room, 3 minutes the plug (newsletter, shoutout, next show).
- **Hosts:** Zaal plus one rotating co-host from the ZAO community; IMan runs the board and the bot.
- **Every episode leaves behind:** a transcript in the index, a recap section in the newsletter, a 60 second clip, one notification.

## First two weeks

1. Day 1: pin the schedule in /zao, open the group chat, post "ZM Farcaster, three mornings a week, starts Monday".
2. Day 2 to 3: run the first show on the WaveWarZ stack as is. OBS, one call, 21 minutes, hard stop.
3. Day 4 to 7: point spaces-recap at the show, publish the transcript, wire the recap into the Thursday newsletter.
4. Week 2: knowledge endpoint over Space transcripts + ZAOresearch, x402, $0.02, MCP on npm. Test with our own agents before anyone else.
5. Week 2: shoutout endpoint, $20 USDC, first read on a WaveWarZ Wednesday.
6. Week 3: miniapp test, one notification per episode, measure live views before and after.

## Verdict

**USE** the playbook as the checklist and credit them. **COPY** the knowledge API and the on-air shoutout, same shape, MIT, on our own transcripts and research. **TEST** the miniapp and one Pods mint. **SKIP** a show token, Hypersub and the Clanker fund lane. **BUILD** `zm-farcaster` as the open repo and run the show from week one on the stack WaveWarZ already uses.

Three calls for Zaal: the morning slot, the co-host, and whether the first episode goes out on Farcaster or on an X Space.

## Sources

- [S1] gmfarcaster.com home, hosts, shop and social links. Read 12 Nov 2026.
- [S2] GM Farcaster FAQ, paragraph.com/@adrienne/gm-farcaster-faq. Read 12 Nov 2026.
- [S3] The Farcaster Playbook for Media Companies, paragraph.com/@adrienne/the-farcaster-playbook-for-media-companies. Read 12 Nov 2026.
- [S4] GM Farcaster Media Kit, mediakit.gmfarcaster.com (numbers as of March 2026). Read 12 Nov 2026.
- [S5] How I Built GMFC101, paragraph.com/@adrienne/how-i-built-gmfc101-a-farcaster-ai-agent-trained-on-video-content-without-eliza. Read 12 Nov 2026. Already lifted in doc 599b.
- [S6] gmfarcaster.com/warpee and gmfarcaster.com/apis. Read 12 Nov 2026.
- [S7] gmfarcaster.com/episodes/ep400, 10 Nov 2026, and Zaal's YouTube screenshot of it (DM, 12 Nov).
- [S8] gmfarcaster.com/cef. Read 12 Nov 2026.
- [S9] gmfarcaster.com/network. Read 12 Nov 2026.
- [S10] npm: gmfarcaster-mcp 0.3.0 and gmfarcaster-shoutout-mcp 0.3.0, MIT, both updated 10 Nov 2026, repository github.com/atenger/gmfarcaster-api.
- [S11] gmfarcaster.com/shoutout. Read 12 Nov 2026.
- [S12] github.com/bankrbot/openclaw-skills/tree/HEAD/gmfarcaster, SKILL.md. Read 12 Nov 2026.
- Related ZAOresearch: 599b (GMFC101 stack), 969 (zaalcaster), 1310 (media outreach), 1425 (WaveWarZ miniapp), 2153 (ZM, ZAO Media), 2189 (Paragraph growth), 2453 (tutorial video script), 2470 (Snap builder).

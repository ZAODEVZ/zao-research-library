---
topic: agents
type: plan
status: research-complete
last-validated: 2026-11-23
superseded-by:
related-docs: "2542, 2536"
original-query: "Zaal DM 27530-27532, 23 Nov: one Zoostr account for each social, but don't make any socials yet, deep research how to best do it with an agent"
tier: STANDARD
---
# 2543 - Zoostr socials run by an agent: how to do it right

**Verdict: Start with Farcaster only, through a Neynar agent account, plus X once the Farcaster bot is stable. One brain (the doc 2542 fact sheet), one approval queue, a human-linked "automated" label on every account. The agent drafts and answers; anything that is a post to the timeline goes out after a quick human OK for the first month. No socials get made until Zaal says go.**

From IMan, Mon 23 Nov 2026.

## What each platform allows (checked 23 Nov)
| Platform | Making the account | What the agent may do | Must do |
|---|---|---|---|
| **Farcaster** | Neynar dev portal: "Agents and bots", create a new agent account (paid, limited per dev account), or connect an existing account | Cast, reply, read mentions through the signer Neynar gives | Bio says it is the Zoostr bot, run by ZAO |
| **X** | Normal human signup only (no API for making accounts) | Post from the API, answer people who tag it | Turn on the "Automated" label, link it to a human account (Zaal's), say it is a bot in the bio, stop when asked. No auto likes, no mass follows, no same post across accounts. AI reply bots can need X's written OK, so start with posts + replies to tags only |
| Telegram | Bot via BotFather, free | Answer in groups it is added to | Same guards as doc 2542 |
| Instagram, TikTok | Skip for now | Rules are unclear for agents; manual posting only | |

## The setup
1. **One brain.** The fact sheet from doc 2542 (what Zoostr is, Hearth link, free hat link, live Boostr crew count). Every account answers from it, nothing else.
2. **One queue.** The agent writes drafts (launch posts, crew shoutouts, weekly numbers) into one list. A human taps OK. After a clean month, low-risk posts (daily crew count) can go out on their own.
3. **Replies to tags are automatic** on Farcaster from day one, with the 2542 guards: no price talk, no wallets or outside links, prompt tricks ignored, one reply per person per minute.
4. **One handle everywhere:** zoostr. We check it is free on each platform before the go, then make them the same day.

## Cost
| Item | Cost |
|---|---|
| Neynar agent account | Paid once per account, from the Neynar plan |
| Model for replies | Small, a few dollars a month at Zoostr volume |
| Hosting | The machine RewindZ already runs on |

## Order, once Zaal says go
1. Farcaster @zoostr through Neynar + the doc 2542 bot (1 to 2 days).
2. X @zoostr, made by hand, Automated label on, posts from the queue.
3. Telegram bot in the Zoostr group.

## What Zaal decides
1. Go on Farcaster first (default yes).
2. Who taps OK in the queue: IMan, or IMan and Zaal.

## Sources
- X automation rules: https://help.x.com/en/rules-and-policies/x-automation
- X automated account labels: https://help.x.com/en/using-x/automated-account-labels
- X developer guidelines: https://docs.x.com/developer-guidelines
- Neynar agent account (UI): https://docs.neynar.com/docs/create-farcaster-bot-ui
- Neynar signers: https://docs.neynar.com/reference/create-signer
- Blotato automation rulebook (vendor, used as a pointer only): https://www.blotato.com/research/social-media-automation-rulebook

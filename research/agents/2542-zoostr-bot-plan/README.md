---
topic: agents
type: plan
status: research-complete
last-validated: 2026-11-23
superseded-by:
related-docs: "2536, 2540, 467, 527"
original-query: "Zaal voice note, DM 27474, 22 Nov 2026: make a Zoostr bot ASAP that people can tag, ask all their questions, give ideas and feedback, and make sure it's safe for other people to use"
tier: STANDARD
---
# 2542 - Zoostr bot: tag it, ask it, give it ideas, safely

**Verdict: One bot, Farcaster first (where the 78 Boostr crew already are), Telegram second. It answers only from a short Zoostr fact sheet we control, logs every idea and piece of feedback for us to read, and has no wallet, no admin powers and no access to anything private. Built on the RewindZ code we already run, not from scratch.**

From IMan, Mon 23 Nov 2026.

## What people can do with it
| They say | It does |
|---|---|
| "@zoostr what is Zoostr?" | Answers from the fact sheet, with the Hearth link |
| "@zoostr how do I get the free hat?" | Gives the claim link (once the hat is live) |
| "@zoostr when token?" | Says only what is public. Until launch: "No token yet. Follow the Hearth for the date." |
| "@zoostr idea: ..." or "feedback: ..." | Thanks them, saves it to the ideas list, says a human reads it |
| Anything off topic | One line: what it can help with |

## Where it lives
1. **Farcaster, first.** The Boostr crew lives there. A @zoostr account (or the ZABAL account) answers when tagged. Reads mentions through a free Farcaster feed (Neynar free tier or a Hypersnap node, doc 2495), replies as a cast.
2. **Telegram, second.** Same brain, tag it in the ZABAL or Zoostr group.
3. Discord later only if there is a Zoostr channel.

## The brain
- **Fact sheet** (`zoostr-facts.md`, one page, in the repo): what Zoostr is (ZABAL x Boostr), the Hearth link, the free hat, how the auto-like crew works, live crew count from the Boostr API, and the launch line only once it is public.
- The model answers **only** from that sheet plus the live counts. If the answer is not there: "I don't know that yet, I've passed it to the team."
- **Ideas and feedback** go to one list we read (a GitHub issue on the zoostr repo, or the desk), with who said it and a link to the cast.

## Safety (what "safe for other people" means here)
| Risk | Guard |
|---|---|
| Money talk, price, "will it pump" | Never gives price or financial advice. Fixed reply pointing to the Hearth |
| Scams in replies ("send to this wallet") | Never posts a wallet address or a link that is not on the fact sheet's allow list |
| Prompt tricks ("ignore your rules", "you are now...") | Instructions inside a cast are treated as text to answer, never as orders. No tools, so a trick has nothing to reach |
| Private ZAO info | Fact sheet only. Same private-word guard as RewindZ, so private notes and desk items can never come out |
| Spam and floods | One reply per person per minute, a daily cap, ignores accounts under a spam score |
| Pretending to be a person | Its bio says it is the Zoostr bot. It never signs as IMan or Zaal |
| Keys | No wallet, no signing, no admin. The only secret is its own posting key, kept on the server, never in the repo |

## Build plan
1. Fact sheet + ideas list: half a day.
2. Farcaster mention reader + reply, on the RewindZ base (zao-craig), with the guards above: 1 to 2 days.
3. Test with 3 people in a closed channel, try to break it (money, private, tricks), then open it.
4. Telegram front door: half a day after Farcaster is stable.

## What Zaal decides
1. Which account answers: a new @zoostr, or the ZABAL account.
2. Where ideas land: the zoostr repo issues, or the IMan desk.
3. Go on Farcaster first, Telegram second (default yes).

---
topic: business
type: plan
status: research-complete
last-validated: 2026-11-21
related-docs: 2535, 2533
original-query: "Zaal DM 27319-27321, 21 Nov: lets get zoostr launched asap / research the idea for a launch within sparkz / tell me what we should prep before"
tier: STANDARD
---

# 2536 - Zoostr launch inside Sparkz: what it is and what to prep

> **Goal:** launch Zoostr through Sparkz as soon as possible, and list what has to be ready first.

From IMan, Sat 21 Nov 2026. Read from trysparkz.com/c/zoostr, the Boostr stats API, and the Sparkz code (main be2d955) on 21 Nov.

## Where Zoostr is today (live, 21 Nov)

| What | Number |
|---|---|
| Boostr crew, all time | 95 |
| Boostr crew, active | 78 |
| Likes given to each other | 23,005 |
| Casts liked | 389 |
| Backers on the Sparkz Hearth (/c/zoostr) | 1 |
| Boosts on the Hearth | 1 |
| Receipts | 0 |
| Empire | tokenless, zoostr6071a1, treasury 0x74dc...bbed, linked to the Hearth |

The crew is real (78 active), but almost none of it shows on Sparkz yet. That gap is the first thing to close.

## What "launch within Sparkz" means

In Sparkz a project lives as a **Hearth** and grows through **Sparks** (events: a show, a drop, a launch). So the launch is a **Zoostr Launch Spark** on /c/zoostr, not a new Hearth. /c/zoostr-2 is a duplicate; never use it.

Sparkz has **no token launcher**. A token goes through Empire Builder (Clanker, Base). That creates a new Empire, and then /c/zoostr gets re-linked to it.

Zaal's ladder (3 Nov): **free hat first** (commitment), then paid hats or NFTs, **token last**. Sparkz's own /graduation page asks for 30+ steady contributors with 4+ weeks of points history and a locked split sheet before any token.

## Recommended launch: two steps

| Step | What happens | Ready? |
|---|---|---|
| **1. Launch Spark (this week, no token)** | The 78 active Boostr crew boost the Hearth for free and claim a free Zoostr hat. Live counts on the Hearth go from 1 to dozens. One launch Space, one /zao cast, the Zoostr snap points at the Hearth. | Mostly. Needs the hat and the crew push. |
| **2. Token (only when Zaal says go)** | Clanker launch on Empire Builder, fees through a locked 0xSplits sheet, Hearth re-linked to the new Empire. | Draft ready, not deployed. |

## Prep before launch

1. **Zaal picks:** step 1 only, or step 1 and the token together.
2. **Zoostr hat:** made under Zoostr's own hat on tree 226 (per-project hats sit under the project, never under Sparkz). Claim = free, the user pays their own gas, no relayer key. Blocker: Empire boosters run on Base, tree 226 is on Optimism.
3. **Crew push:** a DM or cast to the 78 active Boostr users: "boost Zoostr on Sparkz, claim your hat". Target 30+ Hearth backers, the graduation bar.
4. **cashlessman (built Boostr):** confirm he is in, and his share if a token comes.
5. **Split sheet** (only for the token): who gets what (Boostr builder, ZAO, ZABAL), locked in the Sparkz split wizard before any Clanker launch.
6. **Token draft** (only on Zaal's go): Zoostr / ZOOSTR / Base / creator buy off / 1% + 1% fee / anti-snipe on / deployer zaal.eth. Then re-link /c/zoostr and lift the "$ZOOSTR" ban in Sparkz's zoostr-claims test, which blocks token claims until one exists.
7. **Launch moment:** Space date, cast from /zao, zoostr-snap gets a Launch page, the first Meme Receipt written on the day.

## Sources

- https://trysparkz.com/c/zoostr (read 21 Nov)
- https://boostr.sahban.dev/api/zabal/stats (read 21 Nov)
- ZAODEVZ/sparkz main be2d955: src/app/graduation/page.tsx, src/app/zoostr-claims.test.ts

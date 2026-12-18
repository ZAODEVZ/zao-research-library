---
topic: community
type: research
status: research-complete
last-validated: 2026-11-11
related-docs: 2404, 2457
original-query: "prep boston sportz dao for the zao sparkz project. want it to be ready in february for spring training for redsox!" (Zaal, iman-desk #186, 10 Nov 2026)
tier: STANDARD
---

# 2462 - Boston Sportz DAO on Sparkz: prep for Red Sox spring training 2027

> **One line:** Boston Sportz DAO can be on Sparkz well before the first spring game (listed for 21 Feb 2027) if it starts the way every ZAO project on Sparkz starts: a page, a free hat, and one real event, with no token. The one event that fits the idea "put fans in seats" is a small group of fans sent to one game. Three things need Zaal's word before any building: the name and marks, how seats are paid for, and who runs it.

Read on 11 Nov 2026 from Zaal's own messages, the Sparkz repo and public pages. Source numbers like [S2] point to the list at the end. Nothing was built and nothing was posted.

## What Zaal has said

- **8 Sept 2025**, in a community chat: "I want to launch something", "Boston sports", then: "$BSD (Boston Sports DAO) is a community-owned, fan-powered governance token designed to put Red Sox Nation, and all Boston sports fans worldwide, into seats. Literally." [S1]
- **10 Nov 2026**, desk #186: prep it for the Sparkz project, ready in February for Red Sox spring training. [S1]
- **Rules since then that shape it:** a project starts as a Hearth and a Spark is an event that grows it (4 Nov); first a free hat, then paid hats or NFTs, token last (3 Nov); no token before a tokenless start with 50 to 100 people (7 Nov); users never hand us a key (4 Nov); he wants launcher options other than Clanker (11 Nov). [S1]

So the 2025 pitch led with a token. Under his own later rules, the 2027 version leads with people and one event, and the token is the last step, if ever.

## The dates

| Date | What | How sure |
|---|---|---|
| 21 Feb 2027 | First home spring game at JetBlue Park, Fort Myers, against the Twins | From a ticket resale listing, time not set [S2] |
| 22 and 27 Feb 2027 | Home games against the Cardinals and the Braves | Same listing [S2] |
| 21 Mar 2027 | Last spring game in Florida | Reported from the league's schedule release [S3] |
| Not posted | Day pitchers and catchers report; the team's own 2027 page says to check back later | [S4] |

One caution: the schedule was released during labor uncertainty in baseball, so the dates can move. [S3] Plan for the first game, and keep the event able to shift to a later one.

## What "ready in February" can mean

**Step 1: the Hearth (by mid December).** A Boston Sportz DAO page on Sparkz. It is one row in the same seed list that holds ZAO DEVZ, ZABAL, CoC ConcertZ and ZAO Festivals: name, a two-line bio, type culture, status spark. [S5]

**Step 2: the free hat (by mid January).** "Boston Sportz DAO Member", free to claim. It sits under the project's own hat, not under Sparkz (Zaal's 4 Nov rule). It is the sign-up and the count toward 50 to 100 people.

**Step 3: the first Spark (the event, 21 Feb or a later game).** "Seats for spring training": the community sends a small group of fans to one game. Spring tickets were listed from about USD 64 on resale [S2], so ten seats is in the hundreds of dollars, not thousands. Members with the hat vote on who goes, or seats go by draw. Photos and a recap come back to the page.

**Step 4, later and only on Zaal's go:** a paid hat or NFT that funds the next seats, then a token.

Work back from 21 Feb: page and bio agreed by mid December, hat live by mid January, seats bought and the group picked by 7 February.

## What others did

| Group | What they did | What it shows |
|---|---|---|
| Krause House (basketball) | Raised 1,000 ETH in Nov 2021 selling membership tickets as NFTs; the vote token was said to carry no financial value | Membership first, vote second. They never bought a team [S6] |
| WAGMI United (football) | Bought Crawley Town FC; NFT holders got merchandise, events and a say | Owning the club made the perks real, and cost millions [S7] |
| Links DAO (golf) | Two NFT tiers with different voting weight | Simple tiers work [S7] |

These sources are from 2021 to 2022; where each group stands today was not checked. The common lesson: the ones that kept people gave them something real to attend. Seats at a game is that, at a size we can afford.

## Risks

- **Names and logos.** "Red Sox", "Red Sox Nation", the logos and the team colours used as a brand belong to the club and the league. We can say fans go to Red Sox games. We cannot brand the project with their marks or sell anything carrying them. "Boston Sportz DAO" as a name uses only a city and a word.
- **Tickets.** Buying seats and giving them to members is ordinary. Reselling them, or selling a product whose price includes a seat, runs into the ticket terms and, in some places, resale law. Give seats, do not sell them.
- **Pooled money plus a token.** A token sold with the promise that the pool buys seats for holders looks like an investment. That is the strongest reason to keep the token last and to fund the first seats from a sponsor or a plain payment.
- **One sport, one season.** "Boston sports" is four big teams. Starting with baseball in February is right; the page should not read as baseball only.
- **Who runs it.** A Boston project needs someone in or near Boston, and someone in Fort Myers on the day.

## Draft for the Sparkz seed list

Not committed anywhere. For Zaal to edit.

```js
{
  slug: "boston-sportz-dao",
  type: "culture",
  name: "Boston Sportz DAO",
  bio: "Boston fans putting Boston fans in seats. First stop: spring training 2027. Join free, vote on who goes.",
  status: "spark",
  metadata: { entry_point: "culture", zao: true },
}
```

The token rail field is left out on purpose until Zaal picks a launcher.

## Open questions for Zaal

1. Name: "Boston Sportz DAO" with the Z, and is BSD still the short name?
2. Who pays for the first seats: a sponsor, ZAO, or a paid hat?
3. Which game, and is anyone from the community in Florida in late February?
4. Who is the lead for it day to day?
5. Is the hat under a new Boston Sportz DAO hat in tree 226, and who makes that hat?

## Sources

- [S1] Zaal's messages (community chat 8 Sept 2025; DM 3, 4 and 7 Nov 2026; ZAO DEVZ 11 Nov 2026) and iman-desk #186
- [S2] SeatGeek, Red Sox home schedule, read 11 Nov 2026: https://seatgeek.com/boston-red-sox-tickets/schedule?schedules=home
- [S3] Roundtable, Red Sox 2027 spring training schedule: https://roundtable.io/sports/mlb/red-sox/news/boston-red-sox-announce-2027-spring-training-schedule-but-will-it-matter
- [S4] Red Sox spring training page: https://www.mlb.com/redsox/spring-training/
- [S5] Sparkz repo, scripts/seed-zao-projects.mjs: https://github.com/bettercallzaal/sparkz
- [S6] Krause House, membership and ticket sale: https://medium.com/krause-house-dao/membership-is-open-942bee3860ab
- [S7] Bankless DAO, "DAOs Give Fans a Sporting Chance": https://banklessdao.substack.com/p/daos-give-fans-a-sporting-chance

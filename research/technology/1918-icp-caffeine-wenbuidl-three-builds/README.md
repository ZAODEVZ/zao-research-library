---
topic: technology
type: research
status: research-complete
last-validated: 2026-10-20
superseded-by:
related-docs: "1916, 1917"
original-query: "Zaal ask: review this video (WenBuidl on ICP), research ICP and Caffeine AI, then pitch me 3 ideas on what we should build"
tier: STANDARD
---
# 1918 - ICP, Caffeine and WenBuidl: three things the ZAO could build

From IMan, Tue 20 Oct 2026. Zaal (DM 21230, 21231) sent the CloudCast episode "ICP App Turns One Sentence Into a Live Business | WenBuidl" (Chris Yost with Terry Igharoro, 19 Oct 2026, 12 min). Sources: the video (transcribed locally), caffeine.ai and its pricing pages, coverage of the Caffeine launch, Steve Strange's Caffeine app (strange-waves-wvn.caffeine.xyz).

## The video in plain words

- **WenBuidl** is "Shopify for service businesses" (Terry's words). You type one sentence ("drone footage for film and real estate in Nashville").
- In about 7 minutes it gives you, free: a **blueprint** (what you sell, to whom, the pitch), a **first experiment** with a scorecard ("ask 10 Nashville realtors if slow turnaround is killing their listings; 2 yes passes, 5 is the target"), and a **landing page on its own subdomain** (skyframe.wenbuidl.app), hosted on ICP. No canister addresses.
- Paid, you "turn the team on": agents for marketing (six ideas straight away, social posts, SEO pages), bookings (linked to Google, Apple or Outlook calendars), suppliers, and **invoices** (USDC by default, bank transfer, PayPal, Stripe later).
- Every business gets a **business certificate** recorded on ICP by Protcl (Terry's provenance network, which logs what the agents do) and mintable on **Base** as an NFT.
- What works: one sentence in, something real to share out, and a test that tells you if anyone wants it, before you build more.

## ICP in short

- Apps run as **canisters**: smart contracts that hold code, data and serve the web page itself. No separate server or host.
- The app pays for compute (cycles), so **users pay nothing and need no wallet**. Sign-in is Internet Identity, which is passkeys.
- Canisters can call normal web APIs and sign for other chains (Bitcoin, Ethereum and EVM chains like Base).

## Caffeine in short

- DFINITY's chat app builder. Describe the app, it writes and deploys it on ICP at `<name>.caffeine.xyz`, and you change it by chatting.
- Plans run on monthly credits, from a free tier up. Custom domains from the first paid plan; publishing to its App Market from the Studio plan. Stripe checkout built in. Code exports to GitHub.
- Our people already use it: Steve Strange's station site is a Caffeine app.

## Three builds for the ZAO

### 1. ZAO Artist Launch (artists)

WenBuidl, but for ZAO artists. An artist types one sentence ("Afro-trap from Livingstone, I battle on WaveWarZ"). They get:
- A page at `<artist>.thezao...`: bio, songs from Audius and WaveZStation, their Ignite station, booking form.
- A **first experiment**: "get 5 people to own your next song on WaveZStation this week", with a scorecard.
- Their **Play Rights signature** (Hats, doc 1916) as the certificate on Base, so the page shows they are cleared for MixZ.
- Bookings paid into a Split (doc 1917), so a collab is shared automatically.

Why us: we already have every piece (MixZ, WaveZStation, Hats, Splits, Ignite) but no front door that ties them together for one artist. First week: a Caffeine prototype with 3 artists (Steve Strange, Jango UU, IMan).

### 2. BCZ Launch Kit (money, first client)

The same flow sold as a BCZ Strategies offer. A client gives one sentence; inside a day BCZ hands back the blueprint, a first experiment, a live landing page on their own domain and the invoice set up. Fixed scope and price, so delivery takes hours, not weeks (desk #104 ideas 4 and 5).

Why us: it is BCZ's first-client line in the November plan, and it uses what ZAO already does daily (research, sites, agents). First week: run it on ourselves, ZAOstock 2027 and WaveWarZ Africa, and use those two as the case studies in the pitch.

### 3. ZAOstock 2027 sponsor room (money)

One app where a sponsor picks a package, pays by card (Stripe) or USDC into the ZAOstock subaccount on Splits, and gets a **sponsor certificate** minted on Base: proof of what they backed, shown on zaostock.com/live and the stream. Monthly packages for WaveWarZ and the /live sponsors row in the same app.

Why us: sponsors are line 1 of the November plan and the only one with a deck due date (6 Nov). The certificate gives a web3 sponsor something to post. First week: a Caffeine prototype with 3 packages and a test payment.

## Pick

Number 2 first if money comes first: it can bring a paying client this month and builds the kit that 1 and 3 reuse. Then 3 for ZAOstock 2027, then 1.

## Caution

- Caffeine apps run on DFINITY's platform and credits; keep the code exported to GitHub so we can move it.
- WenBuidl is new (episode out 19 Oct) and the business certificate is a paid feature; test it before we lean on Protcl.

---
topic: community
type: research
status: research-complete
last-validated: 2026-11-16
superseded-by:
related-docs: "1958 (In Process, ZAO Photo Mint), 2513 (Zoostr launch)"
original-query: Zaal DM 26483-26487, 16 Nov 2026 - research the @CryptosHaven post on Gleam + PermaTell Proof of Memory, dig into it, there's a repo too
tier: QUICK
---

# 2514 - Gleam wallet + PermaTell "Proof of Memory": keepsakes for meetups, Spaces and launch nights

From IMan, Mon 16 Nov 2026.

> **One line:** PermaTell (an alpha storytelling app on AO, by @TRue_JDHarmony / Arweave NY) added a "Proof of Memory" flow with the Gleam wallet: a community makes a digital keepsake for a moment (first meetup, an X Space, a launch night), the art and claim record live on Arweave, AO runs the claim rules, and people claim by signing with Gleam. For ZAO it is the right idea (keepsakes for fractal, Spaces, ZAOstock, the Zoostr launch) on the wrong chain for now: we already put photos on Arweave through ZAO Photo Mint, and our people hold Base wallets.

## The post (Haven, @CryptosHaven, 16 Nov 2026)

Joltzu Labs ambassador, builder of PermaRadar (flight tracking on Arweave). Says Gleam and PermaTell "just added a branch to the Arweave tree": Proof of Memory lets a community make a keepsake for a moment; Arweave stores the artwork and the claim record, AO runs the claim rules, you sign with Gleam. The pitch: someone opens Gleam the first time to keep a piece of a night, and then already has a permaweb wallet. Gleam is in beta on iOS, Android and desktop by invite.

## The repo: Gleam

| | |
|---|---|
| Repo | [skyf0xx/gleam-arweave-ao-hyperbeam-wallet](https://github.com/skyf0xx/gleam-arweave-ao-hyperbeam-wallet), MIT, TypeScript, created 14 Sept 2026, 6 stars |
| What | Wallet for Arweave, AO and HyperBEAM: Chrome extension, iOS, Android ([gleamwallet.app](https://gleamwallet.app/)) |
| Active | v1.47.0 released 16 Nov 2026, with a security audit doc in the same release |
| For apps | Implements the ArConnect `window.arweaveWallet` API, so existing Arweave apps work unchanged; `window.gleam` for a "Connect with Gleam" button; encrypt / decrypt so an app's data opens on any device |
| Hygiene | SECURITY.md, SCANS.md, gitleaks, semgrep configs in the repo |

## PermaTell

[permatell.permagate.io](https://permatell.permagate.io/), alpha, on AO, "captures the journey behind the creation" for creatives. 64 followers on X. Proof of Memory itself has no public docs or repo yet; the only public description is the post.

## For ZAO

| Moment | Keepsake idea |
|---|---|
| Fractal Mondays | A claimable keepsake per session for the people in the room |
| ZAO Spaces | "I was there" for big Spaces (a guest, a launch) |
| Zoostr launch night (doc 2513) | A launch-night keepsake for the first contributors |
| ZAOstock 2027 | One keepsake per act, claimed on site by QR (fits doc 2506 idea 17) |

**Verdict:** watch, don't build on it yet. Proof of Memory has no docs or repo, and it asks our people for a second wallet on a second chain. We already store on Arweave through ZAO Photo Mint (In Process, doc 1958) and claim on Base. If Proof of Memory ships docs, a one-night test at a fractal session is cheap. Run zaowire's security gate before cloning anything from it.

Sources: [Haven's post](https://x.com/cryptoshaven/status/2122304107050324473), [Gleam repo](https://github.com/skyf0xx/gleam-arweave-ao-hyperbeam-wallet), [gleamwallet.app](https://gleamwallet.app/), [PermaTell](https://permatell.permagate.io/), [AO and Arweave background (ar.io)](https://ar.io/articles/arweave-x-ao-computer-x-ar-io).

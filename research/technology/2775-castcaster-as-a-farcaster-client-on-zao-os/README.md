---
doc: 2775
title: Castcaster as a real Farcaster client, with ZAO OS doing the posting
date: 2026-12-07
source: Zaal, TG 7 Dec 2026, "We should make cast caster a legit client for farcaster. Add zaoos to it and we moving"
tags: [technology, farcaster, castcaster, zaoos, signers]
related-docs: 1924, 2485
---

# 2775: Castcaster as a real Farcaster client

> **One line:** Castcaster today only reads. ZAO OS already signs people in with Farcaster, gets posting rights through Neynar, re-checks those rights on every post and fans one post out to Farcaster, X, Bluesky, Telegram and Discord. **Plan: serve Castcaster from inside ZAO OS, so Castcaster is the client people see and ZAO OS is the engine. No second signer setup.**

## What each one is today (read 7 Dec 2026)

| | Castcaster (bettercallzaal/castcaster, private) | ZAO OS (bettercallzaal/ZAOOS) |
|---|---|---|
| Built as | Static site in `dist/`, served buildless on Vercel (castcaster.com) | Next.js app (zaoos.com) |
| Reads | Client directory, 10 design concepts, `/zao` channel feed from a saved snapshot, or a local read-only gateway to the Hypersnap node | Feeds through Neynar and the Hypersnap node |
| Writes | None. README: "does not sign, publish, react or join on a user's behalf" | Casts through Neynar managed signers (`/api/auth/signer`); `/publish` fans out to 5 networks, dry run on by default |
| Safety on writes | n/a | `write-authority.ts`: before every write, asks Neynar if the signer is still approved and is the session's FID; a revoked signer is refused |

How ZAO OS gets posting rights: the person signs in, ZAO OS asks Neynar for a signer, the ZAO OS app account signs the key request, and the person approves it in their own Farcaster app. The person's wallet keys never touch ZAO OS.

## Options

1. **Castcaster lives inside ZAO OS (recommended).** Move the Castcaster pages into ZAO OS as a route, and point castcaster.com at it. Sign in, posting, replies and likes reuse ZAO OS's existing routes and checks. One app account, one signer flow, one place to fix bugs.
2. **Castcaster stays separate and calls ZAO OS across sites.** Needs cross-site cookies and CORS on every write route. ZAO OS refuses cross-site writes on purpose, so this means weakening that. Not recommended.
3. **Castcaster gets its own signer stack.** A second app account and second set of write checks to keep in step. Twice the work for the same result.

## Build steps for option 1

1. Port `dist/` (directory, compare, favorites, the chosen design) into ZAO OS under `/castcaster`. No visual change.
2. Add Sign in with Farcaster and a compose box that call the existing ZAO OS routes. Feed, thread and profile reads come from ZAO OS instead of the snapshot.
3. Point castcaster.com at the ZAO OS project, so it opens on `/castcaster`.
4. Each step is a small PR through the normal grade.

## To check before building

- **Hypersnap.** Castcaster reads the `/zao` channel from our Hypersnap node; posts go out through Neynar to the main Farcaster network. A test post must be checked on both before we say posts show up everywhere.
- **Cost.** Neynar signers run on the plan ZAO OS already pays for; no new tool.

## Decisions for Zaal

1. castcaster.com opens Castcaster inside ZAO OS: yes or no.
2. Posting open to anyone who signs in, or ZAO members only.

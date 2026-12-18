---
topic: farcaster
type: research
status: research-complete
last-validated: 2026-10-26
superseded-by:
related-docs: "ZAOOS 2666, 010 (archive)"
original-query: "Zaal, DM 22310-22311: github.com/arf0nz0/hypersnap_stuff, 'Research'"
tier: STANDARD
---
# 1951 - hypersnap_stuff: the Hypersnap clients and apps list, and what ZAO does with it

**Verdict: WATCH the list, and ASK to be added once a ZAO app reads from Hypersnap. Nothing to install today. The one thing worth trying is Fatline's read-only node, and only if we want our own Farcaster/Hypersnap node; it rents at about 11 USDC a day, so not now. Zaal's doc 2666 (ZAOOS) still holds: do not migrate FID 19640.**

From IMan, Mon 26 Oct 2026.

## What the repo is

`arf0nz0/hypersnap_stuff` was made today (26 Oct, 18:29 UTC) by arfonzo (Farcaster FID 191503, core team at imgn). It has one real file: `clients_and_apps/README.md`, a hand-kept list of clients and apps that work with **Hypersnap**, Cassie Heart's fork of Farcaster's Snapchain, hosted on Quilibrium. No code, no license. Projects join by PR, alphabetical, 3 links max, and each says whether it is "pure Hypersnap". The list says plainly it does not vouch for anyone's security.

## What is on it (26 Oct)

| Project | What it is | Pure Hypersnap | Our read |
|---|---|---|---|
| Quorum | Quilibrium's official client, privacy first (quorummessenger.com) | Yes | The reference client |
| meowdy (unreleased) | arfonzo's own command-line and terminal client, "for terminals, scripting, agents" | Yes | Most interesting for our bots, once it ships |
| GenyCaster | Not filled in yet | TBC | Nothing to judge |
| warpcats and forkcaster | Web viewers for Farcaster profiles; forkcaster is MIT on GitHub (forkcaster_xyz) | TBC | Read-only viewers |

## Not on the list yet, but in the same space

- **Opencaster** (arcacomputer/opencaster, opencaster.org): a public browser client for Hypersnap, forked from Quorum Desktop, AGPL-3.0. Connect a custody wallet, it makes a scoped device key; it never asks for a recovery phrase.
- **Fatline** (jpfraneto/fatline, fatline.ink, MIT): your own Farcaster or Hypersnap read node and a client "in three commands". It rents a server paid in USDC on Base (about 11 USDC a day), or uses your own server or Docker. It also has a coin launchpad on Base. Its own status line: each command works alone; a full run by a stranger is untested.
- **hypersnap.org** (arcacomputer/hypersnapweb): docs and network info for node operators.

## What it means for the ZAO

1. **Our apps write through Neynar to Farcaster (FID 19640).** Hypersnap reads the same history, but doc 2666 found the new rules are a spec, not built yet, and migrated FIDs reject Ed25519-only messages. So: no change to ZAO OS, ZOE or the bots now.
2. **Getting listed is cheap visibility** with the Hypersnap builders. If a ZAO app (ZAO OS, WaveWarZ, Lwimbo's news, a ZAO client) can read from a Hypersnap node, a 3-line PR to this list puts it in front of them.
3. **meowdy is the one to watch for agents.** A scriptable terminal client could let ZOE or RewindZ post recaps without Neynar. Check again when arfonzo releases it.
4. **Retro claims close 31 Oct** (Cassie, via doc 2666). Members can check theirs with no sign-in at `api.hypria.app/api/snaps/<fid>`.

## Sources

- The list: https://github.com/arf0nz0/hypersnap_stuff/blob/main/clients_and_apps/README.md
- Hypersnap: https://github.com/farcasterorg/hypersnap
- Zaal's doc 2666 (ZAOOS PR 3930): https://github.com/bettercallzaal/ZAOOS/pull/3930
- Fatline: https://github.com/jpfraneto/fatline
- Opencaster: https://github.com/arcacomputer/opencaster
- hypersnap.org source: https://github.com/arcacomputer/hypersnapweb
- arfonzo's profile (forkcaster): https://warpcats.com/arfonzo
- Farcaster on "no token, the token talk is Hypersnap": https://www.bitget.com/news/detail/12560605366841

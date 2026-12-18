---
topic: farcaster
type: research
status: research-complete
last-validated: 2026-11-12
related-docs: 1921, 1951, 2409, 2415, 2454, 2470
original-query: "If you have input about what you want to see, do a lil' vibe coding, I'd love you to pick up the snap compute branch: https://github.com/farcasterorg/snap (fip-21-snap-compute) and see what you can do with it ... Research both of these" (Zaal, DM, 11 Nov 2026)
tier: STANDARD
---

# 2471 - Snap Compute (FIP-21): code that runs inside a Farcaster Snap, and whether ZAO should build on it

> **One line:** Snap Compute is a proposal to let a Farcaster Snap carry a small program that the *client* runs, so a button press needs no server. It lives on a branch in the community org (farcasterorg/snap, PR #1, open since April 2026, no reviews), after the official repo (farcasterxyz/snap) closed the same PR the day it was opened. Today only the branch's own emulator renders it; no production client does. Verdict: **TEST, do not build on it yet.** One evening in the emulator tells us if a WaveWarZ vote or a fractal respect tally works as a compute snap. Ship nothing on it until a real client executes 2.1.

Read on 11 and 12 Nov 2026 from both repos, the pull requests and the branch code. Running the example server was not done here (outside code is not run on this machine without a review), so the run recipe below is written from the repo, marked TEST. Source numbers like [S2] point to the list at the end.

## Where the code lives

| | farcasterxyz/snap | farcasterorg/snap |
|---|---|---|
| Who | The Farcaster team's repo [S1] | A community org that also hosts hypersnap, protocol and client-snapshot (created April 2026) [S2] |
| Stars, last push | 12 stars, pushed 9 Nov 2026 [S1] | 2 stars, pushed 29 Aug 2026, MIT, TypeScript [S2] |
| FIP-21 PR | #86, opened 8 Apr 2026, **closed the same day unmerged**, only a Vercel bot comment [S1] | #1, opened 8 Apr 2026 by CassOnMars (Cassandra Heart), **still open**, +25,297 lines, 124 files, 0 reviews, 0 comments; branch 4 commits ahead of main [S2] |
| Authors on the branch | | Bob Obringer 16 commits, Cass 3 [S2] |
| Spec text | | orgs/farcasterorg/discussions/21 (not readable through the API) [S2] |

Read: the official project did not take it. It lives on as the community org's branch. Zaal's line "pick up the snap compute branch and see what you can do with it" reads like the branch authors inviting builders; it is not a Farcaster roadmap item. Docs.farcaster.xyz/snap says nothing about 2.1 or compute today [S3].

## What it is, in plain words

A Snap today (spec 2.0) is a card with buttons; every press is a POST to the app's server, which sends back the next card. Snap Compute (spec "2.1") adds a `compute` envelope to the card: `bytecode` (base64url), `entrypoint`, `gas_limit`, `capabilities` (for example `user_state`) and `inputs`. The client runs the bytecode itself, so a press is instant and the server can be off. [S2]

- **SnapScript**: a small typed language (fn, let/var, if, maps, `@state_get` / `@state_set`, `@self_fid`, `@render`, `@ui_scene` / `@ui_update`) that compiles to **SnapVM** bytecode. [S2]
- **Two modes**: one-shot (the hello example is a per-user visit counter) and continuous at 60 Hz with a typed heap, `session.commit` checkpoints and a deterministic `session.seed`. Examples on the branch: bouncing ball, particles, sprites, a poll written in assembly, and a playable Asteroids with an on-canvas joystick. [S2]
- **Hub side**: new hyper.proto message types SNAP_REGISTER, SNAP_UPDATE, SNAP_EXECUTION (150 to 152) and root prefixes 55 to 57 for shared state, user state and session, so state is verifiable and can be re-executed on one shard. [S2]
- **Fallback**: the static `ui` card stays required, so a client without compute still shows something. [S2]

## What ZAO could do with it

| Idea | Why compute helps | Risk |
|---|---|---|
| WaveWarZ vote in the cast | Press, see the tally, no server round trip | Only the emulator shows it today |
| Fractal respect tally | Per-user state with `user_state`, verifiable on the hub | Same |
| MixZ mini game or "now playing" | The continuous mode and the Asteroids example prove a game loop runs | Same, plus no sound in the spec |

All three are also doable as plain 2.0 snaps with our server (the twitter-snap template in doc 2470). That is the honest comparison: compute saves the server and makes state verifiable, and costs us building on a branch nobody ships.

## How to test it (TEST, not run here)

1. Download the branch `fip-21-snap-compute` from farcasterorg/snap.
2. `npx tsx examples/compute-hello/server.ts`: no dependencies, compiles the SnapScript at start, serves on port 4444. [S2]
3. `pnpm install && pnpm --filter @farcaster/snap run build && pnpm --filter @farcaster/snap-emulator run dev`, open localhost:3000, enter `http://localhost:4444` and any FID. [S2]
4. Tests for the VM are in `pkgs/snap-compute` (`vitest`: bytecode, checkpoint, conformance, continuous, determinism, e2e, signing). [S2]
5. If the hello counter and the poll run, port the poll to a WaveWarZ battle (two options, one vote per FID) and time it against the same poll as a 2.0 snap.

## Verdict

**TEST.** One evening, by IMan, in the emulator. **Do not build a product on it** until a client people use (the Farcaster app, the Base app) executes spec 2.1, or the official repo takes the FIP. Watch: farcasterorg/snap PR #1 for reviews, docs.farcaster.xyz/snap for "2.1", and Cass or Bob posting a client that runs it.

## Sources

- [S1] github.com/farcasterxyz/snap: repo page and pull request #86. Read 11 Nov 2026.
- [S2] github.com/farcasterorg/snap: repo page, branch fip-21-snap-compute, pull request #1, `examples/compute-hello`, `pkgs/snap-compute`, hyper.proto changes. Read 11 Nov 2026.
- [S3] docs.farcaster.xyz/snap. Read 11 Nov 2026.
- Related: ZAOresearch 1921 and 1951 (hypersnap), 2409 (hypersnap proof-of-work token FIP), 2415 (snap token and Cassie), 2454 (Warpstack), 2470 (Sahban, the twitter-snap template).

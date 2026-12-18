---
topic: open-source-mmos-by-style
type: research
status: draft
last-validated: 2026-11-01
related-docs: [1992]
original-query: "Find me MMOs opensource best options and different styles" (Zaal DM 23156, 1 Nov 2026)
tier: standard
---
# 1993 - Open-source MMOs, best options by style
**Verdict:** Fork nothing big. Build ZAO worlds on Node/TypeScript kits: Reldens or RPG-JS for a ZABAL world, WorkAdventure for a ZAO hangout, and borrow from Kaetram and osu! for WaveWarZ.
From IMan, 1 Nov 2026

Doc 1992 covers server frameworks (Colyseus, SpacetimeDB, Nakama). This doc covers whole games and game kits. Stars, last push and licence checked on GitHub, 1 Nov 2026. "Live" means a push in the last 30 days.

Licence key: MIT, Apache and BSD are free to fork and sell. MPL and LGPL are fine if we share changes to their own files. GPL means our fork must stay open. AGPL means even a hosted server must publish its code. Commons Clause means no selling it as a service.

## 1. Fantasy MMORPG (3D)
| Project | What it is | Licence | Stars | Last push | Call |
|---|---|---|---|---|---|
| [Ryzom Core](https://github.com/ryzom/ryzomcore) | Full code of the commercial MMORPG Ryzom, still running since 2004. C++. | AGPL-3.0 (flag) | 476 | 2026-11-01, live | **SKIP**. Huge C++ codebase, AGPL, nothing in our stack. |
| [Veloren](https://github.com/veloren/veloren) | Voxel action RPG, open world, Rust. Public servers, weekly playtests. | GPL-3.0 | 7.7k | 2026-10-30, live | **WATCH**. Best-run open MMO project; learn from how they run community servers. Rust, not our stack. |
| [Reia](https://github.com/Quaint-Studios/Reia) | Action MMO in Godot plus Rust, early stage. | AGPL-3.0 (flag) | 985 | 2026-10-23, live | **SKIP**. Too early, AGPL. |
| [TrinityCore](https://github.com/TrinityCore/TrinityCore) / [AzerothCore](https://github.com/azerothcore/azerothcore-wotlk) | World of Warcraft server emulators, C++. | GPL-2.0 | 10.9k / 9.1k | 2026-10-31, live | **SKIP**. Need Blizzard's client, legal grey zone. |
| [rAthena](https://github.com/rathena/rathena), [Canary](https://github.com/opentibiabr/canary), [OpenMU](https://github.com/MUnique/OpenMU) | Server emulators for Ragnarok Online, Tibia, MU Online. | GPL / GPL / MIT | 3.6k / 666 / 1.3k | Oct 2026, live | **SKIP**. Same problem: someone else's game and art. |

## 2. Sandbox / voxel
| Project | What it is | Licence | Stars | Last push | Call |
|---|---|---|---|---|---|
| [Luanti](https://github.com/luanti-org/luanti) (was Minetest) | Voxel engine, Minecraft-style. Games and mods in Lua, anyone can host a server. | LGPL-2.1 engine, CC BY-SA media | 13.8k | 2026-10-30, live | **TEST**. Fastest way to stand up a ZAO block world tonight: host a server, add a stage mod, no code fork needed. |
| [Veloren](https://github.com/veloren/veloren) | See above, also voxel. | GPL-3.0 | 7.7k | 2026-10-30, live | **WATCH**. |

## 3. Browser / 2D MMOs and kits
| Project | What it is | Licence | Stars | Last push | Call |
|---|---|---|---|---|---|
| [Reldens](https://github.com/damian-pastorini/reldens) | Open MMORPG platform: Node, Colyseus server, Phaser client, admin panel, chat, items, combat. | MIT | 589 | 2026-11-01, live | **TEST**. Exact match to our stack and to doc 1992's Colyseus pick. Base for a ZABAL world. |
| [RPG-JS](https://github.com/RSamaium/RPG-JS) | TypeScript framework for a browser RPG or MMORPG from the same code, Tiled maps. | MIT | 1.7k | 2026-10-31, live | **TEST**. Cleaner TypeScript than Reldens; pick one of the two after a day each. |
| [Kaetram](https://github.com/Kaetram/Kaetram-Open) | 2D HTML5 MMORPG, extended BrowserQuest, Node/TypeScript. | MPL-2.0 | 752 | 2026-10-13, live | **USE** as reference. Read its server for zones, chat, quests; fine to copy ideas, keep their files open. |
| [BrowserQuest](https://github.com/mozilla/BrowserQuest) | Mozilla's 2012 HTML5 MMO demo. | MPL-2.0 code, CC-BY-SA art | 9.4k | 2023-07, archived | **SKIP**. Dead; Kaetram is its living version. |
| [Stendhal](https://github.com/arianne/stendhal) | Long-running 2D MMORPG, Java, plays in the browser. | GPL-2.0 | 706 | 2026-07-12 | **SKIP**. Java, slow updates. |
| [Phaser](https://github.com/phaserjs/phaser) + [Colyseus tutorial](https://github.com/colyseus/tutorial-phaser) | 2D game engine plus the official multiplayer starter. | MIT | 40.6k / 77 | 2026-08-21 / 2026-01-27 | **USE**. The building blocks under Reldens; the starter is the one-day WaveWarZ room prototype. |
| [Lance](https://github.com/lance-gg/lance) | Node multiplayer game server. | Apache-2.0 | 1.7k | 2024-05 | **SKIP**. Unmaintained since 2024; Colyseus replaced it. |
| Ever-Wilds | No public repo found under that name. | - | - | - | **SKIP** until Zaal sends a link. |

## 4. Social / virtual worlds
| Project | What it is | Licence | Stars | Last push | Call |
|---|---|---|---|---|---|
| [WorkAdventure](https://github.com/workadventure/workadventure) | 2D pixel office/world in the browser; walk up to people to open video and audio. Tiled maps, scripting API. | AGPL-3.0 plus Commons Clause (flag: no reselling as a service) | 5.9k | 2026-10-31, live | **USE**. A ZAO hangout map with a WaveWarZ stage zone and a listening room. Self-host or use their hosted plan. Fine for our own use. |
| [Hubs](https://github.com/Hubs-Foundation/hubs) ([Foundation](https://hubsfoundation.org)) | 3D rooms in the browser and VR, from Mozilla, now community run. | MPL-2.0 | 2.2k | 2026-10-29, live | **TEST**. A 3D listening party room for a drop; heavier to host than WorkAdventure. |
| [Hyperfy](https://github.com/hyperfy-xyz/hyperfy) | Self-hosted 3D worlds in the browser, build in-world, JS apps. | GPL-3.0 | 309 | 2026-04-21 | **WATCH**. No push in 6 months; nice for a 3D ZAOstock venue if it wakes up. |
| [Decentraland explorer](https://github.com/decentraland/unity-explorer) | Client for the Decentraland world, Unity. | Apache-2.0 | 23 | 2026-10-31, live | **SKIP**. Their world and their land, not ours. |
| [Overte](https://github.com/overte-org/overte) | Open VR worlds, the High Fidelity fork. | Apache-2.0 (per project) | 284 | 2026-10-24, live | **SKIP**. Desktop/VR client, too heavy for our audience. |
| [Evennia](https://github.com/evennia/evennia) | Python framework for text MUDs (text MMOs). | BSD-3-Clause | 2.1k | 2026-10-24, live | **WATCH**. A text world could live inside Telegram or Discord bots. |

## 5. Onchain / web3 MMOs
| Project | What it is | Licence | Stars | Last push | Call |
|---|---|---|---|---|---|
| [MUD](https://github.com/latticexyz/mud) | Lattice's framework for fully onchain games on EVM chains, works on Base. | MIT | 871 | 2026-04-10 | **WATCH**. Right chain, but every move is a transaction; doc 1992 says keep chain off the game loop. |
| [OPCraft](https://github.com/latticexyz/opcraft) | Onchain voxel world built on MUD (2022). | GPL-3.0 | 120 | 2023-05 | **SKIP**. Dead demo. |
| [Sky Strife](https://github.com/latticexyz/skystrife-public) | Onchain strategy game on MUD. | MIT | 65 | 2024-07 | **SKIP**. Stopped; read only for match design. |
| [Dark Forest](https://github.com/darkforest-eth/darkforest-v0.6) | Onchain space MMO with zk proofs, the classic. | GPL-3.0 | 44 | 2023-06 | **SKIP**. Dead, but worth reading as game design. |
| [Eternum](https://github.com/BibliothecaDAO/eternum) | Onchain strategy MMO, Starknet, Dojo engine. | MIT | 93 | 2026-11-01, live | **WATCH**. Live onchain MMO, but Starknet, not Base. |
| [Dojo](https://github.com/dojoengine/dojo) | Starknet onchain game engine. | Apache-2.0 | 478 | 2026-05-06 | **SKIP**. Wrong chain for ZABAL. |

## 6. Music / rhythm
No open-source music social MMO exists that we could find. The closest pieces:
| Project | What it is | Licence | Stars | Last push | Call |
|---|---|---|---|---|---|
| [osu!](https://github.com/ppy/osu) | Rhythm game with online multiplayer lobbies, rankings, beatmap sharing. C#. | MIT code; [game resources](https://github.com/ppy/osu-resources) are non-commercial (flag) | 19.4k | 2026-10-30, live | **WATCH**. Study its lobby and scoring flow for WaveWarZ; we cannot ship their art. |
| [YARG](https://github.com/YARC-Official/YARG) | Guitar Hero style band game, plays on plastic guitars and keys. Unity. | LGPL-3.0 | 1.2k | 2026-11-01, live | **TEST**. A ZAO track pack night, artists' songs charted for fans. |
| [ITGmania](https://github.com/itgmania/itgmania) / [Etterna](https://github.com/etternagame/etterna) | Dance and keyboard rhythm games, StepMania forks with online play. | GPL-3.0 / MIT | 321 / 653 | Oct 2026, live | **SKIP**. Niche arcade crowd. |

## Best pick per style
- **Fantasy MMORPG:** Veloren (WATCH). Nothing here we should fork.
- **Sandbox / voxel:** Luanti (TEST), a ZAO server with zero code.
- **Browser / 2D:** Reldens (TEST), Node + Colyseus + Phaser, MIT. RPG-JS as the backup.
- **Social / virtual world:** WorkAdventure (USE) for a ZAO hangout.
- **Onchain:** MUD (WATCH), the only Base-ready option; nothing live to fork.
- **Music / rhythm:** osu! (WATCH) for WaveWarZ lobby and scoring ideas; YARG (TEST) for a fan night.

## Top 3 for ZAO
1. **WorkAdventure, ZAO hangout.** One map: lobby, WaveWarZ stage zone with live audio, ZAOstock room. Works in a browser, no install. Test on our own server first.
2. **Reldens (or RPG-JS), ZABAL world.** Same stack as our bots and doc 1992's Colyseus pick. A small map, quests that pay ZABAL after the session, settled off the game loop.
3. **Phaser + Colyseus starter, WaveWarZ arena.** Two artists, a crowd, live votes and a timer in one room, using osu! lobby flow as the model. This is the doc 1992 test, now with a visual world around it.

Next step if Zaal says go: one-day spike each on WorkAdventure and Reldens, then pick.

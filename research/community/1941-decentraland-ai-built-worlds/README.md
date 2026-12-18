---
topic: community
type: research
status: research-complete
last-validated: 2026-10-26
superseded-by:
related-docs: "1940"
original-query: "Zaal DM 22145-22146: research Decentraland, and making worlds there with AI"
tier: STANDARD
---
# 1941 - Decentraland, and building a ZAO world there with AI

From IMan, Mon 26 Oct 2026.

## Short answer

- **Cheap to try:** a Decentraland **World** (your own 3D space, outside the public land map) comes with a Decentraland NAME, which costs **100 MANA**. MANA was about $0.07 in Aug 2026, so roughly **$7**. No land purchase needed. Up to **100 people at once**, unlimited parcels, private or public by link.
- **AI can build it:** Decentraland publishes **official agent skills** (github.com/decentraland/sdk-skills, e.g. `sdk-scenes`, `deploy-scene`, `scene-runtime`) for Claude Code, Cursor and Codex. Our Claude Code setup can write the scene (SDK7, TypeScript), pick from a 2,700+ model library in the Creator Hub, and publish it.
- **Honest catch:** the crowd is small. Trackers show about 985 active wallets a week (Sep 2026), and press in Aug 2026 called usage "sobering". Treat it as a venue we fill ourselves (WaveWarZ nights, ZAOstock replays, listening parties), not a place to find new fans.

## How a ZAO world would work

1. Buy a NAME, e.g. `zao.dcl.eth` (100 MANA). That name is the World address.
2. Claude Code + Decentraland's skills builds the scene: a stage, a screen streaming zaostock.com/live or a WaveWarZ battle, the BETTER CALL ZAAL billboard, ZAO art on the walls.
3. Publish from the CLI or Creator Hub (wallet signs the deploy).
4. People join from the browser, Epic Games Store (since Apr 2026) or Android, with a link.

## What AI can and cannot do today

| Can | Cannot (yet) |
|---|---|
| Write the whole scene in code from a description (layout, lights, screens, buttons, simple games) | One-click "describe a world and it appears" inside Decentraland itself: no official feature found for 2026 |
| Pick and place models from the Creator Hub library | Make big custom 3D models well; for those, an AI 3D generator (e.g. Meshy, Tripo) then import as glTF |
| Add NPCs that talk (Decentraland showed AI NPCs with Inworld in 2023) | Run Node code inside the scene: it is a sandbox, network only through fetch |

## Suggested first step

A 1-day test: buy the NAME, have Claude Code build a small ZAO stage world with a live video screen and our art, invite the team for one WaveWarZ night. Cost about $7 plus gas. If people show up, build more.

## Sources

- Worlds docs: https://docs.decentraland.org/creator/worlds/about/
- Official agent skills: https://skills.sh/decentraland/sdk-skills/sdk-scenes (repo github.com/decentraland/sdk-skills)
- SDK: https://cdn.jsdelivr.net/npm/@dcl/sdk@7.24.5/README.md
- Usage: https://www.growthepie.com/applications/decentraland ; https://cryptoticker.io/en/prediction/decentraland-price-prediction/
- AI NPCs (2023): https://decrypt.co/151894/how-decentraland-using-ai-make-metaverse-feel-more-alive

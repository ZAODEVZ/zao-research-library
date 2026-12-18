# 2792 - FL Studio MCP: Claude driving FL Studio

**Researched:** 2026-12-17
**Asked by:** Zaal, DM 16 Dec ("deep dive"), link github.com/AttaBotty/flstudio-mcp
**Related:** Zaal's FL Studio course (FL Studio 2026 app, 21 lessons), the IMX mix app and its Cubase live link, DJ ZAO.

## One-line answer

It is a real, active MCP server (MIT, 90 tools) that lets Claude read and change an open FL Studio project, every change undoable. Use the original repo, not the link Zaal sent: that link is an untouched copy 27 commits behind.

## Which repo

| Repo | State |
|---|---|
| rosasynthesiz/flstudio-mcp | The original. 203 stars, started 26 May, v2.0.0 on 26 Nov, last push 5 Dec, issues being fixed. |
| AttaBotty/flstudio-mcp (the link) | A fork made 22 Nov with no changes of its own, now 27 commits behind. No profile behind the account. |

## What it does

- **Mix Doctor:** scans the whole mix and lists real problems (clipping, low headroom, level imbalance, missing high-pass, clashing EQ), each with the evidence and a proposed fix. Fixes go in one at a time, only on approval.
- **Safety layer:** every write is snapshot, write, read back, roll back if FL did not take it. Undo never touches another project.
- **Plugins:** reads and sets knobs by name on native and third-party plugins; suggests chains and presets only from what is installed.
- **Writing music:** notes and chords into the piano roll in any scale (ragas and maqam included), drum steps like `x...x...`, patterns, playlist, multi-track MIDI export.
- **Mixing helpers:** gain staging, level-aware compression, reference-track match, colour and group tracks.
- **Clients:** Claude Code, Claude Desktop, Cursor, Codex. Windows and macOS, FL Studio 2025 and 2026.

## Setup

- **macOS:** one command, no MIDI setup.
- **Windows:** two loopMIDI ports named `FLStudioMCP RX` and `FLStudioMCP TX`, then `scripts\install_windows.bat`. `fl-studio-mcp doctor` says what is wrong if it does not connect.
- Use v2 from GitHub. The PyPI package is still the old v1.

## Security gate

REVIEW, nothing blocking. The flags are test scripts running other test scripts, the Windows installer, a `tasklist` check for FL Studio, and CI actions not pinned to a commit. All expected for a local tool.

## Where it fits for the ZAO

1. **Zaal's FL Studio course.** Lessons can end with "now ask Claude to do it": the student watches the same move made in their own project, and can undo it.
2. **Artist mix check before a battle.** Mix Doctor on a WaveWarZ or ZAO Music artist's project gives a plain list of what to fix before a song goes out.
3. **IMX and DJ ZAO.** IMX already drives Cubase over loopMIDI; this is the same idea for FL Studio, already built, so we do not build our own.

## Next

This PC already has FL Studio 2025 and loopMIDI. Next step is a test run from rosasynthesiz v2.0.0: Mix Doctor on one ZAO song, results added here.

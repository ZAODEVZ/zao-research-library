---
topic: music
type: research
status: research-complete
last-validated: 2026-11-12
related-docs: 2472, 2479, 2480
original-query: "Oooo that's really cool u got any docs? @Imanafrikah we should peep this" and "@Imanafrikah u peep" (Zaal, ZAO DEVZ #2345 and #2352, 12 Nov 2026, on Max Jackson's Generant)
tier: STANDARD
---

# 2483 - Generant, run here: Max Jackson's open-source music workstation, what works on Windows today, and what fits IMIX and MixZ

> **One line:** Generant (mxjxn/Generant, MIT, v0.12.1) is a desktop music workstation that Max Jackson built for himself: an Electron app with SuperCollider synths running inside it (SuperSonic), a tracker, a piano roll, song mode, presets, MIDI, and OSC out to Blender so visuals follow the music. It ran on this PC on 12 Nov: install, 49 tests passing, the demo song loaded and played, transport driven from the terminal over its OSC remote, and the whole demo song regenerated from a script. The parts Max showed in DEVZ (Stable Audio stems, "an API/MCP for everything", composing from his phone) are not in the public repo yet (last push 9 Oct). Verdict: **COPY the "song as code" and "agent drives the transport" ideas into MixZ and IMIX, TEST a ZAO beat generated from a script, ASK Max for the MCP branch, SKIP it as a replacement DAW.**

Run on 12 Nov 2026 in `E:\CODES\MY WORK\ZAO TASKS\generant-demo` (fresh clone, Node 24, Windows 10). Source tags like [S2] point to the list at the end.

## What it is

| | |
|---|---|
| Repo | github.com/mxjxn/Generant, MIT, JavaScript, created 9 Oct 2026, 1 star, last push 9 Oct [S1] |
| Engine | SuperSonic (samaaron/supersonic): SuperCollider's scsynth compiled for the browser, so the synths are SuperCollider SynthDefs and need no audio install. 24 compiled SynthDefs ship in `public/synthdefs` [S1][S2] |
| Shell | Electron. Two dependencies in `package.json`: `supersonic-scsynth` and `supersonic-scsynth-core` [S1] |
| Instruments | Four FM, Envelope Wavetable, VCO, Granular Clouds, Drum Rack, Tape Drums, Glass Keys, Motion [S2] |
| Effects and CV | Gain, VCA, multimode filter, FreeVerb, GVerb hall, chorus, phaser, stereo delay, contour, LFO, envelope, CV scale and mix; CV is 0 to 1 with cable and destination depth multiplied [S2] |
| Sequencing | Tracker (notes, velocity, indexed FX, OFF, Vim-style keys), piano roll, song mode with pattern positions and cues, presets in slots 00 to 7F recalled by a PR FX cell or MIDI Program Change [S2] |
| OSC | Timestamped events from OSC tracks and controls to UDP 57141, or exported as a score; the Blender add-on (mxjxn/osc-score-bridge) bakes them to keyframes [S2] |
| Remote | The app listens on UDP 57142 for `/generant/v1/transport/play`, `stop`, `toggle`, `tempo`, `song/position/select` and `queue`, `pattern/select` and `queue`, `device/param` [S3] |
| Projects | `.rack.json`: devices, routing, notes, patterns, song order, presets, wavetables, OSC tracks; samples embedded only when loaded [S2] |
| Roadmap | TODO.md, 8 Oct: preset morphing, song-mode live recording, bulk arrangement editing, and "agent-facing transaction API and audio/AV rendering using the resolved song timeline" [S1] |

## What ran here

| Step | Result |
|---|---|
| `npm ci` | 335 packages in about a minute; Electron downloaded on first `npm start` |
| `npm test` | 49 model tests, 49 pass, 2.1 s (project model, migration, tracker, song mode, presets, MIDI, OSC score, wavetables) |
| `npm start` | Window "Untitled, Generant 0.12.1" on the desktop; an empty project, as the README says |
| Demo | Set the profile's `default.rack.json` to `public/examples/sideways-bloom.rack.json` (the `RACK_PROFILE` env var picks the profile). The app opened on "Sideways Bloom": 160 BPM, 16 song positions, 8 devices (Velvet chord stabs, Stab ghosts, Root FM bass, Veil chords, Veil room, Velvet bloom, Afterimage, 909 heel and toe) |
| Play from the terminal | One 20-line Node script sends OSC to 57142. `play` started the song: AUDIO READY, master at -12.5 dB, position 02 "Sideways A" at bar 4; `stop` stopped it. Note: the remote binds once per machine, a second instance silently has none |
| Song from code | `node scripts/compose-footwork.mjs` rebuilt the whole demo: 16 patterns, 64 bars, 96 seconds, 8 instruments, 1,822 notes, written straight to the project file |
| Not run | Blender bridge (no Blender here), MIDI hardware, the desktop UI tests (they need Playwright at a path on Max's machine) |

The demo itself: "Sideways Bloom", 160 BPM footwork with an 80 BPM halftime feel, 64 bars, rootless FM chord voicings (Dm9, Bbmaj9#11, Gm9, A7b9b13), 909 samples embedded, a "Veil" pad that only appears at section handoffs. The notes file reads like a producer's revision log; this is a composer's tool first. [S1]

## What Max said that is not in the repo

In ZAO DEVZ on 12 Nov: multi-track editing, custom synths, Stable Audio 3 stems generated locally ("the Bell backtrack is a stable audio 3 locally generated stem"), "an API/mcp under the hood for literally everything", and "I made this track over my phone, talking to my agent running on my computer". He also said it is "still under development, only a personal tool", open source, and "I don't think I've pushed the latest". The public repo stops at 9 Oct, before all of that. [S4]

## What fits ZAO

| Idea in Generant | Where it lands | Move |
|---|---|---|
| A song is a script (`compose-footwork.mjs` writes 1,822 notes, patches and arrangement from code) | IMIX (doc 2472 and the IMIX generator): ACE-Step makes audio, Generant-style scripts make editable projects. A WaveWarZ intro or a ZAO 101 jingle as 40 lines of code, regenerated when the key or tempo changes | **COPY**: write one ZAO beat as a script against Generant's model and play it |
| The transport takes orders over OSC | MixZ "terminal brain" (Dj Afrikah): the same shape, an agent drives play, stop, tempo, pattern and device parameters from a chat | **COPY** the remote contract (`shared/remote.mjs`, 8 commands) as the spec for MixZ's agent control |
| OSC events drive Blender | WaveWarZ battle visuals and the ZM Farcaster show (doc 2474): kick scales the logo, chords open the halos, no FFT guessing | **TEST** later with osc-score-bridge once a ZAO Blender scene exists (the BetterCallZaal movie pipeline already has Blender-adjacent work) |
| SuperCollider in the browser (SuperSonic) | IMIX and MixZ run in the browser; SuperSonic gives real synths there with no plugin install | **TRY** SuperSonic directly for a MixZ FX rack or an IMIX synth layer |
| The phone-to-agent composing Max described | The async IMan agent, ZOE | **ASK** Max for the MCP branch; it is the thing Zaal reacted to and it is not public |
| Replacing a DAW or the DJ decks | | **SKIP**: it is a personal tracker-style workstation, 1 star, one author, no releases; IMan's DJ work stays on the DDJ-SB3 and MixZ |

## Next

1. Reply to Max in DEVZ: it runs on Windows, 49 tests green, the demo plays from the terminal; ask for the MCP and Stable Audio branch when he pushes, and whether a Tuesday workshop slot fits.
2. One ZAO beat as a Generant script (IMan, one evening), checked into the IMIX repo as the first "song as code" example.
3. Lift the eight-command OSC remote into the MixZ agent-control spec.

## Sources

- [S1] github.com/mxjxn/Generant: README, TODO.md, `demos/Sideways Bloom.txt`, `scripts/compose-footwork.mjs`, `package.json`. Clone and run on 12 Nov 2026.
- [S2] Generant docs: `docs/instruments.md`, `docs/sequencer.md`, `docs/osc-blender.md`, `docs/development.md`.
- [S3] `shared/remote.mjs` and `app/remote.mjs` (the OSC remote, UDP 57142, `GENERANT_OSC_PORT`), `app/main.cjs` (`RACK_PROFILE`, default project).
- [S4] ZAO DEVZ Telegram, 12 Nov 2026, #2341 to #2352 (Max Jackson, Zaal).
- Related ZAOresearch: 2472 (MixZ sets and mash-ups), 2479 (ARIatHOME, every sound is a number), 2480 (ZM media server).

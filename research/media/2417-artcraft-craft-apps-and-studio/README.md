---
topic: artcraft-craft-apps-and-studio
type: research
status: draft
last-validated: 2026-11-04
related-docs: [2410]
original-query: "Zaal DM (4 Nov 2026): https://getartcraft.com/apps deep research this"
tier: deep
---
# 2417 - ArtCraft: 16 free open source Rust apps (Adobe style) plus a paid image and video studio
**Verdict:** Craft Apps: WATCH, all early alpha or in development, check again in January. ArtCraft Studio: TEST for movie still consistency (3D posing, Image to Location), but do not pay for credits while Gemini direct does the job.
From IMan, 4 Nov 2026

## Who makes it
- Storyteller.ai (hello@storyteller.ai), the team behind FakeYou, led by Brandon Thomas. GitHub org: github.com/storytold.
- Two products: ArtCraft Studio (generative image and video app, repo since March 2022) and the Crafting Apps (16 native apps, all repos created 30 Sept to 1 Nov 2026).
- Press says the apps are clean room rebuilds of the Adobe suite, written very fast with code assistants. PhotoCraft's README says it outright: "a clean-room reimplementation of Adobe Photoshop".

## The 16 apps (stars on 4 Nov, all Rust, Apache-2.0 or MIT)
| App | What it is | Stars | Status |
|---|---|---|---|
| PhotoCraft | image editor, opens PSD (Photoshop) | 76,866 | early alpha |
| PdfCraft | PDF read, merge, split, secure | 19,541 | early alpha |
| FilmCraft | video editor, colour, sound (Premiere) | 17,516 | in development |
| WordCraft | word processor | 17,300 | in development |
| LightCraft | photo library, raw developer (Lightroom) | 15,477 | in development |
| VectorCraft | vector illustration (Illustrator) | 11,359 | in development |
| Craft Anything | explore and rebuild any software | 11,064 | early alpha |
| EffectCraft | motion graphics, VFX (After Effects) | 8,435 | in development |
| CADCraft | CAD and drafting | 7,628 | in development |
| GridCraft | spreadsheets | 7,144 | in development |
| DesignCraft | page layout (InDesign) | 5,095 | in development |
| DeckCraft | slides | 4,601 | in development |
| FigCraft | interface design (Figma) | 4,285 | early alpha |
| SoundCraft | audio workstation | 4,078 | in development |
| TextureCraft | 3D texture painting | 390 | in development |
| MaterialCraft | procedural materials | 166 | in development |
- One launcher installs and updates all (craft-launcher v0.13.0, 4,919 stars). macOS, Windows, Linux; 15 of 16 also run in the browser (WebAssembly).
- Runs locally on your files, no cloud. Every app can be driven from a CLI, a JSON channel or an MCP server, so our terminal setup could drive it.

## ArtCraft Studio (the AI part)
- Repo storytold/artcraft: 38,747 stars, Apache-2.0. The app is open, but generation runs on other companies' servers; the backend (artcraft-services) has no stated license.
- 62 models: Nano Banana 1, 2, Pro; GPT Image 1.5 to 2.5; FLUX; Seedream; Seedance, Kling, Veo 3.1, Vidu, MiniMax video; Suno music; Hunyuan 3D, Meshy, Tripo meshes; World Labs worlds.
- Bring your own: Grok, Midjourney, Sora, World Labs subscriptions plug in for free.
- Credits: Basic $10 (1,000 credits, about 250 Nano Banana images), Pro $35 (3,750), Max $60 (6,600). 20% off right now. About 63 seconds of Seedance 2.0 video on Basic.
- The useful part is control: pose characters in 3D, keep one room consistent across shots, layer cutouts, then render.

## How ZAO would use it
| Job | Fit |
|---|---|
| The Call movie stills | best fit: 3D posing and Image to Location fix the face and room drift we get from prompts alone |
| Cover art, trading card art | PhotoCraft later, once out of alpha; Gemini plus our own templates for now |
| Reels | FilmCraft too early; keep Remotion |
| Music | Suno inside Studio is paid; IMIX (doc on ACE-Step) stays our path |
- Paid credits do not beat Gemini direct plus Claude Code, so no subscription (ZAO rule). Check exports for any "made with AI" mark before anything is posted.

## Next step
1. IMan installs ArtCraft Studio, poses one The Call scene in 3D and exports it as a guide frame for Gemini; no credit purchase.
2. Recheck PhotoCraft and FilmCraft status in January.

Sources: https://getartcraft.com/apps, https://getartcraft.com/pricing, https://getartcraft.com/faq/models-supported, https://github.com/storytold, https://github.com/storytold/artcraft, https://notebookcheck.net/Photoshop-Premiere-more-Experienced-Rust-developer-recreates-Adobe-suite-with-AI-assistance-as-open-source.1419230.0.html

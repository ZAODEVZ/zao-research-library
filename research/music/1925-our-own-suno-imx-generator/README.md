---
topic: music
type: research
status: research-complete
last-validated: 2026-10-23
superseded-by:
related-docs: "314"
original-query: "Zaal DM 21547-21551: can we make our own Suno, ai music generator, but better for us, and we just improve it"
tier: STANDARD
---
# 1925 - Our own Suno: open music models, and how IMX builds on them

From IMan, Fri 23 Oct 2026.

## The short version

- **Model to build on: ACE-Step 1.5.** Full songs with vocals from a style prompt and lyrics, 50+ languages, fast, and a licence that allows commercial use (sources say MIT or Apache 2.0; check the exact checkpoint before release).
- **Not YuE2:** best vocals of the open models, but about 24 GB of graphics memory and a non-commercial licence (CC BY-NC 4.0).
- **DiffRhythm 2:** fast, songs up to 210 s, weaker vocals.
- **Where it runs:** hosted, because a normal laptop cannot. Listed prices for ACE-Step: about $0.00025 to $0.0005 per second of audio, so roughly 5 to 9 US cents for a 3 minute song.
- **Built into IMX** (IMan's studio app, formerly IMIX): "Create a song" with AI, record and let IMan mix and master, or both.

## Why Suno sounds the way it does

Suno's model is closed and trained on a very large amount of finished, produced music. Duets, harmonies, ad-libs and choirs are in that data, so it makes the whole record at once with every voice in it. Users steer it with tags inside the lyrics ([Male Vocal], [Female Vocal], [Duet], [Choir]) section by section. Open models work the same way with less training, so there is a quality gap today.

## How ours gets better for ZAO

1. **Writing:** IMan writes structured lyrics with voice tags per section (verse, hook, duet, backing) from the artist's idea and persona.
2. **Best of several:** make 3 or 4 takes, score them (timing, key, loudness, vocal clarity), keep the winners.
3. **Real production on top:** every result goes through IMX's mix and master chain; next, split AI songs into stems so AI vocals get the same tuning and mix as real ones.
4. **Artists plus AI:** record real vocals over an AI beat, or add AI backing vocals under real ones.
5. **Train on ZAO, with the artists' OK:** ratings become training data; tune ACE-Step genre by genre (Afro, dancehall, amapiano, Zambian sounds).
6. **Credit and licence on every song:** who made it, which model, what it may be used for, same as ZAO MixZ.

## What is built (23 Oct)

- Sound cards: 7 styles plus one per artist from the tempo and keys of their own songs in the SongChainn catalogue (16 artists).
- Personas: saved artist sound, voices (male, female, duet, lead plus backing, group, rap), language, vibe, notes.
- Parts: full song, beat, drums, bass, melody, main vocal, backing vocals, into a new or existing project.
- Waiting on: a fal.ai key for the hosted model.

## Sources

- arxiv.org/abs/2506.00045 (ACE-Step), github.com/multimodal-art-projection/YuE, arxiv.org/html/2510.22950v3 (DiffRhythm 2)
- songcreator.pro/blog/best-open-source-ai-music-models, boppy.me/blog/best-open-source-ai-music-models
- empiriolabs.ai/models/ace-step-1.5-xl, piapi.ai/ace-step, sogni.ai/models/ace-step-1-5-xl-turbo

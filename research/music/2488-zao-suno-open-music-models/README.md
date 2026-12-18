original-query: "see if we can make our own suno, like a ZAO suno. research as much as we can about ai music generation and the models they use. i wanna download a music model. lets make our own. or figure out how it works and adapt the system prompt etc?" (Zaal, DM, 13 Nov 2026)
tier: STANDARD
related-docs: 1925, 2487, 333, 2484, 2483
---

# 2488 - A ZAO Suno: how Suno works, every open music model you can download, and the path we take

From IMan, Fri 13 Nov 2026.

> **One line:** Suno is a closed model; nobody can download it or read its "system prompt", but the open models have caught up enough to build on: ACE-Step 1.5 XL (MIT licence, vocals, up to 10 minutes, LoRA from 8 songs) is the one to download. Verdict: **BUILD the ZAO Suno as ACE-Step 1.5 plus our own prompt and persona layer (IMIX, doc 1925), then TEST a ZAO LoRA trained on consented artist songs on a rented GPU for under $5; SKIP training from scratch.**

Read first: doc 1925 (IMIX on ACE-Step via fal.ai, waiting on a fal key), doc 2487 (AI artist pipeline), doc 333 (AI music licensing). Web reads on 13 Nov 2026. Claims from one source only are marked [U].

## What Zaal asked, in short answers

- **Can we download Suno?** No. Suno's model is closed. There are no weights to download.
- **Can we copy its "system prompt"?** Not really. Suno is not a chat model with one hidden prompt. What it has is a style-tag and lyrics layer in front of the model, and that layer we can build ourselves. IMIX already does a first version.
- **Can we download a music model?** Yes. Several are free to download. ACE-Step 1.5 XL is the best fit: commercial use allowed, vocals, LoRA training built in.
- **Can we make our own?** Our own sound, yes: a LoRA on ZAO artists' songs. Our own model from zero, no: millions of songs and six figures of compute.

## 1. How Suno and Udio work

### What is publicly known

- **Audio becomes tokens.** Suno's CEO Mikey Shulman said in a March 2024 Latent Space interview that Suno turns audio into discrete tokens and predicts the next token, the same way a chat model predicts the next word. He said much of Suno's private work is in the audio tokenizer (how sound is compressed into tokens).
- **Roots in Bark.** Suno's first public release was Bark (2023, open), a GPT-style model on EnCodec audio tokens, in three stages: semantic tokens, coarse audio, fine audio.
- **Transformer plus diffusion, probably.** Some write-ups describe current Suno as a transformer plus diffusion hybrid. Suno has not confirmed it [U].
- **The open models show the general recipe.** Every open song model in section 2 uses the same building blocks:
  1. A **codec** that squeezes audio into a small code (EnCodec, DAC, HeartCodec at 12.5 frames per second, ACE-Step's DCAE).
  2. A **language model** that reads the style tags and lyrics and plans the song (structure, melody, where words land). ACE-Step 1.5 uses a 0.6B to 4B LM for this; MiniMax Music 3 uses an 8B one built on Qwen3.
  3. A **generator** that fills in the sound (a diffusion or flow model, or more token prediction).
  4. A **decoder** that turns the code back into a WAV.

### Lyrics to vocals

- The model is trained on songs paired with their lyrics, aligned in time. It learns which sounds go with which syllables.
- Section tags in the lyrics ([Verse], [Chorus], [Bridge], [Male Vocal], [Duet]) tell it the structure. The same tags work in Suno, ACE-Step, YuE and MiniMax Music 3.
- Open models measure this with phoneme error rate (how clearly the words come out). HeartMuLa claims the lowest of any open model in every language it tested [U, its own paper].

### The "system prompt" layer

What Suno sells on top of the model, all of which can be rebuilt:

| Suno feature | What it is | Our version |
|---|---|---|
| Style box | Short tag list: genre, mood, BPM, voice, instruments | IMIX sound cards (7 styles, 16 artist cards, doc 1925) |
| Lyric writer | A chat model that writes tagged lyrics | Claude or a local model, writing from the persona |
| Personas, Voices (v5.5, Mar 2026) | Reuse a voice or sound across songs; Voices let a user capture their own voice | IMIX personas; a LoRA per consenting artist (path b) |
| Custom Models (v5.5) | A model tuned on the user's own songs | A ZAO LoRA on ACE-Step |
| Prompt filters | Blocks artist names and copied lyrics (Suno licensed Musixmatch's lyric screen, [U]) | Simple block list in IMIX; no real artist names in prompts |
| Best of several | Two takes per credit, user picks | IMIX: 3 or 4 takes, scored, keep the best (doc 1925) |

### Training data, lawsuits and deals (as of Nov 2026)

- **Aug 2024:** Suno's court filing said it trained on music from the open internet. Labels (UMG, Sony, Warner) had sued Suno and Udio in June 2024.
- **Oct 2025:** UMG settled with Udio. Udio became a "walled garden" licensed platform for 2026. Downloads were cut off, then reopened for 48 hours from 3 Nov 2025.
- **Nov 2025:** Warner settled with Suno (and with Udio). Suno agreed to launch licensed models in 2026 and retire the old ones. Downloads need a paid plan. Suno bought Songkick from Warner.
- **Apr 2026:** Udio signed Kobalt. UMG and Sony talks with Suno stalled over training fees and equity [U].
- **Mar 2026:** Suno v5.5: Voices, Custom Models, My Taste.
- **Jul 2026:** A Munich court ruled against Suno in the GEMA case [U].
- **Sep 2026:** SOCAN sued Suno (2 Sept) [U]. Suno v6, v6-wild and v6-mini launched 9 Sept, built with Warner, BMG and Believe; all older models retired for new songs; downloads capped at 20 a month on Pro and 60 on Premier [U, one detailed source; Suno has not published the v6 training set]. UMG and Sony are still suing Suno.

What this means for ZAO: Suno songs carry Suno's terms and caps. A song from an open model with a commercial licence, run on our own account, is ours under that licence.

## 2. Open music models you can download (Nov 2026)

| Model | Date | Licence (weights) | Commercial OK? | VRAM | Vocals | Length | LoRA / fine-tune | Quality vs Suno |
|---|---|---|---|---|---|---|---|---|
| **ACE-Step 1.5** (2B) and **1.5 XL** (4B) | 28 Jan 2026; XL 2 Apr 2026 | MIT | Yes | 2B turbo under 4 to 6 GB; XL 12 GB with offload, 20 GB without | Yes, 50+ languages | 10 s to 10 min | Yes, built in: about 8 songs, 1 hour on a 12 GB RTX 3090; Side-Step toolkit for LoKR | Team and press claim XL beats Suno v5 [U, own tests]; full song in under 10 s on a 3090 |
| **YuE** (v1) | Jan 2025 | Apache 2.0 | Yes | about 24 GB | Yes | up to about 5 min | Community LoRAs exist | Behind ACE-Step 1.5 and Suno |
| **YuE2-3B** | Sept 2026 | CC BY-NC 4.0 | **No** | 24 GB card advised; about 11 to 14 GB peak on a 4090 | Yes, can also sing a given score | demos to 5 min | No official pipeline yet; 13 community adapters | Claims to beat Suno v5 on 192 prompts, best of 8 (6.96 vs 6.87) [U, own test] |
| **HeartMuLa-oss-3B** | 14 Jan 2026, updates to Feb; cover model Sept | Apache 2.0 | Yes | not stated; two 4090s in the example | Yes (lyrics plus tags) | 4 min default | Not offered | Unreleased 7B said to match Suno [U]; 3B is behind |
| **DiffRhythm 2** | 30 Oct 2025 | Apache 2.0 | Yes | v1 needed 8 GB; v2 not stated | Yes, weaker | up to 210 s | Not offered | Fast, behind on vocals |
| **SongGeneration / LeVo 2** (Tencent) | v2-large 1 Mar 2026 [U] | Listed Apache 2.0, but custom Tencent terms flagged | **Check the LICENSE file** | 10 to 16 GB base; 22 GB+ large [U] | Yes | full song | Not documented | Good vocals per its paper |
| **SongBloom** (Tencent) | NeurIPS 2025 | Unclear ("other" on GitHub, Apache 2.0 on mirrors) | **Unclear** | not found | Yes | 150 s checkpoints | Not documented | Research grade |
| **MiniMax Music 3** | 13 Aug 2026 | CC BY-NC 4.0 | **No** (paid API for commercial) | 24 GB+, or 8 GB with CPU offload; 57 GB download | Yes | up to 5 min | Allowed, non-commercial only | Strong; its own API is the paid version |
| **Stable Audio 3** Small, Medium (Large is API only) | 20 May 2026 | Stability Community Licence (free under $1M revenue a year) | Yes, under $1M revenue | not confirmed | **No vocals, no lyrics** | up to 6 min 20 s | LoRA docs released with the weights | Instrumentals and sound design only; trained on licensed data |
| **InspireMusic** (Alibaba) | 2025 | Apache 2.0 | Yes | small (1.5B) | Song model listed, support unclear | long-form music | Training code in repo | Instrumentals, behind |
| **MusicGen / AudioCraft** (Meta) | 2023 | CC BY-NC 4.0 (code MIT) | **No** | 8 to 16 GB | No | about 30 s per pass | Yes | Old, instrumentals only |

Repos: github.com/ace-step/ACE-Step-1.5, github.com/multimodal-art-projection/YuE, huggingface.co/m-a-p/YuE2-3B, github.com/HeartMuLa/heartlib, huggingface.co/ASLP-lab/DiffRhythm2, github.com/tencent-ailab/SongGeneration, github.com/tencent-ailab/SongBloom, github.com/MiniMax-AI/MiniMax-Music3, github.com/Stability-AI/stable-audio-3, github.com/FunAudioLLM/InspireMusic, github.com/facebookresearch/audiocraft.

**Short list for a ZAO Suno that we can sell from:** ACE-Step 1.5 XL first; HeartMuLa and DiffRhythm 2 as second opinions; Stable Audio 3 for beats and intros with no vocals. YuE2 and MiniMax Music 3 are for listening tests only (non-commercial).

## 3. Three paths for a ZAO Suno

### (a) Wrap an open model with our own prompt and persona layer

- This is IMIX (doc 1925). Persona and sound card in, tagged lyrics written by a chat model, ACE-Step makes 3 or 4 takes, we score and keep the best, then stems and master (doc 2487).
- The "system prompt" Zaal means lives here: the rules that turn an idea into tags plus lyrics. We own and tune it.
- **Cost:** fal.ai ACE-Step 1.5 is $0.0003 per output second (double with "thinking" on). A 3 minute song is about 5 US cents; 4 takes about 22 cents. WaveSpeed lists $0.0002 per second.
- **Time to first song:** same day the fal key lands.

### (b) LoRA on ZAO artists' consented songs

- A LoRA is a small add-on file (tens of MB) that teaches the base model a sound without retraining it. ACE-Step 1.5 has a one-click LoRA trainer in its Gradio app.
- **Data:** ACE-Step says 8 songs can be enough for a style. Better: 20 to 50 songs per sound (one artist, or one ZAO genre lane like house 120 to 128 BPM from doc 2484), each with lyrics and tags, each with written consent.
- **Cost:** about 1 hour on a 12 GB card per LoRA. RunPod RTX 4090: about $0.34 an hour on Community Cloud, $0.89 on Secure Cloud after the 15 Oct 2026 change [U on the exact numbers]; A100 about $1.79. One LoRA: under $5 including setup time. Vast.ai is usually cheaper.
- **Consent:** one form per artist: which songs, which uses, revenue split (0xSplits, doc 333), right to pull out. Never a voice LoRA of someone who has not signed.
- **Result:** "ZAO house", "ZAO amapiano", or an artist's own sound, used inside IMIX like a persona.

### (c) Train from scratch

- ACE-Step v1 was trained on about 1.8 million songs. Stable Audio 3 needed a fully licensed catalogue. Suno and Udio are fighting lawsuits over their data.
- Compute for a model at this level is many thousands of GPU hours: six figures in US dollars at rental prices, before data and staff [estimate, not a quoted figure].
- ZAO does not have millions of licensed songs. **Skip.**

### What runs where

| Where | What it can do |
|---|---|
| **This PC** (Intel HD Graphics 5500, 8 GB RAM, checked 13 Nov) | No music model. It runs IMIX's interface and calls the API. No local generation; it would also overheat. |
| **fal.ai or WaveSpeed** (pay per song) | ACE-Step 1.5 today. Best for path (a). |
| **RunPod or Vast.ai** (pay per hour) | Download ACE-Step 1.5 XL, train LoRAs, run any model in section 2, including the non-commercial ones for listening tests. Best for path (b). |
| **A GPU PC of our own** | A used RTX 3090 (24 GB) runs everything in section 2 and trains LoRAs. Only worth it if renting passes about $40 a month [estimate]. |

## 4. Recommendation

- **Download first:** ACE-Step 1.5 XL (xl-turbo for speed, xl-sft for quality), MIT licence.
- **Where:** a RunPod or Vast.ai pod with a 24 GB card for downloads and LoRA training; fal.ai for everyday IMIX songs. Nothing on this PC.

### The 3 next steps

1. **IMIX live on fal.ai:** IMan adds the fal key; IMIX makes 4 takes per idea on ACE-Step 1.5; ten test songs from ZAO personas, scored against the same prompts on Suno v6-mini.
2. **One rented GPU session (about 2 hours, under $5):** download ACE-Step 1.5 XL on RunPod, run the same ten prompts, and listen next to fal and Suno. Same session, side test of YuE2 and HeartMuLa for vocals (listening only).
3. **First ZAO LoRA:** collect 20 consented songs for one lane (house 120 to 128 BPM, or one artist who says yes), train the LoRA, plug it into IMIX as a persona, and put one result into a WaveWarZ battle.

### What Zaal decides

1. Which lane or artist gets the first LoRA.
2. Whether ZAO pays a small monthly GPU budget (about $10 to $20 for rentals and API songs).
3. The consent and split terms for artists whose songs train a LoRA.

## What is not verified

- Suno's exact architecture and v6 training set: Suno has not published them.
- Suno v6 details (launch 9 Sept, partners, download caps) come mainly from one detailed blog.
- Quality claims (ACE-Step XL beats Suno v5, YuE2 beats Suno v5, HeartMuLa 7B matches Suno) are the makers' own tests.
- SongGeneration and SongBloom licences: sources disagree; read the LICENSE file before any commercial use.
- Stable Audio 3 VRAM and which small models are on Hugging Face.
- RunPod prices changed twice in 2026; confirm on runpod.io before renting.
- The LoRA "8 songs, 1 hour" figure is ACE-Step's own; ZAO-quality results may need more songs.
- No Udio relaunch date confirmed after April 2026.

## Verdict

| Item | Label |
|---|---|
| ACE-Step 1.5 plus IMIX prompt and persona layer (path a) | **BUILD** |
| ACE-Step 1.5 XL on a rented GPU, plus a ZAO LoRA on consented songs (path b) | **TEST** |
| fal.ai for daily songs | **USE** |
| Stable Audio 3 for instrumentals and intros | **USE** |
| YuE2, MiniMax Music 3 | **TEST** for listening only, never for release (non-commercial) |
| SongGeneration, SongBloom | **SKIP** until the licence is clear |
| MusicGen | **SKIP** (old, non-commercial) |
| Training from scratch (path c) | **SKIP** |
| Running models on this PC | **SKIP** |

## Sources

- ACE-Step 1.5 repo and licence: github.com/ace-step/ACE-Step-1.5 (read 13 Nov 2026); ace-step.github.io/ace-step-v1.5.github.io; arxiv.org/abs/2602.00744; ACE-Step v1 paper arxiv.org/abs/2506.00045
- ACE-Step XL coverage: techno-edge.net/article/2026/04/13/4986.html; ai-tldr.dev/releases/ace-step-1-5-xl-music-generation
- YuE: github.com/multimodal-art-projection/YuE; huggingface.co/m-a-p/YuE-s1-7B-anneal-en-cot
- YuE2-3B: huggingface.co/m-a-p/YuE2-3B; comfyui-wiki.com/news/2026-09-11-yue2-3b; mer.vin/news/yue2-3b-claims-it-beats-suno-v6-on-open-music-generation
- HeartMuLa: github.com/HeartMuLa/heartlib; emergentmind.com/papers/2601.10547
- DiffRhythm 2: huggingface.co/ASLP-lab/DiffRhythm2; github.com/ASLP-Lab/DiffRhythm
- SongGeneration / LeVo: huggingface.co/tencent/SongGeneration; arxiv.org/abs/2606.30642; goodfirstissue.org/vllm-project/vllm-omni/issues/3390
- SongBloom: arxiv.org/html/2506.07634v5; awesome.ecosyste.ms/projects/github.com%2Ftencent-ailab%2FSongBloom
- MiniMax Music 3: mer.vin/news/minimax-music-3-is-open-weight-but-not-open-for-business; opensourceforu.com/2026/08/minimax-releases-minimax-music3-open-weight-model
- Stable Audio 3: stability.ai/news-updates/meet-stable-audio-3-the-model-family-built-for-artistic-experimentation-with-open-weight-models; musicbusinessworldwide.com/stability-ai-launches-new-audio-models-that-can-generate-6-minute-music-tracks; the-decoder.com (Stable Audio 3.0 launch)
- InspireMusic: huggingface.co/FunAudioLLM/InspireMusic-1.5B-24kHz; arxiv.org/html/2503.00084v1
- MusicGen licence: huggingface.co/spaces/facebook/MusicGen (LICENSE_weights)
- How Suno works: latent.space/reading/suno-transformers-sing (Mar 2024); amplifypartners.com/barrchives/how-suno-builds-ai-models-for-musicians (Jan 2025); soundonsound.com/techniques/how-ai-music-works
- Suno v5.5: suno.com/blog/v5-5; musicbusinessworldwide.com/suno-launches-v5-5-ai-model-with-voice-capture-and-personalization-features (Mar 2026)
- Suno v6: aimusicpreneur.com/ai-tools-news/suno-v6-v6-wild-v6-mini-launch; roo.beehiiv.com/p/suno-v6-update-2026; layer3labs.io/guides/suno-v5-explained
- Warner and Suno: billboard.com/pro/suno-warner-music-sign-ai-licensing-deal-settle-lawsuit; musicbusinessworldwide.com/warner-music-group-settles-with-suno (Nov 2025)
- UMG, Sony and Suno: ailawwiki.com/News_UMG_Sony_Suno_Settlement_Impasse_April_2026; pulse.bot (Warner terms ruling, May 2026)
- Udio: musicbusinessworldwide.com/universal-music-settles-udio-lawsuit-strikes-deal-for-licensed-ai-music-platform; webpronews.com (downloads halted); musicbusinessworldwide.com (Kobalt deal, Apr 2026)
- Prices: fal.ai/models/fal-ai/ace-step-1.5/llms.txt; wavespeed.ai/docs/docs-api/wavespeed-ai/ace-step; replicate.com/google/lyria-2; usagepricing.com/blueprint/activity/runpod-2026-10-15-secure-cloud-second-hike; spheron.network/blog/gpu-cloud-pricing-comparison-runpod-vs-vastai-2026
- ZAO docs: 1925 (IMIX), 2487 (AI artist pipeline), 333 (AI music licensing), 2484 (WaveWarZ catalogue)

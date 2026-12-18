---
topic: dev-workflows
type: research
status: research-complete
last-validated: 2026-11-07
related-docs: 2434, 2423
original-query: "https://x.com/nyxera0x/status/2118689860437315679"
tier: QUICK
---

# 2437 - One picture to a 3D build that takes itself apart (Nyxera X article)

> **One line:** A maker turns one ChatGPT image into a three.js model written as code, graded against the picture, then filmed coming apart. The trick is not the 3D, it is a "job description" file plus a checklist per picture. ZAO can use the same method for TCG cards, MixZ visuals and festival promos.

## The post

| Field | Value |
|---|---|
| Author | @Nyxera0x, X article, 6 Nov 2026 |
| Title | "How I Turn One Image Into a 3D Simulator That Takes Itself Apart" |
| Tools | Claude Code on Opus 5.5, ChatGPT for the reference image, Node 20+, ffmpeg, Python 3 |
| Promise | A free Claude Code skill at the end: the job description, the checklist, every prompt and 3 animals as code |
| Results | 9 animals started in a week, 5 shipped, 4 thrown out (moth, scarab, fly, hydra) |

## The method in 6 pieces

1. **The reference.** One image from ChatGPT. It sets the look only. Claude reads it and never imports it.
2. **The job description.** One file Claude reads before every build: the look, where the camera goes, what to check first, and one rule above all: nothing gets filmed until the human says yes.
3. **The checklist.** 10 to 12 numbered lines for this one picture, written before any code. Lines use words like "never" and real numbers ("0.15 to 0.25 of the leg's thickness"), because vague lines came back wrong.
4. **The still.** One frame posed like the reference, graded line by line, at least 3 rounds. Then the human grades it again against the picture, not from memory.
5. **The page.** The object in the middle, one button per part; press a part and it comes apart.
6. **The film.** About 21 seconds of parts coming off, then a 10-second cut for posting.

Three lines carry the weight: grade against the picture, the film waits for my yes, and every correction goes back into the job description file so build 5 does not repeat build 1.

## What ZAO can use

| Where | How |
|---|---|
| **ZAO TCG cards** (Thy Rev card, card 2) | A job description file for the card style plus a checklist per card ("the frame never covers the face", "name bar 12% of the height") would cut the "let's upgrade this" back and forth. |
| **MixZ and festival promos** | A ZAOstock moose or a DJ deck that takes itself apart is a strong 10-second reel, made in code, no 3D artist. |
| **Every Claude build loop** | "Corrections go into the file" is the same lesson as doc 2434's RULES.md. Worth adding to the zao-harness AGENTS.md. |

Caution: the ChatGPT reference image is AI-made. ZAO does not bake an AI label into content, and reels made from it get checked like any other post.

## Verdict

**COPY the method.** Write one job description file for ZAO TCG cards first, since two cards are open now. Pick up the free skill when it is posted.

## Sources

- https://x.com/nyxera0x/status/2118689860437315679 (article text read via the fxtwitter API, 7 Nov 2026) [FULL]

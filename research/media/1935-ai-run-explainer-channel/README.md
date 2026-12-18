---
topic: media
type: research
status: research-complete
last-validated: 2026-10-25
superseded-by:
related-docs: "1909, 1914, 1932, 1934"
original-query: "Zaal DM 21933: reddit.com/r/ClaudeUniversity 'From make me a channel to a full content calendar' post"
tier: STANDARD
---
# 1935 - An AI-run explainer channel, built with Claude Code

From IMan, Sun 25 Oct 2026. Zaal shared an r/ClaudeUniversity post. Post read in full (no comments yet).

## What they built

A faceless Instagram channel, The Sneaky MBA, that explains marketing ideas (decoy effect, price anchoring, the funnel) in 40 to 60 second animated Reels. No filming, no editing by hand. Claude Code runs the whole line:

| Step | How |
|---|---|
| Script | A style guide (voice rules, fact guardrails, example bank), then one script per episode: hook, a concrete example per idea, a caveat, a takeaway |
| Voice | Neural TTS per sentence with word timing; every animation cue fires on the exact word |
| Animation | Remotion (React to video), a different visual style per episode |
| Music | A small score made in Python per episode, ducked under the voice |
| QC | Automatic check on every render: resolution, -14 LUFS, true peak, black frames, dead air, sync; plus a one-frame-per-second contact sheet Claude reviews |
| Publish | Upload to Cloudinary, scheduled through the Metricool API with caption, hashtags, cover and AI label |

Result: 20 episodes plus a trailer, one Reel a day through 8 Nov, organic only. No numbers yet.

Their lesson: the first batch was rushed (voice sped up to fit 40 s, generic motion). Fixed by a slower voice, a spoken intro, up to 60 s, and the rule "every sentence gets a visual that literally shows it".

## What it means for ZAO

We already own most of the line:

- **QC:** the same -14 LUFS, peaks -1 dB check we use for Jose's OPEN X shorts.
- **Motion:** Remotion and the design repos in doc 1934.
- **Voice:** Edge TTS and Fish voices from MixZ and RewindZ.
- **Scheduling:** Postiz (doc 1909) does what Metricool does here.

What is missing is the channel idea and the style guide. Two fits:

1. **ZAO 101 in Reels:** fractals, Respect, how to join, WaveWarZ, one idea per Reel. This also feeds the zao-website ask (what ZAO is, how to join).
2. **Music business explained:** splits, play rights, ISRC, distribution, for our artists. Doc 314 and our play rights work are the source.

Next step if Zaal wants it: pick 1 or 2, write the style guide, make 3 pilot Reels, he reviews before anything posts.

## Sources

- Post: https://www.reddit.com/r/ClaudeUniversity/comments/1xek4x4/
- Channel: https://www.instagram.com/the_sneakymba/

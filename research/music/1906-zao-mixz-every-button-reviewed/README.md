---
topic: music
type: research
status: research-complete
last-validated: 2026-10-16
superseded-by:
related-docs: ""
original-query: "ZAO MixZ live test"
tier: STANDARD
---
# 1906 - ZAO MixZ: every button reviewed

From IMan, 16 Oct 2026. Zaal asked (DM 20715 to 20719): review each button, see if it's necessary, and make one page that explains MixZ so anyone can paste it into their AI.

**Count:** about 480 controls in the app. 47 are on screen in SIMPLE before you open anything. The rest sit in PRO menus, fold-out panels and popups.

**The guide page:** zaomixz.vercel.app/how.html (COPY ALL button), same text at zaomixz.vercel.app/llms.txt. Linked from the ? panel. Nothing private in it: no keys, storage, wallets or sources.

## Cut (dead or doing nothing for us)

| Control | Why |
|---|---|
| SOUNDCLOUD and SPOTIFY tabs | Their songs never play on the decks (no licence, and their APIs only give previews). Two tabs that lead nowhere. |
| Decks C and D (4 DECK, 40 controls) | Already hidden since PR 4. Unfinished. Delete the code. |
| PLUGINS (load a .js file) | Lets anyone run outside code inside the app. Risky, nobody uses it. |
| QR Sync / Export / Import (page corner) | Same job as EXPORT ALL / IMPORT in settings. Two places for one thing. |
| YouTube API key box (in STREAM) | Asks the user for their own Google key. Nobody will. Read chat through Restream later instead. |
| VIZ / BARS / RGB | Three visualizer switches nobody touches. Keep one VIZ toggle at most. |

## Merge (two buttons doing one job)

| Controls | Into |
|---|---|
| AUTO MIX and DJ MIXZ | DJ MIXZ only. AUTO MIX is the older engine DJ MixZ already rides on. |
| SUGGEST and the switch pad | The switch pad. SUGGEST shows the same kind of next-track picks. |
| ?, GUIDE, TRY A MOVE | One HELP button with three choices: shortcuts, what's on screen, try a move. |
| TRAVEL and PHONE | PHONE. The phone remote does what travel mode tried to do, better. |
| SHARE MIX (top bar) and SHARE THE MIX (now playing) | Keep the one on the now playing strip. |

## Keep, but fix the name

| Control | Change |
|---|---|
| STEMS | It only splits by frequency, not real vocals/drums. Rename to BANDS, or cut until real stem separation exists. |
| PRO badge on DJ MIXZ | Two "PRO"s in the top bar (the badge and the SIMPLE/PRO switch). Drop the badge until there is a paid plan. |
| TEST | Testing tool for Zaal and IMan. Hide it from normal users (show only with ?test in the link). |

## Keep as is

Decks (play, cue, sync, load, nudge, tempo, key lock, slip, loops, hot cues, FX), mixer (volumes, crossfader, EQ and kills, headphones, fader tools), switch pad, library tabs LOCAL / RECENT / LIKED / PLAYLISTS / AUDIUS / ZAO / BATTLES, DJ MixZ panel, PHONE, INSTALL, LIBRARY, NOW PLAYING strip, set list export, RECORD, GO LIVE / OBS, CHAT (Twitch), controller buttons (LIGHTS ON, DECK AUDIO, LEARN).

## If Zaal says yes

One PR: cut the six, merge the five, rename three. The top bar goes from 11 buttons to 7: DJ MIXZ, LIBRARY, PHONE, SIMPLE | PRO, INSTALL, HELP, and the volume.

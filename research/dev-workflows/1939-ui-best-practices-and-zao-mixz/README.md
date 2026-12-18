---
topic: dev-workflows
type: research
status: research-complete
last-validated: 2026-10-25
superseded-by:
related-docs: ""
original-query: "Zaal DM 22054-22057: clean up the top button colors (just white); research UI best practices for websites and see if MixZ fits"
tier: STANDARD
---
# 1939 - UI best practices, and how ZAO MixZ measures up

From IMan, Sun 25 Oct 2026. Checked against Zaal's live stream photo of zaomixz.vercel.app (DM 22004) and the code on PR 73.

## The rules that matter most (short list)

1. **One main action per screen, and it is the loudest thing on it.** Size, color and position say what matters. Secondary buttons are quieter.
2. **Never hide the main action.** Nothing important inside a sideways-scrolling bar or behind a menu. Put it first (left on desktop, bottom on phones).
3. **Group, do not list.** Related controls sit together with space between groups. Seven plus or minus two items per group, then a menu.
4. **Color means something.** A few colors, each with one job (play = green, live = red, deck A = cyan, deck B = orange). Do not color everything the same, and do not leave everything white either.
5. **Contrast you can read.** Text at least 4.5:1 against its background (WCAG 2.2 AA), 3:1 for big text and button edges.
6. **Big targets.** At least 24 x 24 px (WCAG 2.2), 44 x 44 px for touch. The main action bigger still (Fitts's law: big and close is fast).
7. **Show state.** On/off, active, loading and errors are visible without hovering (Nielsen heuristic 1: visibility of system status).
8. **Same thing, same place, same name** everywhere (desk, phone, help page). Labels in plain words, not internal names.
9. **Fewer choices on the main view.** Advanced controls live in a PRO view; the simple view shows only what a first-time user needs (progressive disclosure).
10. **Test on the real screen size.** Stream layouts, laptops (1366 px wide) and phones all need checking.

## MixZ, rule by rule (SIMPLE view, as streamed 25 Oct)

| Rule | Before | Status |
|---|---|---|
| 2. Never hide the main action | AUTO MIX was pushed off the right edge of a scrolling top bar by the 8 switches; Zaal could not find it live | **Fixed in PR 73**: AUTO MIX is now first on the left |
| 4. Color means something | The 8 switches and several toolbar buttons were plain white/grey | **Fixed in PR 73**: each switch has its own color; deck colors unchanged |
| 1. One loud main action | AUTO MIX, 8 switches, FX BOARD, LIBRARY, PHONE, FEEDBACK, ?, SETTINGS all similar weight | Partly: AUTO MIX now first and colored; next step is making it clearly the biggest |
| 3. Group, do not list | 14+ items in one row | Open: split into [AUTO MIX] [8 switches] [LIBRARY PHONE] [? SETTINGS], FEEDBACK into SETTINGS |
| 7. Show state | "New version ready" pops over the library mid-stream | Open: move it to a small dot on SETTINGS while live |
| 9. Fewer choices | FX BOARD shows on the shared app though all sounds are off there | Open: hide FX BOARD when the board is empty |
| 10. Real screen sizes | Top bar overflowed on Zaal's stream window | Open: test at 1366 and 1920 wide after PR 73 is merged |
| 6. Big targets | Switch chips are 26 px tall | OK on desktop; phone uses the 36 px chips |

## Next steps (small, one PR)

1. AUTO MIX bigger than everything else in the bar.
2. Group the bar into four clusters with gaps; FEEDBACK moves into SETTINGS.
3. Hide FX BOARD when there are no pads.
4. "New version ready" becomes a dot on SETTINGS while a stream is live.

## Sources

- Nielsen Norman Group, 10 usability heuristics: https://www.nngroup.com/articles/ten-usability-heuristics/
- WCAG 2.2 (contrast 1.4.3, non-text contrast 1.4.11, target size 2.5.8): https://www.w3.org/TR/WCAG22/
- Fitts's law in UI: https://www.nngroup.com/articles/fitts-law/
- Progressive disclosure: https://www.nngroup.com/articles/progressive-disclosure/

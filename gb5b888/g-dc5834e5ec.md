# Blueprint look guide

Reference image: the 6-frame grid next to this file shows the target look. Match it closely. If you cannot open the image, follow this guide exactly.

## Goal
A technical blueprint (cyanotype) sheet: white line drawings on deep blue paper, drafting details (dimension lines, numbered balloons, hatching, title block, parts list), handwritten technical lettering, paper stains and folds; drawings draw themselves on as if by an invisible drafting pen.
## Must have (every frame)
1. Deep blueprint blue paper (#1E4FA0 to #2459B3) with subtle texture, faint grid, fold lines and slight stains/vignette.
2. All drawing in white/pale-blue lines (2-3 px) with drafting conventions: dimension arrows, numbered circle balloons, leader lines, hatching, center lines.
3. A title block in the bottom-right corner (box with title, inventor, date, scale, "PATENT PENDING"-style stamp) and a parts list table.
4. Technical handwritten lettering (all caps, slightly irregular) for notes.
5. Drawings appear stroke by stroke; occasional soft white "light" bleed.
## Never
- No colored fills (except very faint white tints), no cartoon outlines, no other paper colors.
## Palette
blue #2155A8, dark blue #173E80, line white #EAF2FF, pale blue #A9C4F0.
## Characters (example only: always use the user's own story, people, product and topic; never add these example characters or the parol unless the user's idea has them)
Objects as machines/diagrams: "The Parol" as a technical drawing with numbered parts (bamboo frame, papel de hapon, light bulb), a house cross-section, a plane trajectory, simple figure outlines in technical style.
## How to draw it in code (Canvas 2D)
- Paper: gradient blue + noise + grid lines alpha .08 + 2 fold lines (light/dark pairs).
- Lines: stroke white with slight width noise; animate drawing by length.
- Balloons: circle + number + leader line with dot; dimensions: line with arrowheads and centered number.
- Title block: grid of rectangles with small caps text.
## Motion & camera
Pans and zooms across the sheet as parts are drawn; an exploded view separating parts; notes boxes appear; ending pull-back showing the whole sheet.
## Text & captions
Technical lettering font (e.g. "Architects Daughter" caps); captions as NOTE boxes with a number (white border on blue), top or bottom.
## 9:16 layout
Main drawing centered, notes box at top, title block and parts list at the bottom right, caption note at about 85%.
## Self-check (stills at 10%, 50%, 85%)
Blue paper with grid/folds? White drafting lines with dimensions/balloons? Title block? Fix before export.

---
Reference frames (ref image): taken from the blueprint demo film of Lemo-Opuscar by Lemomo (LemoLab), https://github.com/lemomo-ai/lemo-opuscar, licensed CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/). The frames were scaled and arranged into a grid. This guide is original text.

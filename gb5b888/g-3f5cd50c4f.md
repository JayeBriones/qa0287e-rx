# 60s Spy Title Sequence look guide

Reference image: the 6-frame grid next to this file shows the target look. Match it closely. If you cannot open the image, follow this guide exactly.

## Goal
A 1960s spy-movie title sequence: torn and cut paper silhouettes, bold condensed jagged letters that characters walk between, flat mustard, red, black and cream colors, paper grain, a secret-agent figure in a hat and trench coat, a key motif.
## Must have (every frame)
1. Flat cut-paper colors: mustard (#E0A52A), brick red (#D0452C), black (#161414), cream (#EDE3CF), with visible paper grain and slightly rough scissor edges.
2. Giant condensed letters (rough-edged, like cut paper) used as scenery: characters walk/run in front of or between letters.
3. Silhouette characters: tall thin figures with hats, coats, scarves, built from flat shapes, jointed limbs with simple walk cycles.
4. Graphic motifs: an eye, a keyhole, diagonal stripes, rooftops and windows as flat shapes, train cars, telephone wires.
5. Captions in a small black tag with a red key/icon, bottom-left.
## Never
- No gradients, no 3D, no detailed faces, no modern UI, no photos.
## Palette
mustard #E0A52A, red #D0452C, black #161414, cream #EDE3CF, window yellow #F2C14E, grey #4A4644.
## Characters (example only: always use the user's own story, people, product and topic; never add these example characters or the parol unless the user's idea has them)
Migo as a small silhouette with a cap; Lola with a bun and shawl; Tatay as the "agent" in a cap and jacket with a balikbayan box; a parol as the glowing "secret". Barrio rooftops and a jeepney as flat shapes.
## How to draw it in code (Canvas 2D)
- Paper shapes: polygons with jittered edges (add small noise to each vertex), flat fill, 1 px darker cut-edge line, soft 3 px offset shadow at alpha .25.
- Letters: draw text in a heavy condensed font (e.g. "Bebas Neue", "League Gothic"), then roughen edges by drawing the glyph path with a jagged mask, or stack slight offsets.
- Grain: noise overlay alpha .06.
- Figures: rigid parts rotated at joints; walk = alternating leg angles.
## Motion & camera
Jazzy, rhythmic: lateral camera trucking past letters, cuts on the beat, shapes sliding in like paper pulled across a table, letter-by-letter title reveals.
## Text & captions
Title cards in condensed caps; captions in a black tag with a red key icon, bottom-left.
## 9:16 layout
Giant letters fill the middle band, the figure walks at the baseline at 70%, sky color above, caption at about 88%.
## Self-check (stills at 10%, 50%, 85%)
Flat cut-paper colors with grain? Giant rough letters as scenery? Silhouette figures? Fix before export.

---
Reference frames (ref image): taken from the spy-titles demo film of Lemo-Opuscar by Lemomo (LemoLab), https://github.com/lemomo-ai/lemo-opuscar, licensed CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/). The frames were scaled and arranged into a grid. This guide is original text.

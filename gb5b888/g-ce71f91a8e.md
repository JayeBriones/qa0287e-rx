# Woodcut Print look guide

Reference image: the 6-frame grid next to this file shows the target look. Match it closely. If you cannot open the image, follow this guide exactly.

## Goal
A carved woodcut/linocut print come to life: bold black areas and white cut lines, gouge marks that follow the form, a printed paper sheet on a dark background, with very rare touches of a single warm color (fire, cheeks).
## Must have (every frame)
1. Mostly black and cream/white only; the image is defined by carved white lines on black (or black lines on cream).
2. Visible gouge marks: parallel carved lines that follow the shape of objects (contour hatching), with uneven chisel edges.
3. Printed texture: slightly uneven ink coverage, small specks, wood grain in large black areas.
4. Scenes framed as a print with a margin, sometimes on a rolled or framed sheet against a dark backdrop.
5. A single sparing warm accent (#D9643A) only for fire/light or a blush.
## Never
- No gradients or soft shading, no full color, no thin vector lines, no photographic detail.
## Palette
ink black #141414, paper #EFE7D6, warm accent #D9643A.
## Characters (example only: always use the user's own story, people, product and topic; never add these example characters or the parol unless the user's idea has them)
Stocky folk-art figures (round heads, knitted caps, long coats) carved in silhouette with white detail cuts. Filipino scenes: a barrio at night with a church bell tower, a bahay kubo, a family by a lamp, a parol glowing (the one accent).
## How to draw it in code (Canvas 2D)
- Work on a black "block" canvas; "carve" by drawing cream strokes: contour hatching = many parallel offset lines following a shape's outline/direction, widths 2-5 px with tapered ends.
- Edges: add jagged noise to cut edges.
- Print: overlay paper texture, randomly drop ink in tiny specks, add faint wood grain lines in black areas.
- Accent: a few cut areas filled with the warm color, multiplied.
## Motion & camera
Slow pans across the print, shapes "carve in" (white lines appear like a gouge moving), characters move in simple limited animation (2-3 poses), occasional page/print transitions.
## Text & captions
Classic serif (e.g. "IM Fell English") in black on the cream margin below the print.
## 9:16 layout
A vertical print panel (with a cream margin) filling most of the frame; caption in the bottom margin at about 88%.
## Self-check (stills at 10%, 50%, 85%)
Black/cream carved look with contour gouge lines? Print texture? Only one sparing warm accent? Fix before export.

---
Reference frames (ref image): taken from the woodcut demo film of Lemo-Opuscar by Lemomo (LemoLab), https://github.com/lemomo-ai/lemo-opuscar, licensed CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/). The frames were scaled and arranged into a grid. This guide is original text.

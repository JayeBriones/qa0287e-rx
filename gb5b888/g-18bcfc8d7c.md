# Pen Plotter look guide

Reference image: the 6-frame grid next to this file shows the target look. Match it closely. If you cannot open the image, follow this guide exactly.

## Goal
A real pen plotter machine drawing on paper, filmed close: the black plotter carriage and rail move across a cream sheet, a felt pen draws dense brown contour lines, profiles and numbers, then a red pen draws the key line; shallow depth of field, warm desk light.
## Must have (every frame)
1. A physical plotter: black metal rail and carriage holding a pen (red cap, blue cap etc.), casting real shadows on the paper.
2. Cream paper (#EFE7D6) with lines being drawn live by the pen tip — the drawing grows exactly where the pen is.
3. Dense brown contour lines (topographic style, #7A4A33) or charts, plus a red pen (#D9302A) for highlight lines and big numbers.
4. Close camera with shallow depth of field and warm light; small printed labels and thin frames like a map sheet.
5. Numbers/labels drawn in a thin single-line font (like plotter lettering).
## Never
- No flat digital overlays that are not drawn by the pen, no dark scenes, no cartoon characters.
## Palette
paper #EFE7D6, contour brown #7A4A33, ink black #1E1E1E, red #D9302A, machine black #1A1A1C, rail metal #9EA3A8.
## Characters (example only: always use the user's own story, people, product and topic; never add these example characters or the parol unless the user's idea has them)
No characters: the story is drawn as a map and charts — the barrio's contour map, a dashed route of Tatay's journey, a line chart of days until Christmas, the parol drawn as a single red outline at the end, big red numbers.
## How to draw it in code
If three.js is available (npm "three" or a CDN), build it in real 3D with three.js. If not, fake it convincingly in Canvas 2D (isometric/axonometric projection, depth-sorted shapes, painted shadows) and say so.
- Paper as a plane with a canvas texture that you draw on progressively (update texture each frame); carriage = boxes; pen = cylinder whose tip follows the current drawing point.
- 2D fallback: top/oblique view, draw the paper canvas progressively, draw the carriage and pen as shaded shapes with drop shadows, blur the far edges.
## Motion & camera
Mechanical precision: pen moves fast along paths, lifts between strokes (tiny jump), carriage slides on the rail. Camera glides close over the paper, then pulls back to reveal the full sheet.
## Text & captions
Thin single-stroke font for drawn labels; captions small clean sans at the bottom on the paper margin.
## 9:16 layout
Paper fills the frame, rail across the top third or diagonal, pen near the center, caption at about 88%.
## Self-check (stills at 10%, 50%, 85%)
Plotter machine visible? Lines drawn live by the pen? Brown contours + red highlight? Shallow DOF? Fix before export.

---
Reference frames (ref image): taken from the pen-plotter demo film of Lemo-Opuscar by Lemomo (LemoLab), https://github.com/lemomo-ai/lemo-opuscar, licensed CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/). The frames were scaled and arranged into a grid. This guide is original text.

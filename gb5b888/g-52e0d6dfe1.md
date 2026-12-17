# Chalkboard look guide

Reference image: the 6-frame grid next to this file shows the target look. Match it closely. If you cannot open the image, follow this guide exactly.

## Goal
A real classroom chalkboard: dusty white and colored chalk on a dark green board with a wooden frame and chalk tray, characters and diagrams written stroke by stroke with chalky texture.
## Must have (every frame)
1. Dark green slate board (#1F3A30 to #27463A) with faint eraser smears and dust; wooden frame and tray visible at the edges in wide shots.
2. All marks are chalk: grainy, broken strokes with dusty edges and slight transparency; white is main, with orange/yellow/pink chalk accents.
3. Writing appears stroke by stroke in correct stroke order, with a small chalk-dust puff at stroke starts.
4. Boxes, underlines, arrows, circles and dotted guides drawn by hand; a date written in the top corner.
5. Subtitles in a small dark translucent box at the bottom (outside the chalk drawing style).
## Never
- No clean vector lines, no fills, no bright digital colors, no photo textures, no cartoon outlines.
## Palette
board #22423A, smear #2C4F45, chalk white #EDEDE4, orange #E58A3A, yellow #E8D36A, pink #E49AA6, wood #6B4A2E.
## Characters (example only: always use the user's own story, people, product and topic; never add these example characters or the parol unless the user's idea has them)
Chalk drawings of simple people and objects (a child, a lola, a father with a bag, a parol star, a house, a plane), drawn like a teacher would: outlines with a little hatching.
## How to draw it in code (Canvas 2D)
- Chalk stroke: along a path, stamp many tiny semi-transparent dots/short dashes with random gaps (texture noise), width 6-10 px, alpha .7-.9; skip stamps where a noise value is low to make the broken texture.
- Dust: faint white blur (alpha .05) around recent strokes; tiny particles falling at stroke start.
- Board: dark green fill + large soft smear blobs + fine noise.
- Reveal strokes progressively in order; text via a handwriting font converted to chalk by clipping the chalk texture to the glyphs.
## Motion & camera
Teacher pace: strokes appear one by one, camera slowly pans across the board and zooms in on details. Occasional eraser wipe leaving a smear.
## Text & captions
Board text in handwritten chalk style. Caption: small sans in a dark translucent rounded box at the bottom center.
## 9:16 layout
Board fills the frame (frame edges on the sides), title and date at the top, main drawing in the middle, caption at about 88%.
## Self-check (stills at 10%, 50%, 85%)
Dark green board with smears? Grainy chalk strokes appearing in order? White + 1-2 chalk accent colors? Fix before export.

---
Reference frames (ref image): taken from the chalkboard demo film of Lemo-Opuscar by Lemomo (LemoLab), https://github.com/lemomo-ai/lemo-opuscar, licensed CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/). The frames were scaled and arranged into a grid. This guide is original text.

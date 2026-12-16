# Watercolor Brush look guide

Reference image: the 6-frame grid next to this file shows the target look. Match it closely. If you cannot open the image, follow this guide exactly.

## Goal
A quiet hand-painted watercolor book: soft washes on warm cream paper, lots of empty space, elegant serif type. Calm, airy, gentle.
## Must have (every frame)
1. Warm cream paper (#ECE6D2) with soft grain, visible as the main color of the frame (40%+ empty space).
2. Washes have soft blooming edges and darker pigment pooling at the rims; colors are muted and layered (distant layers lighter and bluer).
3. Thin dark-brown hand-drawn line (#5A3A2A) used sparingly for ground lines, branches and trunks.
4. Landscapes are layered strips: far hills pale, middle hills warmer, foreground with small detailed plants/trees.
5. A small round sun or moon painted as a flat circle with faint horizontal brush streaks.
## Never
- No hard vector fills, no outlines around every shape, no saturated neon, no black backgrounds, no 3D.
## Palette
paper #ECE6D2, earth #D9A27A, terracotta sun #D9573B, sage #8FAF8A, leaf green #5D8C5A, deep green #2F6A4A, sky grey-blue #9FB3C2, brown line #5A3A2A.
## Characters
Small figures (1/10 of frame), simple painted shapes without heavy outlines, soft shadows. Filipino setting: rice fields, nipa hut, coconut palms, carabao, river.
## How to draw it in code (Canvas 2D)
- Wash: build a wobbly polygon, fill at alpha .25-.4 several times with slight offsets (3-6 layers), then stroke the same path with the same color at alpha .35 and width 3 to make the darker rim. Use globalCompositeOperation "multiply" so overlaps darken.
- Granulation: overlay 3000 random dots of the wash color at alpha .05 inside the shape.
- Trees: brown line trunk (tapered), leaves as clusters of 20-60 small soft ellipses.
- Paper: cream fill + grain + subtle warm vignette.
## Motion & camera
Very slow lateral drifts (left to right), elements paint themselves in (alpha grows from 0 with a soft spreading edge over 0.6-1.0 s). Birds/leaves drift slowly. Cross-dissolve between scenes.
## Text & captions
Italic serif (e.g. "Cormorant Garamond Italic") in dark brown, centered at the bottom, no box. Small caps chapter label top-left (e.g. "01 / 05").
## 9:16 layout
Horizon around 55% height, sky and sun above, painted ground below, caption at about 85%. Use a lot of empty paper on top.
## Self-check (stills at 10%, 50%, 85%)
Soft bleeding edges with darker rims? Muted colors on cream paper? Plenty of empty space? No hard vector look? Fix before export.

---
Reference frames (ref image): taken from the watercolor demo film of Lemo-Opuscar by Lemomo (LemoLab), https://github.com/lemomo-ai/lemo-opuscar, licensed CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/). The frames were scaled and arranged into a grid. This guide is original text.

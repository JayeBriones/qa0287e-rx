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
6. Every painted area must show real watercolor behaviour up close: uneven pigment (lighter and darker patches inside one shape), a darker dried rim, soft bleeding where two wet colors touch, and paper texture showing through. If a shape looks like a flat vector blob with a blur, it is wrong.
7. Plants and trees are detailed (dozens of small leaf dabs, thin branching lines), like the reference, not simple ball shapes.
## Night scenes
Keep the cream paper as the base but lay pale indigo/blue-grey washes (#6F7FA6 to #3E4A72 at alpha .35-.6) over the sky, darker toward the top; the moon is a pale cream circle with a soft halo; warm light (lamp, parol) is a glowing yellow-orange wash that bleeds outward. Night must read as night, but never pure black.
## Never
- No hard vector fills, no outlines around every shape, no saturated neon, no pure black backgrounds, no 3D.
- No blob figures: people have painted heads, hair, clothes folds and hands, drawn with wash layers plus a few thin brown lines.
## Palette
paper #ECE6D2, earth #D9A27A, terracotta sun #D9573B, sage #8FAF8A, leaf green #5D8C5A, deep green #2F6A4A, sky grey-blue #9FB3C2, brown line #5A3A2A.
## Characters (example only: always use the user's own story, people, product and topic; never add these example characters or the parol unless the user's idea has them)
Figures are small in wide shots (1/10 of frame); close-ups are allowed but must stay painterly (wash layers, soft edges, a few thin brown lines for eyes, hair and hands). Filipino setting: rice fields, nipa hut, coconut palms, carabao, river.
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
Horizon around 55-60% height. The empty paper lives in the SKY (top). The lower part must be painted foreground layers all the way down (rice paddies, path, grass dabs, water, a closer bush or palm at the edge), lighter toward the bottom, never one flat colour band. Captions sit over this painted foreground at about 85%. Characters stand on the ground line large enough to read (at least 12% of frame height in wide shots).
## Self-check (stills at 10%, 50%, 85%)
Soft bleeding edges with darker rims? Muted colors on cream paper? Plenty of empty space? No hard vector look? Fix before export.

---
Reference frames (ref image): taken from the watercolor demo film of Lemo-Opuscar by Lemomo (LemoLab), https://github.com/lemomo-ai/lemo-opuscar, licensed CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/). The frames were scaled and arranged into a grid. This guide is original text.

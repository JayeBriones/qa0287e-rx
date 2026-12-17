# Color-Coded Mechanism look guide

Reference image: the 6-frame grid next to this file shows the target look. Match it closely. If you cannot open the image, follow this guide exactly.

## Goal
A clean mechanical explainer: a precise 3D mechanism (gears, springs, wheels) in soft pastel color-coding per system on a warm light background, rendered with gentle ambient occlusion, plus thin leader labels and big numbers. Like a beautiful museum diagram of how a watch works.
## Must have (every frame)
1. Warm off-white background (#EFEBE4) and light grey base plates/housing (#D7D3CC).
2. Mechanical parts in real 3D with soft shading and AO; each SYSTEM has its own pastel color: mustard (#E3B23C), teal green (#6CC0A0), lavender blue (#7F8CE0), accent red (#E5462E) for the key part.
3. Precise motion: gears mesh and turn at correct relative speeds, springs oscillate, levers tick.
4. Thin leader lines with small colored dots and labels; big numbers with small explanation ("4,800×").
5. Tiny mono header labels at the top (FIG. 1 · …) and bilingual-style captions bottom-left.
## Never
- No dark backgrounds, no photoreal metal, no cartoon outlines, no clutter.
## Palette
bg #EFEBE4, plate #D7D3CC, mustard #E3B23C, teal #6CC0A0, lavender #7F8CE0, red #E5462E, text #2A2A2A.
## Characters (example only: always use the user's own story, people, product and topic; never add these example characters or the parol unless the user's idea has them)
The mechanism is the hero. For a family story: a "parol machine" or clock mechanism where each system represents a family member (Tatay's gear far away, Migo's small gear, Lola's spring), turning until the light (red part) switches on at midnight.
## How to draw it in code
If three.js is available (npm "three" or a CDN), build it in real 3D with three.js. If not, fake it convincingly in Canvas 2D (isometric/axonometric projection, depth-sorted shapes, painted shadows) and say so.
- Gears: extrude a toothed 2D shape (involute-ish), assign pastel materials (MeshStandardMaterial roughness .7), ambient occlusion or soft shadows.
- Ratios: rotate each gear by angle = base * ratio.
- 2D fallback: draw gears as flat toothed shapes with a lighter top face and darker side band (2.5D).
## Motion & camera
Slow orbits and close-ups along the gear train, a cut-open watch case revealing the mechanism, exploded-by-system view, then reassembly.
## Text & captions
Clean sans (e.g. "Inter"); big numbers bold; captions bottom-left with a short line of subtitle text.
## 9:16 layout
Mechanism centered and large, labels on the sides, big number in the upper third, caption at about 88%.
## Self-check (stills at 10%, 50%, 85%)
Warm light background? Pastel color per system + red key part? Precise meshing motion? Thin labels? Fix before export.

---
Reference frames (ref image): taken from the precise-mechanism demo film of Lemo-Opuscar by Lemomo (LemoLab), https://github.com/lemomo-ai/lemo-opuscar, licensed CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/). The frames were scaled and arranged into a grid. This guide is original text.

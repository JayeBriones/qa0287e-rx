# Radar Sweep Documentary look guide

Reference image: the 6-frame grid next to this file shows the target look. Match it closely. If you cannot open the image, follow this guide exactly.

## Goal
A dark, cinematic documentary in moody 3D: night landscapes, a big radio dish or machinery under stars and wind, cool blue-grey lighting, subtle rain/particles, thin technical overlays (charts, angles, timestamps), and restrained serif titles. Serious, tense, awe-inspiring.
## Must have (every frame)
1. Very dark scenes (#07090C) lit by cool moonlight/blue-grey; low-key lighting with a few highlights.
2. Clean 3D objects with realistic but simple materials (metal, concrete, terrain), soft fog, stars, rain or dust particles.
3. Thin technical overlays: small mono labels, angle readouts ("37.2°"), line charts drawn live, timestamps.
4. Restrained typography: thin serif or light sans titles; small bilingual captions bottom-left.
5. Slow camera moves, cinematic framing, occasional monitor/inset showing a key image.
6. Silhouettes have natural human shapes (head, shoulders, coat, cap, bag, slight pose), lit from behind with a thin rim light; never capsule mannequins.
## Never
- No bright colors, no cartoon style, no busy UI.
## Palette
night #07090C, blue-grey #2A3440, steel #8A97A6, white text #E6EAEE, accent warm #F2B33A (rare).
## Characters (example only: always use the user's own story, people, product and topic; never add these example characters or the parol unless the user's idea has them)
Silhouettes only. Story: a stormy night at the port/airport, a radar/dish tracking Tatay's plane (angle readouts, a line chart of wind), a monitor inset showing the barrio's parol lighting up, the final arrival in quiet light.
## How to draw it in code
If three.js is available (npm "three" or a CDN), build it in real 3D with three.js. If not, fake it convincingly in Canvas 2D and say so. (fog, PointLight/DirectionalLight, particles, simple models from primitives). 2D overlays drawn on a canvas layer.
## Motion & camera
Slow dolly/crane, wind and rain motion, readouts updating, chart lines drawing.
## Text & captions
Light serif title (e.g. "Cormorant"), mono readouts, small captions bottom-left.
## 9:16 layout
Subject centered-low with sky above, overlays at the top/right, caption at about 88%.
## Self-check (stills at 10%, 50%, 85%)
Dark cinematic 3D night + technical overlays + restrained type? Fix before export.

---
Reference frames (ref image): taken from the dark-documentary demo film of Lemo-Opuscar by Lemomo (LemoLab), https://github.com/lemomo-ai/lemo-opuscar, licensed CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/). The frames were scaled and arranged into a grid. This guide is original text.

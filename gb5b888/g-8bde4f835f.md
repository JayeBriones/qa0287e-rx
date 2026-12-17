# Projection-Mapped Model look guide

Reference image: the 6-frame grid next to this file shows the target look. Match it closely. If you cannot open the image, follow this guide exactly.

## Goal
A white architectural model of a town/city (all buildings in matte white/beige) in a dark room, with data projected onto it: buildings light up in orange or blue by category, shadows sweep, numbers and labels appear in thin type. Elegant urban-data storytelling.
## Must have (every frame)
1. A detailed white/clay model city (blocks, streets, river, bridges) with soft ambient occlusion, on a dark backdrop.
2. Projection highlights: selected buildings glow in orange (#F2A03A) or blue shades, like light projected on the model.
3. Thin overlay typography: big light numbers ("23%", "2025") with small labels and legends.
4. Sun/shadow animation sweeping across the model when relevant.
5. Bilingual-style small captions bottom-center.
## Never
- No textures or colors on the model except projected light, no cartoon outlines, no heavy UI.
## Palette
model #D9D2C6, shadow #6E6A64, backdrop #0E0E10, orange #F2A03A, blue gradient #1E4FD8→#9CC8FF, text #F0F0F0.
## Characters (example only: always use the user's own story, people, product and topic; never add these example characters or the parol unless the user's idea has them)
No characters: the barrio as a white model; the house with the parol glows warm; Tatay's route lights up building by building from the port to the house; final shot with all homes glowing with parols.
## How to draw it in code
If three.js is available (npm "three" or a CDN), build it in real 3D with three.js. If not, fake it convincingly in Canvas 2D and say so. (boxes with MeshStandardMaterial white, soft shadows/AO; projected colors via emissive or per-building color changes). 2D fallback: isometric white blocks with shadows and color overlays.
## Motion & camera
Slow orbits and pushes over the model, highlights spreading, shadows moving, numbers counting.
## Text & captions
Thin light sans (e.g. "Inter Light") for numbers; small captions bottom-center.
## 9:16 layout
Model fills the frame at an angle, numbers top-left, caption at about 88%.
## Self-check (stills at 10%, 50%, 85%)
White model city + projected color highlights + thin big numbers? Fix before export.

---
Reference frames (ref image): taken from the white-model demo film of Lemo-Opuscar by Lemomo (LemoLab), https://github.com/lemomo-ai/lemo-opuscar, licensed CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/). The frames were scaled and arranged into a grid. This guide is original text.

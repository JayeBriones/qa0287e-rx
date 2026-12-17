# 2.5D Pixel Art look guide

Reference image: the 6-frame grid next to this file shows the target look. Match it closely. If you cannot open the image, follow this guide exactly.

## Goal
"HD-2D" look: pixel-art sprite characters standing in a real 3D diorama world (voxel/blocky buildings, water, lamps) with cinematic lighting, strong depth of field (tilt blur), bloom, god rays, and a moody night palette.
## Must have (every frame)
1. Characters are FLAT 2D pixel-art sprites (crisp pixels, drawn on a plane facing the camera) placed in a 3D scene — not voxel/3D-block figures.
2. The world is 3D and slightly blocky/voxel-like (wooden docks, stone, houses with glowing windows, water).
3. Depth of field like a miniature: a sharp band of about 30-40% of the frame height holds the subject AND its surroundings (village, pier, houses readable); blur only the far top and the near bottom. Never let blur cover most of the frame. Use wide establishing shots of the lit village, not only close-ups.
4. Cinematic light: warm lamp and fire light with bloom and glow halos, cool blue moonlight, visible light beams; most scenes are night or dusk.
5. Elegant serif italic captions; dialog in a thin-bordered dark box with a small name tab.
## Never
- No flat 2D backgrounds, no fully sharp images, no cartoon outlines, no daylight pastel palette by default, no realistic human 3D models.
## Palette
night blue #0E1A2E #1F3550, sea #1B3A5C, warm lamp #FFB347 #FFD98A, fire #FF7A2A, wood #7A3E1E, stone #5C5F66, moon beam #BFD4FF.
## Characters (example only: always use the user's own story, people, product and topic; never add these example characters or the parol unless the user's idea has them)
Pixel sprites about 40-60 px tall in the low-res sprite space, with 2-3 shades; Pinoy cast (Migo with a parol, Lola with a shawl, Tatay with a balikbayan box). Settings: fishing village at night, pier, bahay kubo, church with lights, plaza with parols.
## How to draw it in code
If three.js is available (npm "three" or a CDN), build it in real 3D with three.js. If not, fake it convincingly in Canvas 2D (isometric projection, depth-sorted shapes, painted shadows) and say so.
- Sprites: draw pixel art to a small canvas, use as a texture with NearestFilter on a plane facing the camera.
- World: boxes/voxel geometry with MeshStandardMaterial, point lights at lamps, emissive windows.
- Post: depth-of-field/tilt blur (blur the top and bottom bands strongly), UnrealBloom, light shafts as additive transparent planes, rain or embers as particles, slight vignette.
- 2D fallback: paint blurred background and foreground layers, sharp middle band with the sprites, add glow halos with "lighter" compositing.
## Motion & camera
Slow cinematic dolly and crane moves over the diorama; characters walk with 2-4 frame sprite cycles; flickering flames, drifting embers or rain; rack focus between characters.
## Text & captions
Italic serif (e.g. "Cormorant Garamond Italic") in cream, bottom center; for dialog a dark translucent box with a thin light border and a name tab.
## 9:16 layout
Tilt the camera down onto the diorama so the scene fills the vertical frame; subject in the sharp middle band (40-65% height), blurred foreground at the bottom, captions at about 85%.
## Self-check (stills at 10%, 50%, 85%)
Pixel sprites in a 3D world? Strong depth-of-field blur? Warm glows + bloom at night? Fix before export.

---
Reference frames (ref image): taken from the hd-2d demo film of Lemo-Opuscar by Lemomo (LemoLab), https://github.com/lemomo-ai/lemo-opuscar, licensed CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/). The frames were scaled and arranged into a grid. This guide is original text.

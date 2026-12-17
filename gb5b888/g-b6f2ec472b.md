# LiDAR Survey look guide

Reference image: the 6-frame grid next to this file shows the target look. Match it closely. If you cannot open the image, follow this guide exactly.

## Goal
A LiDAR point-cloud documentary: landscapes appear as millions of glowing points (green/white) over black, then the trees are stripped away to reveal a bare-earth relief (grey shaded terrain) with hidden features traced in amber lines; technical overlays with coordinates and measurements.
## Must have (every frame)
1. Point clouds: dense small points with depth fade, colored by height/type (vegetation green-white, ground grey).
2. Bare-earth relief: smooth grey hillshade terrain with soft lighting, revealed after "removing" vegetation.
3. Amber/yellow tracing lines (#F2B33A) highlighting features (walls, paths, outlines), drawn progressively.
4. Technical HUD: coordinates and dataset info top-left (small mono), big amber numbers with units, thin bars comparing values.
5. Bilingual-style captions in a dark translucent box bottom-left.
## Never
- No cartoon illustrations, no flat UI cards, no saturated colors besides amber accent.
## Palette
black #050607, points green-white #CFE8C0 / #6F9A6A, terrain grey #B9B4AA, shade #6E6A62, amber #F2B33A, text #E8E8E8.
## Characters (example only: always use the user's own story, people, product and topic; never add these example characters or the parol unless the user's idea has them)
No characters: survey of the barrio at night as a point cloud; remove the trees to reveal the old path from the sea to the house (Tatay's way home) traced in amber; the house where the parol is (a bright point cluster).
## How to draw it in code
If three.js is available (npm "three" or a CDN), build it in real 3D with three.js. If not, fake it convincingly in Canvas 2D and say so. (THREE.Points with height-based colors; terrain as a displaced plane with MeshStandardMaterial; amber lines as Line2). 2D fallback: project generated 3D points to screen with depth-sorted small dots.
## Motion & camera
Slow drone-like flyovers, points fading in, a sweep that removes vegetation, lines tracing, camera settling on the key spot.
## Text & captions
Mono for data (e.g. "IBM Plex Mono"), clean sans for captions.
## 9:16 layout
Terrain fills the frame in perspective, HUD top-left, numbers mid-right, caption at about 88%.
## Self-check (stills at 10%, 50%, 85%)
Point cloud + bare-earth relief + amber tracing + data HUD? Fix before export.

---
Reference frames (ref image): taken from the lidar-survey demo film of Lemo-Opuscar by Lemomo (LemoLab), https://github.com/lemomo-ai/lemo-opuscar, licensed CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/). The frames were scaled and arranged into a grid. This guide is original text.

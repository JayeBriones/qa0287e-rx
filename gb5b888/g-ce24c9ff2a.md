# Isometric Infographic look guide

Reference image: the 6-frame grid next to this file shows the target look. Match it closely. If you cannot open the image, follow this guide exactly.

## Goal
A friendly isometric world map infographic: a big isometric landscape (fields, terraces, forests, rivers, ports, towns) with tiny people and vehicles, a dashed route line following a journey, big numbers with leader lines, and clean caption pills. Soft, warm, informative.
## Must have (every frame)
1. True isometric projection with three-tone flat shading (top light, two side tones) and no outlines.
2. Rich miniature landscape: trees as cones/balls, terraced fields, roads, rivers, a port with ships/containers, buildings.
3. A dashed journey line (white or dark) that draws along the route, connecting scenes.
4. Big numbers/labels with thin leader lines and small caps units ("1 SACK · 60 KG", "11,000 km").
5. Caption pills: white rounded pill with a small red dot and dark text, bottom center.
## Never
- No perspective camera, no outlines, no gradients, no dark palettes.
## Palette
grass #78B05A, dark green #4E8C46, tree #3E7C3A, path #E3C79A, soil #A9744F, roof red #D2483C, water #4C8FD6, sand #EADBB8, building beige #E6D3B3, text #2A2A2A.
## Characters (example only: always use the user's own story, people, product and topic; never add these example characters or the parol unless the user's idea has them)
Tiny people (2-4% of frame) and vehicles (jeepney, truck, boat, plane). Story as a journey map: Tatay's route from abroad to the barrio, Migo's house, the parol at the window.
## How to draw it in code (Canvas 2D)
- Iso projection as in other iso styles; depth sort objects.
- Terrain as a big iso slab with side faces (soil layers) visible at edges.
- Dashed route: setLineDash and animate lineDashOffset/progress along a polyline.
- Leader lines: thin line from object to a label with a small dot.
## Motion & camera
Slow continuous pans/zooms following the route line; tiny workers and vehicles moving; zoom into a building interior cut-away at the end.
## Text & captions
Clean sans (e.g. "Nunito Sans"); big numbers bold; caption pills bottom center.
## 9:16 layout
Landscape fills the frame diagonally, route line moving through it, numbers in empty corners, caption pill at about 88%.
## Self-check (stills at 10%, 50%, 85%)
Isometric 3-tone landscape? Dashed journey line? Big numbers + leader lines? Caption pill? Fix before export.

---
Reference frames (ref image): taken from the iso-infographic demo film of Lemo-Opuscar by Lemomo (LemoLab), https://github.com/lemomo-ai/lemo-opuscar, licensed CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/). The frames were scaled and arranged into a grid. This guide is original text.

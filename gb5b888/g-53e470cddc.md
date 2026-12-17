# Brick Toy look guide

Reference image: the 6-frame grid next to this file shows the target look. Match it closely. If you cannot open the image, follow this guide exactly.

## Goal
A tabletop stop-motion-like film made of plastic toy bricks: shiny bricks with studs, a brick-built character, baseplates on a real table, household objects as giant props, shallow depth of field and soft daylight. (Generic toy bricks only: no brand names or logos.)
## Must have (every frame)
1. Everything is built from rectangular plastic bricks and plates with round studs on top; slightly glossy plastic with soft highlights and tiny surface imperfections.
2. A green or grey studded baseplate on a wooden or light table; real-scale household props around (teacup, books, pencils) look huge.
3. Strong shallow depth of field (macro photography): background softly blurred, bokeh.
4. Soft natural window light, gentle shadows, bright primary colors (red, white, yellow, blue, green).
5. The character is brick-built (blocky body, simple printed face/visor), moves in small stop-motion steps.
## Never
- No brand names or logos on studs, no copies of real minifigures or sets, no cartoon outlines, no flat 2D shapes.
## Palette
brick red #C8241C, white #F2F2EE, yellow #F5C518, blue #1E64C8, green baseplate #3FA34D, dark grey #5B5F63, black #1C1C1C, table wood #B08A64.
## Characters (example only: always use the user's own story, people, product and topic; never add these example characters or the parol unless the user's idea has them)
A brick-built hero (e.g. a boy built from bricks with a printed smile) and brick versions of Lola and Tatay. Builds: a bahay kubo from brown/tan bricks, a jeepney from bricks, a parol made of transparent yellow bricks that lights up.
## How to draw it in code
If three.js is available (npm "three" or a CDN), build it in real 3D with three.js. If not, fake it convincingly in Canvas 2D (isometric projection, depth-sorted shapes, painted shadows) and say so.
- Brick geometry: rounded box (or box with small bevel) + cylinders for studs; MeshPhysicalMaterial with clearcoat 0.6-1, roughness 0.25.
- Environment light (simple gradient env map) + one soft directional light with shadows; table plane with wood color.
- Post: depth of field (BokehPass) and slight bloom; mild film grain.
- Stop-motion feel: update character poses on twos (every 2 frames), small snaps, occasional brick "clicks" into place.
- 2D fallback: draw bricks as rounded rectangles with stud ellipses, highlights and shadows, blur the background layer.
## Motion & camera
Macro camera with slow pushes and low angles at brick level; bricks fly in and snap into place (build sequences); character hops/waddles; rack focus between foreground and background.
## Text & captions
Rounded bold sans (e.g. "Nunito Black") in white with soft shadow; captions on a dark rounded pill with a small brick icon, bottom center.
## 9:16 layout
Low camera so the build rises vertically: baseplate in the lower third, the build/character centered and tall, blurred household props in the background top.
## Self-check (stills at 10%, 50%, 85%)
Studded glossy bricks? Table + giant props? Strong DOF? No logos? Fix before export.

---
Reference frames (ref image): taken from the brick-toy demo film of Lemo-Opuscar by Lemomo (LemoLab), https://github.com/lemomo-ai/lemo-opuscar, licensed CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/). The frames were scaled and arranged into a grid. This guide is original text.

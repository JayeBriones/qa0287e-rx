# Crayon Picture Book look guide

Reference image: the 6-frame grid next to this file shows the target look. Match it closely. If you cannot open the image, follow this guide exactly.

## Goal
A children's picture book drawn live in wax crayon on cream paper. Feels hand-made by a careful kid-at-heart illustrator: warm, simple, sleepy.
## Must have (every frame)
1. Cream, toothy paper fills the whole frame (#E8E3CF with faint grain). Never a flat digital white or a gradient sky by default.
2. Every shape is filled with visible diagonal crayon hatching that leaves paper showing through (about 20-35% gaps). No solid flat fills.
3. Outlines are thin, wobbly, dark navy crayon (#2E2F5E), slightly broken, never perfect vector strokes.
4. Big simple shapes: house = box + triangle roof, moon = circle with face, trees = scribbled ball on a stick.
5. Night scenes switch the paper to a blue watercolor wash (#3B4377 to #4A5590) with uneven blotches; stars are small hand-drawn 5-point stars in cream.
## Never
- No 3D, no gradients, no glossy highlights, no drop shadows, no photo textures, no thick black cartoon outlines.
## Palette
paper #E8E3CF, navy line #2E2F5E, red roof #D9483B, wall ochre #E7B24A, moon yellow #F2C230 with orange spots #E8893A, grass green #5DAA3F, pink cheeks #F2A2A0, night wash #3B4377.
## Characters (example only: always use the user's own story, people, product and topic; never add these example characters or the parol unless the user's idea has them)
Small (about 1/8 of frame height), round head, dot eyes with a white highlight, pink cheek blush, simple dress or shirt, 4-line limbs. Objects (moon, sun, lamp) can have faces with big round eyes. Filipino setting: bahay kubo or simple house, sari-sari store, mango tree, banig, jeepney drawn as a box with circles.
## How to draw it in code (Canvas 2D)
- Paper: fill #E8E3CF, then add 4000 tiny random specks (alpha .04-.08) and a soft vignette (corners 8% darker).
- Crayon fill: clip to the shape, draw parallel lines at about 60 degrees, 3-4 px apart, width 2-3 px, each line jittered ±1.5 px and alpha .55-.85, skip random short segments so paper shows.
- Crayon outline: sample the path every 6 px, add ±1.2 px noise, stroke 2 times with width 2.5 and alpha .8 so it looks waxy.
- Line boil: re-seed the jitter every 4 frames (not every frame) so lines gently shimmer.
- Watercolor night: big blurred blobs (shadowBlur 40) of the night colors, plus darker horizontal streaks.
## Motion & camera
Gentle and storybook-like: slow pans across the page, soft zoom-ins (5-15%), characters hop or bob in small arcs (squash 5%). Objects can "draw themselves in" (outline first, then hatching fills) when they appear. Hold each beat; nothing fast.
## Text & captions
Handwritten rounded font (e.g. "Patrick Hand", "Gaegu" or similar) in navy, placed on the paper with no box. Title written like a child's book title in the top-left.
## 9:16 layout
Fill the WHOLE frame with the scene: sky + moon/sun in the top third, house/characters large in the middle (house at least 60% of frame width), grass/ground reaching the bottom edge. Captions sit ON the scene at about 80% height (over the grass), taking at most 15% of the height. Never leave a big empty strip of plain paper for captions. Keep text inside a 90 px safe margin.
## Self-check (look at stills at 10%, 50%, 85%)
Paper visible everywhere? Hatching with gaps on every fill? Wobbly navy outlines? No gradients or 3D? If any answer is no, fix before export.

---
Reference frames (ref image): taken from the crayon-book demo film of Lemo-Opuscar by Lemomo (LemoLab), https://github.com/lemomo-ai/lemo-opuscar, licensed CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/). The frames were scaled and arranged into a grid. This guide is original text.

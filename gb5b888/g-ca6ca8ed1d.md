# Firefly Pointillism look guide

Reference image: the 6-frame grid next to this file shows the target look. Match it closely. If you cannot open the image, follow this guide exactly.

## Goal
A night world drawn entirely with tiny glowing points of light like fireflies: figures, animals and landscapes are made of thousands of luminous dots that swarm, disperse and reassemble; dark green-black background, soft bloom.
## Must have (every frame)
1. Very dark green/black background (#060A06) with mist bands.
2. EVERYTHING made of small glowing points (1-3 px) in warm yellow-green (#E8F2A0, #B8D86A) and gold; no solid lines or fills.
3. Shapes defined by point density along outlines and inside (figures, deer, trees, grass fields).
4. Points drift, twinkle and swarm between shapes (particles flowing from one form to another).
5. Small soft captions (bilingual style) bottom-center.
6. Main figures are big and bright: 30-50% of frame height, dense enough (thousands of points) to read clearly, with a soft glow halo; the frame should never feel mostly empty black.
## Never
- No solid shapes, no outlines, no bright backgrounds, no UI.
## Palette
bg #060A06, mist #1A2A1A, firefly #E8F2A0, green #B8D86A, gold #F2C860.
## Characters (example only: always use the user's own story, people, product and topic; never add these example characters or the parol unless the user's idea has them)
Migo and the parol made of fireflies; Tatay far away as a dim cluster; the parol lighting up as a swarm forming a star; final hug as two firefly figures merging into one glow.
## How to draw it in code (Canvas 2D)
- Sample target points from shapes (draw shape to offscreen canvas, pick random pixels inside/along edges).
- Particles move toward targets with springs + noise; twinkle alpha with random phase.
- Draw with "lighter" composite and small radial gradients; add a blurred copy for bloom.
## Motion & camera
Slow, magical: forms assemble and dissolve, swarms flow across, slow drifts and pushes.
## Text & captions
Small light sans/serif in soft white, bottom-center.
## 9:16 layout
Horizon/grass band at the lower third, figures centered, sky with drifting points above, caption at about 88%.
## Self-check (stills at 10%, 50%, 85%)
Everything made of glowing points? Swarming transitions? Dark misty background? Fix before export.

---
Reference frames (ref image): taken from the firefly-pointillism demo film of Lemo-Opuscar by Lemomo (LemoLab), https://github.com/lemomo-ai/lemo-opuscar, licensed CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/). The frames were scaled and arranged into a grid. This guide is original text.

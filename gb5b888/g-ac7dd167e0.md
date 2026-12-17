# Data Physicalization look guide

Reference image: the 6-frame grid next to this file shows the target look. Match it closely. If you cannot open the image, follow this guide exactly.

## Goal
Data made physical: stacks of real-looking tiles/slabs (like stacked paper or plates) grow on a wooden turntable/table under warm studio light, each stack a value; labels and big numbers float beside them. Tactile, beautiful, museum-like.
## Must have (every frame)
1. Physical 3D stacks of thin slabs (teal-glass, cream, gold-edged) on a round wooden base with engraved markings.
2. Warm studio lighting, soft shadows, shallow depth of field on a beige backdrop.
3. Stacks grow by slabs landing one by one; heights encode values.
4. Thin elegant labels with small numbers and units; one big highlighted number in orange.
5. Captions in a light box bottom-left.
6. Big numbers and labels always sit on clear backdrop space (never over a stack), and each label matches the line being spoken.
## Never
- No flat 2D charts, no dark backgrounds, no cartoon outlines.
## Palette
backdrop #EDE6DB, wood #6B4A35, teal glass #5FB8B0, cream slab #EFE7D6, gold edge #D9A64A, orange #E8622E, text #2A2A2A.
## Characters (example only: always use the user's own story, people, product and topic; never add these example characters or the parol unless the user's idea has them)
No characters: each day of December is a slab stack (Migo's parol progress), a separate stack for "km from Tatay" that shrinks to zero, final dial view of all days around the turntable.
## How to draw it in code
If three.js is available (npm "three" or a CDN), build it in real 3D with three.js. If not, fake it convincingly in Canvas 2D and say so. (instanced thin boxes, wood texture via canvas, soft shadows, DOF).
## Motion & camera
Slabs dropping with small bounces, camera orbiting the turntable, final pull-up to a top view like a dial.
## Text & captions
Clean serif or sans labels; caption box bottom-left.
## 9:16 layout
Turntable at the lower half, stacks rising upward, labels at the sides, caption at about 88%.
## Self-check (stills at 10%, 50%, 85%)
Physical slab stacks on a wooden turntable + warm light + DOF + elegant labels? Fix before export.

---
Reference frames (ref image): taken from the data-physical demo film of Lemo-Opuscar by Lemomo (LemoLab), https://github.com/lemomo-ai/lemo-opuscar, licensed CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/). The frames were scaled and arranged into a grid. This guide is original text.

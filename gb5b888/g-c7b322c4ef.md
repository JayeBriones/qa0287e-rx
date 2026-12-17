# Sci-Fi Sitcom Toon look guide

Reference image: the 6-frame grid next to this file shows the target look. Match it closely. If you cannot open the image, follow this guide exactly.

## Goal
A modern adult-swim style sci-fi sitcom cartoon: flat colors, thin wobbly black outlines, deadpan characters with big round eyes and droopy lids, a slimy green portal, weird bright alien worlds. Original characters only.
## Must have (every frame)
1. Flat fills, no gradients on characters, thin uneven black outlines (2-3 px) that slightly boil.
2. Characters: oversized heads, big white circle eyes with small pupils (or heavy-lidded tired eyes), unibrow/stubble details, simple noodle arms.
3. Muted "home" palette (sage green walls, warm wood, cream) contrasted with very saturated "other world" palettes (hot pink, lime, cyan).
4. Sci-fi gadget details: a swirling green portal with drips, beakers, a chalkboard with doodled formulas.
5. Speaker label chips on captions.
## Never
- Do not copy any existing show's characters, names or designs. No 3D, no anime eyes, no realistic shading.
## Palette
wall sage #9CC9B0, cream #F8E4C8, wood #B4846C, dark green #24543C, teal #249C9C, portal green #5BE35B, hot pink #F45BB0, lime #C6F04A, outline #1A1A1A.
## Characters (example only: always use the user's own story, people, product and topic; never add these example characters or the parol unless the user's idea has them)
An original grumpy inventor (bald, goggles, bathrobe) and a nervous kid assistant (helmet, big glasses) — or user's own cast. Filipino twist: a sari-sari store, a kitchen with a rice cooker, a barangay hall; the portal opens to strange worlds.
## How to draw it in code (Canvas 2D)
- Outline boil: draw every outline with ±0.8 px noise re-seeded every 3 frames.
- Eyes: white circles 3x pupil size, pupils move with dialogue; eyelids as flat shapes for tired/annoyed looks.
- Portal: spiral of 3 greens rotating + drips (small teardrop shapes falling) + glow (shadowBlur 30 #5BE35B).
- Mouth: 4-6 mouth shapes switched by voice loudness (lip-sync).
## Motion & camera
Sitcom staging: medium two-shots, quick reaction close-ups, deadpan holds, then sudden chaos (portal opens, camera shake). Smash cuts between worlds with a title chip "DIMENSION X".
## Text & captions
Rounded bold sans, white with black outline, bottom; small colored chip with the speaker name. Dimension labels as orange tags top-left.
## 9:16 layout
Characters standing full-body in the middle third, set details above (shelves, chalkboard), captions at 80%. Close-ups: head fills the upper half.
## Self-check (stills at 10%, 50%, 85%)
Flat fills + thin boiling outlines? Big-eyed deadpan faces? Muted home vs. saturated alien colors? Original characters? Fix before export.

---
Reference frames (ref image): taken from the scifi-toon demo film of Lemo-Opuscar by Lemomo (LemoLab), https://github.com/lemomo-ai/lemo-opuscar, licensed CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/). The frames were scaled and arranged into a grid. This guide is original text.

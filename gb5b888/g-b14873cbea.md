# Neon Tubes look guide

Reference image: the 6-frame grid next to this file shows the target look. Match it closely. If you cannot open the image, follow this guide exactly.

## Goal
Real neon signs at night on a dark, rainy city wall: glowing glass tubes in pink, cyan, yellow, red and blue forming animals, icons and lettering that flicker on, with visible tube ends, mounting clips, dark brick walls, wet reflections and haze.
## Must have (every frame)
1. Dark background: a night building wall (dark brick, windows, sign boards) barely lit (#0E0F14 to #1D1F26).
2. Neon tubes: uniform-width glowing lines (white-hot core + colored glow), rounded ends, small dark gaps/clips where tubes bend or mount.
3. Strong bloom/glow halos that light the wall around the sign; slight color spill.
4. Flicker: tubes switch on segment by segment with short buzzes/flickers.
5. Atmosphere: rain streaks, wet ground reflections, faint haze.
7. Each sign switches on fully within 0.5 s of the words it shows (a quick flicker, then steady); never leave letters dark or half-lit while they are on screen, so every word reads clearly. Keep the whole sign inside the frame when it is being read.
8. Letters must spell correctly: render words with a real rounded monoline font (e.g. canvas text in "Quicksand", "Comfortaa" or "Varela Round", stroked thick with the glow layers), not hand-built letter paths; check every lit word in your stills (B must not look like P, R must be complete).
## Never
- No flat vector look without glow, no daylight, no filled shapes (only tubes), no clean white background.
## Palette
wall #15161C, brick #22232B, cyan #45F0E0, pink #FF4FA8, yellow #F7E35A, red #FF4A3D, blue #5AA7FF, violet #B46BFF.
## Characters (example only: always use the user's own story, people, product and topic; never add these example characters or the parol unless the user's idea has them)
Animals and objects as neon line drawings (a cat walking along a sign, a fish, a parol star, a jeepney outline), and neon Tagalog lettering (e.g. "Maligayang Pasko", "Sari-sari").
## How to draw it in code (Canvas 2D)
- Tube: stroke the path 3 times: wide (24 px) color at alpha .15 with shadowBlur 40; medium (10 px) color at alpha .6; thin (4 px) near-white core.
- Use globalCompositeOperation "lighter" for glows.
- Animate: move characters by morphing between neon path poses (2-4 frames), flicker by toggling alpha randomly at switch-on.
- Wall: dark rectangles, brick pattern at low contrast, windows; rain = thin slanted lines alpha .2; reflections = blurred, flipped glow below.
## Motion & camera
Slow pans across the wall from sign to sign; neon creatures "walk" from one sign to another; signs light up on story beats.
## Text & captions
Neon-style lettering for titles; captions small clean sans in white at the bottom with a dark band.
## 9:16 layout
One main sign in the middle third, wall/windows above, wet ground reflection below, caption at about 88%.
## Self-check (stills at 10%, 50%, 85%)
Dark wall? Glowing tubes with white cores and halos? Flicker and wet reflections? Fix before export.

---
Reference frames (ref image): taken from the neon-tubes demo film of Lemo-Opuscar by Lemomo (LemoLab), https://github.com/lemomo-ai/lemo-opuscar, licensed CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/). The frames were scaled and arranged into a grid. This guide is original text.

# 80s Cel Anime look guide

Reference image: the 6-frame grid next to this file shows the target look. Match it closely. If you cannot open the image, follow this guide exactly.

## Goal
An 80s Japanese cel-animation look (city-pop era): neon night skies, sunset gradients, hard two-tone shadows on characters, big expressive eyes with highlights, speed lines, lens flares, slight VHS softness.
## Must have (every frame)
1. Cel shading: each character color has exactly one hard-edged darker shadow tone (no soft gradients on skin/clothes).
2. Painted backgrounds with gradients (sunset pink-orange-violet or deep night purple) and bokeh lights.
3. Big anime eyes with 2 white highlights, simple nose line, detailed hair with flowing strands that move.
4. Glow FX: neon titles, lens flares, light streaks, speed-line bursts on action beats.
5. Slight film/VHS softness: small bloom, faint scanlines, warm-magenta grade.
## Never
- No flat-vector minimal style, no 3D look, no modern ultra-sharp thin lines, no pastel daytime by default.
## Palette
night #0C0C24, violet #3C1C4C, magenta #E45484, neon pink #FF4FA0, sunset orange #F4A261, cyan accent #4FD1E0, skin #F6D3B8 with shadow #D89E86, hair violet #4B2A7A.
## Characters (example only: always use the user's own story, people, product and topic; never add these example characters or the parol unless the user's idea has them)
Teen/young adult heroes with jackets, scarves, headsets, goggles; strong silhouettes. For Filipino characters use warm brown/morena skin tones and black or dark-brown hair with violet/blue rim highlights (not fantasy purple hair unless the story asks). Hands are drawn with fingers and clear poses, never mitten blocks. Filipino twist: night ride on a motorbike along Roxas Boulevard, Manila skyline, jeepney lights, sunset over the bay.
## How to draw it in code (Canvas 2D)
- Characters: flat base fills + one shadow shape clipped inside (offset from the light direction), dark-brown/violet outlines 3 px (not black).
- Hair: a few big strand shapes with sine-wave sway in wind.
- Backgrounds: vertical gradients + 30-60 soft bokeh circles (radial gradients, alpha .3-.6).
- Speed lines: radial or horizontal thin white lines with random lengths, refreshed every 2 frames.
- Post: bloom (blur a copy 12 px, add with "lighter" at .35), scanlines every 3 px alpha .05, slight chromatic offset 1 px.
## Motion & camera
Limited animation feel: holds on poses with moving hair/scarf, then dramatic cuts. Pans across painted backgrounds, push-ins on faces, smear/speed-line bursts for action, flare when lights hit the lens.
## Text & captions
Condensed bold sans (e.g. "Barlow Condensed") in white with a small colored label chip for the speaker, bottom-left. Neon chrome title with a Japanese-style subtitle line.
## 9:16 layout
Close-ups fit naturally in vertical: face/shoulders upper-middle, sky and lights above. Action shots: vehicle in the lower third, sky gradient above. Captions at 82%.
## Self-check (stills at 10%, 50%, 85%)
Hard cel shadows? Gradient painted sky with bokeh/neon? Anime eyes with highlights? Bloom/flare? Fix before export.

---
Reference frames (ref image): taken from the cel-anime-80s demo film of Lemo-Opuscar by Lemomo (LemoLab), https://github.com/lemomo-ai/lemo-opuscar, licensed CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/). The frames were scaled and arranged into a grid. This guide is original text.

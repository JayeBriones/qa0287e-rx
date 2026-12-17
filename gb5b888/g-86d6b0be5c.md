# Thermal Camera look guide

Reference image: the 6-frame grid next to this file shows the target look. Match it closely. If you cannot open the image, follow this guide exactly.

## Goal
A thermal-imaging camera view: everything rendered in an "iron" heat palette (black → deep purple → magenta → orange → yellow → white), with crosshair temperature readouts, a color scale bar, timestamps and split before/after comparisons. Scientific and moody.
## Must have (every frame)
1. False-color thermal look on every surface: cold = deep purple/indigo (#2A0F5C), warm = magenta/orange (#D9366E, #F08A24), hot = yellow/white (#FFE45A, #FFFFFF).
2. Smooth heat blooms around warm sources (windows, people, lamps, animals) with soft falloff.
3. Overlays: small crosshair markers with temperature values ("14.9 °C") and labels, a vertical color scale bar with numbers on the right, a timestamp bottom-left.
4. Occasional split-screen comparing normal color vs thermal, or before vs after.
5. Clean small sans labels in white.
## Never
- No cartoon outlines, no normal colors except in a deliberate split comparison, no heavy UI.
## Palette
cold #1A0A3A, purple #4B1A8C, magenta #D9366E, orange #F08A24, yellow #FFE45A, hot #FFFFFF, label white #FFFFFF.
## Characters (example only: always use the user's own story, people, product and topic; never add these example characters or the parol unless the user's idea has them)
People and animals as warm glowing shapes (Migo, Lola, Tatay arriving warm in the cold night, a sleeping cat), the house at night with warm windows, the parol as the hottest bright spot; the hug as two warm shapes merging.
## How to draw it in code (Canvas 2D or three.js)
- Render a grayscale "temperature" image (shapes with blurred radial gradients for heat), then map each pixel through a 256-color iron palette (lookup table) using getImageData, or a shader.
- Add sensor noise (fine grain) and slight blur.
- Overlays drawn after the palette mapping.
## Motion & camera
Slow handheld-like drift, zooms onto hot spots, readouts updating, a wipe revealing the thermal view over the normal one.
## Text & captions
Small clean sans in white; captions bottom-left on a translucent dark band.
## 9:16 layout
Subject centered, scale bar on the right edge, timestamp bottom-left, caption at about 88%.
## Self-check (stills at 10%, 50%, 85%)
Iron palette everywhere? Heat blooms? Crosshair readouts + scale bar? Fix before export.

---
Reference frames (ref image): taken from the thermal-camera demo film of Lemo-Opuscar by Lemomo (LemoLab), https://github.com/lemomo-ai/lemo-opuscar, licensed CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/). The frames were scaled and arranged into a grid. This guide is original text.

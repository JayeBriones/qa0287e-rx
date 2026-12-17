# Copperplate Engraving look guide

Reference image: the 6-frame grid next to this file shows the target look. Match it closely. If you cannot open the image, follow this guide exactly.

## Goal
A natural-history copperplate engraving brought to life: fine black engraved line work (parallel hatching, cross-hatching, stippling) on aged cream paper, scientific plate layout with framed border, figure labels in elegant script, circular magnified insets; later a light sepia/watercolor tint may be added.
## Must have (every frame)
1. Aged cream paper (#E9DFC8) with a thin double-line plate border and small plate number/title in small caps.
2. Everything drawn as engraving: tones made ONLY by line density (parallel/contour hatching, cross-hatch, stipple dots), black/dark-brown ink.
3. Scientific plate devices: circular magnified insets with leader lines, "FIG. 1" labels, Latin-style names in italic script, specimen centered.
4. Lines engrave themselves in progressively (burin strokes appearing).
5. Optional subtle hand-tint (ochre, grey-blue) in later shots.
6. Figures are drawn like old book engravings (realistic proportions, contour hatching on faces and clothes), not cartoon dolls; the plate stays fully inside the 9:16 frame.
## Never
- No flat fills (except light tint), no thick cartoon outlines, no modern UI.
## Palette
paper #E9DFC8, ink #1F1A14, tint ochre #C99A3A, tint blue-grey #8FA0A8.
## Characters (example only: always use the user's own story, people, product and topic; never add these example characters or the parol unless the user's idea has them)
A "plate" of the parol: "ANG PAROL · Stella natalis" (plate titles in the video's language) with insets of the bamboo joint, the papel de hapon, the bulb; Migo and Tatay as small engraved figures in a vignette scene; a ship/plane engraved.
## How to draw it in code (Canvas 2D)
- Tone fields: for each shape, generate parallel lines following its contour (offset curves) with spacing from a tone value; cross-hatch for darker areas; stipple for soft gradients.
- Draw strokes progressively in order (outline first, then hatching).
- Insets: clip circle, draw zoomed detail, thin line to the main figure.
## Motion & camera
Slow, scholarly: engraving appears, camera glides to insets, labels write in, occasional tint wash.
## Text & captions
Small caps serif headings ("IM Fell English SC"), italic script for labels; captions small italic at the bottom on the paper.
## 9:16 layout
Tall plate: title top, specimen center, insets left/right, caption at about 88%.
## Self-check (stills at 10%, 50%, 85%)
Engraved line tones only? Plate border + insets + script labels? Fix before export.

---
Reference frames (ref image): taken from the engraving demo film of Lemo-Opuscar by Lemomo (LemoLab), https://github.com/lemomo-ai/lemo-opuscar, licensed CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/). The frames were scaled and arranged into a grid. This guide is original text.

# 16-bit Pixel RPG look guide

Reference image: the 6-frame grid next to this file shows the target look. Match it closely. If you cannot open the image, follow this guide exactly.

## Goal
A 16-bit era role-playing game cutscene: chunky pixel art at low resolution scaled up with hard edges, ordered-dither shading, RPG dialog boxes with portraits, and the occasional battle or menu screen.
## Must have (every frame)
1. Render at a low internal resolution (e.g. 270x480 for 9:16) and scale up 4x with NO smoothing (imageSmoothingEnabled=false). Every pixel is a crisp square.
2. Limited palette per scene (16-32 colors) with ordered (Bayer) dithering for gradients: skies, shadows, lighting. No smooth gradients.
3. Characters are small sprites (about 16x24 to 24x32 low-res pixels) with 1-px dark outlines, 2-3 shades per color, and simple 2-4 frame walk/idle cycles.
4. Dialog box: dark navy/blue gradient-dithered window with a 2-px light border and rounded corners, a pixel portrait on the left, text in a pixel font typed letter by letter with a blinking arrow.
5. Game UI moments: a "FILE 1 · place · time" label, a status/HP bar, or a battle menu (FIGHT / ITEM / MAGIC / RUN) for dramatic beats.
## Never
- No anti-aliased or blurry pixels, no high-res vector shapes, no 3D, no modern flat UI, no fonts that are not pixel fonts. Do not copy existing game characters, logos or UI exactly.
## Palette
night castle greys #1E2233 #3A4156 #6A7390, stone #4A4F63, crystal cyan #39C6F0, warm fire #F28A2E #FFD35A, forest #2C6B35 #3E8E41, sunset #F0805A #6A3A6E, UI blue #1E4FA8 with border #DDE6FF. Optional "handheld" scene in 4 greens #0F380F #306230 #8BAC0F #9BBC0F.
## Characters (example only: always use the user's own story, people, product and topic; never add these example characters or the parol unless the user's idea has them)
Pinoy cast as sprites: Migo (red shirt, black hair), Lola (grey bun, duster dress), Tatay (cap, backpack). Settings in pixel tiles: bahay kubo, barangay street, jeepney, parol, sari-sari store, beach.
## How to draw it in code (Canvas 2D)
- Draw everything on a small offscreen canvas in integer coordinates, then drawImage scaled to 1080x1920 with smoothing off.
- Bayer 4x4 matrix to dither between two palette colors for sky, light pools and shadows.
- Sprites as arrays of palette indices (strings), drawn pixel by pixel; flip for direction.
- Pixel font: draw a bitmap font from a small glyph table, or use a pixel font like "Press Start 2P" / "Silkscreen" rendered at the low resolution.
- Light: a dithered circle of warm color around lamps/parol, flickering by 1 palette step.
## Motion & camera
Tile-based: characters walk on a grid, camera scrolls in whole pixels. Text types at about 30 chars/second. Screen transitions: mosaic/pixelate, fade to black in palette steps, or a wipe. Dramatic beat = a short shake of 1-2 pixels.
## Text & captions
Captions live inside the RPG dialog box (bottom 22% of the frame) with the speaker's portrait. Narration can use a box without a portrait.
## 9:16 layout
Scene in the top 75% (room or map from a 3/4 top-down or side view), dialog box in the bottom 25%. Keep characters large enough: sprite height at least 12% of the frame after scaling (use 6x scale for close shots), and frame rooms tighter so the scene is not mostly empty wall.
## Self-check (stills at 10%, 50%, 85%)
Hard square pixels, no blur? Dithered gradients? RPG dialog box with portrait? Limited palette? Fix before export.

---
Reference frames (ref image): taken from the pixel-rpg demo film of Lemo-Opuscar by Lemomo (LemoLab), https://github.com/lemomo-ai/lemo-opuscar, licensed CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/). The frames were scaled and arranged into a grid. This guide is original text.

# Pop Art look guide

Reference image: the 6-frame grid next to this file shows the target look. Match it closely. If you cannot open the image, follow this guide exactly.

## Goal
Bold pop art: primary-color panels, Ben-Day halftone dots, thick black outlines, repeated objects in grids, big condensed headlines with offset shadows, and label stickers. Loud, punchy, graphic.
## Must have (every frame)
1. Flat primary colors: red, blue, yellow on cream, with black outlines (4-6 px).
2. Ben-Day halftone dots for shading and backgrounds (visible dot patterns).
3. Repetition: the same object repeated in a grid or row (Warhol-style), sometimes in shifting colors.
4. Big bold condensed headlines (black or yellow) with a solid offset shadow, plus white label boxes with a black border and red underline/shadow.
5. Slightly misregistered print feel: color fills offset a few px from the outlines; light paper grain.
## Never
- No gradients, no soft shadows, no realistic rendering, no muted palettes.
## Palette
red #D9302A, blue #2462A8, yellow #F4C52B, cream #F3EAD3, black #141414, dot pink #F29AA0.
## Characters (example only: always use the user's own story, people, product and topic; never add these example characters or the parol unless the user's idea has them)
Iconic objects as heroes (a parol, a mango, a jeepney, a pandesal, a rice cooker) and bold comic-style people when needed (thick outlines, halftone skin shading).
## How to draw it in code (Canvas 2D)
- Halftone: fill a shape with a dot grid (8-12 px spacing), dot radius from a tone value; rotate the grid 45°.
- Outline: stroke 5 px black with round joins; fill offset by (3,3).
- Repetition grid: draw the same object function in a 3x4 grid with color swaps per cell.
- Headline: draw text twice (shadow color offset 6 px, then main).
## Motion & camera
Snappy: pop-in scales with overshoot, fast cuts between panels, grids filling one cell at a time, color swaps on the beat, slight shake on impacts.
## Text & captions
Condensed heavy sans (e.g. "Anton"/"Bebas Neue") headlines; captions in a white box with black border and red offset shadow, bottom center.
## 9:16 layout
Headline in the top third, the hero object or grid in the middle, label sticker overlapping, caption at about 88%.
## Self-check (stills at 10%, 50%, 85%)
Primary colors + black outlines? Ben-Day dots? Repetition grid somewhere? Big headline with offset shadow? Fix before export.

---
Reference frames (ref image): taken from the pop-art demo film of Lemo-Opuscar by Lemomo (LemoLab), https://github.com/lemomo-ai/lemo-opuscar, licensed CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/). The frames were scaled and arranged into a grid. This guide is original text.

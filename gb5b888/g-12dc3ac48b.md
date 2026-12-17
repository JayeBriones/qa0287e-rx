# 1930s Rubber Hose Cartoon look guide

Reference image: the 6-frame grid next to this file shows the target look. Match it closely. If you cannot open the image, follow this guide exactly.

## Goal
A 1930s black-and-white "rubber hose" cartoon: bouncy objects with faces, pie-cut eyes, white gloves, bendy tube limbs, old film grain, sepia-grey tones, 4:3 picture with black bars.
## Must have (every frame)
1. Monochrome grey/sepia only (no color). Old film look: grain, flicker, dust specks, faint scratches, soft vignette.
2. Characters have tube "rubber hose" limbs with no elbows/knees, white four-finger gloves, big shoes, pie-cut (pac-man) eyes, wide smiles.
3. Thick clean black outlines with constant width, flat grey fills.
4. Everything bounces: idle characters bob to the beat; objects (cups, clocks, salt shakers) are alive with faces.
5. The picture is 4:3 inside the frame with black bars (in 9:16: a 4:3 or square picture box centered, black above and below, or fill the frame but keep a rounded-corner film gate).
## Never
- No color, no gradients except vignette, no modern thin lines, no 3D, no realistic anatomy.
- Do not imitate famous cartoon characters (no Mickey-, Felix-, Bendy- or Cuphead-like mice or cats). Prefer living objects (palayok, tabo, rice cooker, parol) and original people/animals with their own shapes.
## Palette
black #0C0C0C, dark grey #3C3C3C, mid #6C6C6C, light #9C9C9C, paper white #E8E6DE, sepia tint #84846C (overall multiply).
## Characters (example only: always use the user's own story, people, product and topic; never add these example characters or the parol unless the user's idea has them)
Anthropomorphic objects and animals: a coffee cup, a pan, a sugar cube, an alarm clock, a cat. Filipino twist: a palayok, a tabo, a jeepney, a pan de sal, a rice cooker as cartoon characters.
## How to draw it in code (Canvas 2D)
- Outline: stroke width 5-6 px black, lineJoin round. Fills in flat greys.
- Rubber limbs: quadratic curve from shoulder to hand with the control point swinging (no joints); width 6 px constant.
- Pie eyes: white oval, black pupil with a small triangle wedge cut out.
- Film: each frame add grain (random grey noise alpha .08), 1-3 dust specks, a rare vertical scratch, global brightness flicker ±4%, and a "gate weave" offset ±1 px.
- Line boil: re-jitter outlines ±0.8 px every 2 frames.
## Motion & camera
Bouncy, snappy, on a musical beat: anticipation (squash), fast stretch, overshoot, settle. Idle bounce loop of 0.5 s. Camera mostly static like a stage; iris in/out (circle wipe) to start and end scenes; title card with sunburst rays.
## Text & captions
Caption plaques with an ornate thin border and small caps serif, white on dark grey, bottom center. Title card: fat rounded display letters with outline.
## 9:16 layout
Default: fill the full 1080x1920 frame (rounded-corner film gate around the edges, no big black bars): shelves and props in the top third, characters large in the middle (at least 40% of frame height), floor at about 75%, caption plaque at about 85%. Keep the old-film look.
## Self-check (stills at 10%, 50%, 85%)
Black-and-white with grain/flicker? Pie eyes + gloves + hose limbs? Bouncy poses? Fix before export.

---
Reference frames (ref image): taken from the rubber-hose demo film of Lemo-Opuscar by Lemomo (LemoLab), https://github.com/lemomo-ai/lemo-opuscar, licensed CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/). The frames were scaled and arranged into a grid. This guide is original text.

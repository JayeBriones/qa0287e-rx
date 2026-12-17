# Whiteboard Explainer look guide

Reference image: the 6-frame grid next to this file shows the target look. Match it closely. If you cannot open the image, follow this guide exactly.

## Goal
A clean whiteboard explainer: hand-drawn marker lines appear stroke by stroke while realistic marker pens move across a slightly glossy white board with faint ghosts of erased drawings. Calm, clear, smart.
## Must have (every frame)
1. Off-white glossy whiteboard background (#F3F2EF) with faint grey smudges/ghost lines of previously erased drawings and a soft sheen.
2. Everything is DRAWN ON in stroke order (lines grow from start to end); text is handwritten letter by letter.
3. Mostly black marker (#2A2A2A), with one or two accent markers: orange-red (#E06A45) and blue (#3A6FD8). Line width uniform like a real marker (about 5-7 px at 1080).
4. A realistic marker pen (with cap color matching the ink) moves to where the line is being drawn, casting a soft shadow; it leaves the frame between drawings.
5. Simple diagrams: icons, arrows, timelines, clocks, maps, numbers — plenty of white space.
## Never
- No colored fills or shading, no textures besides the board, no cartoon characters with detailed faces, no fonts that look typed (use handwriting).
## Palette
board #F3F2EF, ghost #E2E1DD, black #2A2A2A, accent orange #E06A45, accent blue #3A6FD8.
## Characters (example only: always use the user's own story, people, product and topic; never add these example characters or the parol unless the user's idea has them)
Simple line people (stick or outline figures) and objects drawn as clean icons: a house, a parol star, a plane, a door, a calendar. Emotion through simple faces (dots and a curve).
## How to draw it in code (Canvas 2D)
- Store each drawing as polylines; reveal by drawing a growing fraction of the total path length (setLineDash trick or partial point lists).
- Handwriting: a single-stroke handwriting font (e.g. "Caveat", "Gochi Hand") revealed with a moving clip rectangle, or draw glyph paths.
- Marker pen: a simple 3D-looking pen image (body + cap + tip with shadow) drawn at the current stroke end, tilted 30°.
- Ghosts: a few faint grey random curves at alpha .08 under everything.
## Motion & camera
Steady drawing pace, camera pans/zooms to the area being drawn, then pulls back to show the whole board. Erase-wipe transitions (a soft white swipe).
## Text & captions
Captions in a handwritten font in a thin-bordered white box with a small underline, bottom center.
## 9:16 layout
Top: title/handwritten heading; middle: diagram; bottom: caption box at about 88%. Use the vertical space for step-by-step stacks (drawing grows downward).
## Self-check (stills at 10%, 50%, 85%)
Board with ghost smudges? Strokes drawing on with a moving marker? Mostly black with one accent? Handwritten text? Fix before export.

---
Reference frames (ref image): taken from the whiteboard demo film of Lemo-Opuscar by Lemomo (LemoLab), https://github.com/lemomo-ai/lemo-opuscar, licensed CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/). The frames were scaled and arranged into a grid. This guide is original text.

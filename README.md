# Polygon Morph

Polygons morph from one shape to another through an animated resistance field instead of a
straight interpolation — each vertex moves at its own speed depending on a wave that shifts
underneath the shape as it travels, so the result stretches and warps on its way to landing
instead of gliding there evenly.

The field itself is three overlapping sine waves (diagonal, counter-diagonal, vertical) averaged
into a resistance value between 0 and 1. A vertex sitting on high resistance nearly stalls;
one on low resistance moves near full speed — and since every vertex samples the field
independently, some race ahead while others lag behind. The wave's gradient also gives each
vertex a small directional pull, not just a speed change.

The vertex count itself adjusts while morphing, not just the positions: near-flat sections lose
vertices they don't need, sharp corners get a neighbor vertex inserted to hold their shape, and
any vertex that strays too far off the straight line between start and end gets killed off —
capped at 64 vertices total, so the mesh stays clean and corners don't pile up.

9 shape presets (square, triangle, 5-point star, hexagon, pentagon, octagon, 8-point star,
12-point star, dodecagon) are mapped to `1–5`/`QWER` for the start shape and `6–0`/`ASDF` for the
end shape — or press `X` to draw a custom shape by hand. `Space` starts the morph, arrow keys
adjust the wave's frequency and amplitude, scroll changes morph speed, and `G`/`H`/`T` toggle the
wave visualization, wave force, and vertex trails.

```bash
pip install pygame numpy
python main.py
```

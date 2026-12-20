# Polygon Morph

Polygons morph from one shape into another through an animated resistance field, instead of a
straight interpolation. Each vertex moves at its own speed, depending on a wave that shifts
underneath the shape as it travels, so the shape stretches and warps on its way to landing rather
than gliding there evenly.

The field itself is three overlapping sine waves (diagonal, counter-diagonal, vertical) averaged
into a resistance value between 0 and 1. A vertex sitting on high resistance nearly stalls. One on
low resistance moves at close to full speed. Since every vertex samples the field independently,
some race ahead while others lag behind, and the wave's gradient also gives each vertex a small
directional pull, not just a change in speed.

The vertex count itself adjusts while morphing too. Near-flat sections lose vertices they don't
need, sharp corners get a neighbor inserted to hold their shape, and any vertex that strays too
far off the straight line between start and end gets removed. It's capped at 64 vertices total, so
the mesh stays clean and corners don't pile up.

```bash
pip install pygame numpy
python main.py
```

Controls:
- `1-5` / `QWER` — set the start shape (square, triangle, star, hexagon, pentagon, octagon,
  8-point star, 12-point star, dodecagon)
- `6-0` / `ASDF` — set the end shape
- `X` — draw a custom shape by hand
- `Space` — start the morph, `Backspace` — reset
- Arrow keys — wave frequency and amplitude, `Scroll` — morph speed
- `G` / `H` / `T` — toggle wave visualization, wave force, and vertex trails

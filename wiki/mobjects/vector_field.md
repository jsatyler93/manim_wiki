---
title: Vector Fields
manim_module: manim.mobject.vector_field
related: [_overview.md, graphing.md, ../animations/movement.md, ../catalog/physics_simulation.md, ../catalog/calculus.md, ../catalog/linear_algebra.md]
---

# Vector Fields

This page covers the official vector-field family:

- `ArrowVectorField`
- `StreamLines`
- `VectorField`

## Which Field Type To Use

- use `ArrowVectorField` when local direction and magnitude at sampled points matters most
- use `StreamLines` when global flow structure matters most
- use both together when you need local and global intuition at once

## ArrowVectorField

```python
field = ArrowVectorField(
    lambda p: np.array([-p[1], p[0], 0]),
    x_range=[-4, 4, 1],
    y_range=[-3, 3, 1],
)
self.play(Create(field))
```

Typical uses:

- phase portraits
- gradient-style direction fields
- local flow maps
- field sketches in linear algebra or calculus

## Important Parameters

```python
field = ArrowVectorField(
    func,
    x_range=[-5, 5, 1],
    y_range=[-3, 3, 1],
    colors=[BLUE, YELLOW, RED],
    length_func=lambda norm: 0.35 * sigmoid(norm),
)
```

- `x_range`, `y_range`: sampling region and spacing
- `colors`: magnitude-based color ramp
- `length_func`: compress or expand lengths for readability

## StreamLines

```python
stream_lines = StreamLines(
    lambda p: np.array([-p[1], p[0], 0]),
    x_range=[-4, 4, 0.4],
    y_range=[-3, 3, 0.4],
)
self.add(stream_lines)
self.play(stream_lines.create())
```

Use `StreamLines` when the audience should read trajectories rather than sampled local arrows.

## Reliable Field Strategy

1. decide whether the story is local, global, or both
2. choose arrow field, streamlines, or both
3. control density before adding color or animation complexity
4. pair the field with one moving sample trajectory if the dynamics matter

## Common Failure Modes

- making the field too dense too early
- using only arrows when the real point is flow structure
- using only streamlines when the audience also needs local vector direction
- not compressing lengths, so a few large vectors dominate readability

## Best Companion Pages

- `graphing.md`
- `../animations/movement.md`
- `../catalog/calculus.md`
- `../catalog/linear_algebra.md`

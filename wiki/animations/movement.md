---
title: Movement Animations
manim_module: manim.animation.movement
related: [_overview.md, rotation.md, transform.md, updaters.md, ../mobjects/vector_field.md, ../catalog/physics_simulation.md, ../catalog/fourier_signals.md, ../catalog/3d_and_geometry.md]
---

# Movement Animations

This page covers the movement-side animation family in the official reference:

- `MoveAlongPath`
- `Homotopy`
- `PhaseFlow`
- `SmoothedVectorizedHomotopy`

These are the animations to reach for when the path or motion law itself is the point.

## Which Movement Animation To Use

- use `MoveAlongPath` when one object should follow a visible path
- use `Homotopy` when the whole object should deform continuously under a custom map
- use `PhaseFlow` when points should move according to a vector field
- use `Rotate` or `Rotating` from the rotation page when the motion is fundamentally angular

## MoveAlongPath

```python
path = ArcBetweenPoints(LEFT * 2, RIGHT * 2, angle=TAU / 4)
dot = Dot(LEFT * 2)
self.play(MoveAlongPath(dot, path), run_time=2)
```

Reliable rule:

- start the object at the beginning of the path unless you intentionally want a jump at the start

## Homotopy

```python
def wave_homotopy(x, y, z, t):
    return np.array([x, y + 0.3 * np.sin(x + t * TAU), z])

self.play(Homotopy(wave_homotopy, text, run_time=2))
```

Use `Homotopy` when the object should be continuously deformed by a custom rule rather than merely moved rigidly.

## PhaseFlow

```python
def field(point):
    x, y = point[:2]
    return np.array([-y, x, 0])

self.play(PhaseFlow(field, plane, run_time=3))
```

Use this when the motion should follow a vector field rather than a predetermined path.

## SmoothedVectorizedHomotopy

Use this when you need homotopy-style deformation with smoother interpolation on vectorized mobjects.

## Reliable Movement Strategy

1. decide whether the motion is path-following, field-following, or deformation
2. pick the animation that matches that mathematical story
3. add guide paths, arrows, or traces if the motion itself needs explanation
4. avoid substituting generic transforms when the movement law matters

## Common Failure Modes

- using `Transform` when the scene really needs `MoveAlongPath`
- using `MoveAlongPath` when the real mathematical story is a vector field
- deforming complex objects with homotopies before first establishing a readable reference view

## Best Companion Pages

- `rotation.md`
- `transform.md`
- `updaters.md`
- `../mobjects/vector_field.md`

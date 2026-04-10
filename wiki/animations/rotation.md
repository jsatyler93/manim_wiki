---
title: Rotation Animations
manim_module: manim.animation.rotation
related: [_overview.md, movement.md, ../mobjects/geometry.md, ../camera/three_d_camera.md]
---

# Rotation Animations

Rotation deserves its own page because it is foundational and slightly different from simple translation.

## Rotate

Use `Rotate` for one explicit rotation animation.

```python
from manim import *

self.play(Rotate(square, angle=PI / 2))
```

Common parameters:

- `angle`
- `about_point`
- `about_edge`
- `axis` for 3D cases

## Rotating

Use `Rotating` for a more declarative rotation animation object.

```python
self.play(Rotating(square, radians=TAU, run_time=3))
```

## Important Distinction

- object rotation: rotate the mobject in the scene
- camera rotation: change the viewpoint instead

For viewpoint changes in 3D, see [[../camera/three_d_camera]].

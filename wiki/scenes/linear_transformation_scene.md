---
title: LinearTransformationScene
manim_module: manim.scene.vector_space_scene
related: [_overview.md, vector_scene.md, ../mobjects/matrix.md, ../catalog/linear_algebra.md]
---

# LinearTransformationScene

Use this scene family when the point is to show how a matrix transforms space, vectors, and geometric objects.

## Core Idea

The scene is built around a coordinate plane and objects that should deform together under a linear map.

```python
from manim import *

class MatrixAction(Scene):
    def construct(self):
        plane = NumberPlane()
        square = Square().set_fill(BLUE, 0.3)
        i_hat = Vector([1, 0], color=GREEN)
        j_hat = Vector([0, 1], color=RED)
        matrix = [[2, 1], [1, 2]]

        self.add(plane, square, i_hat, j_hat)
        self.play(
            plane.animate.apply_matrix(matrix),
            square.animate.apply_matrix(matrix),
            i_hat.animate.apply_matrix(matrix),
            j_hat.animate.apply_matrix(matrix),
        )
```

## Mental Model

A linear transformation scene is usually built from three layers:

1. background space
   - `NumberPlane`
2. reference vectors
   - basis vectors, target vectors, labels
3. transformed objects
   - shapes, paths, regions, text that should move with the space

## Core Operations

### Apply A Matrix

```python
self.play(mobject.animate.apply_matrix([[2, 1], [0, 1]]))
```

### Apply To Several Objects Together

```python
self.play(
    plane.animate.apply_matrix(matrix),
    square.animate.apply_matrix(matrix),
    vector.animate.apply_matrix(matrix),
    run_time=3,
)
```

### Show Before/After For One Vector

```python
v = Vector([2, 1], color=YELLOW)
v_image = v.copy().apply_matrix([[2, 1], [1, 2]]).set_color(PINK)
self.add(v)
self.play(TransformFromCopy(v, v_image))
```

## Best Uses

- matrix multiplication intuition
- determinant as area scaling
- eigenvectors and invariant directions
- basis-change explanations

## Design Rules

- transform the plane and the key objects together, or the story becomes visually inconsistent
- color-code basis vectors early and keep those colors stable
- use this scene type when the space itself is part of the explanation, not just the objects inside it

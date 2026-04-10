---
title: VectorScene
manim_module: manim.scene.vector_space_scene
related: [_overview.md, linear_transformation_scene.md, ../mobjects/graphing.md, ../catalog/linear_algebra.md]
---

# VectorScene

Use this scene family when teaching vectors, coordinates, and plane-based linear algebra ideas.

## What It Is Good For

- basis vectors
- coordinate grids
- vector addition and decomposition
- labels tied to arrows and points

## Typical Workflow

```python
from manim import *

class VectorIntro(Scene):
    def construct(self):
        plane = NumberPlane()
        vector = Vector([2, 1], color=YELLOW)
        label = MathTex("(2,1)").next_to(vector.get_end(), UR)
        self.add(plane)
        self.play(GrowArrow(vector), Write(label))
```

## Relationship To Other Pages

- use [[linear_transformation_scene]] when the emphasis is matrix action on the plane
- use [[../catalog/linear_algebra]] for concept-level examples drawn from 3b1b sources

---
title: Code Patterns — Overview
related: [scene_structure.md, camera_movement.md, equations.md, coordinate_systems.md, updater_patterns.md, lagged_animations.md, grouping.md, 3b1b_extracted.md]
---

# Code Patterns

Recurring patterns for building Manim community edition videos, extracted from 3b1b source code and best practices.

## Pattern Index

| Pattern | Description |
|---------|-------------|
| [[scene_structure]] | How to organize a Scene from scratch |
| [[camera_movement]] | Zoom, pan, follow with MovingCameraScene |
| [[equations]] | LaTeX, MathTex, color-coded formulas |
| [[coordinate_systems]] | Axes, NumberPlane, coordinate transforms |
| [[updater_patterns]] | Dynamic animations with ValueTracker + updaters |
| [[lagged_animations]] | Staggered effects with LaggedStart |
| [[grouping]] | VGroup organization and manipulation |
| [[3b1b_extracted]] | Patterns extracted from manim_3b1b source |

## The 3b1b Video Formula

From studying the source in `manim_3b1b/`:

1. **Helper functions** defined at module level (not in classes)
2. **Scene class** with `construct` calling helper methods
3. **`self.wait()`** used frequently for pacing
4. **`LaggedStart` + `FadeIn`** for revealing multi-part diagrams
5. **`always_redraw` / `f_always`** for dynamic elements
6. **`t2c` dicts** for color-coded mathematical variables
7. **`SurroundingRectangle`** for highlighting key results
8. **`ValueTracker`** for animating parameters

## Common Imports

```python
from manim import *
import numpy as np
```

That's all you need. `from manim import *` pulls in everything including `np` functions via Manim's namespace in some versions, but explicit `import numpy as np` is safer.

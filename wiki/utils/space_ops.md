---
title: Space Operations (Vector Math)
manim_module: manim.utils.space_ops
3b1b_equivalent: manimlib.utils.space_ops (same)
related: [../mobjects/geometry.md, ../mobjects/graphing.md]
---

# Space Operations

Vector math utilities for working with Manim's 3D coordinate system. All positions in Manim are `np.array([x, y, z])`.

## Imports

```python
import numpy as np
from manim import *
# space_ops functions are included in `from manim import *`
```

## Key Constants

```python
ORIGIN = np.array([0, 0, 0])
UP     = np.array([0, 1, 0])
DOWN   = np.array([0, -1, 0])
RIGHT  = np.array([1, 0, 0])
LEFT   = np.array([-1, 0, 0])
OUT    = np.array([0, 0, 1])   # out of screen
IN     = np.array([0, 0, -1])  # into screen

PI   = np.pi
TAU  = 2 * np.pi
DEGREES = np.pi / 180    # multiply by degrees to get radians
```

## Rotation

```python
rotate_vector(vector, angle, axis=OUT)
# Returns the vector rotated by angle around axis

v = RIGHT
rotated = rotate_vector(v, PI/4)   # 45° CCW in xy plane
rotated = rotate_vector(v, PI/4, axis=UP)  # around y-axis

# Rotation matrix
rotation_matrix(angle, axis=OUT)  # → 3x3 numpy array
rotation_about_z(angle)           # → 3x3 matrix
```

## Angle of a Vector

```python
angle_of_vector(vector)           # → angle in radians
angle_between_vectors(v1, v2)     # → angle between them
```

## Normalization

```python
normalize(vector)                 # unit vector in same direction
np.linalg.norm(vector)            # magnitude
```

## Interpolation

```python
interpolate(start, end, alpha)    # linear interpolation, alpha ∈ [0,1]
# Works on numbers, arrays, colors

mid_point = interpolate(LEFT * 2, RIGHT * 2, 0.5)  # → ORIGIN
```

## Point on a Line

```python
# Point 30% of the way from A to B
p = interpolate(A, B, 0.3)
```

## Midpoint

```python
midpoint = (point_a + point_b) / 2
# or:
midpoint = interpolate(point_a, point_b, 0.5)
```

## Distance

```python
dist = np.linalg.norm(point_a - point_b)
```

## Practical Patterns

### Position around a circle
```python
n = 6
points = [
    np.array([np.cos(TAU * i / n), np.sin(TAU * i / n), 0])
    for i in range(n)
]
hexagon_dots = VGroup(*[Dot(p) for p in points])
```

### Evenly spaced points on a segment
```python
n = 5
points = [interpolate(LEFT * 2, RIGHT * 2, i / (n-1)) for i in range(n)]
```

### Perpendicular direction
```python
# Perpendicular to a line (in 2D)
line_dir = normalize(end - start)
perp = rotate_vector(line_dir, PI/2)
```

### Angle between two objects
```python
a = LEFT * 2
b = RIGHT * 2 + UP
angle = angle_between_vectors(a, b)
```

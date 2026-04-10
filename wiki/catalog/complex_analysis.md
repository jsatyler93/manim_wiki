---
title: Complex Analysis and Number Theory
tags: [#parametric, #shader, #updaters]
source_files:
  - _2015/complex_multiplication_article.py
  - _2016/zeta.py
  - _2018/WindingNumber.py
  - _2018/holomorphic.py
  - _2019/diffyq/part4/complex_functions.py
  - _2026/print_gallery/conformal_maps.py
related: [_overview.md, fractals_and_shaders.md, ../mobjects/graphing.md, topology.md, ../animations/transform.md, ../patterns/coordinate_systems.md]
---

# Complex Analysis and Number Theory

This part of the repo is not just "draw a complex plane."
Its deeper pattern is to turn analytic transformations into visible deformation rules: multiply, wind, project, color by argument, or trace the effect of complex exponentials on geometry.

---

## 1. Complex Plane Mapping

**What it shows**: how a complex function `f(z)` transforms a grid.

```python
mob.apply_complex_function(lambda z: z**2)
mob.apply_complex_function(lambda z: np.exp(z))
mob.apply_complex_function(lambda z: (z - 1) / (z + 1))
```

High-level pattern:

- keep a reference grid visible
- apply the same function to many geometric primitives
- let local deformation explain the map

---

## 2. Complex Multiplication As Rotation Plus Scale

Source: `_2015/complex_multiplication_article.py`

The older complex-multiplication code is valuable because it encodes the core teaching move:

- multiplication changes angle and magnitude simultaneously
- repeated multiplication becomes repeated geometric action

```python
solutions = [
    radius * np.exp(complex(0, 1) * (2 * np.pi * k + theta) / n)
    for k in range(n)
]
```

This supports several reusable stories:

- powers of a complex number
- roots of unity
- solving `z^n = w`
- dividing by a complex number through inverse scaling and rotation

---

## 3. Color By Argument And Magnitude

Source: `_2018/WindingNumber.py`

One of the strongest ideas in the winding-number code is to encode angle and radius into color and brightness.

```python
def point_to_rev(point):
    return fdiv(np.arctan2(y, x), TAU)

def point_to_rescaled_size(p):
    base_size = point_to_size(p)
    return np.sqrt(fdiv(base_size, base_size + 1))
```

High-level pattern:

- hue tracks argument
- brightness tracks radius or a monotone function of radius
- local color changes reveal branch behavior and winding information

This is a powerful alternative to adding more labels.

---

## 4. Winding Number As Accumulated Rotation

Source: `_2018/WindingNumber.py`

The winding-number scenes treat a closed path as an angle-accumulation process around a point.

```python
total_angle = 0
for i in range(len(z_vals) - 1):
    dz = z_vals[i + 1] / z_vals[i]
    total_angle += np.angle(dz)
```

High-level pattern:

- choose a reference point
- track how a path rotates around it
- turn topological information into cumulative angular data

This is one of the cleanest bridges from motion to theorem.

---

## 5. Local Linearization Through Zoom

Source: `_2018/holomorphic.py`

The `AnalyzeZSquared` scene uses zooming to show that complex maps become locally linear.

```python
complex_homotopy = lambda z, t: z**(1.0 + t)
```

The key idea is not only "zoom in."
It is:

- keep the global map visible
- zoom into one point
- show that the transformation locally behaves like multiplication by a derivative

That is a major visual pattern for holomorphicity.

---

## 6. Complex Exponentials As Rotating Vectors

Source: `_2019/diffyq/part4/complex_functions.py`

This file ties complex exponentials to rotating-vector intuition.

```python
v1.add_updater(lambda v: v.set_angle(get_t()))
v2.add_updater(lambda v: v.set_angle(-get_t()))
```

Then real-valued behavior appears as a projection or sum:

- `e^{ix}` and `e^{-ix}` become rotations
- cosine appears as a real projection of their sum

This is a high-value pattern because it links:

- Fourier ideas
- complex exponentials
- oscillation
- real/imaginary decomposition

---

## 7. Input Space vs Output Space

Source: `_2026/print_gallery/conformal_maps.py`

Even the warmup scenes in `conformal_maps.py` are useful because they carefully distinguish:

- real line
- complex plane
- point as number
- point as vector
- transformed output

That distinction matters in complex-analysis explanations.
Many scenes fail when they blur "the value", "the location", and "the image under a function."

---

## 8. Stereographic Projection As A Bridge

Source: `_2026/hairy_ball/spheres.py`

```python
def stereographic_proj(point3d):
    x, y, z = point3d
    denom = 1 - z
    return np.array([x / denom, y / denom, 0])
```

This belongs here as well as in topology because it lets sphere-based complex geometry become planar.

High-level use:

- move a problem into the complex plane
- do argument and magnitude reasoning there
- interpret the result back on a sphere or curved surface

---

## 9. Deep Complex-Analysis Patterns Extracted

- visualize multiplication as coupled angle-and-magnitude change
- encode argument and radius into color when labels would be too heavy
- treat winding as cumulative angular change
- use zoom to reveal local linearity
- build oscillations from rotating complex exponentials
- keep input space and output space conceptually separate
- use stereographic projection to move between planar and spherical viewpoints

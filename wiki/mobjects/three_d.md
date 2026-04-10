---
title: 3D Mobjects
manim_module: manim.mobject.three_d
related: [_overview.md, ../scenes/three_d_scene.md, ../camera/three_d_camera.md, ../patterns/coordinate_systems.md, ../catalog/3d_and_geometry.md, ../catalog/topology.md]
---

# 3D Mobjects

Use with `ThreeDScene`. Import with `from manim import *`.

This page tracks the highest-value official 3D classes for practical scene work:

- `ThreeDAxes`
- `Surface`
- `Sphere`
- `Cylinder`
- `Cone`
- `Torus`
- `Arrow3D`
- `Line3D`
- `Cube`, `Prism`, `Dot3D`

## Which Object To Reach For

- use `Surface` for general parameterized geometry
- use built-ins like `Sphere`, `Cylinder`, `Cone`, and `Torus` when a standard solid is enough
- use `Arrow3D` and `Line3D` for vectors, normals, and construction lines
- use `ThreeDAxes` when coordinate interpretation matters

## ThreeDAxes

```python
axes = ThreeDAxes(
    x_range=[-3, 3, 1],
    y_range=[-3, 3, 1],
    z_range=[-2, 2, 1],
    x_length=6,
    y_length=6,
    z_length=4,
)
```

## Surface

```python
surface = Surface(
    lambda u, v: np.array([u, v, np.sin(u) + np.cos(v)]),
    u_range=[-PI, PI],
    v_range=[-PI, PI],
    resolution=(30, 30),
    fill_color=BLUE,
    fill_opacity=0.8,
    checkerboard_colors=[BLUE_D, BLUE_E],
)
```

`Surface` is the core 3D workhorse. Use it for:

- graphs of functions of two variables
- parameterized manifolds
- deformed or custom surfaces
- topology-heavy constructions

## Sphere

```python
Sphere(radius=1)
Sphere(radius=2, resolution=(30, 30))
Sphere(center=np.array([1, 0, 0]), radius=0.5)
```

Use the built-in `Sphere` unless you specifically need a custom parameterization.

## Cylinder

```python
Cylinder(radius=1, height=2)
Cylinder(radius=0.5, height=3, fill_color=TEAL, fill_opacity=0.7)
```

## Cone

```python
Cone(base_radius=1, height=2)
Cone(base_radius=1, height=2, direction=UP)
```

## Torus

```python
Torus(major_radius=2, minor_radius=0.5)
```

## Arrow3D And Line3D

```python
Arrow3D(start=ORIGIN, end=OUT * 2, color=RED)
Line3D(start=ORIGIN, end=np.array([1, 1, 1]))
```

These are especially useful for:

- tangent vectors
- normal vectors
- axis markers
- distance and projection constructions

## Other Useful Built-Ins

```python
Cube(side_length=2)
Prism(dimensions=[1, 2, 3])
Dot3D(point=[1, 1, 1], radius=0.06)
```

## Design Rules

- pick the simplest built-in solid first, then escalate to `Surface`
- if the geometry is hard to parse, add section lines, projection lines, or a shadow companion
- camera choices are part of the object design in 3D
- pair a 3D object with at least one 2D readout when possible

## Practical Patterns

### Basic 3D setup

```python
class My3DScene(ThreeDScene):
    def construct(self):
        axes = ThreeDAxes()
        self.set_camera_orientation(phi=75 * DEGREES, theta=-45 * DEGREES)
        self.play(Create(axes))

        surface = Surface(
            lambda u, v: axes.c2p(u, v, np.sin(u) * np.cos(v)),
            u_range=[-PI, PI],
            v_range=[-PI, PI],
            checkerboard_colors=[BLUE_D, TEAL_D],
        )
        self.play(Create(surface), run_time=3)
```

### Parametric 3D curve

```python
curve = ParametricFunction(
    lambda t: np.array([np.cos(t), np.sin(t), t / TAU]),
    t_range=[0, TAU * 2],
    color=YELLOW,
)
self.play(Create(curve), run_time=4)
```

## Common Failure Modes

- building a custom `Surface` when a built-in solid would be clearer
- relying on the object alone without guide lines or axes
- using dense 3D geometry where sampled arrows or cross-sections would be more legible

## Best Companion Pages

- `../scenes/three_d_scene.md`
- `../camera/three_d_camera.md`
- `../patterns/coordinate_systems.md`
- `../catalog/3d_and_geometry.md`

---
title: 3D and Geometric Visualization
tags: [#3d, #parametric, #physics]
source_files:
  - _2023/optics_puzzles/wave_machine.py
  - _2025/cosmic_distance/
  - _2026/hairy_ball/spheres.py
  - _2018/sphere_area.py
  - _2021/shadows.py
related: [_overview.md, ../scenes/three_d_scene.md, ../camera/three_d_camera.md, ../camera/moving_camera.md, ../mobjects/three_d.md, ../patterns/coordinate_systems.md, ../patterns/scene_structure.md]
---

# 3D and Geometric Visualization

---

## 1. Core 3D Scene Setup

```python
from manim import *
import numpy as np

class My3DScene(ThreeDScene):
    def construct(self):
        # Essential: set camera before adding objects
        self.set_camera_orientation(phi=75 * DEGREES, theta=-45 * DEGREES)
        axes = ThreeDAxes()
        self.play(Create(axes))
        self.begin_ambient_camera_rotation(rate=0.2)
        self.wait(6)
        self.stop_ambient_camera_rotation()
```

---

## 2. Wave Machine (2023 Optics)

Source: `_2023/optics_puzzles/wave_machine.py`

**What it shows**: Series of oscillating rods creating a traveling wave — demonstrates how SHM becomes wave propagation.

```python
class WaveMachine(Group):
    def __init__(
        self,
        n_rods=30,
        rod_length=2.5,
        spacing=0.25,
        frequency=0.5,
        **kwargs
    ):
        super().__init__(**kwargs)
        self.frequency = frequency
        self.time = 0

        for i in range(n_rods):
            rod = Cylinder(radius=0.04, height=rod_length, color=GREY_B)
            rod.rotate(PI / 2, RIGHT)   # point it horizontally
            rod.shift(OUT * i * spacing)
            self.add(rod)

        self.add_updater(lambda m, dt: m.update_rods(dt))

    def update_rods(self, dt):
        self.time += dt
        n = len(self)
        for i, rod in enumerate(self):
            phase = TAU * i / n * 3   # spatial phase
            angle = PI / 4 * np.sin(TAU * self.frequency * self.time - phase)
            rod.set_angle(angle, axis=RIGHT, about_point=rod.get_center())


class WaveMachineScene(ThreeDScene):
    def construct(self):
        self.set_camera_orientation(phi=70 * DEGREES, theta=-20 * DEGREES)
        machine = WaveMachine(n_rods=40, spacing=0.3)
        machine.move_to(ORIGIN)
        self.add(machine)
        self.begin_ambient_camera_rotation(rate=0.1)
        self.wait(10)
```

---

## 3. Surface Plots

```python
# Saddle surface
surface = Surface(
    lambda u, v: np.array([u, v, u**2 - v**2]),
    u_range=[-2, 2],
    v_range=[-2, 2],
    resolution=(30, 30),
    checkerboard_colors=[BLUE_D, TEAL_E],
    fill_opacity=0.8,
)

# Torus
surface = Surface(
    lambda u, v: np.array([
        (2 + np.cos(v)) * np.cos(u),
        (2 + np.cos(v)) * np.sin(u),
        np.sin(v),
    ]),
    u_range=[0, TAU],
    v_range=[0, TAU],
    resolution=(30, 20),
    checkerboard_colors=[BLUE_D, TEAL_E],
)

# Klein bottle (immersed in 3D)
def klein_bottle(u, v):
    # ... complex parametrization
    pass
```

---

## 4. Sphere Area (2018)

Source: `_2018/sphere_area.py`

**What it shows**: Archimedes' theorem — sphere area = cylinder area. Latitude strips.

```python
def get_latitude_strip(sphere_radius, phi_start, phi_end, n_slices=50):
    """A latitude strip on a sphere, shown as a flat ring."""
    r_start = sphere_radius * np.sin(phi_start)
    r_end = sphere_radius * np.sin(phi_end)

    ring = Annulus(
        inner_radius=r_start,
        outer_radius=r_end,
        fill_color=BLUE,
        fill_opacity=0.7,
        stroke_width=0,
    )
    return ring

# Unroll the sphere into a cylinder
class SphereToRectangle(ThreeDScene):
    def construct(self):
        self.set_camera_orientation(phi=70 * DEGREES, theta=-45 * DEGREES)

        sphere = Sphere(radius=2, resolution=(30, 30))
        sphere.set_color(BLUE_E)
        sphere.set_shading(0.4, 0.5, 0.5)

        self.play(Create(sphere))
        self.wait(2)

        # Unroll to show area = 4πr²
        cylinder = Cylinder(radius=2, height=4 * PI, resolution=(30, 1))
        cylinder.set_color(TEAL_E)
        self.play(ReplacementTransform(sphere, cylinder), run_time=3)
```

---

## 5. Shadow Projection (2021)

Source: `_2021/shadows.py`

**What it shows**: 3D shapes projecting shadows onto 2D planes.

```python
def get_shadow(mobject, light_source, plane_z=0):
    """Project a 3D mobject onto the z=plane_z plane from a light source."""
    shadow = mobject.copy()

    def project_point(point):
        # Ray from light_source through point, find where z=plane_z
        direction = point - light_source
        if abs(direction[2]) < 1e-6:
            return point.copy()
        t = (plane_z - light_source[2]) / direction[2]
        return light_source + t * direction

    shadow.apply_function(project_point)
    shadow.set_fill(BLACK, opacity=0.5)
    shadow.set_stroke(width=0)
    return shadow

class ShadowScene(ThreeDScene):
    def construct(self):
        self.set_camera_orientation(phi=70 * DEGREES, theta=-45 * DEGREES)
        light = np.array([0, 0, 5])

        cube = Cube(side_length=1.5, fill_opacity=0.8, fill_color=BLUE)
        shadow = always_redraw(lambda: get_shadow(cube, light, plane_z=-2))

        floor = Square(side_length=8, fill_color=GREY_D, fill_opacity=0.5)
        floor.rotate(PI / 2, RIGHT).shift(DOWN * 2)

        self.add(floor, shadow, cube)
        self.play(Rotating(cube, angle=TAU, run_time=6, rate_func=linear))
```

---

## 6. Cosmic Distance / Space Visualization (2025)

Source: `_2025/cosmic_distance/`

**What it shows**: Planets, stellar parallax, cosmic distance ladder.

```python
# Planet orbits
def get_orbit(radius, color=WHITE, n_points=200):
    return ParametricFunction(
        lambda t: np.array([
            radius * np.cos(TAU * t),
            radius * np.sin(TAU * t),
            0,
        ]),
        t_range=[0, 1],
        color=color,
        stroke_width=1,
        stroke_opacity=0.5,
    )

def get_planet(radius=0.15, color=BLUE, orbit_radius=2):
    planet = Sphere(radius=radius, resolution=(21, 11))
    planet.set_color(color)
    planet.set_shading(0.3, 0.5, 0.2)
    planet.move_to(RIGHT * orbit_radius)
    return planet

# Animate orbit
class SolarSystem(ThreeDScene):
    def construct(self):
        self.set_camera_orientation(phi=20 * DEGREES, theta=-90 * DEGREES)
        sun = Sphere(radius=0.5, resolution=(21, 11)).set_color(YELLOW)
        sun.set_shading(0.3, 0.8, 0.5)

        earth = get_planet(0.15, BLUE, orbit_radius=3)
        orbit = get_orbit(3, color=GREY, )

        t = ValueTracker(0)
        earth.add_updater(lambda m: m.move_to(
            np.array([3 * np.cos(t.get_value()), 3 * np.sin(t.get_value()), 0])
        ))

        self.add(sun, orbit, earth)
        self.play(t.animate.set_value(TAU), run_time=6, rate_func=linear)
```

---

## 7. Hairy Ball Vector Fields on Spheres (2026)

Source: `_2026/hairy_ball/spheres.py`

```python
# Vector field on sphere surface
def get_sphere_vector_field(field_func, n_points=200, scale=0.3):
    """field_func: point_on_sphere → tangent_vector."""
    sphere_points = fibonacci_sphere(n_points)
    vectors = VGroup()
    for p in sphere_points:
        v = field_func(p)
        if np.linalg.norm(v) < 0.01:
            continue
        arrow = Arrow3D(
            p,
            p + v * scale,
            resolution=4,
            color=interpolate_color(BLUE, RED, abs(v[2])),
        )
        vectors.add(arrow)
    return vectors

# Example: rotation field (has zero — hairy ball theorem)
def rotation_field(p):
    x, y, z = p
    return np.array([-y, x, 0])  # zero at poles

# Combing field (has exactly 2 zeros)
def comb_field(p):
    # Stereographic lift of constant field
    u, v = stereographic_proj(p)[:2]
    # ... Jacobian transform
    pass
```

---

## Shading for 3D Appearance

The `set_shading` call gives objects a 3D look:
```python
sphere = Sphere(radius=1)
sphere.set_shading(
    0.3,   # specular strength
    0.5,   # shininess
    0.2,   # gloss
)

# For 2D objects with pseudo-3D look (manimgl sheen):
rod = Line(...)
rod.set_sheen(1, direction=UP)   # manimgl only
# Community: use gradient stroke
rod.set_stroke(color=[WHITE, GREY_B])
```

---

## Deep 3D And Geometry Patterns Extracted

The strongest geometric patterns in the repo go beyond "put objects in a `ThreeDScene`".

- Cross-sections and shadows do the explanatory work.
  `_2018/sphere_area.py`, `_2021/shadows.py`, and parts of `_2025/cosmic_distance/` repeatedly reduce 3D reasoning to 2D slices, projections, or silhouettes.

- Surface parameterization is a storytelling tool.
  The sphere, cylinder, torus, and warped surfaces are often shown both as objects and as parameterized constructions, so the viewer sees how the surface is built.

- Projection is a bridge, not just a rendering trick.
  In sphere-area and hairy-ball scenes, projection preserves the structure that matters and lets the difficult problem be solved in a simpler coordinate system.

- 3D scenes benefit from paired flat readouts.
  Orbit geometry, shadows, spherical vector fields, and distance constructions become much clearer when accompanied by planar arcs, labels, or auxiliary diagrams.

- Camera motion should reveal structure, not just decorate.
  The best 3b1b 3D shots orbit specifically to expose alignment, hidden intersections, tangency, or orientation.

- Repeated samples beat dense surfaces when direction matters.
  Vector fields on spheres, star fields, and orbit samples often use carefully chosen discrete representatives rather than one overloaded surface.

## Reusable High-Level Moves

- Use a cross-section or shadow whenever the 3D object hides the reason.
- Show both the surface and the rule generating the surface.
- Prefer projection-based arguments when a curved object can be understood in a flatter space.
- Add a 2D companion diagram for any intricate 3D claim.
- Move the camera only when the change exposes a new invariant or relation.

## Best Source Files For Future Ingestion

- `_2018/sphere_area.py`
- `_2021/shadows.py`
- `_2025/cosmic_distance/planets.py`
- `_2025/cosmic_distance/supplements.py`
- `_2026/hairy_ball/spheres.py`

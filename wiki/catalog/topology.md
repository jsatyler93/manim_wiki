---
title: Topology
manim_module: manim
related: [../mobjects/three_d.md, ../scenes/three_d_scene.md, ../patterns/coordinate_systems.md, ../camera/three_d_camera.md, complex_analysis.md, 3d_and_geometry.md]
sources:
  - _2024/inscribed_rect/loops.py
  - _2024/inscribed_rect/helpers.py
  - _2026/hairy_ball/spheres.py
  - _2026/hairy_ball/model3d.py
  - _2026/print_gallery/conformal_maps.py
---

# Topology

Topology-flavored Manim work divides into a few recurring motifs: closed curves with constrained markers, lifting low-dimensional objects into higher-dimensional surfaces to reveal hidden structure, sphere-to-plane projection, vector fields on curved surfaces, and orientation transport along paths. The source files span the inscribed-rectangle problem, the hairy ball theorem, and conformal/stereographic projection.

All code below targets **Manim Community Edition**. Key API differences from manimgl are noted inline.

---

## 1. Parameterized Loop With Moving Markers

**Source:** `_2024/inscribed_rect/loops.py`

A `ValueTracker` holding a list of proportions drives multiple dots along a closed curve. Every frame the updater calls `point_from_proportion` to reposition each dot.

```python
from manim import *

class LoopWithMarkers(Scene):
    def construct(self):
        loop = ParametricFunction(
            lambda t: np.array([
                np.cos(t) + 0.3 * np.cos(2 * t),
                np.sin(t) + 0.2 * np.sin(3 * t),
                0,
            ]),
            t_range=[0, TAU],
            color=BLUE,
        )
        # manimgl uses ValueTracker with a list; community edition:
        # store four proportions as four separate trackers
        props = [ValueTracker(v) for v in [0.1, 0.35, 0.6, 0.85]]
        dots = VGroup(*[Dot(color=YELLOW) for _ in props])

        for dot, tracker in zip(dots, props):
            dot.add_updater(
                lambda m, tr=tracker: m.move_to(
                    loop.point_from_proportion(tr.get_value())
                )
            )

        self.add(loop, dots)
        anims = [tracker.animate.set_value(tracker.get_value() + 0.15)
                 for tracker in props]
        self.play(*anims, run_time=3)
```

Key notes:
- `loop.point_from_proportion(p)` is the community equivalent of manimgl's `quick_point_from_proportion`.
- Use a default-argument capture (`tr=tracker`) inside the lambda so each updater closes over its own tracker, not the loop variable.
- Any `ParametricFunction` with `t_range=[0, TAU]` works as the loop; the curve need not be a circle.

---

## 2. Dynamic Chords, Midpoints, and Inscribed Polygons

**Source:** `_2024/inscribed_rect/loops.py`

Once dots are pinned to a curve via updaters, downstream geometry (chords, midpoints, polygons) can be built with `always_redraw`. This is the backbone of the inscribed-rectangle scene.

```python
from manim import *

class InscribedPolygon(Scene):
    def construct(self):
        loop = ParametricFunction(
            lambda t: np.array([np.cos(t), 0.6 * np.sin(t), 0]),
            t_range=[0, TAU],
            color=BLUE,
        )
        props = [ValueTracker(v) for v in [0.0, 0.25, 0.5, 0.75]]
        dots = VGroup(*[Dot(color=YELLOW) for _ in props])
        for dot, tr in zip(dots, props):
            dot.add_updater(lambda m, t=tr: m.move_to(
                loop.point_from_proportion(t.get_value() % 1)
            ))

        # chord connecting first and third dot
        chord = always_redraw(lambda: Line(
            dots[0].get_center(), dots[2].get_center(), color=TEAL
        ))
        # midpoint of chord
        mid_dot = always_redraw(lambda: Dot(
            midpoint(dots[0].get_center(), dots[2].get_center()),
            color=RED,
        ))
        # full rectangle outline
        rect = always_redraw(lambda: Polygon(
            *[d.get_center() for d in dots], color=YELLOW
        ))

        self.add(loop, dots, chord, mid_dot, rect)
        self.play(
            *[tr.animate.set_value(tr.get_value() + 0.12) for tr in props],
            run_time=4,
        )
```

Pattern: `always_redraw` + `add_updater` form a reactive graph — change any tracker and every downstream object redraws automatically.

---

## 3. Parameter-Space Search for Inscribed Shapes

**Source:** `_2024/inscribed_rect/helpers.py`

The visible animation is driven by a hidden numerical search. Given a parameterized loop, find the four parameter values `(t0, t1, t2, t3)` whose image points form a rectangle. The search uses iterated refinement: start broad, score candidates, zoom in.

```python
import numpy as np
from manim import TAU

def find_inscribed_rectangle(loop_func, n_init=40, n_refine=4, n_candidates=20):
    """
    Returns four parameter values in [0,1) such that
    loop_func maps them to an approximate rectangle.

    loop_func: callable t -> np.array([x, y, 0])
    """
    best_params = np.array([0.0, 0.25, 0.5, 0.75])
    search_radius = 0.5

    def score(params):
        pts = np.array([loop_func(t) for t in params])
        # midpoints of both diagonals should coincide
        mid_ac = (pts[0] + pts[2]) / 2
        mid_bd = (pts[1] + pts[3]) / 2
        midpoint_err = np.linalg.norm(mid_ac - mid_bd)
        # diagonals should have equal length
        diag_ac = np.linalg.norm(pts[2] - pts[0])
        diag_bd = np.linalg.norm(pts[3] - pts[1])
        diag_err = abs(diag_ac - diag_bd)
        return midpoint_err + diag_err

    for _ in range(n_refine):
        grids = [
            np.linspace(p - search_radius / 2, p + search_radius / 2, n_candidates) % 1
            for p in best_params
        ]
        best_score = float("inf")
        for t0 in grids[0][::4]:          # coarse outer sweep
            for t1 in grids[1][::4]:
                for t2 in grids[2][::4]:
                    for t3 in grids[3][::4]:
                        s = score(np.array([t0, t1, t2, t3]))
                        if s < best_score:
                            best_score = s
                            best_params = np.array([t0, t1, t2, t3])
        search_radius /= 8

    return best_params
```

Design principle: separate the *search* from the *animation*. Pre-compute target parameters, store them, then drive a `ValueTracker` from start values to end values with `animate.set_value(...)`.

---

## 4. Loop-to-Surface Lift (Pair-Space Construction)

**Source:** `_2024/inscribed_rect/helpers.py`

A single closed curve `gamma` generates a 2-parameter surface by considering all *pairs* of points on the curve. The surface height encodes a scalar relationship (e.g. distance between the pair). This makes the inscribed-rectangle theorem a question about a surface intersecting a diagonal.

```python
import numpy as np
from manim import *

def get_pair_surface_func(loop_func):
    """
    (u, v) -> point in R^3 encoding a pair of points on the loop.
    x, y = midpoint of (loop(u), loop(v))
    z    = half-distance between them
    """
    def surface_func(u, v):
        p1 = loop_func(u)[:2]
        p2 = loop_func(v)[:2]
        midpt = (p1 + p2) / 2
        dist  = np.linalg.norm(p1 - p2) / 2
        return np.array([midpt[0], midpt[1], dist])
    return surface_func


class PairSurface(ThreeDScene):
    def construct(self):
        self.set_camera_orientation(phi=60 * DEGREES, theta=-45 * DEGREES)

        def loop(t):
            return np.array([np.cos(TAU * t), 0.7 * np.sin(TAU * t), 0])

        sf = get_pair_surface_func(loop)
        surf = Surface(
            lambda u, v: sf(u, v),
            u_range=[0, 1],
            v_range=[0, 1],
            resolution=(30, 30),
            fill_opacity=0.7,
        )
        surf.set_color_by_gradient(BLUE, GREEN)
        axes = ThreeDAxes()
        self.add(axes, surf)
        self.begin_ambient_camera_rotation(rate=0.2)
        self.wait(5)
```

Note: `ParametricSurface` in manimgl is `Surface` in Community Edition. Pass `u_range` and `v_range` as keyword arguments.

---

## 5. Fibonacci Sphere — Uniform Point Distribution on S²

**Source:** `_2026/hairy_ball/spheres.py`

The Fibonacci sphere algorithm places `n` points nearly uniformly on the unit sphere using the golden angle. It is the standard starting point for any scene that needs evenly-spaced sphere samples — vector field arrows, dots, or test sites for the hairy ball theorem.

```python
import numpy as np

def fibonacci_sphere(n: int, radius: float = 1.0) -> np.ndarray:
    """
    Return (n, 3) array of points approximately uniformly
    distributed on a sphere of the given radius.

    Algorithm: golden-angle spiral in latitude/longitude.
    Translated from manimgl _2026/hairy_ball/spheres.py to
    plain numpy for use in Manim Community Edition.
    """
    golden_ratio = (1 + np.sqrt(5)) / 2          # phi
    i = np.arange(n, dtype=float)

    # latitude: arccos maps [-1,1] uniformly to sphere area
    theta = np.arccos(1 - 2 * (i + 0.5) / n)    # polar angle from north pole
    phi   = TAU * i / golden_ratio                 # azimuthal angle, golden step

    x = np.sin(theta) * np.cos(phi)
    y = np.sin(theta) * np.sin(phi)
    z = np.cos(theta)

    return radius * np.column_stack([x, y, z])


# TAU must be defined; if using outside Manim just set TAU = 2 * np.pi
TAU = 2 * np.pi
```

**Using it in a scene:**

```python
from manim import *

class FibonacciSphereScene(ThreeDScene):
    def construct(self):
        self.set_camera_orientation(phi=70 * DEGREES, theta=30 * DEGREES)
        pts = fibonacci_sphere(200)

        dots = VGroup(*[
            Dot3D(point=p, radius=0.04, color=BLUE)
            for p in pts
        ])
        self.add(dots)
        self.begin_ambient_camera_rotation(rate=0.15)
        self.wait(6)
```

Why Fibonacci and not random? Random sampling clusters at poles. Fibonacci ensures no two points are within `O(1/sqrt(n))` of each other, which makes vector-field visualizations legible at any zoom level.

---

## 6. Stereographic Projection — Sphere to Plane and Back

**Source:** `_2024/inscribed_rect/helpers.py`, `_2026/hairy_ball/spheres.py`

Stereographic projection maps the unit sphere (minus north pole) bijectively to the plane. It is conformal (angle-preserving) and is the bridge used in both the inscribed-rectangle proof and the hairy-ball transport argument.

```python
import numpy as np

def stereographic_proj(points3d: np.ndarray, epsilon: float = 1e-10) -> np.ndarray:
    """
    Project points on unit sphere to the plane via north-pole projection.
    points3d: (n, 3) array on S^2
    Returns:  (n, 3) array with z=0 (planar points)
    """
    x, y, z = points3d[:, 0], points3d[:, 1], points3d[:, 2]
    denom = 1.0 - z
    denom = np.where(np.abs(denom) < epsilon, np.inf, denom)
    return np.column_stack([x / denom, y / denom, np.zeros(len(x))])


def inv_stereographic_proj(points2d: np.ndarray) -> np.ndarray:
    """
    Lift plane points back to unit sphere.
    points2d: (n, 2) or (n, 3) array (z column ignored)
    Returns:  (n, 3) array on S^2
    """
    u = points2d[:, 0]
    v = points2d[:, 1]
    r2 = u * u + v * v
    denom = 1.0 + r2
    return np.column_stack([
        2 * u / denom,
        2 * v / denom,
        (r2 - 1) / denom,
    ])
```

**Animating the lift:**

```python
from manim import *

class StereographicLift(ThreeDScene):
    def construct(self):
        self.set_camera_orientation(phi=60 * DEGREES, theta=-60 * DEGREES)

        # grid of plane points
        plane_pts = np.array([
            [x, y, 0]
            for x in np.linspace(-2, 2, 8)
            for y in np.linspace(-2, 2, 8)
        ])
        sphere_pts = inv_stereographic_proj(plane_pts)

        plane_dots  = VGroup(*[Dot3D(p, radius=0.05, color=YELLOW) for p in plane_pts])
        sphere_dots = VGroup(*[Dot3D(p, radius=0.05, color=TEAL)   for p in sphere_pts])

        sphere = Sphere(radius=1, fill_opacity=0.15, stroke_width=0)
        self.add(sphere, plane_dots)
        self.play(Transform(plane_dots, sphere_dots), run_time=3)
        self.wait(2)
```

Tip: the transformation is conformal, so grid squares near the origin map to nearly-square patches on the sphere. Grid squares far from the origin map to tiny patches near the north pole. This property is worth animating separately with colored grid cells.

---

## 7. Vector Field Transport: Plane to Sphere via Jacobian

**Source:** `_2026/hairy_ball/spheres.py`

The hairy ball theorem says every continuous tangent vector field on S² must vanish somewhere. The proof strategy in the animation: define a nowhere-zero field in the plane, lift it to the sphere via the Jacobian of inverse stereographic projection, and show where the lifted field must collapse.

```python
import numpy as np

def jacobian_inv_stereo(u: np.ndarray, v: np.ndarray) -> np.ndarray:
    """
    Jacobian of inv_stereographic_proj at each (u,v).
    Returns (n, 3, 2) array — for each point, a 3x2 matrix
    mapping R^2 tangent vectors to R^3 tangent vectors on S^2.
    """
    r2 = u * u + v * v
    d  = (1.0 + r2) ** 2
    # partial derivatives of the sphere map w.r.t. u and v
    dxdu = (2 * (1 - u*u + v*v)) / d   # approximation; full formula below
    # For production use, compute exact 3x2 Jacobian per point:
    n = len(u)
    J = np.zeros((n, 3, 2))
    J[:, 0, 0] = 2 * (1 - u**2 + v**2) / d          # dx/du
    J[:, 0, 1] = -4 * u * v / d                       # dx/dv
    J[:, 1, 0] = -4 * u * v / d                       # dy/du
    J[:, 1, 1] = 2 * (1 + u**2 - v**2) / d           # dy/dv
    J[:, 2, 0] = 4 * u / d                            # dz/du
    J[:, 2, 1] = 4 * v / d                            # dz/dv
    return J


def lift_vector_field(sphere_pts: np.ndarray, plane_field_func) -> np.ndarray:
    """
    Lift a 2D vector field to tangent vectors on S^2.
    sphere_pts:      (n, 3) points on unit sphere
    plane_field_func: callable (n,2) -> (n,2)
    Returns: (n, 3) tangent vectors on S^2
    """
    plane_pts = stereographic_proj(sphere_pts)[:, :2]   # (n,2)
    v2d = plane_field_func(plane_pts)                    # (n,2)
    u, v = plane_pts[:, 0], plane_pts[:, 1]
    J = jacobian_inv_stereo(u, v)                        # (n,3,2)
    # matrix-vector product: J @ v2d for each point
    v3d = np.einsum("nij,nj->ni", J, v2d)
    return v3d
```

**Using it in a scene** (arrows on sphere):

```python
from manim import *

class HairyBallField(ThreeDScene):
    def construct(self):
        self.set_camera_orientation(phi=70 * DEGREES, theta=30 * DEGREES)
        sphere = Sphere(radius=1, fill_opacity=0.2, stroke_width=0)

        pts = fibonacci_sphere(80)
        # a simple rotation field in the plane: f(u,v) = (-v, u)
        def rotation_field_2d(pts2d):
            return np.column_stack([-pts2d[:, 1], pts2d[:, 0]])

        v3d = lift_vector_field(pts, rotation_field_2d)
        # scale arrows
        scale = 0.15
        arrows = VGroup(*[
            Arrow3D(start=p, end=p + scale * vn, color=YELLOW)
            for p, vn in zip(pts, v3d / (np.linalg.norm(v3d, axis=1, keepdims=True) + 1e-8))
        ])
        self.add(sphere, arrows)
        self.begin_ambient_camera_rotation(rate=0.1)
        self.wait(8)
```

---

## 8. Tangent Vector Fields Directly on a Surface

**Source:** `_2026/hairy_ball/spheres.py`

Two complementary strategies for generating tangent fields on S² without going through the plane:

```python
import numpy as np

def rotation_field_3d(points3d: np.ndarray, axis: np.ndarray = np.array([0, 0, 1])) -> np.ndarray:
    """
    Tangent field on S^2 induced by rotation about `axis`.
    v(p) = axis x p   (cross product is tangent to sphere at p)
    """
    return np.cross(axis[np.newaxis, :], points3d)


def flatten_to_tangent(points3d: np.ndarray, ambient_field: np.ndarray) -> np.ndarray:
    """
    Project an ambient R^3 vector field onto the tangent plane of S^2.
    Removes the normal (radial) component at each point.
    """
    # unit normals (for unit sphere, normal == position)
    normals = points3d / (np.linalg.norm(points3d, axis=1, keepdims=True) + 1e-8)
    # dot product of each vector with its normal
    radial = np.sum(ambient_field * normals, axis=1, keepdims=True)
    return ambient_field - radial * normals
```

`rotation_field_3d` gives a field with two zeros (poles of the rotation axis), consistent with the hairy ball theorem (index sum = 2 for S²).

`flatten_to_tangent` lets you define any smooth vector field in R³ and project it onto the sphere surface — useful for gradient fields, wind patterns, or custom flow animations.

---

## 9. Möbius Strip and Torus — Coordinate Reparameterization

**Source:** `_2024/inscribed_rect/helpers.py`

Both the Möbius strip and torus arise from the same rectangle `[0,1] x [0,1]` with different edge identifications, making them natural companions in any topology explanation.

```python
import numpy as np
from manim import *

def torus_func(u, v, R=1.5, r=0.5):
    """Standard torus: u=longitude, v=latitude."""
    theta = TAU * v
    phi   = TAU * u
    return np.array([
        (R + r * np.cos(theta)) * np.cos(phi),
        (R + r * np.cos(theta)) * np.sin(phi),
        r * np.sin(theta),
    ])

def mobius_strip_func(u, v, R=1.5, half_width=0.4):
    """
    Möbius strip: as u goes 0->1 (full loop), the cross-section
    rotates by pi (half-turn), creating a one-sided surface.
    v in [-1, 1] controls position across the width.
    """
    theta = TAU * u
    tilt  = theta / 2          # half-twist
    # center circle
    cx = R * np.cos(theta)
    cy = R * np.sin(theta)
    # normal direction rotates with tilt
    nx =  np.cos(tilt) * np.cos(theta)
    ny =  np.cos(tilt) * np.sin(theta)
    nz =  np.sin(tilt)
    w = half_width * v
    return np.array([cx + w * nx, cy + w * ny, w * nz])


class MobiusTorus(ThreeDScene):
    def construct(self):
        self.set_camera_orientation(phi=65 * DEGREES, theta=-50 * DEGREES)

        torus = Surface(
            lambda u, v: torus_func(u, v),
            u_range=[0, 1], v_range=[0, 1],
            resolution=(40, 20),
            fill_opacity=0.7,
        )
        torus.set_color_by_gradient(BLUE, TEAL)

        mobius = Surface(
            lambda u, v: mobius_strip_func(u, v),
            u_range=[0, 1], v_range=[-1, 1],
            resolution=(60, 10),
            fill_opacity=0.8,
        )
        mobius.set_color_by_gradient(RED, ORANGE)

        self.play(Create(torus))          # manimgl: ShowCreation -> Create
        self.wait(2)
        self.play(ReplacementTransform(torus, mobius), run_time=3)
        self.wait(3)
```

Key difference: the torus has Euler characteristic 0 (no zeros required for tangent fields); the Möbius strip is non-orientable. Both are visualized identically via `Surface` in Community Edition.

---

## 10. Conformal Maps on the Plane

**Source:** `_2026/print_gallery/conformal_maps.py`

Conformal maps preserve angles locally. They appear as complex functions `f: C -> C` that map grid lines to curved grids where every intersection is still a right angle. In Manim the pattern is: define a grid, compute `f(z)` pointwise, rebuild the grid from transformed points.

```python
import numpy as np
from manim import *

def complex_map(z: np.ndarray, func) -> np.ndarray:
    """Apply a complex function to an array of complex numbers."""
    return func(z)

def grid_to_complex(mobject: NumberPlane) -> np.ndarray:
    """Extract grid intersection points as complex numbers."""
    pts = mobject.get_all_points()
    return pts[:, 0] + 1j * pts[:, 1]


class ConformalGridMap(Scene):
    def construct(self):
        plane = NumberPlane(x_range=[-3, 3], y_range=[-3, 3])
        self.add(plane)

        # Build source and target dot arrays for a conformal map
        x_vals = np.linspace(-2, 2, 20)
        y_vals = np.linspace(-2, 2, 20)
        source_pts = np.array([[x, y, 0] for x in x_vals for y in y_vals])
        z = source_pts[:, 0] + 1j * source_pts[:, 1]

        # Example: f(z) = z^2  (angle-doubling conformal map)
        w = z ** 2
        target_pts = np.array([w.real, w.imag, np.zeros(len(w))]).T

        source_dots = VGroup(*[Dot(p, radius=0.04, color=BLUE)  for p in source_pts])
        target_dots = VGroup(*[Dot(p, radius=0.04, color=YELLOW) for p in target_pts])

        self.add(source_dots)
        self.play(Transform(source_dots, target_dots), run_time=3)
        self.wait(2)
```

**Common conformal maps to visualize:**

| Map | Formula | Effect |
|-----|---------|--------|
| Square | `z^2` | Doubles angles, folds upper half-plane |
| Reciprocal | `1/z` | Inverts the plane (Möbius transformation) |
| Exponential | `exp(z)` | Wraps horizontal strips around the origin |
| Joukowski | `z + 1/z` | Maps circle to airfoil cross-section |
| Möbius | `(az+b)/(cz+d)` | Maps circles/lines to circles/lines |

---

## 11. Orientation Transport Along a Trajectory (Moving Frame)

**Source:** `_2026/hairy_ball/model3d.py`

Moving a 3D model along a curve requires continuously rebuilding a local orthonormal frame from the curve's tangent (heading), a secondary vector, and their cross product. This pattern generalizes to any glyph traveling on any path.

```python
import numpy as np
from manim import *

def moving_frame_at(curve: ParametricFunction, prop: float, d: float = 1e-4):
    """
    Return (position, heading, wing, roof) at parameter `prop` in [0,1].
    - heading: unit tangent vector
    - wing:    unit vector perpendicular to heading, in the osculating plane
    - roof:    heading x wing (completes right-hand frame)
    """
    prop = np.clip(prop, d, 1 - d)
    p0 = curve.point_from_proportion(prop - d)
    p1 = curve.point_from_proportion(prop)
    p2 = curve.point_from_proportion(prop + d)

    heading  = p2 - p0
    heading /= np.linalg.norm(heading) + 1e-10

    # curvature vector points toward center of curvature
    accel   = p2 - 2 * p1 + p0
    wing    = accel - np.dot(accel, heading) * heading
    wing_n  = np.linalg.norm(wing)
    if wing_n < 1e-10:
        wing = np.array([0.0, 0.0, 1.0])
    else:
        wing /= wing_n
    roof = np.cross(heading, wing)
    return p1, heading, wing, roof


class ModelAlongCurve(ThreeDScene):
    def construct(self):
        self.set_camera_orientation(phi=60 * DEGREES, theta=-45 * DEGREES)

        curve = ParametricFunction(
            lambda t: np.array([np.cos(t), np.sin(t), t / TAU]),
            t_range=[0, 2 * TAU],
            color=BLUE,
        )
        arrow = Arrow3D(start=ORIGIN, end=RIGHT * 0.5, color=RED)

        tracker = ValueTracker(0.01)

        def update_arrow(mob):
            prop = tracker.get_value()
            pos, heading, wing, roof = moving_frame_at(curve, prop)
            mob.become(Arrow3D(start=pos, end=pos + 0.4 * heading, color=RED))

        arrow.add_updater(update_arrow)
        self.add(curve, arrow)
        self.play(tracker.animate.set_value(0.99), run_time=6, rate_func=linear)
        self.wait(1)
```

The frame construction: `heading` from finite differences, `wing` from the acceleration (curvature) direction, `roof = heading x wing`. Any oriented model can be reoriented by applying the rotation matrix `[heading | wing | roof]`.

---

## 12. Surface Deformation and Homeomorphisms

A homeomorphism between two surfaces can be animated by interpolating parameterization functions. The same `(u, v)` grid traces continuously from one shape to another.

```python
from manim import *
import numpy as np

def sphere_param(u, v):
    phi   = PI * u         # 0 to pi
    theta = TAU * v        # 0 to tau
    return np.array([np.sin(phi)*np.cos(theta), np.sin(phi)*np.sin(theta), np.cos(phi)])

def cylinder_param(u, v, height=2.0):
    theta = TAU * v
    z     = height * (u - 0.5)
    return np.array([np.cos(theta), np.sin(theta), z])

def lerp_surface(func_a, func_b, t):
    """Return a surface function interpolated between func_a and func_b."""
    def func(u, v):
        return (1 - t) * func_a(u, v) + t * func_b(u, v)
    return func


class SphereToPlane(ThreeDScene):
    def construct(self):
        self.set_camera_orientation(phi=70 * DEGREES, theta=30 * DEGREES)
        tracker = ValueTracker(0.0)

        surf = always_redraw(lambda: Surface(
            lerp_surface(sphere_param, cylinder_param, tracker.get_value()),
            u_range=[0, 1], v_range=[0, 1],
            resolution=(25, 25),
            fill_opacity=0.7,
        ).set_color_by_gradient(BLUE, GREEN))

        self.add(surf)
        self.play(tracker.animate.set_value(1.0), run_time=4)
        self.wait(2)
        self.play(tracker.animate.set_value(0.0), run_time=4)
```

Warning: `always_redraw` on a `Surface` is expensive. For smooth deformations prefer animating vertex positions directly with `become` on each frame, or pre-render the intermediate surfaces and use `Succession`.

---

## Summary of Core Patterns

| Pattern | Key class/function | Scene type |
|---------|-------------------|------------|
| Points on curve | `ParametricFunction` + `add_updater` | `Scene` |
| Constrained geometry | `always_redraw` downstream | `Scene` |
| Pair-space surface | `Surface(lambda u,v: ...)` | `ThreeDScene` |
| Uniform sphere samples | `fibonacci_sphere(n)` | `ThreeDScene` |
| Sphere ↔ plane | `stereographic_proj` / `inv_stereographic_proj` | `ThreeDScene` |
| Lifted vector fields | Jacobian transport | `ThreeDScene` |
| Tangent fields | cross product / `flatten_to_tangent` | `ThreeDScene` |
| Torus / Möbius | `Surface` with custom parameterization | `ThreeDScene` |
| Conformal maps | complex arithmetic on point arrays | `Scene` |
| Moving frame | finite differences on `ParametricFunction` | `ThreeDScene` |
| Homeomorphism | `lerp_surface` + `ValueTracker` | `ThreeDScene` |

### API Translation Cheatsheet (manimgl → Community)

| manimgl | Community Edition |
|---------|------------------|
| `ShowCreation(m)` | `Create(m)` |
| `FadeInFrom(m, dir)` | `FadeIn(m, shift=dir)` |
| `Tex(r"...")` (math) | `MathTex(r"...")` |
| `ParametricSurface(...)` | `Surface(...)` |
| `self.frame` | `self.camera.frame` (needs `MovingCameraScene`) |
| `f_always(obj.fn, lam)` | `obj.add_updater(lambda m: m.fn(lam()))` |
| CONFIG dict | constructor keyword arguments |
| `obj.quick_point_from_proportion(t)` | `obj.point_from_proportion(t)` |
| `self.embed()` | *(remove; use `self.wait()`)* |

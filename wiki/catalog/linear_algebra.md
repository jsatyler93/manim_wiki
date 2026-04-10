---
title: Linear Algebra Visualization
tags: [#updaters, #3d, #parametric]
source_files:
  - _2016/eola/chapter1.py through chapter11.py
  - _2024/linalg/eigenlecture.py
  - _2021/matrix_exp.py
  - once_useful_constructs/vector_space_scene.py
related: [_overview.md, ../scenes/scene.md, ../scenes/vector_scene.md, ../scenes/linear_transformation_scene.md, ../mobjects/matrix.md, ../mobjects/graphing.md, ../mobjects/vector_field.md, ../animations/transform.md, ../patterns/coordinate_systems.md]
---

# Linear Algebra Visualization

The Essence of Linear Algebra (EOLA) series is 3b1b's most iconic work. The core of all EOLA videos: **NumberPlane + Arrows + ApplyMatrix**.

---

## Core Pattern: Basis Vectors on a Grid

```python
from manim import *

class LinearTransformScene(Scene):
    def construct(self):
        # Background grid
        plane = NumberPlane(
            background_line_style={
                "stroke_color": BLUE_D,
                "stroke_width": 1,
                "stroke_opacity": 0.5,
            }
        )

        # Basis vectors
        i_hat = Arrow(ORIGIN, RIGHT, buff=0, color=GREEN, max_tip_length_to_length_ratio=0.2)
        j_hat = Arrow(ORIGIN, UP, buff=0, color=RED, max_tip_length_to_length_ratio=0.2)
        i_label = MathTex(r"\hat{\imath}").next_to(i_hat.get_end(), DR).set_color(GREEN)
        j_label = MathTex(r"\hat{\jmath}").next_to(j_hat.get_end(), LEFT).set_color(RED)

        self.add(plane, i_hat, j_hat, i_label, j_label)

        # Apply transformation
        matrix = [[2, 1], [1, 2]]
        self.play(
            plane.animate.apply_matrix(matrix),
            i_hat.animate.apply_matrix(matrix),
            j_hat.animate.apply_matrix(matrix),
            run_time=3,
        )
```

## Matrix Transformation Animation

```python
# The key: animate EVERYTHING together
def apply_matrix_to_scene(self, matrix, mobjects, run_time=3):
    self.play(
        *[mob.animate.apply_matrix(matrix) for mob in mobjects],
        run_time=run_time,
    )

# Common matrix examples:
shear     = [[1, 1], [0, 1]]
rotation  = [[0, -1], [1, 0]]   # 90° CCW
scale     = [[2, 0], [0, 0.5]]  # squish
reflect_x = [[1, 0], [0, -1]]
```

## Vector Coordinate Label

From `once_useful_constructs/vector_space_scene.py`:

```python
def get_vector_label(vector, coords, color=WHITE):
    """Show [x, y] label next to a vector arrow."""
    matrix = Matrix([[str(coords[0])], [str(coords[1])]])
    matrix.set_height(0.8)
    matrix.next_to(vector.get_end(), RIGHT if coords[0] >= 0 else LEFT, buff=0.1)
    return matrix

# Usage:
v = Arrow(ORIGIN, RIGHT * 2 + UP, buff=0, color=YELLOW)
label = get_vector_label(v, [2, 1])
self.add(v, label)
```

## Eigenvalue/Eigenvector Visualization

Source: `_2024/linalg/eigenlecture.py`

```python
# Color scheme (3b1b 2024 convention)
EIGENVALUE_COLORS = [TEAL, YELLOW]  # λ₁, λ₂

# Display system of equations
ode_system = Tex(
    R"""
    \left[\begin{array}{c} x'(t) \\ y'(t) \end{array}\right] =
    \left[\begin{array}{cc} 1 & 2 \\ 3 & 1 \end{array}\right]
    \left[\begin{array}{c} x(t) \\ y(t) \end{array}\right]
    """
)

# Color eigenvalues in formulas
tex = Tex(
    R"\tilde{x}(t) = \tilde{x}_0 e^{\lambda_1 t}",
    t2c={R"\lambda_1": TEAL, R"\lambda_2": YELLOW},
)
```

**Matplotlib colormap for eigenvalue intensity**:
```python
import matplotlib.pyplot as plt

def get_intensity_colors(values, cmap_name='viridis'):
    """Map scalar values → RGB colors via matplotlib colormap."""
    cmap = plt.get_cmap(cmap_name)
    return cmap(np.clip(values, 0, 1))[:, :3]

# Usage: color a grid of points by eigenvalue magnitude
colors = get_intensity_colors(np.abs(eigenvalues))
```

## Matrix Exponential (2021)

Source: `_2021/matrix_exp.py`

**What it shows**: e^(At) as a continuous transformation; connects linear algebra and ODEs.

```python
import scipy.linalg

def get_matrix_exp(A, t):
    """Compute matrix exponential e^(At)."""
    return scipy.linalg.expm(A * t)

# Animate continuous matrix deformation
t_tracker = ValueTracker(0)
plane = NumberPlane()

def get_matrix_at_t():
    A = np.array([[0, -1], [1, 0]])  # rotation generator
    return get_matrix_exp(A, t_tracker.get_value())

plane.add_updater(lambda m: m.apply_matrix(
    get_matrix_at_t() @ np.linalg.inv(get_matrix_at_t())  # differential update
))
```

**Simpler approach** — animate matrix linearly then apply:
```python
t = ValueTracker(0)
start_matrix = np.eye(2)
end_matrix = np.array([[2, 1], [0, 1]])

def get_current_matrix():
    alpha = t.get_value()
    return (1 - alpha) * start_matrix + alpha * end_matrix

# animate t from 0 to 1
```

## Dot Products and Projections

```python
# Visual projection
v = RIGHT * 2 + UP
u = RIGHT  # unit vector to project onto

proj_length = np.dot(v, u) / np.dot(u, u)
proj_point = proj_length * u

# Draw the projection
proj_line = DashedLine(ORIGIN, proj_point, color=YELLOW)
proj_dot = Dot(proj_point, color=YELLOW)
perp_line = DashedLine(proj_point, v, color=WHITE, stroke_width=1)

v_arrow = Arrow(ORIGIN, v, buff=0, color=BLUE)
self.play(GrowArrow(v_arrow))
self.play(Create(proj_line), FadeIn(proj_dot), Create(perp_line))
```

## Determinant Visualization

```python
# Determinant = area scaling factor
# Show parallelogram formed by two vectors
v1 = np.array([2, 1])
v2 = np.array([1, 2])
det = v1[0] * v2[1] - v1[1] * v2[0]   # = 3

parallelogram = Polygon(
    ORIGIN,
    v1,
    v1 + v2,
    v2,
    fill_color=BLUE,
    fill_opacity=0.3,
    stroke_color=BLUE,
)
area_label = MathTex(f"\\text{{det}} = {det}").move_to(parallelogram.get_center())
self.play(DrawBorderThenFill(parallelogram), Write(area_label))
```

## Vector Space Scene Utilities

From `once_useful_constructs/vector_space_scene.py`:

```python
# Faded background grid pattern
def setup_faded_grid(self):
    plane = NumberPlane(
        background_line_style={
            "stroke_color": BLUE_D,
            "stroke_width": 1.5,
            "stroke_opacity": 0.4,
        },
        axis_config={"stroke_color": WHITE, "stroke_width": 2},
    )
    self.add(plane)
    return plane

# Add labeled basis vectors
def add_basis_vectors(self, plane):
    i_hat = Vector([1, 0], color=GREEN)
    j_hat = Vector([0, 1], color=RED)
    i_label = MathTex(r"\hat{\imath}").next_to(i_hat.get_end(), DR).set_color(GREEN)
    j_label = MathTex(r"\hat{\jmath}").next_to(j_hat.get_end(), LEFT).set_color(RED)
    self.play(GrowArrow(i_hat), GrowArrow(j_hat))
    self.play(Write(i_label), Write(j_label))
    return VGroup(i_hat, j_hat), VGroup(i_label, j_label)
```

---

## Deep Linear Algebra Patterns Extracted

The linear algebra files are not just about `ApplyMatrix`. The repo repeatedly uses a stronger set of ideas:

- Linear maps are understood by what they do to a small generating set.
  Basis vectors, a unit square, and a few labeled test vectors carry most of the explanatory load.

- Multiple views of the same operator matter.
  A matrix can appear as:
  - transformed grid geometry
  - columns as moved basis vectors
  - a vector field or phase flow
  - an ODE generator through `e^{At}`

- Columns are treated as geometry, not bookkeeping.
  Several scenes in `matrix_exp.py` and EOLA explain matrix multiplication by literally reading columns as images of basis vectors.

- Dynamics clarify static matrices.
  `matrix_exp.py` and `eigenlecture.py` show that a matrix is not only a one-shot transformation. It can be the local rule of a continuous flow.

- Invariant directions deserve visual privilege.
  Eigenvectors, stable lines, and preserved subspaces are highlighted because they compress the behavior of the whole map.

- Labels must move with the transformed object.
  `vector_space_scene.py` spends a lot of machinery on transformable labels and moving mobjects. This is a core practical lesson for usable Manim linear-algebra scenes.

## Reusable High-Level Moves

- Start with grid + basis + unit square before dense formulas.
- Explain a matrix column-by-column whenever possible.
- Promote invariant or special directions visually.
- If the map is part of a differential equation, show the induced flow as well as the matrix.
- Treat labels and coordinate displays as first-class transformable objects.

## Best Source Files For Future Ingestion

- `once_useful_constructs/vector_space_scene.py`
- `_2016/eola/chapter1.py`
- `_2021/matrix_exp.py`
- `_2024/linalg/eigenlecture.py`

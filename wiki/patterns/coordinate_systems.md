---
title: Coordinate System Patterns
related: [_overview.md, ../mobjects/graphing.md, ../mobjects/number_line.md]
---

# Coordinate System Patterns

## Axes Setup

### Standard setup
```python
axes = Axes(
    x_range=[-3, 3, 1],
    y_range=[-2, 4, 1],
    x_length=8,
    y_length=5,
    axis_config={
        "include_numbers": True,
        "color": WHITE,
    },
)
labels = axes.get_axis_labels(MathTex("x"), MathTex("f(x)"))

self.play(Create(axes), Write(labels))
```

### With tick numbers
```python
axes = Axes(
    x_range=[-5, 5, 1],
    y_range=[-3, 8, 1],
    axis_config={
        "include_numbers": True,
        "font_size": 24,
    },
)
```

### Positioned on screen
```python
axes = Axes(...).to_edge(DOWN, buff=0.5)   # anchor to bottom
axes = Axes(...).shift(LEFT * 2)            # shift left
```

## Plotting Functions

```python
# Single curve
curve = axes.plot(lambda x: x**2, color=BLUE, x_range=[0, 3])

# Multiple curves
sin_curve = axes.plot(np.sin, color=BLUE, x_range=[-PI, PI])
cos_curve = axes.plot(np.cos, color=RED, x_range=[-PI, PI])

self.play(Create(sin_curve), Create(cos_curve))
```

### Labeled curve
```python
curve = axes.plot(lambda x: np.sin(x), color=BLUE)
label = axes.get_graph_label(
    curve,
    label=MathTex(r"\sin(x)"),
    x_val=PI/4,
    direction=UR,
)
self.play(Create(curve), Write(label))
```

## Dots and Points

### Mark a specific point
```python
x0 = 2
y0 = axes.underlying_function(x0)   # not standard — use the function
y0 = 4  # x^2 at x=2

dot = Dot(axes.c2p(x0, y0), color=YELLOW)
x_line = axes.get_vertical_line(axes.c2p(x0, 0), color=YELLOW)
y_line = axes.get_horizontal_line(axes.c2p(0, y0), color=RED)

self.play(FadeIn(dot), Create(x_line), Create(y_line))
```

### Moving dot on curve
```python
t = ValueTracker(-3)
dot = always_redraw(
    lambda: Dot(axes.c2p(t.get_value(), t.get_value()**2), color=YELLOW)
)
self.add(dot)
self.play(t.animate.set_value(3), run_time=4, rate_func=linear)
```

## Area Under Curve

```python
curve = axes.plot(lambda x: 0.5 * x**2, color=BLUE, x_range=[0, 3])
area = axes.get_area(
    curve,
    x_range=[0, 2],
    color=[BLUE_D, BLUE_B],
    opacity=0.5,
)
self.play(Create(curve))
self.play(FadeIn(area))
```

## Riemann Rectangles

```python
rects = axes.get_riemann_rectangles(
    curve,
    x_range=[0, 3],
    dx=0.5,
    color=BLUE,
    fill_opacity=0.5,
    stroke_width=1,
)
# Animate decreasing dx
rects_fine = axes.get_riemann_rectangles(curve, x_range=[0, 3], dx=0.1)
self.play(FadeIn(rects))
self.play(ReplacementTransform(rects, rects_fine), run_time=2)
```

## NumberPlane (Grid)

```python
# Default grid
plane = NumberPlane()

# Styled grid (3b1b style)
plane = NumberPlane(
    x_range=[-7, 7],
    y_range=[-4, 4],
    background_line_style={
        "stroke_color": TEAL_D,
        "stroke_width": 1,
        "stroke_opacity": 0.5,
    },
    axis_config={"stroke_color": WHITE, "stroke_width": 2},
)

# Plotting on NumberPlane
curve = plane.plot(lambda x: np.sin(x), color=YELLOW)
```

## Linear Transformation on Plane

```python
class LinearTransform(Scene):
    def construct(self):
        plane = NumberPlane()
        matrix = [[1, 1], [0, 1]]  # shear

        vectors = VGroup(
            Arrow(ORIGIN, plane.c2p(1, 0), buff=0, color=GREEN),
            Arrow(ORIGIN, plane.c2p(0, 1), buff=0, color=RED),
        )

        self.add(plane, vectors)
        self.play(
            plane.animate.apply_matrix(matrix),
            *[v.animate.apply_matrix(matrix) for v in vectors],
            run_time=3,
        )
```

## ComplexPlane

```python
plane = ComplexPlane()
plane.add_coordinates()

# Mark complex number
z = complex(2, 1)
dot = Dot(plane.n2p(z), color=YELLOW)
label = MathTex(r"2+i").next_to(dot, UR, buff=0.1)

self.add(plane)
self.play(FadeIn(dot), Write(label))
```

## Projection And Lift Patterns

When a problem is easier in one coordinate system than another, the repo repeatedly uses a projection/lift workflow:

1. project the geometry into a simpler space
2. do the calculation or define the rule there
3. lift the result back

### Stereographic projection

```python
def stereographic_proj(points3d, epsilon=1e-10):
    x, y, z = points3d.T
    denom = 1 - z
    denom[np.abs(denom) < epsilon] = np.inf
    return np.array([x / denom, y / denom, 0 * z]).T

def inv_stereographic_proj(points2d):
    u, v = points2d.T
    norm_squared = u * u + v * v
    denom = 1 + norm_squared
    return np.array([
        2 * u / denom,
        2 * v / denom,
        (norm_squared - 1) / denom,
    ]).T
```

Use cases:

- define a vector field in the plane, then lift it to the sphere
- show how a sphere-based problem becomes planar
- move between topology/complex-analysis views without changing the underlying object

## Durable Cross-Topic Patterns

### Pick The Space That Makes The Law Visible

The repo repeatedly changes coordinate systems because different spaces make different invariants obvious.

Examples:
- `Axes` for rates, areas, and accumulated quantities
- `NumberPlane` for vectors and linear maps
- `ComplexPlane` for multiplication, winding, and holomorphic maps
- spherical surfaces or projected planes for topology and geometry

### Input Space And Output Space Should Both Be Visible

When explaining a map, a transform, or a field, keep at least two of these visible if possible:

- the input domain
- the transformed output
- a moving sample point
- a summary quantity or trace

This pattern is central in:
- `../catalog/fourier_signals.md`
- `../catalog/complex_analysis.md`
- `../catalog/topology.md`
- `../catalog/linear_algebra.md`

## Coordinate Labels

```python
# Add numbers to both axes
axes = Axes(x_range=[-3, 3], y_range=[-2, 4])
axes.add_coordinates()

# Add only specific numbers
axes.add_coordinates(
    x_values=[-2, 0, 1, 2],
    y_values=[0, 1, 4],
)
```

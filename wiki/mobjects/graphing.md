---
title: Graphing Mobjects
manim_module: manim.mobject.graphing
3b1b_equivalent: manimlib - NumberPlane, Axes (similar)
related: [_overview.md, number_line.md, matrix.md, value_tracker.md, vector_field.md, ../patterns/coordinate_systems.md, ../catalog/calculus.md, ../catalog/linear_algebra.md, ../catalog/complex_analysis.md, ../catalog/probability_stats.md]
---

# Graphing

This page covers the highest-value graphing classes from the official Manim Community reference:

- coordinate systems: `Axes`, `NumberPlane`, `ComplexPlane`, `PolarPlane`, `ThreeDAxes`
- plotted objects: `FunctionGraph`, `ParametricFunction`, `ImplicitFunction`
- quantitative displays: `BarChart`, `SampleSpace`

## Which Class To Start With

- use `Axes` when x/y measurement matters
- use `NumberPlane` when the grid itself is part of the explanation
- use `ComplexPlane` when numbers should be treated as complex values
- use `PolarPlane` when the geometry is naturally radial
- use `ThreeDAxes` when a true 3D coordinate frame is required

## Reliable Working Pattern

For most analytic scenes, the safest sequence is:

1. choose the coordinate system
2. place labels and scales
3. plot the main object
4. add one moving sample point or one highlighted region
5. drive variation with a `ValueTracker`

## Axes

The standard coordinate system with x and y axes.

```python
axes = Axes(
    x_range=[-3, 3, 1],
    y_range=[-2, 4, 1],
    x_length=6,
    y_length=4,
    axis_config={"color": WHITE},
    tips=True,
)
self.play(Create(axes))
```

Useful companion methods:

```python
axes.add_coordinates()
labels = axes.get_axis_labels(MathTex("x"), MathTex("y"))
curve_label = axes.get_graph_label(curve, label=MathTex("f(x)"))
```

## Plotting Functions

```python
curve = axes.plot(lambda x: x**2, color=BLUE)
curve = axes.plot(lambda x: np.sin(x), x_range=[-PI, PI], color=YELLOW)
curve = axes.plot(lambda x: np.exp(x), x_range=[-2, 2])
```

Decision rule:

- use `axes.plot(...)` when the graph belongs inside a measured coordinate system
- use `FunctionGraph(...)` only when you do not need axes, tick labels, or coordinate conversion

For discontinuities:

```python
curve = axes.plot(
    lambda x: 1 / x,
    discontinuities=[0],
    color=RED,
)
```

## Coordinate Conversion

```python
axes.c2p(x, y)      # coordinates -> point
axes.p2c(point)     # point -> coordinates
axes.i2gp(x0, curve)  # graph input -> point on plotted curve
```

This is the core reliability layer for analytic scenes. Use these methods instead of hand-placing points in screen coordinates.

## Area And Riemann Rectangles

```python
area = axes.get_area(
    curve,
    x_range=[0, 2],
    color=BLUE,
    opacity=0.5,
)

rects = axes.get_riemann_rectangles(
    curve,
    x_range=[0, 2],
    dx=0.2,
    color=BLUE,
    fill_opacity=0.5,
)
```

These are especially relevant for:

- `../catalog/calculus.md`
- `../catalog/probability_stats.md`

## NumberPlane

A full grid for vector and transformation scenes.

```python
plane = NumberPlane(
    x_range=[-5, 5, 1],
    y_range=[-4, 4, 1],
    background_line_style={
        "stroke_color": TEAL,
        "stroke_width": 1,
        "stroke_opacity": 0.6,
    },
)
```

Use `NumberPlane` when the audience should read vectors, transformed grids, or spatial deformation directly from the screen.

## ComplexPlane

```python
plane = ComplexPlane(x_range=[-3, 3], y_range=[-2, 2])
plane.add_coordinates()

dot = Dot(plane.n2p(complex(1, 1)), color=YELLOW)
```

This is the default bridge for:

- complex multiplication
- roots and arguments
- winding-number scenes
- conformal or complex-function intuition

## PolarPlane

```python
polar = PolarPlane(
    azimuth_step=12,
    radius_max=3,
    size=6,
)
curve = polar.plot(lambda theta: 1 + np.cos(theta))
```

Use this when radial structure is clearer than Cartesian structure.

## FunctionGraph

```python
graph = FunctionGraph(lambda x: x**2, x_range=[-3, 3], color=BLUE)
```

Prefer this only when you do not need a full measured coordinate system.

## ImplicitFunction

Use this for equations of the form `F(x, y) = 0`.

```python
curve = ImplicitFunction(
    lambda x, y: x**2 + y**2 - 4,
    color=YELLOW,
)
```

## ParametricFunction

```python
curve = ParametricFunction(
    lambda t: np.array([np.cos(t), np.sin(t), 0]),
    t_range=[0, TAU],
    color=BLUE,
)
```

This is one of the broadest utility classes in the vault because it underlies:

- traced geometric curves
- orbit paths
- Fourier drawings
- topological loops
- 3D space curves

## BarChart

```python
chart = BarChart(
    values=[4, 7, 2, 9, 3],
    bar_names=["A", "B", "C", "D", "E"],
    y_range=[0, 10, 2],
    y_length=5,
    x_length=8,
)
```

This is the official-reference-side bridge to:

- probability distributions
- count summaries
- ML score displays
- comparison scenes

## SampleSpace

The official graphing reference also includes `SampleSpace`, which is useful for subdivided probability rectangles and partition-based probability visuals.

## Practical Patterns

### Standard graph setup

```python
axes = Axes(
    x_range=[-1, 5, 1],
    y_range=[-1, 10, 2],
    x_length=8,
    y_length=5,
    axis_config={"include_numbers": True},
).to_edge(DOWN)

labels = axes.get_axis_labels(MathTex("x"), MathTex("f(x)"))
curve = axes.plot(lambda x: x**2, color=BLUE, x_range=[0, 3])
self.play(Create(axes), Write(labels))
self.play(Create(curve), run_time=2)
```

### Moving dot along a curve

```python
t = ValueTracker(0)
dot = always_redraw(lambda: Dot(axes.i2gp(t.get_value(), curve), color=YELLOW))
self.add(dot)
self.play(t.animate.set_value(3), run_time=3, rate_func=linear)
```

### NumberPlane with vector

```python
plane = NumberPlane()
v = Arrow(ORIGIN, plane.c2p(2, 3), buff=0, color=YELLOW)
label = MathTex(r"\vec{v}").next_to(v.get_end(), UR)
self.add(plane)
self.play(GrowArrow(v), Write(label))
```

## Common Failure Modes

- plotting without using coordinate conversion helpers
- using `FunctionGraph` when `Axes` would communicate scale better
- using `NumberPlane` when a measured `Axes` object would be clearer
- overloading one scene with too many curves before adding a tracked sample point or highlighted region

## Best Companion Pages

- `value_tracker.md`
- `vector_field.md`
- `../patterns/coordinate_systems.md`
- `../catalog/calculus.md`
- `../catalog/linear_algebra.md`

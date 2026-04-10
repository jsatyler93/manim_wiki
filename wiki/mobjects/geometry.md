---
title: Geometry Mobjects
manim_module: manim.mobject.geometry
3b1b_equivalent: manimlib.mobject.geometry
related: [_overview.md, types.md, text_and_tex.md, graphing.md, ../catalog/3d_and_geometry.md, ../catalog/topology.md, ../catalog/linear_algebra.md]
---

# Geometry

This page covers the standard 2D geometric building blocks in Manim Community.

These are the shapes you reach for constantly in explanatory scenes:

- `Circle`, `Ellipse`, `Dot`, `LabeledDot`
- `Square`, `Rectangle`, `RoundedRectangle`
- `Triangle`, `RegularPolygon`, `Polygon`
- `Line`, `Arrow`, `DoubleArrow`, `Vector`
- `Arc`, `ArcBetweenPoints`, `Sector`, `Annulus`
- `Angle`, `RightAngle`
- `Brace`, `BraceBetweenPoints`
- `Cross`

## Which Geometry To Reach For

- use circles, rectangles, and polygons for stable semantic objects
- use lines and arrows for relations, directions, and constructions
- use arcs and angles when the geometry of turning matters
- use braces when a span or grouping should become explicit

## Core Shapes

```python
Circle(radius=1)
Dot(point=RIGHT * 2, color=YELLOW)
Square(side_length=2)
Rectangle(width=4, height=2)
Polygon([-1, 0, 0], [1, 0, 0], [0, 1.5, 0])
```

## Lines And Arrows

```python
line = Line(LEFT, RIGHT)
arrow = Arrow(LEFT, RIGHT, buff=0)
vector = Vector(UP + RIGHT, color=BLUE)
```

Use `Vector` when the object should read as a vector rather than a generic arrow.

## Arcs And Regions

```python
arc = Arc(radius=2, start_angle=PI / 4, angle=PI / 2)
curved = ArcBetweenPoints(LEFT, RIGHT, angle=PI / 4)
sector = Sector(radius=2, angle=PI / 4, fill_opacity=0.5)
annulus = Annulus(inner_radius=1, outer_radius=2)
```

## Angles

```python
angle = Angle(line1, line2, radius=0.5)
right_angle = RightAngle(line1, line2, length=0.3)
```

## Braces

```python
brace = Brace(obj, direction=DOWN)
label = brace.get_tex("n")
```

## Reliable Geometry Strategy

1. choose the simplest shape that communicates the role
2. add labels only after the base geometry is readable
3. use guide marks like braces, angles, and arrows to expose relationships
4. move into graphing objects when measured coordinates matter

## Common Failure Modes

- using raw geometry when a graphing object would better communicate coordinates
- overdecorating a shape before its role is visually clear
- treating braces and angles as optional when they actually carry the explanatory meaning

## Best Companion Pages

- `graphing.md`
- `text_and_tex.md`
- `../catalog/3d_and_geometry.md`

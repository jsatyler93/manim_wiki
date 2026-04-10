---
title: Growing Animations
manim_module: manim.animation.growing
related: [_overview.md, creation.md, fading.md]
---

# Growing Animations

Animations where objects grow into view from a point or edge.

## GrowFromCenter

Object grows from a center point to full size.

```python
self.play(GrowFromCenter(circle))
self.play(GrowFromCenter(square))
self.play(GrowFromCenter(dot))
```

## GrowFromPoint

Object grows from a specific point in space.

```python
self.play(GrowFromPoint(circle, point=LEFT * 3))
self.play(GrowFromPoint(text, point=ORIGIN))
```

## GrowFromEdge

Object grows outward from one of its edges.

```python
self.play(GrowFromEdge(rectangle, edge=LEFT))
self.play(GrowFromEdge(bar, edge=DOWN))    # grows upward from bottom
```

**`edge`** takes direction constants: `UP`, `DOWN`, `LEFT`, `RIGHT`, `UL`, `UR`, `DL`, `DR`

**Common use**: bar chart bars growing up from the baseline:
```python
bars = VGroup(*[Rectangle(width=0.5, height=h) for h in heights])
self.play(LaggedStart(
    *[GrowFromEdge(bar, DOWN) for bar in bars],
    lag_ratio=0.1,
))
```

## GrowArrow

Grows an arrow from its tail to its tip.

```python
arrow = Arrow(LEFT, RIGHT, color=YELLOW)
self.play(GrowArrow(arrow))
```

## SpinInFromNothing

Object spins (rotates) in from nothing, growing to full size.

```python
self.play(SpinInFromNothing(star))
self.play(SpinInFromNothing(circle, angle=TAU))  # full rotation
```

## ShrinkToCenter

The reverse — object shrinks to a point and disappears.

```python
self.play(ShrinkToCenter(circle))
```

## Practical Patterns

### Reveal a chart with growing bars
```python
bar_chart = BarChart(
    values=[3, 5, 2, 7, 4],
    bar_names=["A", "B", "C", "D", "E"],
)
self.play(LaggedStart(
    *[GrowFromEdge(bar, DOWN) for bar in bar_chart.bars],
    lag_ratio=0.15,
    run_time=2,
))
```

### Grow then highlight
```python
self.play(GrowFromCenter(circle))
self.wait(0.5)
self.play(Indicate(circle))
```

### Coordinate system reveal
```python
axes = Axes(x_range=[-4, 4], y_range=[-3, 3])
self.play(GrowFromCenter(axes))
```

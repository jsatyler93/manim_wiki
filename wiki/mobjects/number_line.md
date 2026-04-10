---
title: NumberLine
manim_module: manim.mobject.number_line
related: [_overview.md, graphing.md, value_tracker.md, ../catalog/number_theory.md, ../catalog/probability_stats.md, ../catalog/calculus.md]
---

# NumberLine

`NumberLine` is the one-dimensional coordinate primitive in Manim Community.

Use it when one scalar axis should be the whole visual world.

## When To Use NumberLine

- tracking a scalar value
- interval or measure arguments
- one-dimensional motion
- probability or calculus scenes where a full `Axes` object would be overkill

## Basic Usage

```python
nl = NumberLine(
    x_range=[-3, 3, 1],
    length=8,
    include_numbers=True,
    include_tip=True,
)
```

## Coordinate Conversion

```python
nl.n2p(value)
nl.p2n(point)
```

## Labels And Ticks

```python
nl.add_numbers(x_values=[-2, 0, 2])
nl.add_labels({-1: MathTex("-1"), 0: MathTex("0"), 1: MathTex("1")})
```

## UnitInterval

```python
UnitInterval(include_numbers=True)
```

## Reliable Number-Line Strategy

1. use `NumberLine` when one dimension is enough
2. add only the tick labels that help the argument
3. use dots, braces, or highlighted segments to expose structure
4. switch to `Axes` only when a second measured dimension becomes important

## Practical Patterns

### Highlight an interval

```python
highlight = Line(nl.n2p(-2), nl.n2p(2), color=YELLOW, stroke_width=6)
brace = Brace(highlight, DOWN)
label = brace.get_tex("4")
```

### Dot tracking a value

```python
t = ValueTracker(0)
dot = always_redraw(lambda: Dot(nl.n2p(t.get_value()), color=RED))
self.add(nl, dot)
self.play(t.animate.set_value(7), run_time=3)
```

## Common Failure Modes

- using a full `Axes` object when the scene is really one-dimensional
- overcrowding the line with too many tick labels
- placing dots in raw screen coordinates instead of with `n2p`

## Best Companion Pages

- `graphing.md`
- `value_tracker.md`

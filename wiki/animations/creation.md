---
title: Creation Animations
manim_module: manim.animation.creation
3b1b_equivalent: manimlib.animation.creation (ShowCreation → Create)
related: [_overview.md, fading.md, transform.md]
---

# Creation Animations

Animations for drawing, writing, and revealing objects.

## Create (was ShowCreation in manimgl)

Draws a mobject by tracing its boundary/path progressively.

```python
self.play(Create(circle))      # draws circle stroke
self.play(Create(line))        # draws line
self.play(Create(square))      # traces square border
self.play(Create(polygon))
```

**Use for**: strokes, lines, curves, outlines. Not ideal for filled shapes (use `DrawBorderThenFill`).

## Write

Animates text/LaTeX as if being written. Works best with `Text` and `MathTex`.

```python
self.play(Write(Text("Hello World")))
self.play(Write(MathTex(r"e^{i\pi} + 1 = 0")))
self.play(Write(formula, run_time=3))
```

**Parameters**:
```python
Write(mobject, run_time=1, lag_ratio=0.01, rate_func=linear)
```

**3b1b pattern** — writing equations step by step:
```python
eq1 = MathTex(r"\int_0^\infty e^{-x} dx")
eq2 = MathTex(r"= 1")
self.play(Write(eq1))
self.wait()
self.play(Write(eq2.next_to(eq1, RIGHT)))
```

## DrawBorderThenFill

First draws the border, then fills in. Best for filled shapes like circles, squares.

```python
self.play(DrawBorderThenFill(circle))
self.play(DrawBorderThenFill(square))
```

**vs Create**: `Create` only draws the stroke. `DrawBorderThenFill` draws stroke then fills.

## Uncreate / Unwrite

Reverse of `Create` and `Write` — erases the object.

```python
self.play(Uncreate(circle))
self.play(Unwrite(text))
```

## ShowPassingFlash

Draws a brief flash of color along a path, then disappears.

```python
self.play(ShowPassingFlash(
    circle.copy().set_color(YELLOW),
    time_width=0.3,
    run_time=1,
))
```

**time_width**: fraction of the arc that's visible at once (0.1 = thin flash, 0.8 = most of it)

**Common use**: highlighting a path, showing signal propagation:
```python
# Flash along an arrow
arrow = Arrow(LEFT, RIGHT)
self.add(arrow)
self.play(ShowPassingFlash(
    arrow.copy().set_color(YELLOW),
    time_width=0.5,
    run_time=1.5,
))
```

## ShowCreationThenDestruction

Creates the mobject, then destroys it. One-shot effect.

```python
self.play(ShowCreationThenDestruction(circle))
```

## AddTextLetterByLetter

Types text one character at a time.

```python
self.play(AddTextLetterByLetter(Text("Hello")))
```

## Practical Patterns

### Revealing a formula progressively
```python
lhs = MathTex(r"f(x) = ")
rhs = MathTex(r"x^2 + 2x + 1")

self.play(Write(lhs))
self.wait(0.5)
self.play(Write(rhs.next_to(lhs, RIGHT)))
```

### Drawing a complex figure
```python
axes = Axes(x_range=[-3, 3], y_range=[-2, 2])
curve = axes.plot(lambda x: x**2, color=BLUE)

self.play(Create(axes))
self.play(Create(curve), run_time=2)
```

### Flash highlight on an equation
```python
eq = MathTex(r"E = mc^2")
self.add(eq)
# Highlight the whole equation
self.play(ShowPassingFlash(
    eq.copy().set_color(YELLOW),
    time_width=1.0,
    run_time=1.0,
))
```

---
title: Indication Animations
manim_module: manim.animation.indication
related: [_overview.md, creation.md]
---

# Indication Animations

Animations used to draw attention to existing objects without permanently changing them.

## Indicate

Briefly scales up and changes color, then returns to original state.

```python
self.play(Indicate(equation))
self.play(Indicate(circle, color=YELLOW, scale_factor=1.3))
```

**Parameters**:
- `color`: highlight color (default `YELLOW`)
- `scale_factor`: how much to scale up (default `1.2`)

## Flash

Emits short lines radiating from a point, like a star burst.

```python
self.play(Flash(dot.get_center()))
self.play(Flash(
    equation.get_right(),     # flash at a specific point
    color=YELLOW,
    line_length=0.4,
    num_lines=12,
    flash_radius=0.5,
    run_time=0.5,
))
```

**Parameters**:
- `point`: the center of the flash
- `color`: flash color
- `line_length`: length of each line
- `num_lines`: number of radiating lines
- `flash_radius`: radius around the center

## Circumscribe

Draws a shape (rectangle or circle) around an object, then fades it out.

```python
self.play(Circumscribe(equation))
self.play(Circumscribe(text, shape=Circle))
self.play(Circumscribe(
    group,
    shape=Rectangle,
    color=RED,
    buff=0.2,
    fade_out=True,
    run_time=2,
))
```

**Parameters**:
- `shape`: `Rectangle` (default) or `Circle`
- `color`: border color (default `YELLOW`)
- `buff`: padding around the object
- `fade_out`: whether the box fades out at the end (default `True`)
- `time_width`: for the passing flash variant

## ShowPassingFlash

A colored version of the mobject that passes along it and disappears. Good for highlighting paths/curves.

```python
self.play(ShowPassingFlash(
    curve.copy().set_color(YELLOW),
    time_width=0.5,
    run_time=1.5,
))
```

See also [[creation#ShowPassingFlash]].

## Wiggle

Object wiggles (shakes) in place.

```python
self.play(Wiggle(text))
self.play(Wiggle(
    equation,
    scale_value=1.3,
    rotation_angle=0.05 * TAU,
    n_wiggles=6,
    run_time=1,
))
```

## ApplyWave

A wave passes through the object (good for text).

```python
self.play(ApplyWave(text))
self.play(ApplyWave(text, direction=UP, amplitude=0.3, run_time=1))
```

## FocusOn

Creates concentric circles converging on a point. (May not exist in all community versions — use `Flash` instead.)

```python
self.play(FocusOn(dot.get_center()))
```

## Practical Patterns

### Highlight a key term in an equation
```python
eq = MathTex(r"E = ", r"m", r"c^2")
self.play(Write(eq))
self.play(Indicate(eq[1], color=YELLOW))  # highlight 'm'
```

### Box around important result
```python
result = MathTex(r"\boxed{x = \frac{-b \pm \sqrt{b^2-4ac}}{2a}}")
self.play(Write(result))
self.play(Circumscribe(result, color=GOLD, run_time=1.5))
```

### Flash at intersection point
```python
dot = Dot(axes.c2p(2, 3), color=YELLOW)
self.play(Create(dot))
self.play(Flash(dot.get_center(), color=YELLOW, line_length=0.3))
```

### Wiggle to indicate error/wrong answer
```python
wrong = MathTex(r"2 + 2 = 5")
self.play(Wiggle(wrong, color=RED))
```

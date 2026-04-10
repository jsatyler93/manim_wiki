---
title: 3b1b manimgl vs Manim Community — Differences
related: [_index.md, patterns/3b1b_extracted.md]
---

# manimgl vs Manim Community — Translation Guide

The `manim_3b1b/` source uses **manimgl** (3Blue1Brown's personal fork). This wiki targets **manim community edition**. This page is the translation layer.

---

## Import

| manimgl | manim community |
|---------|-----------------|
| `from manimlib import *` | `from manim import *` |
| `from manim_imports_ext import *` | `from manim import *` |

---

## Scene Base Classes

| manimgl | manim community | Notes |
|---------|-----------------|-------|
| `Scene` | `Scene` | Same name, slightly different internals |
| `InteractiveScene` | *(no equivalent)* | Interactive dev tool, no community equivalent |
| `PiCreatureScene` | *(no equivalent)* | 3b1b custom character |
| `TeacherStudentsScene` | *(no equivalent)* | 3b1b custom |

---

## Text & LaTeX

| manimgl | manim community | Notes |
|---------|-----------------|-------|
| `Tex(r"\frac{1}{2}")` | `MathTex(r"\frac{1}{2}")` | Use `MathTex` for math mode |
| `TexText("hello $x$")` | `Tex("hello $x$")` | Mixed text+math |
| `OldTex(...)` | *(deprecated)* | Legacy, avoid |
| `Text("hello")` | `Text("hello")` | Same |
| `t2c={"x": BLUE}` | `t2c={"x": BLUE}` | Same — text-to-color mapping |

**Critical**: In 3b1b source, `Tex()` is used for math. In community, `Tex()` is for mixed text, `MathTex()` is for pure math.

---

## Animation Names

| manimgl | manim community | Notes |
|---------|-----------------|-------|
| `ShowCreation` | `Create` | Renamed |
| `ShowCreation` | `DrawBorderThenFill` | For filled shapes |
| `FadeInFrom(obj, dir)` | `FadeIn(obj, shift=dir)` | Direction as kwarg |
| `FadeOutAndShift(obj, dir)` | `FadeOut(obj, shift=dir)` | Direction as kwarg |
| `ApplyMethod(obj.set_color, RED)` | `obj.animate.set_color(RED)` | `.animate` syntax preferred |
| `ShowPassingFlash` | `ShowPassingFlash` | Same |
| `Write` | `Write` | Same |
| `Transform` | `Transform` | Same |
| `ReplacementTransform` | `ReplacementTransform` | Same |
| `MoveToTarget` | `MoveToTarget` | Same |
| `LaggedStart` | `LaggedStart` | Same |
| `AnimationGroup` | `AnimationGroup` | Same |
| `Succession` | `Succession` | Same |
| `Rotate` | `Rotate` | Same |
| `GrowFromCenter` | `GrowFromCenter` | Same |
| `Indicate` | `Indicate` | Same |
| `Flash` | `Flash` | Same |
| `Circumscribe` | `Circumscribe` | Same |
| `FocusOn` | *(removed)* | Use `Flash` or `Indicate` |

---

## Camera & Frame

| manimgl | manim community | Notes |
|---------|-----------------|-------|
| `self.frame` | `self.camera.frame` | Access the camera frame |
| `frame = self.frame` | `frame = self.camera.frame` | Common pattern |
| `frame.set_width(n)` | `self.camera.frame.set_width(n)` | Zoom out |
| `frame.move_to(point)` | `self.camera.frame.move_to(point)` | Pan camera |
| `frame.set_euler_angles(...)` | `self.camera.set_euler_angles(...)` | 3D rotation |

In community edition, use `MovingCameraScene` to get an animatable `self.camera.frame`.

```python
# Community edition camera movement
class MyScene(MovingCameraScene):
    def construct(self):
        self.play(self.camera.frame.animate.move_to(RIGHT * 3))
        self.play(self.camera.frame.animate.set_width(20))
```

---

## Mobject API

| manimgl | manim community | Notes |
|---------|-----------------|-------|
| `obj.set_stroke(color, width)` | `obj.set_stroke(color=color, width=width)` | Kwargs preferred |
| `obj.set_fill(color, opacity)` | `obj.set_fill(color=color, opacity=opacity)` | Kwargs preferred |
| `obj.f_always.move_to(fn)` | `obj.add_updater(lambda m: m.move_to(fn()))` | No `f_always` in community |
| `VGroup` | `VGroup` | Same |
| `Group` | `Group` | Same |
| `NumberPlane` | `NumberPlane` | Same |
| `ComplexPlane` | `ComplexPlane` | Same |
| `ParametricCurve` | `ParametricFunction` | Renamed |
| `get_graph(fn)` | `axes.plot(fn)` | Method on Axes object |

---

## CONFIG Dict (Legacy 3b1b Pattern)

manimgl used `CONFIG = {...}` class dicts. Community edition uses `__init__` parameters or class attributes directly.

```python
# manimgl (old pattern)
class MyScene(Scene):
    CONFIG = {
        "color": BLUE,
        "radius": 1,
    }

# manim community (current)
class MyScene(Scene):
    def construct(self):
        circle = Circle(radius=1, color=BLUE)
```

---

## Running Scenes

| manimgl | manim community |
|---------|-----------------|
| `manimgl file.py SceneName` | `manim -pql file.py SceneName` |
| `-se <line>` interactive mode | *(no equivalent)* |
| `-p` preview | `-p` preview (same) |
| `checkpoint_paste()` | *(no equivalent)* |

---

## Key Gotchas

1. **`Tex` vs `MathTex`**: Most 3b1b code uses `Tex()` for math — translate to `MathTex()` in community
2. **`ShowCreation` → `Create`**: Very common rename, easy to miss
3. **`f_always`**: Not in community — use `add_updater(lambda m: ...)` instead
4. **`InteractiveScene`**: No equivalent — just use `Scene` in community
5. **`self.frame`**: Becomes `self.camera.frame` in `MovingCameraScene`
6. **`ApplyMethod`**: Deprecated pattern — use `.animate.method()` instead

---
title: Scene Structure
related: [_overview.md, ../scenes/scene.md, equations.md, grouping.md]
---

# Scene Structure

How to structure a Manim Community Edition scene effectively.

## The Standard Template

```python
from manim import *
import numpy as np


# ── Module-level helper functions ──────────────────────────────────────────

def get_styled_axes(x_range, y_range):
    """Helper functions keep construct() readable."""
    return Axes(
        x_range=x_range,
        y_range=y_range,
        axis_config={"color": WHITE, "include_tip": True},
    )


def highlight_box(mob, color=YELLOW):
    return SurroundingRectangle(mob, color=color, buff=0.1)


# ── Scene class ─────────────────────────────────────────────────────────────

class MyExplanation(Scene):
    def construct(self):
        self.introduce_title()
        self.show_setup()
        self.demonstrate_key_idea()
        self.conclude()

    def introduce_title(self):
        title = Text("My Topic", font_size=60)
        subtitle = Text("A visual explanation", font_size=36, color=GREY_A)
        subtitle.next_to(title, DOWN, buff=0.3)

        self.play(Write(title), run_time=1.5)
        self.play(FadeIn(subtitle, shift=UP * 0.3))
        self.wait(1.5)
        self.play(
            title.animate.scale(0.6).to_edge(UP),
            FadeOut(subtitle),
        )

    def show_setup(self):
        axes = get_styled_axes([-3, 3], [-2, 4])
        axes.move_to(ORIGIN)
        self.play(Create(axes))
        self.axes = axes  # save for later methods

    def demonstrate_key_idea(self):
        curve = self.axes.plot(lambda x: x**2, color=BLUE)
        label = MathTex(r"f(x) = x^2", color=BLUE)
        label.next_to(curve, UR, buff=0.2)

        self.play(Create(curve), run_time=2)
        self.play(Write(label))
        self.wait(1)

        # Highlight key point
        dot = Dot(self.axes.c2p(1, 1), color=YELLOW)
        self.play(FadeIn(dot, scale=0.5))
        self.play(Indicate(dot, scale_factor=2))

    def conclude(self):
        self.play(*[FadeOut(m) for m in self.mobjects])
        final = Text("Key Insight", font_size=48)
        self.play(Write(final))
        self.wait(2)
```

## Key Principles from 3b1b Source

### 1. Helper Functions at Module Level

```python
# Good: readable, reusable
def get_bit_grid(n_rows, n_cols, ...):
    ...

def get_one_rects(block, buff=SMALL_BUFF):
    ...
```

### 2. Scene Methods per "Beat"

```python
class MyScene(Scene):
    def construct(self):
        self.setup_scene()       # add background, title
        self.part_one()          # first concept
        self.transition()        # wipe/fade
        self.part_two()          # second concept
```

### 3. Pacing with self.wait()

```python
self.play(Write(equation))
self.wait()           # let viewer read (1 second)
self.play(Indicate(equation[1]))
self.wait(0.5)        # short pause
self.play(Transform(equation, result))
self.wait(2)          # let the result sink in
```

### 4. Background Setup (3b1b style)

```python
def construct(self):
    # Dark background with subtle grid
    bg = FullScreenRectangle()
    bg.set_fill(GREY_E, 1)
    bg.set_stroke(width=0)
    self.add(bg)

    # Everything else on top
    ...
```

Or just set background color:
```python
self.camera.background_color = "#1C1C1C"
```

### 5. Scene Transitions

```python
# Fade everything out between major sections
self.play(*[FadeOut(m, run_time=0.5) for m in self.mobjects if m != background])

# Or shift everything off screen
self.play(*[mob.animate.shift(LEFT * 15) for mob in content_group])
```

### 6. Saving references to reuse

```python
def setup_scene(self):
    self.axes = Axes(...)
    self.plane = NumberPlane(...)

def later_method(self):
    curve = self.axes.plot(...)  # reuse self.axes
```

## Common Scene Shapes

### Title card → content
```python
title = Text("Topic").scale(1.5)
self.play(Write(title))
self.wait(1)
self.play(title.animate.scale(0.5).to_edge(UP))
# Now add content below the small title
```

### Split screen (two topics)
```python
left = VGroup(...)
right = VGroup(...)
left.move_to(LEFT * 3)
right.move_to(RIGHT * 3)
divider = Line(UP * 4, DOWN * 4, color=GREY)
self.play(Create(divider), FadeIn(left), FadeIn(right))
```

### Equation derivation flow
```python
steps = [
    MathTex(r"a^2 + b^2 = c^2"),
    MathTex(r"c = \sqrt{a^2 + b^2}"),
    MathTex(r"c = \sqrt{9 + 16} = 5"),
]
VGroup(*steps).arrange(DOWN, buff=0.5)
for step in steps:
    self.play(Write(step))
    self.wait(0.8)
```

### Sample Then Reorganize

A recurring 3b1b pattern for combinatorics and puzzles:

```python
# 1. show a large source pool
number_grid = VGroup(Integer(n) for n in range(1, 101)).arrange_in_grid(10, 10)
self.play(FadeIn(number_grid, lag_ratio=0.01))

# 2. highlight or sample a subset
sample = VGroup(*random.sample(list(number_grid), 10))
self.play(sample.animate.set_fill(TEAL))

# 3. reorganize for reasoning
sample.target = sample.generate_target()
sample.target.arrange_in_grid(2, 5)
self.play(MoveToTarget(sample))
```

Use this when the audience first needs provenance, then needs a cleaner reasoning layout.

## Durable Cross-Topic Scene Shapes

### Raw Object -> Measured View -> Abstract Rule

A very common 3b1b structure is:

1. show the concrete object or process
2. attach measurements or auxiliary geometry
3. only then introduce the abstract formula or transformed representation

This appears in:
- pendulum and epidemic scenes
- Fourier wrapping scenes
- sphere/cylinder projection scenes
- neural-network and embedding explanations

### Local Slice Before Full System

When the full object is too large, explain one row, one token, one neuron, one parameter, or one small neighborhood first.

This is especially important for:
- `../catalog/data_and_ml.md`
- `../catalog/fractals_and_shaders.md`
- `../catalog/linear_algebra.md`

### Side-By-Side Linked Views

If a process has two mathematically equivalent views, put them on screen together and synchronize them instead of showing them sequentially.

Examples:
- physical process plus graph
- waveform plus phasor
- vector plus coordinate column
- sphere plus projection plane

---
title: Patterns Extracted from manim_3b1b Source
related: [_overview.md, ../_differences.md, scene_structure.md]
source: ../manim_3b1b/
---

# Patterns Extracted from manim_3b1b

These patterns are directly observed in the `manim_3b1b/` source code. All examples have been translated to **Manim Community Edition** syntax.

---

## 1. Module-Level Helper Functions

From `manim_3b1b/_2020/hamming.py`:

```python
# 3b1b defines standalone helper functions, not methods
def get_background(color=GREY_E):
    bg = FullScreenRectangle()
    bg.set_fill(color, 1)
    bg.set_stroke(width=0)
    return bg

def get_bit_grid(n_rows, n_cols, bits=None, buff=MED_SMALL_BUFF, height=4):
    ...
    return bit_mobs
```

**Community translation — same pattern works**:
```python
from manim import *

def get_background(color=GREY_E):
    bg = FullScreenRectangle()
    bg.set_fill(color, 1)
    bg.set_stroke(width=0)
    return bg

class MyScene(Scene):
    def construct(self):
        self.add(get_background())
```

---

## 2. f_always Pattern (Counter/Live Display)

From `manim_3b1b/_2020/hamming.py`:
```python
# 3b1b:
f_always(counter.set_value, lambda: len(one_rects))
```

**Community translation**:
```python
counter.add_updater(lambda m: m.set_value(len(one_rects)))
# or more explicitly:
counter.add_updater(lambda m: m.set_value(get_count()))
```

---

## 3. SurroundingRectangle for Highlights

From `manim_3b1b/_2020/hamming.py`:
```python
def get_one_rects(block, buff=SMALL_BUFF):
    rects = VGroup()
    for bit in get_ones(block):
        rect = SurroundingRectangle(bit, buff=buff)
        rect.set_stroke(YELLOW, 3)
        rect.set_fill(YELLOW, 0.2)
        rects.add(rect)
    return rects
```

**Community — identical (SurroundingRectangle is the same)**:
```python
def get_highlight_boxes(items, color=YELLOW, buff=SMALL_BUFF):
    return VGroup(*[
        SurroundingRectangle(item, color=color, buff=buff)
                .set_fill(color, opacity=0.2)
        for item in items
    ])
```

---

## 4. arrange_in_grid Pattern

From `manim_3b1b/_2020/hamming.py`:
```python
bit_mobs.arrange_in_grid(n_rows, n_cols, buff=buff)
```

**Community — same API**:
```python
items = VGroup(*[Square(side_length=0.4) for _ in range(16)])
items.arrange_in_grid(4, 4, buff=0.1)
```

---

## 5. Integer / DecimalNumber Display

From `manim_3b1b/_2020/hamming.py`:
```python
counter = Integer()
counter.match_color(one_rects[0])
counter.match_height(label[1])
counter.next_to(label[1], RIGHT, buff=buff, aligned_edge=DOWN)
```

**Community — same classes**:
```python
from manim import Integer, DecimalNumber

counter = Integer(0, color=YELLOW)
counter.scale(1.5)
self.add(counter)

tracker = ValueTracker(0)
counter.add_updater(lambda m: m.set_value(int(tracker.get_value())))
self.play(tracker.animate.set_value(42), run_time=3)
```

---

## 6. Vector Scene Pattern

From `manim_3b1b/once_useful_constructs/vector_space_scene.py`:

```python
# 3b1b adds a faded NumberPlane as background
def lock_in_faded_grid(self, dimness=0.7, axes_dimness=0.5):
    plane = self.add_plane()
    axes = plane.get_axes()
    plane.fade(dimness)
    axes.set_color(WHITE)
    axes.fade(axes_dimness)
```

**Community — reimplement**:
```python
def setup_faded_grid(self):
    plane = NumberPlane(
        background_line_style={
            "stroke_color": BLUE_D,
            "stroke_width": 1.5,
            "stroke_opacity": 0.4,
        }
    )
    self.add(plane)
    return plane
```

---

## 7. Vector/Arrow Patterns

From `manim_3b1b/once_useful_constructs/vector_space_scene.py`:

```python
# 3b1b:
vector = Vector(numerical_vector, color=YELLOW)
self.play(GrowArrow(vector))
```

**Community — same**:
```python
v = Vector([2, 1], color=YELLOW)
self.play(GrowArrow(v))
```

**Basis vectors** (i-hat, j-hat):
```python
i_hat = Vector([1, 0], color=GREEN)
j_hat = Vector([0, 1], color=RED)
self.play(GrowArrow(i_hat), GrowArrow(j_hat))
```

---

## 8. Custom SVGMobject Subclasses

From `manim_3b1b/custom/drawings.py`:
```python
class Car(SVGMobject):
    file_name = "Car"
    height = 1
    color = GREY_B
```

**Community — same pattern**:
```python
class MyIcon(SVGMobject):
    def __init__(self, **kwargs):
        super().__init__("path/to/icon.svg", **kwargs)
        self.set_height(1)
        self.set_color(WHITE)
```

---

## 9. Sound Wave / Oscillation Pattern

From `manim_3b1b/_2020/hamming.py`:
```python
def get_sound_wave():
    sound = VGroup(*[
        Line(DOWN, UP).set_height(
            (0.3 + 0.8 * random.random()) * abs(np.sin(x))
        )
        for x in np.linspace(0, 3 * PI, 100)
    ])
    sound.arrange(RIGHT, buff=0.05)
    return sound
```

**Community — same pattern**:
```python
import random
def get_waveform(amplitude=1.0, n_lines=100):
    wave = VGroup(*[
        Line(
            DOWN * (0.3 + 0.8 * random.random()) * abs(np.sin(x)),
            UP * (0.3 + 0.8 * random.random()) * abs(np.sin(x)),
            stroke_width=1.5,
        )
        for x in np.linspace(0, 3 * PI, n_lines)
    ])
    wave.arrange(RIGHT, buff=0.02)
    return wave
```

---

## 10. match_height / match_width Pattern

From `manim_3b1b/_2020/hamming.py`:
```python
counter.match_height(label[1])
counter.next_to(label[1], RIGHT, buff=buff, aligned_edge=DOWN)
```

**Community — same methods**:
```python
label = Text("Count:")
counter = Integer(42)
counter.match_height(label)
counter.next_to(label, RIGHT, buff=0.2, aligned_edge=DOWN)
group = VGroup(label, counter)
```

---

## 11. FullScreenRectangle Background

Very common 3b1b pattern — dark grey background:

```python
bg = FullScreenRectangle(fill_color=GREY_E, fill_opacity=1, stroke_width=0)
self.add(bg)
# All other objects layered on top
```

---

## 12. VGroup Indexing to Get Parts

From various 3b1b sources:
```python
# Access submobjects by index
self[0]     # first submobject
self[1][0]  # first submobject of second submobject
```

**Community — same**:
```python
eq = MathTex(r"E = mc^2")
# eq[0] is the single text part
# eq[0][0] is first character...

# Better: split explicitly
eq = MathTex(r"E", r"=", r"m", r"c^2")
eq[0].set_color(YELLOW)    # E
eq[2].set_color(RED)       # m
eq[3].set_color(BLUE)      # c^2
```

---

## 13. State Tracker Drives A Whole Simulation

Seen clearly in `colliding_blocks_v2/blocks.py`.

Pattern:
- one mathematical state object stores the authoritative variables
- visible mobjects bind themselves to that state
- sounds, counters, traces, and labels all derive from the same state

Why it matters:
- the scene stops being "many objects each simulating themselves"
- instead it becomes "one model, many synchronized views"

Community translation idea:
```python
class ModelState(ValueTracker):
    def __init__(self):
        super().__init__(0)
        self.x = 0
        self.v = 1

    def step(self, dt):
        self.x += self.v * dt

state = ModelState()
dot = Dot()
dot.add_updater(lambda m: m.move_to(RIGHT * state.x))
```

---

## 14. One Process, Several Linked Representations

Repeated throughout `pendulum.py`, `sir.py`, `matrix_exp.py`, and the Fourier files.

Canonical 3b1b move:
- show the object itself
- show a graph of one variable over time
- show a phase-space or transformed-space view
- drive them all from the same trackers

This is one of the strongest reusable ideas in the repo. If a concept has dynamics, 3b1b often shows:
- object space
- symbolic space
- graph space
- transformed space

all at once.

---

## 15. Explain A Transformation By Transporting A Point

Seen in Fourier wrapping, stereographic projection, and linear transformations.

Pattern:
- attach a moving point or little neighborhood to an input object
- transport it through the mapping
- leave a trail, shadow, or output indicator behind

This is often more understandable than showing the full formula first.

---

## 16. Compute In A Convenient Space, Then Lift Back

Seen in:
- `_2018/fourier.py`
- `_2026/hairy_ball/spheres.py`
- `_2025/cosmic_distance/`

Pattern:
- project a hard geometry problem into a simpler space
- do the computation there
- map the result back to the original object

Examples:
- time graph wrapped onto a circle
- spherical vector field built from a planar one via stereographic projection
- 3D geometry explained through 2D cross-sections and shadows

---

## 17. Parameter Nudging Beats Full Formula Dumps

Seen in `adding_waves.py`, `attention.py`, `embedding.py`, and `sphere_area.py`.

Pattern:
- expose one parameter at a time
- animate a small change
- let the viewer see local causality before introducing the whole equation

Typical parameters:
- amplitude, frequency, phase
- camera angle
- matrix entry
- infection radius or transmission probability
- geometric angle or cut location

---

## 18. Large Data Or Huge State Spaces Need Aggregation Layers

Seen in:
- `nn/part1.py`
- `transformers/attention.py`
- `wordle/simulations.py`
- `grover/state_vectors.py`

Pattern:
- do not show every primitive equally
- collapse detail into bars, heatmaps, grouped labels, or sampled subsets
- zoom into one representative slice when local detail matters

This is a core vault principle for Manim scenes that would otherwise become unreadable.

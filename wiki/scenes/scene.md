---
title: Scene — Base Class
manim_module: manim.scene.scene
3b1b_equivalent: manimlib.scene.scene.Scene / InteractiveScene
related: [_overview.md, moving_camera_scene.md, ../patterns/scene_structure.md]
---

# Scene

The base class for all Manim animations.

## Structure

```python
from manim import *

class MyScene(Scene):
    def construct(self):
        # All animation code goes here
        pass
```

## Core Methods

### Adding Objects

```python
self.add(mob)              # add instantly (no animation)
self.add(*mobs)            # add multiple
self.remove(mob)           # remove instantly
self.clear()               # remove everything
```

### Playing Animations

```python
self.play(animation)                    # single animation
self.play(anim1, anim2)                 # parallel
self.play(anim, run_time=2)             # control duration
self.play(anim, rate_func=smooth)       # easing
self.play(anim, lag_ratio=0.1)          # for group animations
```

### Waiting

```python
self.wait()               # 1 second
self.wait(2.5)            # 2.5 seconds
self.wait_until("key condition")   # advanced
```

### Camera

```python
# In Scene (static camera):
self.camera.background_color = BLACK
self.camera.frame_width     # 14.22 by default
self.camera.frame_height    # 8.0 by default

# For moving camera, use MovingCameraScene
```

## Scene Configuration

```python
class MyScene(Scene):
    def construct(self):
        self.camera.background_color = DARK_BLUE
        # ...
```

Or via CLI: `manim -pql scene.py MyScene --background_color #001122`

## self.mobjects

A list of all objects currently in the scene:

```python
self.mobjects                    # all current objects
self.play(*[FadeOut(m) for m in self.mobjects])  # fade out everything
```

## Sections (for video chapters)

```python
self.next_section("Introduction")
# ... animations for this section ...
self.next_section("Main Content")
# ... animations ...
```

## Saving State

```python
# Take a snapshot for later reference
self.save_state()   # saves current mobject states

# Not available in base Scene — use checkpoints with:
mob.save_state()
self.play(mob.animate.shift(RIGHT))
self.play(Restore(mob))   # return to saved state
```

## The Typical Scene Pattern

```python
class ExplainSomething(Scene):
    def construct(self):
        # 1. Title / intro
        title = Text("Important Concept").to_edge(UP)
        self.play(Write(title))
        self.wait(0.5)

        # 2. Setup objects
        diagram = self.build_diagram()
        self.play(FadeIn(diagram))
        self.wait(1)

        # 3. Animate key insight
        self.play(Indicate(diagram.key_part, color=YELLOW))
        self.wait(2)

        # 4. Cleanup / transition
        self.play(*[FadeOut(m) for m in self.mobjects])

    def build_diagram(self):
        circle = Circle(color=BLUE)
        label = MathTex("A").next_to(circle, RIGHT)
        return VGroup(circle, label)
```

## Useful Scene Utilities

```python
# Surround a group with a rectangle
box = SurroundingRectangle(mob, color=YELLOW, buff=0.1)

# Create a background rectangle behind text
bg = BackgroundRectangle(text, color=BLACK, fill_opacity=0.8)

# Underline
underline = Underline(text, color=YELLOW)
```

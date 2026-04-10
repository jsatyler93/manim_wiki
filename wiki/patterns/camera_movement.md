---
title: Camera Movement Patterns
related: [_overview.md, ../scenes/moving_camera_scene.md, ../scenes/three_d_scene.md]
---

# Camera Movement Patterns

## Basic Camera Pan & Zoom

Always use `MovingCameraScene` when camera needs to move.

```python
class PanAndZoom(MovingCameraScene):
    def construct(self):
        # Setup
        plane = NumberPlane()
        self.add(plane)

        # Zoom into a detail
        detail_point = RIGHT * 3 + UP * 2
        self.play(
            self.camera.frame.animate
                .move_to(detail_point)
                .set_width(4),   # zoom in: smaller width = more zoom
            run_time=2,
        )
        self.wait(1)

        # Zoom back out to default
        self.play(
            self.camera.frame.animate
                .move_to(ORIGIN)
                .set_width(config.frame_width),  # restore default width
            run_time=2,
        )
```

## Camera Frame Defaults

```python
config.frame_width   # ≈ 14.22
config.frame_height  # ≈ 8.0

# Or:
FRAME_WIDTH  = 14.222222
FRAME_HEIGHT = 8.0
```

## Save and Restore Camera State

```python
class ZoomInOnDetail(MovingCameraScene):
    def construct(self):
        diagram = self.build_diagram()
        self.add(diagram)

        # Save current state
        self.camera.frame.save_state()

        # Zoom into a part
        key_part = diagram[2]
        self.play(
            self.camera.frame.animate
                .move_to(key_part)
                .set_height(key_part.height * 2),
            run_time=1.5,
        )
        self.wait(2)

        # Restore
        self.play(Restore(self.camera.frame), run_time=1.5)
```

## Camera Following an Object

```python
class CameraFollow(MovingCameraScene):
    def construct(self):
        path = ParametricFunction(
            lambda t: np.array([t, np.sin(t), 0]),
            t_range=[0, TAU * 2],
        )
        dot = Dot(color=YELLOW)
        self.add(path, dot)

        # Camera follows the dot
        self.camera.frame.add_updater(
            lambda m: m.move_to(dot.get_center())
        )

        self.play(
            MoveAlongPath(dot, path),
            run_time=6,
            rate_func=linear,
        )

        self.camera.frame.clear_updaters()
```

## 3b1b Frame Pattern (Translated)

3b1b uses `self.frame` directly (manimgl). Community translation:

```python
# 3b1b original:
frame = self.frame
self.play(frame.animate.scale(0.5))

# Community equivalent:
class MyScene(MovingCameraScene):
    def construct(self):
        frame = self.camera.frame
        self.play(frame.animate.scale(0.5))
```

## Smooth Zoom Sequence

```python
class SmoothZoomReveal(MovingCameraScene):
    def construct(self):
        # Start zoomed out (large frame = zoomed out)
        self.camera.frame.set_width(config.frame_width * 3)

        # Content at normal scale
        content = VGroup(
            Circle(radius=1, color=BLUE),
            Text("Center").scale(0.5),
        )
        self.add(content)

        # Zoom in to reveal
        self.play(
            self.camera.frame.animate.set_width(config.frame_width),
            run_time=3,
            rate_func=smooth,
        )
```

## Pan Across a Wide Scene

```python
class PanAcross(MovingCameraScene):
    def construct(self):
        # Build a wide timeline
        events = VGroup()
        for i in range(10):
            e = VGroup(
                Circle(radius=0.3, color=BLUE),
                Text(f"Event {i}", font_size=20).shift(DOWN * 0.8),
            ).shift(RIGHT * i * 2)
            events.add(e)

        self.add(events)

        # Start at left, pan to right
        self.camera.frame.move_to(events[0])
        self.play(
            self.camera.frame.animate.move_to(events[-1]),
            run_time=6,
            rate_func=linear,
        )
```

## Focus On Each Step

```python
def focus_on(self, mob, run_time=1, scale=1.5):
    self.play(
        self.camera.frame.animate
            .move_to(mob.get_center())
            .set_width(mob.get_width() * scale),
        run_time=run_time,
    )
```

---
title: MovingCameraScene
manim_module: manim.scene.moving_camera_scene
3b1b_equivalent: manimlib - self.frame (direct access)
related: [_overview.md, scene.md, ../camera/moving_camera.md, ../patterns/camera_movement.md, ../patterns/scene_structure.md]
---

# MovingCameraScene

Use this when you need to animate the camera frame itself: zooming, panning, reframing, or following a target.

## Mental Model

`self.camera.frame` is the visible window. In a moving-camera scene, you usually animate the frame rather than moving the world.

```python
class MyScene(MovingCameraScene):
    def construct(self):
        circle = Circle()
        self.play(Create(circle))
        self.play(self.camera.frame.animate.scale(0.5))
```

## Core Operations

### Zoom

```python
self.play(self.camera.frame.animate.scale(0.5))
```

### Pan

```python
self.play(self.camera.frame.animate.move_to(RIGHT * 3))
```

### Reframe On A Target

```python
self.play(
    self.camera.frame.animate
    .move_to(target)
    .set_width(target.width * 1.5)
)
```

### Save And Restore

```python
self.camera.frame.save_state()
self.play(self.camera.frame.animate.scale(0.3).move_to(detail))
self.play(Restore(self.camera.frame))
```

## Following An Object

```python
dot = Dot(ORIGIN)
self.camera.frame.add_updater(lambda m: m.move_to(dot.get_center()))
self.play(dot.animate.move_to(RIGHT * 5), run_time=3)
self.camera.frame.clear_updaters()
```

## Reliable Scene Strategy

1. establish the global layout first
2. move the frame only when local detail genuinely matters
3. use save/restore when the close-up is temporary
4. prefer a simple highlight over camera motion when possible

## Common Failure Modes

- zooming before the viewer understands the overall layout
- overusing frame motion when a local highlight would be clearer
- choosing a tight frame that removes too much context

## Best Companion Pages

- `../camera/moving_camera.md`
- `../patterns/camera_movement.md`

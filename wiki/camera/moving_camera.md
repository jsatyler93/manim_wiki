---
title: Moving Camera
manim_module: manim.camera.moving_camera
related: [_overview.md, three_d_camera.md, ../scenes/moving_camera_scene.md, ../patterns/scene_structure.md]
---

# Moving Camera

Use this page for frame-motion patterns where the visible region itself is animated.

This is the camera-side concept page; the scene-side companion is `../scenes/moving_camera_scene.md`.

## Mental Model

The visible region is represented by a frame mobject.

In moving-camera scenes, you usually animate the frame, not the world.

```python
frame = self.camera.frame
self.play(frame.animate.scale(0.5))
self.play(frame.animate.move_to(RIGHT * 3))
```

## Core Operations

### Zoom

```python
self.play(self.camera.frame.animate.scale(0.6))
```

### Recenter On A Target

```python
self.play(self.camera.frame.animate.move_to(target))
```

### Fit Width To An Object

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
self.play(self.camera.frame.animate.scale(0.4).move_to(detail))
self.play(Restore(self.camera.frame))
```

## Reliable Camera Strategy

1. establish a stable full-scene view first
2. zoom only when the detail view is genuinely easier to read
3. keep the frame motion motivated by structure, not by decoration
4. use save/restore for temporary focus excursions

## Best Uses

- zooming into a local derivation step
- following a moving detail in a large diagram
- scanning across a wide scene without moving all content
- temporarily isolating one substructure inside a dense construction

## Common Failure Modes

- moving the frame before the viewer knows the global layout
- zooming too tightly and losing the surrounding context
- using frame motion where a simpler object highlight would be enough

## Relationship To Scene Pages

Use `../scenes/moving_camera_scene.md` for scene-level examples and orchestration.
Use this page for the frame-motion concepts themselves.

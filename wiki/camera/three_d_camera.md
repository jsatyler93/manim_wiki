---
title: Three D Camera
manim_module: manim.camera.three_d_camera
related: [_overview.md, ../scenes/three_d_scene.md, moving_camera.md, ../mobjects/three_d.md, ../patterns/coordinate_systems.md, ../catalog/3d_and_geometry.md, ../catalog/topology.md]
---

# Three D Camera

Use this page for orientation, orbital motion, and 3D viewpoint control.

This is the camera-side counterpart to `../scenes/three_d_scene.md`. The official reference names the underlying class `ThreeDCamera`, but in practice you usually manipulate it through `ThreeDScene`.

## Orientation Parameters

```python
self.set_camera_orientation(
    phi=70 * DEGREES,
    theta=-45 * DEGREES,
    gamma=0,
    zoom=1.0,
)
```

- `phi`: how far above or below the object you are
- `theta`: which horizontal side you view from
- `gamma`: roll
- `zoom`: view scale

## Camera Motion Patterns

### Set A Stable Starting View

```python
self.set_camera_orientation(phi=75 * DEGREES, theta=-45 * DEGREES)
```

### Move To A New View

```python
self.move_camera(phi=55 * DEGREES, theta=25 * DEGREES, run_time=2)
```

### Ambient Rotation

```python
self.begin_ambient_camera_rotation(rate=0.2)
self.wait(4)
self.stop_ambient_camera_rotation()
```

Use ambient rotation when it reveals hidden geometry. Do not use it by default.

## Reliable Camera Strategy

1. pick a stable initial view
2. add axes or a reference object
3. confirm the geometry is readable before any motion
4. move the camera only to reveal a new relation

## Common Readability Setups

- isometric-style exposition:
  - `phi=70 * DEGREES`
  - `theta=-45 * DEGREES`
- flatter geometric argument:
  - smaller `phi` to emphasize projection or cross-section
- object-centered orbit:
  - stable object, moving camera

## Common Failure Modes

- moving the camera before the viewer has a stable frame of reference
- using ambient rotation when a single deliberate `move_camera` would communicate better
- choosing dramatic angles that hide the critical intersection, tangent, or alignment

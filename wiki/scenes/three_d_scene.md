---
title: ThreeDScene
manim_module: manim.scene.three_d_scene
related: [_overview.md, ../mobjects/three_d.md, ../camera/three_d_camera.md, moving_camera_scene.md, ../patterns/scene_structure.md, ../catalog/3d_and_geometry.md, ../catalog/topology.md]
---

# ThreeDScene

Use for rendering 3D objects, surfaces, and camera orbiting.

`ThreeDScene` is the main scene family for official Manim Community 3D work. In practice it is the orchestration layer that combines:

- 3D mobjects
- camera orientation and motion
- lighting and shading
- 2D overlays or explanatory companions

## Basic Setup

```python
class My3DScene(ThreeDScene):
    def construct(self):
        self.set_camera_orientation(phi=75 * DEGREES, theta=-45 * DEGREES)
        axes = ThreeDAxes()
        self.play(Create(axes))
```

## Camera Orientation

```python
self.set_camera_orientation(
    phi=75 * DEGREES,
    theta=-45 * DEGREES,
    gamma=0,
    zoom=1.0,
)
```

For most reliable educational scenes, start with a stable isometric-ish view, then move only when the geometry demands it.

## Animating Camera

```python
self.move_camera(phi=60 * DEGREES, theta=45 * DEGREES, run_time=2)
```

## Ambient Camera Rotation

```python
self.begin_ambient_camera_rotation(rate=0.2)
self.wait(5)
self.stop_ambient_camera_rotation()
```

## Lighting

```python
self.renderer.camera.light_source.move_to(3 * IN)
```

## Reliable Scene Recipe

1. set the camera orientation first
2. add a reference frame such as `ThreeDAxes`
3. add the main surface or solids
4. add guide lines, labels, or sample vectors
5. only then animate camera changes

## When To Use ThreeDScene

- use it when depth or surface orientation is part of the explanation
- stay in 2D when projection, cross-section, or transformed coordinates would tell the story more clearly

## Durable 3D Scene Patterns

- object plus 2D companion diagram
- surface plus sampled tangent or normal vectors
- stable initial pose before orbital reveal
- cross-section or projection insert when raw 3D becomes hard to parse

## Practical Patterns

### Rotating surface reveal

```python
class RotatingSurface(ThreeDScene):
    def construct(self):
        axes = ThreeDAxes()
        self.set_camera_orientation(phi=75 * DEGREES, theta=-45 * DEGREES)

        surface = Surface(
            lambda u, v: axes.c2p(u, v, np.sin(u) * np.cos(v)),
            u_range=[-PI, PI],
            v_range=[-PI, PI],
            checkerboard_colors=[BLUE_D, TEAL_E],
        )

        self.play(Create(axes), run_time=1)
        self.play(Create(surface), run_time=3)
        self.begin_ambient_camera_rotation(rate=0.3)
        self.wait(6)
```

### 3D vector visualization

```python
class VectorField3D(ThreeDScene):
    def construct(self):
        axes = ThreeDAxes(x_range=[-3, 3], y_range=[-3, 3], z_range=[-2, 2])
        self.set_camera_orientation(phi=70 * DEGREES, theta=-60 * DEGREES)
        self.add(axes)

        vectors = [
            Arrow3D(ORIGIN, np.array([1, 0, 0]), color=RED),
            Arrow3D(ORIGIN, np.array([0, 1, 0]), color=GREEN),
            Arrow3D(ORIGIN, np.array([0, 0, 1]), color=BLUE),
        ]
        for v in vectors:
            self.play(GrowArrow(v))
```

## Common Failure Modes

- adding 3D objects before locking a readable camera angle
- relying on camera motion to fix an unclear object instead of improving the construction
- forgetting that many arguments are better told by pairing the 3D object with a flat explanatory overlay

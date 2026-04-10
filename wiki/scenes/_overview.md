---
title: Scenes - Overview
manim_module: manim.scene
related: [scene.md, moving_camera_scene.md, three_d_scene.md, zoomed_scene.md, vector_scene.md, linear_transformation_scene.md]
---

# Scenes - Overview

Every Manim animation is a `Scene` subclass. The `construct` method is where the animation is written.

## Scene Types

| Class | Use when |
|-------|----------|
| [[scene]] `Scene` | Default scene type |
| [[moving_camera_scene]] `MovingCameraScene` | Camera needs to pan, zoom, or reframe |
| [[three_d_scene]] `ThreeDScene` | 3D objects and surfaces |
| [[zoomed_scene]] `ZoomedScene` | Need a zoomed-in insert panel |
| [[vector_scene]] `VectorScene` | Teaching vectors and coordinate geometry |
| [[linear_transformation_scene]] `LinearTransformationScene` | Showing matrix action on a grid |

## Suggested Reading Order

- start with `[[scene]]`
- add `[[moving_camera_scene]]` for reframing
- add `[[three_d_scene]]` for 3D work
- use `[[vector_scene]]` and `[[linear_transformation_scene]]` for linear-algebra-heavy explanations

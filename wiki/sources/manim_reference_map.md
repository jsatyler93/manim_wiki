---
title: Manim Community Reference Map
related: [_overview.md, ../animations/_overview.md, ../camera/_overview.md, ../mobjects/_overview.md, ../scenes/_overview.md, ../utils/color.md, ../catalog/_overview.md, ../patterns/_overview.md]
official_reference: https://docs.manim.community/en/stable/reference.html
---

# Manim Community Reference Map

The official Manim reference should drive the API-facing side of this vault.

## Official Structure To Mirror

The current official reference is organized around these API-facing sections:

- Animations
- Cameras
- Mobjects
- Scenes
- Configuration and utils

This vault should mirror that structure on the API side, then attach repo-specific patterns and examples on top.

## Local Vault Alignment

- `animations/` -> animation-related classes and usage
- `camera/` -> camera classes and camera behaviors
- `mobjects/` -> object families and display structures
- `scenes/` -> scene classes and orchestration
- `utils/` -> color, math helpers, templates, rate functions
- `patterns/` -> cross-cutting usage patterns
- `catalog/` -> concept and capability examples

## High-Value Crosswalks

### Dynamics And Updaters

- official docs area:
  - Animations -> updaters
  - Mobjects -> `ValueTracker`
- local pages:
  - `../animations/updaters.md`
  - `../mobjects/value_tracker.md`
  - `../patterns/updater_patterns.md`
- strongest catalog destinations:
  - `../catalog/physics_simulation.md`
  - `../catalog/fourier_signals.md`
  - `../catalog/calculus.md`
  - `../catalog/data_and_ml.md`

### Plane-Based Math

- official docs area:
  - Mobjects -> graphing -> `Axes`, `NumberPlane`, `ComplexPlane`, `PolarPlane`
  - Mobjects -> vector field -> `ArrowVectorField`, `StreamLines`
- local pages:
  - `../mobjects/graphing.md`
  - `../mobjects/vector_field.md`
  - `../patterns/coordinate_systems.md`
- strongest catalog destinations:
  - `../catalog/linear_algebra.md`
  - `../catalog/complex_analysis.md`
  - `../catalog/fourier_signals.md`
  - `../catalog/probability_stats.md`

### Matrix And Table Displays

- official docs area:
  - Mobjects -> `Matrix`, `DecimalMatrix`, `IntegerMatrix`
  - Mobjects -> `Table`, `MathTable`, `IntegerTable`, `DecimalTable`
- local pages:
  - `../mobjects/matrix.md`
  - `../mobjects/table.md`
- strongest catalog destinations:
  - `../catalog/linear_algebra.md`
  - `../catalog/data_and_ml.md`
  - `../catalog/probability_stats.md`

### Transforming Space

- official docs area:
  - Animations -> transform -> `ApplyMatrix`, `ApplyFunction`, `ApplyComplexFunction`
  - Scenes
- local pages:
  - `../animations/transform.md`
  - `../scenes/vector_scene.md`
  - `../scenes/linear_transformation_scene.md`
- strongest catalog destinations:
  - `../catalog/linear_algebra.md`
  - `../catalog/complex_analysis.md`
  - `../catalog/topology.md`

### 3D Geometry And Camera

- official docs area:
  - Cameras -> `ThreeDCamera`, `MovingCamera`, `MultiCamera`
  - Mobjects -> three_d -> `Surface`, `Sphere`, `Cylinder`, `Arrow3D`, `ThreeDAxes`
  - Scenes -> `ThreeDScene`, `MovingCameraScene`
- local pages:
  - `../camera/three_d_camera.md`
  - `../camera/moving_camera.md`
  - `../mobjects/three_d.md`
  - `../scenes/three_d_scene.md`
- strongest catalog destinations:
  - `../catalog/3d_and_geometry.md`
  - `../catalog/topology.md`

### Text, Numbers, And Structured Readouts

- official docs area:
  - Animations -> numbers
  - Mobjects -> text -> `Text`, `MathTex`, `DecimalNumber`, `Integer`, `Variable`
- local pages:
  - `../animations/numbers.md`
  - `../mobjects/text_and_tex.md`
- strongest catalog destinations:
  - `../catalog/calculus.md`
  - `../catalog/data_and_ml.md`
  - `../catalog/probability_stats.md`

## Reading Paths

### Idea -> API -> Example

1. start in `../catalog/`
2. jump to the relevant API page in `../animations/`, `../mobjects/`, `../scenes/`, or `../camera/`
3. use `../patterns/` to recover the durable scene-design pattern

### API -> Examples

1. start from the official reference page for the class or module
2. find the matching local API page here
3. jump outward into the strongest catalog pages using the `related` links

## Policy

The official docs define names and module boundaries.
The 3b1b repo provides creative examples and visual strategies.
This vault exists to join those two sources into one specialized local knowledge base.

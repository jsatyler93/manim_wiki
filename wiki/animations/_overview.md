---
title: Animations - Overview
manim_module: manim.animation
related: [composition.md, creation.md, fading.md, growing.md, indication.md, movement.md, transform.md, updaters.md, rotation.md, numbers.md]
---

# Animations - Overview

All animations are passed to `self.play(...)`.

## Module Map

| Module | Key Classes |
|--------|-------------|
| [[composition]] | `AnimationGroup`, `LaggedStart`, `LaggedStartMap`, `Succession` |
| [[creation]] | `Create`, `Write`, `DrawBorderThenFill`, `Uncreate`, `Unwrite` |
| [[fading]] | `FadeIn`, `FadeOut`, `FadeTransform`, `FadeTransformPieces` |
| [[growing]] | `GrowFromCenter`, `GrowFromPoint`, `GrowFromEdge`, `GrowArrow` |
| [[indication]] | `Indicate`, `Flash`, `Circumscribe`, `Wiggle`, `FocusOn`, `ApplyWave` |
| [[movement]] | `MoveAlongPath`, `Homotopy`, `PhaseFlow`, `SmoothedVectorizedHomotopy` |
| [[transform]] | `Transform`, `ReplacementTransform`, `TransformFromCopy`, `MoveToTarget`, `ApplyMatrix`, `ApplyComplexFunction` |
| [[updaters]] | `UpdateFromFunc`, `UpdateFromAlphaFunc`, `MaintainPositionRelativeTo` |
| [[rotation]] | `Rotate`, `Rotating` |
| [[numbers]] | `ChangeDecimalToValue`, `ChangingDecimal` |

## Suggested Reading Order

- start with `[[transform]]`, `[[movement]]`, and `[[updaters]]`
- add `[[rotation]]` and `[[numbers]]` once the core motion model is clear
- use `[[composition]]` when you need multi-animation orchestration

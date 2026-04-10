---
title: Transform Animations
manim_module: manim.animation.transform
3b1b_equivalent: manimlib.animation.transform
related: [_overview.md, fading.md, creation.md, movement.md, ../scenes/vector_scene.md, ../scenes/linear_transformation_scene.md, ../patterns/scene_structure.md, ../catalog/linear_algebra.md, ../catalog/complex_analysis.md, ../catalog/topology.md]
---

# Transform Animations

Transformations morph one mobject into another or apply a spatial map to it.

This page covers the highest-value transform families from the official reference:

- `Transform`, `ReplacementTransform`, `TransformFromCopy`
- `MoveToTarget`, `Restore`
- `ApplyMatrix`, `ApplyFunction`, `ApplyComplexFunction`
- `TransformMatchingShapes`, `TransformMatchingTex`

## Which Transform To Use

- use `Transform` when the same logical object is changing identity
- use `ReplacementTransform` when the old object should be replaced by a new one
- use `TransformFromCopy` when you want the original and the result visible together
- use `MoveToTarget` when the target state is easier to configure imperatively
- use matching transforms when continuity of parts matters more than raw morphing
- use function-based transforms when the point is a spatial map, not just a shape swap

## Transform

```python
self.play(Transform(circle, square))
```

The source object is mutated and ends up looking like the target.

## ReplacementTransform

```python
self.play(ReplacementTransform(circle, square))
```

Use this when the old object should conceptually leave the scene.

## TransformFromCopy

```python
self.play(TransformFromCopy(equation, result))
```

This is especially useful for derivations and dataflow-style explanations.

## MoveToTarget

```python
circle = Circle()
circle.generate_target()
circle.target.shift(RIGHT * 2)
circle.target.set_color(RED)
self.play(MoveToTarget(circle))
```

This is one of the most reliable patterns for regrouping, layout changes, and staged scene reorganizations.

## Restore

```python
mob.save_state()
mob.shift(RIGHT * 3).set_color(RED)
self.play(Restore(mob))
```

Use this when you want a reversible excursion away from a stored state.

## ApplyMatrix

```python
self.play(ApplyMatrix([[2, 1], [0, 1]], square))
```

Best companion destinations:

- `../scenes/linear_transformation_scene.md`
- `../catalog/linear_algebra.md`

## ApplyFunction

```python
self.play(ApplyFunction(lambda p: p + 0.3 * np.sin(p[0]) * UP, grid))
```

Use this for general pointwise spatial deformation.

## ApplyComplexFunction

```python
self.play(ApplyComplexFunction(lambda z: z**2, plane))
```

This is a direct bridge into:

- `../catalog/complex_analysis.md`
- `../catalog/topology.md`

## Matching Transforms

### TransformMatchingTex

```python
eq1 = MathTex(r"x", r"+", r"y", r"=", r"z")
eq2 = MathTex(r"x", r"+", r"y", r"+", r"w", r"=", r"z")
self.play(TransformMatchingTex(eq1, eq2))
```

### TransformMatchingShapes

```python
self.play(TransformMatchingShapes(old_group, new_group))
```

Use these whenever continuity of meaningful parts matters to the explanation.

## Reliability Rules

- decide object identity before choosing between `Transform` and `ReplacementTransform`
- if labels or updaters are attached, clear or rebuild them intentionally
- when continuity of symbols matters, prefer `TransformMatchingTex`
- when continuity of a spatial map matters, prefer `ApplyMatrix`, `ApplyFunction`, or `ApplyComplexFunction`

## Common Failure Modes

- using `Transform` when `ReplacementTransform` would make downstream code clearer
- forgetting that `Transform` mutates the source object
- using generic transforms for equations when matching transforms would preserve structure better
- transforming an object while an updater is still fighting its state

---
title: Fading Animations
manim_module: manim.animation.fading
3b1b_equivalent: manimlib.animation.fading
related: [_overview.md, creation.md, transform.md]
---

# Fading Animations

## FadeIn

Fades an object into view from transparent.

```python
self.play(FadeIn(circle))
self.play(FadeIn(text, shift=UP))       # fade in while drifting up
self.play(FadeIn(group, scale=0.8))     # fade in while scaling up
self.play(FadeIn(obj, shift=RIGHT * 0.5, run_time=2))
```

**Parameters**:
- `shift`: direction the object drifts while fading in
- `scale`: scale factor at the start (grows to 1.0 as it fades in)
- `target_position`: fade in from a specific position

**3b1b manimgl equivalent**: `FadeIn(obj)` (same name) or `FadeInFrom(obj, direction)` → use `FadeIn(obj, shift=direction)` in community.

## FadeOut

Fades an object out.

```python
self.play(FadeOut(circle))
self.play(FadeOut(text, shift=DOWN))     # fade out while drifting down
self.play(FadeOut(group, scale=1.2))     # fade out while scaling up
```

**Common pattern** — clean up the scene:
```python
self.play(*[FadeOut(mob) for mob in self.mobjects])
```

## FadeTransform

Fades one object out while fading another in, with a smooth transition.

```python
self.play(FadeTransform(old_obj, new_obj))
```

**vs Transform**: `Transform` morphs the shape. `FadeTransform` cross-fades. Use `FadeTransform` when the objects look very different.

## FadeTransformPieces

Splits both mobjects into submobjects and fades each piece individually.

```python
self.play(FadeTransformPieces(old_group, new_group))
```

## Practical Patterns

### Staggered fade in of a list
```python
items = VGroup(*[Text(s) for s in ["Point 1", "Point 2", "Point 3"]])
items.arrange(DOWN, aligned_edge=LEFT, buff=0.4)
self.play(LaggedStart(
    *[FadeIn(item, shift=RIGHT * 0.3) for item in items],
    lag_ratio=0.3,
))
```

### Fade out everything and start fresh
```python
self.play(*[FadeOut(m) for m in self.mobjects], run_time=1.5)
# or more elegantly:
self.play(FadeOut(*self.mobjects))
```

### Cross-dissolve between two scenes
```python
scene_a = VGroup(circle, text_a)
scene_b = VGroup(square, text_b)
self.add(scene_a)
self.wait(2)
self.play(FadeTransform(scene_a, scene_b), run_time=1.5)
```

### Fade in with direction (replaces 3b1b's FadeInFrom)
```python
# 3b1b: FadeInFrom(obj, UP)
# Community:
self.play(FadeIn(obj, shift=UP))

# 3b1b: FadeOutAndShift(obj, DOWN)
# Community:
self.play(FadeOut(obj, shift=DOWN))
```

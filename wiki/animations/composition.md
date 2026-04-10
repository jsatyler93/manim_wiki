---
title: Animation Composition
manim_module: manim.animation.composition
3b1b_equivalent: manimlib.animation.composition
related: [_overview.md, creation.md, fading.md]
---

# Animation Composition

Tools for combining multiple animations into sequences or groups.

## AnimationGroup

Runs multiple animations **in parallel** (all start at the same time).

```python
self.play(AnimationGroup(
    FadeIn(circle),
    Write(text),
    Create(square),
))
```

With `lag_ratio`: introduces a stagger between start times.

```python
# lag_ratio=0: all start simultaneously (default)
# lag_ratio=1: each starts after the previous fully ends
# lag_ratio=0.2: each starts when previous is 20% done

self.play(AnimationGroup(
    *[FadeIn(dot) for dot in dots],
    lag_ratio=0.15,
))
```

## LaggedStart

A shorthand for `AnimationGroup` with `lag_ratio` already set. More readable for stagger effects.

```python
self.play(LaggedStart(
    *[Create(obj) for obj in objects],
    lag_ratio=0.1,
))
```

**3b1b pattern** (from manim_3b1b source):
```python
# Common 3b1b idiom for fading in many objects
self.play(LaggedStart(
    *[FadeIn(mob, shift=UP * 0.5) for mob in group],
    lag_ratio=0.05,
    run_time=3,
))
```

## LaggedStartMap

Apply the same animation to each item in a mobject, with a lag.

```python
self.play(LaggedStartMap(FadeIn, group, lag_ratio=0.1))
self.play(LaggedStartMap(Write, equations, lag_ratio=0.2))
```

Equivalent to:
```python
self.play(LaggedStart(*[FadeIn(m) for m in group], lag_ratio=0.1))
```

## Succession

Runs animations **sequentially**, one after another.

```python
self.play(Succession(
    Create(circle),
    Write(text),
    FadeIn(square),
))
```

Each animation starts only after the previous one completes.

**vs AnimationGroup**: `Succession` = sequential, `AnimationGroup` = parallel.

## Practical Patterns

### Fade in a list of items with stagger
```python
items = VGroup(*[Text(s) for s in ["A", "B", "C", "D"]])
items.arrange(DOWN, buff=0.4)
self.play(LaggedStart(
    *[FadeIn(item, shift=RIGHT * 0.3) for item in items],
    lag_ratio=0.2,
    run_time=2,
))
```

### Write equations one by one
```python
eqs = VGroup(eq1, eq2, eq3)
self.play(Succession(*[Write(eq) for eq in eqs]))
```

### Simultaneous transforms with stagger
```python
self.play(AnimationGroup(
    *[ReplacementTransform(old, new) for old, new in pairs],
    lag_ratio=0.1,
))
```

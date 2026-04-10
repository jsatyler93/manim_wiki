---
title: Lagged / Staggered Animation Patterns
related: [_overview.md, ../animations/composition.md, grouping.md]
---

# Lagged and Staggered Animation Patterns

## The Core Tool: LaggedStart

```python
# Fade in a list with stagger
self.play(LaggedStart(
    *[FadeIn(item) for item in items],
    lag_ratio=0.1,    # each starts 10% after the previous
    run_time=3,
))
```

`lag_ratio`:
- `0.0` = all simultaneous (same as `AnimationGroup`)
- `0.1` = each starts when previous is 10% done (fast cascade)
- `0.5` = each starts halfway through previous
- `1.0` = each starts after previous fully finishes (same as `Succession`)

## Pattern 1: Reveal a List

```python
bullet_points = VGroup(
    Text("First point"),
    Text("Second point"),
    Text("Third point"),
    Text("Fourth point"),
).arrange(DOWN, aligned_edge=LEFT, buff=0.3)
bullet_points.to_edge(LEFT).shift(RIGHT * 0.5)

self.play(LaggedStart(
    *[FadeIn(pt, shift=RIGHT * 0.3) for pt in bullet_points],
    lag_ratio=0.3,
    run_time=2,
))
```

## Pattern 2: Grid of Objects

```python
dots = VGroup(*[
    Dot(radius=0.15, color=random_bright_color())
    for _ in range(20)
])
dots.arrange_in_grid(4, 5, buff=0.4)

self.play(LaggedStart(
    *[GrowFromCenter(dot) for dot in dots],
    lag_ratio=0.1,
    run_time=3,
))
```

## Pattern 3: Writing Multiple Equations

```python
eqs = VGroup(
    MathTex(r"1 + 1 = 2"),
    MathTex(r"2 + 2 = 4"),
    MathTex(r"4 + 4 = 8"),
    MathTex(r"8 + 8 = 16"),
).arrange(DOWN, buff=0.4)

self.play(LaggedStart(
    *[Write(eq) for eq in eqs],
    lag_ratio=0.5,   # wait until each is half-written before starting next
))
```

## Pattern 4: LaggedStartMap (Shorthand)

```python
group = VGroup(circle, square, triangle, pentagon)

# Apply same animation to all items in a group
self.play(LaggedStartMap(FadeIn, group, lag_ratio=0.2))
self.play(LaggedStartMap(FadeOut, group, lag_ratio=0.1))
self.play(LaggedStartMap(Indicate, group, lag_ratio=0.15))
```

## Pattern 5: Cascade Highlight

```python
items = VGroup(...)
# Highlight each item in sequence
for item in items:
    self.play(Indicate(item, color=YELLOW, scale_factor=1.2), run_time=0.5)
    self.wait(0.3)

# Or with LaggedStart (less control but cleaner):
self.play(LaggedStart(
    *[Indicate(item) for item in items],
    lag_ratio=1.0,  # fully sequential
))
```

## Pattern 6: Simultaneous Reveals with Different Delays

```python
self.play(
    AnimationGroup(
        FadeIn(title),
        FadeIn(subtitle, shift=UP),
        FadeIn(diagram),
        lag_ratio=0.4,
        run_time=3,
    )
)
```

## Pattern 7: 3b1b Hamming-style Reveal

From the hamming.py source — reveal a grid of bits:
```python
bit_grid = get_bit_grid(8, 8)
self.play(
    LaggedStartMap(FadeIn, bit_grid, lag_ratio=0.05),
    run_time=3,
)
```

## Pattern 8: Succession (One After Another)

```python
self.play(Succession(
    Create(circle),           # runs first
    Write(label),             # runs after circle done
    Indicate(circle),         # runs after label done
))
```

## Stagger with Custom Timing

For very precise control:
```python
animations = [FadeIn(item) for item in items]
for i, anim in enumerate(animations):
    self.play(anim, run_time=0.3)
    if i < len(animations) - 1:
        self.wait(0.1)
```

## Common Mistakes

```python
# WRONG: passing a list instead of unpacking
self.play(LaggedStart([FadeIn(a), FadeIn(b)]))  # doesn't work

# CORRECT: unpack with *
self.play(LaggedStart(*[FadeIn(a), FadeIn(b)]))
self.play(LaggedStart(FadeIn(a), FadeIn(b)))
```

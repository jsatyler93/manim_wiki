---
title: Rate Functions (Easing)
manim_module: manim.utils.rate_functions
3b1b_equivalent: manimlib.utils.rate_functions (same names)
related: [../animations/_overview.md]
---

# Rate Functions

Rate functions control how animations progress over time. Pass via `rate_func=` in `self.play(...)`.

## Most Common

```python
from manim import smooth, linear, rush_into, rush_from, there_and_back

self.play(Create(obj), rate_func=smooth)         # default — ease in and out
self.play(Create(obj), rate_func=linear)         # constant speed
self.play(Create(obj), rate_func=rush_into)      # fast start, slow end
self.play(Create(obj), rate_func=rush_from)      # slow start, fast end
self.play(Create(obj), rate_func=there_and_back) # forward then reverse
```

## Full List

| Function | Description |
|----------|-------------|
| `smooth` | S-curve, ease in + ease out (default) |
| `linear` | Constant speed, t → t |
| `rush_into` | Starts fast, ends slow |
| `rush_from` | Starts slow, ends fast |
| `there_and_back` | Goes to 1 then returns to 0 |
| `there_and_back_with_pause` | there_and_back with a pause at the peak |
| `running_start(rate)` | Overshoots slightly at the start |
| `overshoot` | Overshoots the end, bounces back |
| `wiggle` | Oscillates |
| `squish_rate_func(func, a, b)` | Compresses func into [a, b] of the timeline |
| `slow_into` | Very smooth entry |
| `double_smooth` | Two smooth curves |
| `not_quite_there` | Approaches but doesn't reach 1.0 |
| `lingering` | Pauses at end |

## Custom Rate Function

Any function `f: [0,1] → [0,1]`:

```python
import numpy as np

def bounce(t):
    # Simple bounce effect
    return abs(np.sin(t * PI * 3)) * (1 - t) + t

self.play(GrowFromCenter(circle), rate_func=bounce)
```

## squish_rate_func

Compress an animation into a portion of its allocated time:

```python
# Only animate during the first half of run_time
self.play(
    Create(obj),
    rate_func=squish_rate_func(smooth, 0, 0.5),
    run_time=2,
)

# This is useful in AnimationGroup to stagger:
self.play(
    AnimationGroup(
        Create(obj1),
        squish_rate_func(smooth, 0, 0.5)),
        Create(obj2,
        squish_rate_func(smooth, 0.5, 1)),
    )
)
```

## Practical Usage

### Natural text reveal
```python
self.play(Write(text), rate_func=linear)  # linear feels natural for writing
```

### Bouncy appearance
```python
self.play(GrowFromCenter(circle), rate_func=there_and_back)
```

### Emphasize arrival
```python
self.play(
    obj.animate.move_to(target),
    rate_func=rush_from,  # slow then fast — feels like snapping into place
)
```

### Pendulum motion
```python
def pendulum(t):
    return (1 - np.cos(t * PI)) / 2  # starts and ends at rest

self.play(
    Rotate(pendulum_arm, angle=PI/4, about_point=pivot),
    rate_func=pendulum,
    run_time=1.5,
)
```

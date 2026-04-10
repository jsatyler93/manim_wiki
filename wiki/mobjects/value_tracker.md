---
title: ValueTracker
manim_module: manim.mobject.value_tracker
related: [_overview.md, ../animations/updaters.md, ../mobjects/graphing.md, ../patterns/updater_patterns.md, ../catalog/calculus.md, ../catalog/fourier_signals.md, ../catalog/physics_simulation.md]
---

# ValueTracker

`ValueTracker` is the standard scalar state driver in Manim Community.

If one page in the API layer deserves to be treated as production-critical, this is one of them.

## What It Is For

Use a `ValueTracker` when:

- one number controls many visible objects
- a parameter should vary continuously
- a scene needs one authoritative scalar state

## Basic Usage

```python
t = ValueTracker(0)
t.get_value()
t.set_value(5)
self.play(t.animate.set_value(10), run_time=3)
```

## Core Pattern

```python
t = ValueTracker(0)
curve = always_redraw(
    lambda: axes.plot(lambda x: np.sin(x + t.get_value()), color=BLUE)
)
self.add(t, curve)
self.play(t.animate.set_value(TAU), run_time=4, rate_func=linear)
```

This is the core bridge from static scenes to dynamic analytic scenes.

## ComplexValueTracker

```python
z = ComplexValueTracker(complex(1, 0))
dot = always_redraw(lambda: Dot(plane.n2p(z.get_value()), color=YELLOW))
self.play(z.animate.set_value(complex(0, 1)), run_time=2)
```

Use this when the natural state variable is a complex number rather than a real scalar.

## Multiple Trackers

```python
a = ValueTracker(1)
b = ValueTracker(2)
```

Use multiple trackers when the scene has genuinely distinct control parameters. Do not add trackers casually when one combined state would be clearer.

## Reliable Tracker Strategy

1. decide the smallest set of state variables that truly drive the scene
2. make them explicit as trackers
3. derive every dependent visual from those trackers
4. avoid hidden duplicate state in the displayed mobjects

## Practical Patterns

### Animated counter

```python
tracker = ValueTracker(0)
counter = always_redraw(lambda: Integer(int(tracker.get_value())).move_to(UP * 2))
self.play(tracker.animate.set_value(100), run_time=3)
```

### Parameterized geometry

```python
r = ValueTracker(1)
circle = always_redraw(lambda: Circle(radius=r.get_value(), color=BLUE))
self.play(r.animate.set_value(3), run_time=2)
```

### Moving sample point

```python
t = ValueTracker(0)
dot = always_redraw(
    lambda: Dot(np.array([np.cos(t.get_value()), np.sin(t.get_value()), 0]), color=YELLOW)
)
```

## Common Failure Modes

- using plain Python variables for dynamic state that should be animatable
- scattering related state across many trackers with no clear ownership
- letting displayed mobjects hold their own independent copies of the same state
- forgetting that a tracker becomes valuable mainly when many views depend on it

## Best Companion Pages

- `../animations/updaters.md`
- `graphing.md`
- `../patterns/updater_patterns.md`

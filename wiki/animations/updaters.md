---
title: Updater Animations
manim_module: manim.animation.updaters / mobject updaters
3b1b_equivalent: manimlib - f_always, add_updater
related: [_overview.md, movement.md, ../mobjects/value_tracker.md, ../patterns/updater_patterns.md, ../catalog/physics_simulation.md, ../catalog/fourier_signals.md, ../catalog/calculus.md]
---

# Updaters

Updaters make objects respond dynamically every frame.

This is one of the most important parts of the Manim Community API for building 3b1b-style scenes.

## Which Mechanism To Use

- use `add_updater` for simple in-place updates
- use `always_redraw` when the object should be rebuilt from scratch each frame
- use `UpdateFromFunc` or `UpdateFromAlphaFunc` when the update is tied to one animation rather than ongoing scene state
- use `ValueTracker` when a number should drive the whole dynamic system

## add_updater

```python
label = Text("tracking")
label.add_updater(lambda m: m.next_to(dot, UP))
```

Use this when the object identity should stay stable and only its position or simple properties change.

If you need time step access:

```python
mob.add_updater(lambda m, dt: m.shift(dt * RIGHT))
```

## always_redraw

```python
label = always_redraw(lambda: Text("dot").next_to(dot, UP))
```

Use this when the object must be recreated from the current state, for example:

- tangent lines
- plotted curves
- labels whose content changes
- dynamically rebuilt guides or regions

## ValueTracker

```python
t = ValueTracker(0)
curve = always_redraw(lambda: axes.plot(lambda x: np.sin(x + t.get_value())))
self.play(t.animate.set_value(TAU), run_time=3)
```

See `../mobjects/value_tracker.md` for the tracker-specific page.

## UpdateFromFunc

```python
def updater(mob):
    mob.move_to(target.get_center())

self.play(UpdateFromFunc(dot, updater), run_time=2)
```

Use this when you want the update only during one animation call.

## UpdateFromAlphaFunc

```python
def update_circle(mob, alpha):
    mob.become(Circle(radius=1 + alpha))

self.play(UpdateFromAlphaFunc(circle, update_circle), run_time=2)
```

Use this when the update should depend directly on animation progress `alpha`.

## MaintainPositionRelativeTo

```python
self.play(
    dot.animate.shift(RIGHT * 3),
    MaintainPositionRelativeTo(label, dot),
)
```

This is useful for one-off alignment preservation during an animation, not as a replacement for persistent updater architecture.

## Reliable Updater Strategy

1. decide what the authoritative state is
2. use one or a few trackers to represent that state
3. derive all visual views from those trackers
4. choose `add_updater` or `always_redraw` based on whether identity should persist

## Common Failure Modes

- attaching too many independent updaters with competing sources of truth
- using `always_redraw` for everything, even when a simple updater would be cheaper and clearer
- forgetting to clear updaters before a transform that should temporarily own the mobject
- burying core scene logic inside many anonymous updater lambdas instead of keeping one clear state model

## Best Companion Pages

- `../mobjects/value_tracker.md`
- `../patterns/updater_patterns.md`
- `../catalog/physics_simulation.md`

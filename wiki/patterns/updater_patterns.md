---
title: Updater Patterns
related: [_overview.md, ../animations/updaters.md, ../mobjects/value_tracker.md]
---

# Updater Patterns

The most powerful technique in Manim for dynamic animations.

## The Core Formula

```python
# 1. Create a ValueTracker (the "driver")
t = ValueTracker(initial_value)

# 2. Create dynamic objects with always_redraw
dynamic_obj = always_redraw(lambda: create_object_from(t.get_value()))

# 3. Add to scene
self.add(t, dynamic_obj)

# 4. Animate the tracker
self.play(t.animate.set_value(final_value), run_time=duration)
```

## Pattern 1: Animated Graph

```python
a = ValueTracker(1)

axes = Axes(x_range=[-3, 3], y_range=[-5, 10])
curve = always_redraw(
    lambda: axes.plot(
        lambda x: a.get_value() * x**2,
        color=BLUE,
    )
)
label = always_redraw(
    lambda: MathTex(f"f(x) = {a.get_value():.1f}x^2")
               .to_edge(UP)
)

self.add(axes, curve, label)
self.play(a.animate.set_value(3), run_time=3)
self.play(a.animate.set_value(-1), run_time=2)
```

## Pattern 2: Tracking Dot with Label

```python
axes = Axes(x_range=[-3, 3], y_range=[-2, 9])
parabola = axes.plot(lambda x: x**2, color=BLUE)

t = ValueTracker(-3)

dot = always_redraw(
    lambda: Dot(axes.i2gp(t.get_value(), parabola), color=YELLOW)
)
coord_label = always_redraw(
    lambda: MathTex(
        f"({t.get_value():.1f},\\ {t.get_value()**2:.1f})"
    ).next_to(dot, UR, buff=0.1).scale(0.6)
)
x_line = always_redraw(
    lambda: axes.get_vertical_line(axes.i2gp(t.get_value(), parabola))
)

self.add(axes, parabola, dot, coord_label, x_line)
self.play(t.animate.set_value(3), run_time=5, rate_func=linear)
```

## Pattern 3: Phase Shift

```python
phase = ValueTracker(0)

axes = Axes(x_range=[-PI, PI], y_range=[-1.5, 1.5])
sin_wave = always_redraw(
    lambda: axes.plot(
        lambda x: np.sin(x + phase.get_value()),
        color=BLUE,
    )
)
cos_wave = always_redraw(
    lambda: axes.plot(
        lambda x: np.cos(x + phase.get_value()),
        color=RED,
    )
)

self.add(axes, sin_wave, cos_wave)
self.play(phase.animate.set_value(TAU), run_time=4, rate_func=linear)
```

## Pattern 4: add_updater (Simpler, Faster)

Use `add_updater` (not `always_redraw`) for simple repositioning — cheaper since it doesn't recreate:

```python
dot = Dot(ORIGIN, color=YELLOW)
label = MathTex("P")
label.add_updater(lambda m: m.next_to(dot, UR, buff=0.1))

self.add(dot, label)
self.play(dot.animate.shift(RIGHT * 3))  # label follows
```

## Pattern 5: Tracing a Path

Draw a trace as an object moves:

```python
t = ValueTracker(0)

dot = always_redraw(
    lambda: Dot(
        np.array([np.cos(t.get_value()), np.sin(t.get_value()), 0]),
        color=YELLOW,
    )
)

trace = VMobject(color=RED, stroke_width=2)
trace.set_points_as_corners([np.array([1, 0, 0])])  # initial point

def update_trace(mob):
    new_point = np.array([np.cos(t.get_value()), np.sin(t.get_value()), 0])
    mob.add_points_as_corners([new_point])

trace.add_updater(update_trace)

self.add(trace, dot)
self.play(t.animate.set_value(TAU * 2), run_time=6, rate_func=linear)
```

## Pattern 6: Multiple Trackers (Parametric)

```python
a = ValueTracker(1)
b = ValueTracker(0)

axes = Axes(x_range=[-4, 4], y_range=[-4, 10])
curve = always_redraw(
    lambda: axes.plot(
        lambda x: a.get_value() * x**2 + b.get_value(),
        color=BLUE,
        x_range=[-3, 3],
    )
)
vertex = always_redraw(
    lambda: Dot(
        axes.c2p(0, b.get_value()),
        color=RED,
    )
)

self.add(axes, curve, vertex)
self.play(b.animate.set_value(3), run_time=2)
self.play(a.animate.set_value(0.5), run_time=2)
self.play(b.animate.set_value(-2), a.animate.set_value(2), run_time=2)
```

## Pattern 7: DecimalNumber Display

```python
tracker = ValueTracker(0)

display = always_redraw(
    lambda: VGroup(
        Text("Value: ", font_size=36),
        DecimalNumber(
            tracker.get_value(),
            num_decimal_places=2,
            font_size=36,
        ).set_color(YELLOW),
    ).arrange(RIGHT).to_edge(UP)
)

self.add(display)
self.play(tracker.animate.set_value(100), run_time=4)
```

## Removing Updaters Before Transform

```python
label.clear_updaters()    # IMPORTANT before Transform
self.play(Transform(label, new_label))
```

## Durable Cross-Topic Patterns

### One Tracker, Many Views

One `ValueTracker` or state object drives several synchronized outputs:

- a moving dot
- a graph
- a label or number readout
- a transformed-space view

This is the single most reusable 3b1b-to-Community pattern.

Good destinations:
- `../catalog/physics_simulation.md`
- `../catalog/fourier_signals.md`
- `../catalog/calculus.md`
- `../catalog/data_and_ml.md`

### Separate Model State From Visual State

Use a tracker or model object as the source of truth, then derive visuals from it with updaters.

Avoid letting several mobjects each carry their own version of the same state.

### Reveal A Process By Adding A Summary View

The raw moving object is rarely enough. Pair it with:

- a `DecimalNumber`
- a graph on `Axes`
- a `BarChart` or `Table`
- a traced path

This usually makes the animation understandable much earlier.

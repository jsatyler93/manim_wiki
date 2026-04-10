---
title: Calculus Visualization
tags: [#updaters, #parametric, #physics]
source_files:
  - _2017/eoc/chapter1.py through chapter10.py
  - _2019/diffyq/
  - _2025/laplace/
related: [_overview.md, linear_algebra.md, physics_simulation.md, fourier_signals.md, ../mobjects/graphing.md, ../mobjects/value_tracker.md, ../animations/updaters.md, ../mobjects/vector_field.md, ../patterns/updater_patterns.md]
---

# Calculus Visualization

The repo has a substantial calculus corpus spanning intuitive area arguments, derivatives, differential equations, and Laplace-transform workflows.
Its deeper pattern is to make rates, accumulation, and operators visible through evolving state and changing representations.

---

## 1. Area Intuition With Riemann Rectangles

Source: `_2017/eoc/chapter1.py`

```python
axes = Axes(x_range=[0, 4], y_range=[0, 5])
graph = axes.plot(lambda x: 0.35 * ((x - 2) ** 3 - 2 * (x - 2) + 6))
rects = axes.get_riemann_rectangles(
    graph,
    x_range=[0, 4],
    dx=0.2,
    color=(BLUE, GREEN),
    fill_opacity=0.9,
    stroke_width=1,
)
```

Use this whenever the story is "area as accumulated slices."

---

## 2. Derivative As Motion And Local Slope

Source family: `_2017/eoc/`

```python
x_tracker = ValueTracker(1.0)
tangent = always_redraw(lambda: TangentLine(
    graph,
    alpha=(x_tracker.get_value() - 0.0) / 4.0,
    length=3,
    color=YELLOW,
))
```

This is one of the strongest reusable patterns in the archive:

- moving point
- local linear approximation
- visible tension between "instantaneous" and "change over time"

---

## 3. Clocks, Counters, And Measured Change

Source: `_2017/eoc/chapter2.py`

The repo often introduces derivatives through time displays, cars, and changing counters before formal graphs.

```python
class IncrementNumber(Succession):
    def __init__(self, num_mob, changes_per_second=1, run_time=11, **kwargs):
        transforms = [
            Transform(num_mob, OldTex(str(num)).move_to(num_mob, LEFT))
            for num in range(int(run_time * changes_per_second))
        ]
        super().__init__(*transforms, run_time=run_time, rate_func=None, **kwargs)
```

High-level lesson:

- sometimes the best entry into calculus is not a graph
- use clocks, counters, or moving objects to make "rate" concrete first
- only then promote the idea into a graph or formula

---

## 4. Differential Equation State Evolution

Source family: `_2019/diffyq/`

```python
theta = ValueTracker(0.7)
omega = ValueTracker(0.0)

def step_system(dt):
    theta.set_value(theta.get_value() + omega.get_value() * dt)
    omega.set_value(omega.get_value() - np.sin(theta.get_value()) * dt)
```

Key idea:

- evolve hidden state
- project it into pendulum motion, graph motion, or phase-space motion

This is one of the deepest reusable calculus patterns in the repository.

---

## 5. Phase Space As Geometry Of State

Source: `_2019/diffyq/part1/phase_space.py`

`phase_space.py` makes calculus more intelligible by replacing "the system changes over time" with "the system traces a path through state space."

```python
dot = Dot(self.get_state_point(state.pendulum), color=YELLOW)
```

The file also builds a grid of initial conditions and collapses them into points on a plane.

High-level pattern:

- show many initial states as many physical configurations
- collapse them into state-space points
- let trajectories explain the differential equation

This is a high-leverage pattern for any ODE-focused animation.

---

## 6. Discrete Evolution Rules

Source: `_2019/diffyq/part3/discrete_case.py`

The repo often explains continuous equations by first showing a discrete local update rule.

```python
def update_dots(self, dots, dt):
    for ds in zip(dots, dots[1:], dots[2:]):
        y0, y1, y2 = [p[1] for p in points]
        mean_diff = 0.5 * (y2 - 2 * y1 + y0) / dx
        self.update_dot(dot=ds[1], dt=dt, mean_diff=mean_diff)
```

This is valuable because:

- local finite differences are visually concrete
- the PDE appears as a neighbor-based averaging or diffusion rule
- boundary conditions become easier to explain

---

## 7. Operator View Through Laplace

Source family: `_2025/laplace/`

The Laplace files make calculus feel more structural by treating derivatives and integrals as operators that transform one representation into another.

```python
revealed = always_redraw(
    lambda: curve.copy().pointwise_become_partial(curve, 0, alpha.get_value())
)
```

and

```python
terms = VGroup(
    Tex(R"f(t)"),
    Tex(R"F(s)"),
    Tex(R"f'(t)"),
    Tex(R"sF(s) - f(0)"),
)
```

High-level lesson:

- a transform-domain scene is still a calculus scene
- but the visual grammar shifts from motion-in-time to operator relations between spaces

---

## 8. Integrals As Geometry

Source: `_2025/laplace/integration.py`

`integration.py` repeatedly treats integrals as visible area, not just notation.

```python
rect.add_updater(
    lambda m: m.set_shape(get_t() * x_unit, y_unit).move_to(origin, DL)
)
```

Later it compares exponential-integral area to a unit square.

High-level pattern:

- accumulate area with a growing region
- keep the formula visible while the geometry grows
- connect exact symbolic results back to geometric comparison

---

## 9. Deep Calculus Patterns Extracted

- start with concrete change before formalizing derivative language
- use moving points and tangent objects for local linearization
- represent evolving systems by hidden state plus visible projection
- collapse many physical states into phase-space geometry
- explain continuous behavior through discrete update rules when possible
- treat transform methods as operator changes of viewpoint, not as unrelated algebra
- keep accumulation geometric whenever the viewer needs intuition

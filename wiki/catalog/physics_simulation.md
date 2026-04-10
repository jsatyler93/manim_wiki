---
title: Physics Simulation
tags: [#physics, #updaters, #custom-animation]
source_files:
  - _2019/diffyq/part1/pendulum.py
  - _2020/sir.py
  - _2023/clt/galton_board.py
  - _2025/colliding_blocks_v2/blocks.py
related: [_overview.md, ../animations/updaters.md, ../mobjects/value_tracker.md, ../animations/movement.md, ../mobjects/vector_field.md, ../patterns/updater_patterns.md, ../patterns/scene_structure.md]
---

# Physics Simulation

The 3b1b approach to physics: **build custom VGroup subclasses** with updaters that compute physics each frame.

## Core Pattern: VGroup + Updater Physics

```python
class PhysicsObject(VGroup):
    def __init__(self, **kwargs):
        super().__init__(**kwargs)
        self.velocity = np.zeros(3)
        self.time = 0
        # Build visual components
        self.build_parts()
        # Attach physics updater
        self.add_updater(lambda m, dt: m.step_physics(dt))

    def step_physics(self, dt):
        self.time += dt
        self.velocity += self.get_acceleration() * dt
        self.shift(self.velocity * dt)
        self.update_visuals()
```

---

## 1. Pendulum (2019)

Source: `_2019/diffyq/part1/pendulum.py`

**What it shows**: Damped pendulum with angle arc, velocity vector, phase space.

```python
# Key config (manimgl) — translate CONFIG → __init__ kwargs in community
class Pendulum(VGroup):
    # Parameters:
    length = 3
    gravity = 9.8
    damping = 0.1
    initial_theta = 0.3    # initial angle in radians
    omega = 0              # initial angular velocity
    n_steps_per_frame = 100  # sub-frame accuracy

    def step(self, dt):
        """Euler integration of pendulum ODE."""
        for _ in range(self.n_steps_per_frame):
            d_theta = self.omega * dt / self.n_steps_per_frame
            d_omega = (-self.gravity / self.length * np.sin(self.theta)
                       - self.damping * self.omega) * dt / self.n_steps_per_frame
            self.theta += d_theta
            self.omega += d_omega
```

**Community translation**:
```python
from manim import *
import numpy as np

class Pendulum(VGroup):
    def __init__(self, length=3, gravity=9.8, damping=0.1,
                 theta=0.3, omega=0, **kwargs):
        super().__init__(**kwargs)
        self.L = length
        self.g = gravity
        self.b = damping
        self.theta = theta
        self.omega = omega

        # Visual parts
        pivot = Dot(UP * 2, color=GREY)
        rod = Line(UP * 2, UP * 2 + self.get_bob_offset(), stroke_width=3, color=GREY_B)
        bob = Circle(radius=0.2, fill_opacity=1, fill_color=GREY_BROWN, stroke_width=0)
        bob.move_to(rod.get_end())

        self.rod = rod
        self.bob = bob
        self.pivot_point = UP * 2
        self.add(pivot, rod, bob)

        self.add_updater(lambda m, dt: m.step(dt))

    def get_bob_offset(self):
        return np.array([
            self.L * np.sin(self.theta),
            -self.L * np.cos(self.theta),
            0
        ])

    def step(self, dt, n=100):
        for _ in range(n):
            sub_dt = dt / n
            alpha = (-self.g / self.L * np.sin(self.theta)
                     - self.b * self.omega)
            self.theta += self.omega * sub_dt
            self.omega += alpha * sub_dt
        offset = self.get_bob_offset()
        self.rod.put_start_and_end_on(self.pivot_point, self.pivot_point + offset)
        self.bob.move_to(self.pivot_point + offset)


class PendulumScene(Scene):
    def construct(self):
        p = Pendulum(length=3, theta=PI/4, damping=0.05)
        self.add(p)
        self.wait(10)
```

**Sheen styling** (3b1b polished look):
```python
rod.set_stroke(color=GREY_B, width=3)
rod.set_sheen(sheen_factor=1, direction=UP)   # manimgl only
# Community: use gradient stroke instead
rod.set_stroke(color=[WHITE, GREY_B], width=3)
```

---

## 2. SIR Epidemic Model (2020)

Source: `_2020/sir.py`

**What it shows**: Agent-based disease spread with S/I/R states, wandering, social distancing.

**Key techniques**:
- SVG person icon as the agent body
- Per-agent updater for movement + infection logic
- Infection ring: expanding circle animation
- `dt` in updaters for time-accurate simulation

```python
# Agent architecture (community translation)
class Person(VGroup):
    STATUS_COLORS = {"S": BLUE, "I": RED, "R": GREY_D}

    def __init__(self, status="S", **kwargs):
        super().__init__(**kwargs)
        self.status = status
        self.velocity = np.zeros(3)
        self.infection_time = None

        # Visual
        body = SVGMobject("person.svg").set_height(0.2)
        body.set_color(self.STATUS_COLORS[status])
        self.add(body)
        self.body = body

        self.add_updater(lambda m, dt: m.update_position(dt))
        self.add_updater(lambda m, dt: m.check_infection(dt))

    def update_position(self, dt):
        # Random walk with boundary reflection
        if np.random.random() < 0.02:  # change direction occasionally
            angle = np.random.uniform(0, TAU)
            self.velocity = np.array([np.cos(angle), np.sin(angle), 0]) * 0.5
        self.shift(self.velocity * dt)
        # Boundary
        center = self.get_center()
        for dim, limit in enumerate([6, 3.5]):
            if abs(center[dim]) > limit:
                self.velocity[dim] *= -1

    def set_status(self, status):
        self.status = status
        self.body.set_color(self.STATUS_COLORS[status])
        if status == "I":
            self.infection_time = 0
```

---

## 3. Galton Board (2023)

Source: `_2023/clt/galton_board.py`

**What it shows**: Ball physics + peg collisions → binomial → normal distribution.

**Key techniques**:
- 3D spheres with shading: `Sphere(radius=r, resolution=(51, 26))`
- `set_shading(0.25, 0.5, 0.5)` for 3D appearance
- Sound effects: `self.add_sound("plate.wav")`
- Bucket tracking: each bucket has a `.balls` attribute

```python
# Ball + bucket architecture
def get_ball(self, color=YELLOW):
    ball = Sphere(radius=self.ball_radius, resolution=(21, 11))
    ball.set_color(color)
    ball.set_shading(0.25, 0.5, 0.5)
    return ball

# Random trajectory as path pieces
def random_trajectory(self, ball, pegs, buckets, bits):
    pieces = []
    pos = pegs[0].get_top()
    for row, bit in enumerate(bits):
        next_peg = self.get_target_peg(row, bit)
        arc = ArcBetweenPoints(pos, next_peg.get_top(), angle=-TAU/6 * (1 - 2*bit))
        pieces.append(arc)
        pos = next_peg.get_top()
    return pieces
```

---

## 4. Colliding Blocks (2019, 2025)

Source: `_2019/clacks/`, `_2025/colliding_blocks_v2/blocks.py`

**What it shows**: Two blocks colliding = compute π digits via momentum/energy conservation.

**Key techniques**:
- Elastic collision math: `v1' = ((m1-m2)*v1 + 2*m2*v2) / (m1+m2)`
- Phase space visualization: position space → velocity space
- Sound at each collision

```python
# Collision detection + resolution
def step(self, dt):
    self.v1 += self.a1 * dt  # wall force
    self.v2 += self.a2 * dt
    self.x1 += self.v1 * dt
    self.x2 += self.v2 * dt

    if self.x1 <= 0:   # block1 hits wall
        self.v1 *= -1
        self.num_clacks += 1

    if self.x2 - self.x1 <= self.block1.width:  # blocks collide
        m1, m2 = self.m1, self.m2
        v1, v2 = self.v1, self.v2
        self.v1 = ((m1 - m2) * v1 + 2 * m2 * v2) / (m1 + m2)
        self.v2 = ((m2 - m1) * v2 + 2 * m1 * v1) / (m1 + m2)
        self.num_clacks += 1
```

---

## General Physics Pattern

### Sub-frame integration (critical for accuracy)
```python
def add_updater(self, dt):
    N = 100  # sub-steps per frame
    for _ in range(N):
        self.euler_step(dt / N)
```

### Updater with dt access
```python
obj.add_updater(lambda m, dt: m.step(dt))
# Note: lambda MUST accept dt as second arg to receive it
# If only lambda m: ..., dt is not passed
```

### Sound on events
```python
# In a scene:
self.add_sound("click.wav")   # manimgl
# Community manim:
self.add_sound("click.wav", time_offset=0)
```

---

## Deep Physics Patterns Extracted

The repo-level lesson is not just "animate physics with updaters". The stronger 3b1b patterns are:

- One authoritative state model, many views.
  `pendulum.py` links the pendulum body, angle arc, velocity vector, and live graph. `sir.py` links agent motion, status counts, and epidemic curves. `blocks.py` links positions, collision count, velocity-space reasoning, and sound cues.

- Event-driven visuals on top of continuous dynamics.
  The underlying model evolves continuously, but the scene emphasizes discrete events: collisions, infections, bucket landings, threshold crossings, or recovery transitions.

- Sub-frame simulation for correctness, not just smoothness.
  In the stronger examples, extra mini-steps are used because the mathematics would visibly break under naive frame-rate stepping.

- Derived geometry reveals the governing law.
  In `pendulum.py`, gravity components and angle geometry expose the equation. In `blocks.py`, geometric reflections in transformed velocity space explain collision counts. In `sir.py`, braces, sliders, and graphs turn raw simulation into interpretable structure.

- Simulation plus summary view.
  The raw world is almost always paired with a compressed readout: a graph, a count, a phase portrait, or a bucket histogram. This is one of the most reusable Manim design rules in the repo.

## Reusable High-Level Moves

- Bind every visible subsystem to one state tracker or model object.
- Separate continuous evolution from event annotation.
- Promote hidden quantities into visible derived mobjects: force components, totals, rates, energies, or collision counts.
- Build a second representation that compresses long-run behavior while the raw simulation continues on screen.
- Use sound or flashes only on mathematically meaningful events.

## Best Source Files For Future Ingestion

- `_2019/diffyq/part1/pendulum.py`
- `_2020/sir.py`
- `_2023/clt/galton_board.py`
- `_2025/colliding_blocks_v2/blocks.py`

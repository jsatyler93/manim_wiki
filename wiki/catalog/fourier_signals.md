---
title: Fourier Series, Signals, and Waves
tags: [#parametric, #updaters, #scipy, #3d]
source_files:
  - _2019/diffyq/part2/fourier_series.py
  - _2018/fourier.py
  - _2022/piano/fourier_animations.py
  - _2023/optics_puzzles/wave_machine.py
  - _2023/optics_puzzles/adding_waves.py
  - _2025/laplace/main_equations.py
related: [_overview.md, physics_simulation.md, ../animations/updaters.md, ../animations/movement.md, ../animations/transform.md, ../mobjects/graphing.md, ../mobjects/value_tracker.md, ../patterns/updater_patterns.md, ../patterns/coordinate_systems.md]
---

# Fourier Series, Signals, and Waves

The 3b1b Fourier series visualization is one of the most iconic — rotating vectors tracing out any shape.

---

## 1. Rotating Vector Fourier Series (2019)

Source: `_2019/diffyq/part2/fourier_series.py`

**What it shows**: Sum of rotating complex exponentials tracing an arbitrary path.

**Core pattern** — chained rotating vectors:

```python
from manim import *
import numpy as np

class FourierCirclesScene(Scene):
    n_vectors = 10
    slow_factor = 0.25

    def setup(self):
        self.vector_clock = ValueTracker(0)
        self.vector_clock.add_updater(
            lambda m, dt: m.increment_value(self.slow_factor * dt)
        )
        self.add(self.vector_clock)

    def get_freqs(self):
        n = self.n_vectors
        freqs = list(range(n // 2, -n // 2, -1))
        freqs.sort(key=abs)
        return freqs

    def get_rotating_vectors(self, coefficients, freqs=None):
        if freqs is None:
            freqs = self.get_freqs()

        vectors = VGroup()
        last_tip = [ORIGIN]

        for freq, coef in zip(freqs, coefficients):
            amp = abs(coef)
            phase = np.angle(coef)

            def make_vector(freq=freq, amp=amp, phase=phase, prev=last_tip):
                v = Arrow(ORIGIN, RIGHT * amp, buff=0, color=BLUE)
                v.add_updater(lambda m, f=freq, a=amp, p=phase, pr=prev:
                    m.put_start_and_end_on(
                        pr[0],
                        pr[0] + a * np.array([
                            np.cos(TAU * f * self.vector_clock.get_value() + p),
                            np.sin(TAU * f * self.vector_clock.get_value() + p),
                            0
                        ])
                    )
                )
                last_tip[0] = v.get_end  # update the shared reference
                return v

            vectors.add(make_vector())
        return vectors

    def get_drawn_path(self, vectors):
        """Trace the tip of the last vector."""
        path = VMobject(color=YELLOW, stroke_width=2)
        path.set_points_as_corners([ORIGIN])

        def update_path(m):
            if len(vectors) > 0:
                new_point = vectors[-1].get_end()
                if np.linalg.norm(new_point - m.get_last_point()) > 0.01:
                    m.add_points_as_corners([new_point])
        path.add_updater(update_path)
        return path
```

**Computing Fourier coefficients from a path**:
```python
def get_fourier_coefficients(path_func, n_vectors, t_range=(0, 1)):
    """path_func: t → (x, y) complex number"""
    coefficients = []
    for freq in range(-n_vectors // 2, n_vectors // 2):
        def integrand(t, f=freq):
            z = path_func(t)
            return z * np.exp(-TAU * 1j * f * t)
        # Numerical integration
        from scipy import integrate
        real, _ = integrate.quad(lambda t: integrand(t).real, *t_range)
        imag, _ = integrate.quad(lambda t: integrand(t).imag, *t_range)
        coefficients.append(complex(real, imag))
    return coefficients
```

---

## 2. Fourier Transform Visualization (2018)

Source: `_2018/fourier.py`

**What it shows**: "Wrapping" a signal around a circle, center of mass traces the FT.

```python
def get_fourier_graph(axes, time_func, t_min, t_max, n_samples=1000, **kwargs):
    """Numerical Fourier transform at a given frequency."""
    freqs = np.linspace(0, 10, 200)
    transforms = []
    t_vals = np.linspace(t_min, t_max, n_samples)
    signal = time_func(t_vals)

    for freq in freqs:
        # Complex exponential wrapping
        weights = np.exp(-TAU * 1j * freq * t_vals)
        integral = np.mean(signal * weights)
        transforms.append(abs(integral))

    return axes.plot(
        lambda x: np.interp(x, freqs, transforms),
        color=YELLOW,
        **kwargs
    )
```

---

## 3. Wave Superposition (2023 Optics)

Source: `_2023/optics_puzzles/adding_waves.py`, `wave_machine.py`

**What it shows**: Multiple sine waves added together; wave propagation in 3D.

```python
# Wave sum function
def get_wave_sum(axes, frequencies, amplitudes, phases, t_tracker):
    """Sum of sinusoidal waves at a given time."""
    def wave_func(x):
        t = t_tracker.get_value()
        return sum(
            amp * np.sin(TAU * freq * x - TAU * freq * t + phase)
            for freq, amp, phase in zip(frequencies, amplitudes, phases)
        )
    return axes.plot(wave_func, color=TEAL, x_range=axes.x_range[:2])
```

**3D Wave Machine** (ThreeDScene):
```python
class WaveMachine(Group):
    """Series of rods rotating at offset phases — visually shows wave propagation."""
    def __init__(self, n_rods=20, rod_length=2, spacing=0.4, **kwargs):
        super().__init__(**kwargs)
        for i in range(n_rods):
            rod = Cylinder(radius=0.04, height=rod_length, color=GREY_B)
            rod.rotate(PI/2, RIGHT)   # horizontal
            rod.shift(RIGHT * i * spacing)
            self.add(rod)
        self.add_updater(lambda m, dt: m.update_rotation(dt))
        self.time = 0
        self.frequency = 0.5

    def update_rotation(self, dt):
        self.time += dt
        for i, rod in enumerate(self):
            phase = TAU * i / len(self) * 2   # spatial phase offset
            angle = np.sin(TAU * self.frequency * self.time - phase)
            rod.set_angle(angle, axis=RIGHT)
```

---

## 4. Piano/Music Fourier (2022)

Source: `_2022/piano/fourier_animations.py`

**What it shows**: Musical notes as sine waves → frequency spectrum.

```python
# Load and analyze audio
import numpy as np

def get_frequency_spectrum(audio_data, sample_rate, window_size=2048):
    """FFT of audio signal."""
    fft = np.fft.rfft(audio_data[:window_size])
    freqs = np.fft.rfftfreq(window_size, 1 / sample_rate)
    amplitudes = np.abs(fft) / window_size
    return freqs, amplitudes

# Display as bars
def spectrum_to_bars(axes, freqs, amps, max_freq=4000):
    mask = freqs < max_freq
    bars = VGroup(*[
        axes.get_riemann_rectangles(
            axes.plot(lambda x, f=f, a=a: a if abs(x - f) < 5 else 0),
            color=interpolate_color(BLUE, YELLOW, f / max_freq),
        )
        for f, a in zip(freqs[mask], amps[mask]) if a > 0.01
    ])
    return bars
```

---

## 5. Live Progressive Graph (Laplace 2025)

Source: `_2025/laplace/main_equations.py`

**Key pattern**: Graph that draws itself as `self.time` advances — using `pointwise_become_partial`.

```python
class LiveGraph(Scene):
    def construct(self):
        axes = Axes((0, 20), (-1, 1), x_axis_config={"unit_size": 0.6})
        self.axes = axes
        self.add(axes)

        # Full graph (invisible reference)
        full_graph = axes.plot(np.cos, color=TEAL)

        # Shown graph grows from left to right with time
        shown = full_graph.copy()
        shown.add_updater(
            lambda m: m.pointwise_become_partial(full_graph, 0, self.time / 20)
        )

        # Dot at current position
        dot = always_redraw(lambda: Dot(
            axes.c2p(self.time, np.cos(self.time)),
            color=YELLOW
        ).scale(0.8))

        # Horizontal line from dot to y-axis
        h_line = always_redraw(lambda: Line(
            axes.y_axis.n2p(np.cos(self.time)),
            axes.c2p(self.time, np.cos(self.time)),
            stroke_width=1, color=WHITE
        ))

        self.add(shown, dot, h_line)
        self.wait(20)   # self.time advances with real time
```

---

## 6. Heat Equation Visualization (2019)

Source: `_2019/diffyq/part2/heat_equation.py`

**What it shows**: Fourier modes as solutions to the heat equation; temperature distribution.

```python
# Temperature distribution as sum of decaying Fourier modes
def heat_solution(x, t, n_modes=10):
    """T(x,t) = sum of sin modes * exp(-k^2 * t)"""
    result = 0
    for n in range(1, n_modes + 1):
        k = n * PI   # spatial frequency
        coef = 2 * np.sin(n * PI * 0.5)  # example initial condition
        result += coef * np.sin(k * x) * np.exp(-k**2 * t)
    return result

# Animate cooling
t_tracker = ValueTracker(0)
curve = always_redraw(
    lambda: axes.plot(
        lambda x: heat_solution(x, t_tracker.get_value()),
        color=interpolate_color(RED, BLUE, t_tracker.get_value() / 5),
    )
)
self.add(curve)
self.play(t_tracker.animate.set_value(5), run_time=8, rate_func=linear)
```

---

## Key Tools Summary

| Goal | Tool |
|------|------|
| FFT of signal | `np.fft.fft()`, `np.fft.rfft()` |
| Numerical Fourier integral | `scipy.integrate.quad()` |
| Live growing curve | `pointwise_become_partial()` |
| Rotating vector chain | `Arrow` + `add_updater` per vector |
| Wave sum | `always_redraw(lambda: axes.plot(sum_func))` |
| Gradient across series | `set_submobject_colors_by_gradient(BLUE, YELLOW)` |

---

## Deep Signal Patterns Extracted

Across the Fourier, optics, piano, and Laplace files, the deeper reusable ideas are:

- One phenomenon shown in both time-space and transform-space.
  A waveform is rarely left alone. It gets paired with rotating vectors, a wrapped curve, a frequency plot, or a phasor.

- Wrapping as a universal transform metaphor.
  `_2018/fourier.py` uses circular wrapping so "matching frequency" becomes visible as center-of-mass displacement. This is one of the best examples in the repo of turning an integral into geometry.

- Progressive decomposition.
  `_2022/piano/fourier_animations.py` repeatedly zooms from a full audio signal into a segment, then into basis components. This is a reusable scene structure for any signal-analysis topic.

- Parameterized wave families instead of one fixed formula.
  `_2023/optics_puzzles/adding_waves.py` treats amplitude, phase, frequency, and speed as live knobs. That makes interference legible as a family of behaviors rather than a single equation.

- The same structure appears in multiple guises.
  Rotating vectors, phasors, complex exponentials, and summed sinusoids are repeatedly shown as equivalent descriptions of one process.

- Time-revealed drawing is itself explanatory.
  `_2025/laplace/main_equations.py` uses partial graph revelation and moving indicators to make a static function feel like a live causal process.

## Reusable High-Level Moves

- Pair any signal with at least one transformed representation.
- Treat parameters as continuously adjustable controls.
- Move between full signal, local window, basis pieces, and recomposed sum.
- Use a moving point, phasor tip, or center-of-mass marker to expose the transform dynamically.
- When explaining linearity, literally show parts combine before showing formulas combine.

## Best Source Files For Future Ingestion

- `_2018/fourier.py`
- `_2019/diffyq/part2/fourier_series.py`
- `_2022/piano/fourier_animations.py`
- `_2023/optics_puzzles/adding_waves.py`
- `_2023/optics_puzzles/wave_machine.py`
- `_2025/laplace/main_equations.py`

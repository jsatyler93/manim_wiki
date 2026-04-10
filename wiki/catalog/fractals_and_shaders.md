---
title: Fractals and GPU Shaders
tags: [#shader, #3d, #complex-analysis]
source_files:
  - _2021/newton_fractal.py
  - _2021/holomorphic_dynamics.py
  - _2016/fractal_charm.py
related: [_overview.md, complex_analysis.md, ../animations/transform.md, ../mobjects/graphing.md, ../mobjects/value_tracker.md, ../patterns/coordinate_systems.md, ../patterns/scene_structure.md]
---

# Fractals and GPU Shaders

The most visually spectacular technique in 3b1b's arsenal. Uses custom GLSL shaders for real-time fractal rendering.

## Architecture (manimgl only)

The shader-based approach is **manimgl-specific**. It uses a `Mobject` subclass with a `shader_folder` pointing to GLSL files. Community Manim has no direct equivalent.

```python
# manimgl shader mobject structure:
class NewtonFractal(Mobject):
    CONFIG = {
        "shader_folder": "newton_fractal",   # → newton_fractal.vert + newton_fractal.frag
        "data_dtype": [('point', np.float32, (3,))],
        "coefs": [1.0, -1.0, 1.0, 0.0, 0.0, 1.0],
        "n_steps": 30,
        "colors": ROOT_COLORS_DEEP,
    }
    def init_uniforms(self):
        super().init_uniforms()
        self.set_coefs(self.coefs)
        self.set_n_steps(self.n_steps)
        self.set_colors(self.colors)
```

## Community Edition Alternatives

Without GPU shaders, use **numpy pixel computation** → `ImageMobject`:

```python
from manim import *
import numpy as np

def mandelbrot_color(c, max_iter=100):
    z = 0
    for i in range(max_iter):
        if abs(z) > 2:
            return i / max_iter
        z = z**2 + c
    return 0.0

class MandelbrotSet(Scene):
    def construct(self):
        # Resolution (lower = faster)
        W, H = 800, 600
        x_range = (-2.5, 1.0)
        y_range = (-1.2, 1.2)

        # Compute pixel values
        pixels = np.zeros((H, W, 3), dtype=np.uint8)
        for py in range(H):
            for px in range(W):
                x = x_range[0] + (x_range[1] - x_range[0]) * px / W
                y = y_range[0] + (y_range[1] - y_range[0]) * py / H
                t = mandelbrot_color(complex(x, y))
                # Color map: blue → yellow
                r = int(255 * min(1, t * 2))
                b = int(255 * (1 - t))
                pixels[H - 1 - py, px] = [r, 50, b]

        # Save and load as image
        from PIL import Image
        img = Image.fromarray(pixels)
        img.save("/tmp/mandelbrot.png")

        image = ImageMobject("/tmp/mandelbrot.png")
        image.set_height(FRAME_HEIGHT)
        self.add(image)
```

**Note**: For animated fractals, pre-render frames or use a shader library.

## Glow Dot (from Newton Fractal)

The `glow_dot` function creates a visually beautiful glowing point — concentric circles with opacity falloff:

```python
def glow_dot(point, r_min=0.05, r_max=0.15, color=YELLOW, n=20, opacity_mult=1.0):
    """Creates a glowing dot effect using concentric circles."""
    result = VGroup(*(
        Dot(point, radius=interpolate(r_min, r_max, a))
        for a in np.linspace(0, 1, n)
    ))
    result.set_fill(color, opacity=opacity_mult / n)
    return result

# Usage:
dot = glow_dot(axes.c2p(0, 0), color=YELLOW)
self.add(dot)
```

## Figure/Portrait Pattern (from Newton Fractal)

Placing historical figures with labels:

```python
def get_figure(image_name, person_name, year_text, height=3):
    image = ImageMobject(image_name).set_height(height)
    rect = SurroundingRectangle(image, buff=0).set_stroke(WHITE, 2)
    name = Text(person_name, font_size=36).set_color(GREY_A)
    year = Text(year_text, font_size=30).set_color(GREY_A)
    year.next_to(name, DOWN, buff=0.2)
    label = VGroup(name, year).next_to(image, DOWN)
    return Group(rect, image, label)
```

## Color Maps for Fractals

```python
ROOT_COLORS_DEEP = ["#440154", "#3b528b", "#21908c", "#5dc963", "#29abca"]
ROOT_COLORS_BRIGHT = [RED, GREEN, BLUE, YELLOW, MAROON_B]

# Viridis colormap (from matplotlib):
import matplotlib.pyplot as plt
cmap = plt.get_cmap('viridis')
color = cmap(t)[:3]  # (r, g, b)
```

## Polynomial to LaTeX String

Utility from newton_fractal.py for displaying polynomial equations:

```python
def coefs_to_poly_string(coefs):
    """Convert coefficient list → LaTeX string for a polynomial."""
    n = len(coefs) - 1
    # coefs = [a_0, a_1, ..., a_n]  (constant term first)
    terms = []
    for i, c in enumerate(reversed(coefs)):
        if c == 0:
            continue
        power = n - i
        term = f"{c}" if abs(c) != 1 or power == 0 else ""
        if power == 1:
            term += "z"
        elif power > 1:
            term += f"z^{{{power}}}"
        terms.append(term)
    return " + ".join(terms)

# Example: MathTex(coefs_to_poly_string([1, 0, 0, -1, 0, 1]))
```

## Holomorphic/Complex Function Visualization

Source: `_2021/holomorphic_dynamics.py`

Coloring the complex plane by where iteration converges:

```python
# Color scheme: 9 gradient stops
MANDELBROT_COLORS = [
    "#1C1D21",  # near black
    "#10366F",  # deep blue
    "#2E5EAA",
    "#4E88C7",
    "#79B0D9",
    "#9ECAE1",
    "#C6DBEF",
    "#F7DBA7",  # warm yellow
    "#F4A261",  # orange
]

# c → orbit → escape time → color index
def get_escape_time(c, max_iter=256):
    z = 0
    for i in range(max_iter):
        z = z**2 + c
        if abs(z) > 2:
            return i
    return max_iter
```

## Fractal Dimension (2017)

Source: `_2017/fractal_dimension.py`

Animating self-similar fractals:

```python
# Sierpinski triangle approach: recursive subdivision
def get_sierpinski(n_levels):
    if n_levels == 0:
        return Triangle()
    sub = get_sierpinski(n_levels - 1)
    result = VGroup(
        sub.copy().scale(0.5).move_to(UP * 0.5),
        sub.copy().scale(0.5).move_to(DL * 0.5),
        sub.copy().scale(0.5).move_to(DR * 0.5),
    )
    return result
```

## Hilbert Curve (2016)

Source: `_2016/hilbert/`

Space-filling curve through recursive subdivision:

```python
# Each iteration: subdivide each segment into 4
# The key: mapping 1D index → 2D point via Hilbert curve
def hilbert_point(n, order):
    """Map integer n to point on Hilbert curve of given order."""
    x, y = 0, 0
    s = 1
    while s < order:
        rx = 1 if (n & 2) else 0
        ry = 1 if (n & 1) != rx else 0
        if ry == 0:
            if rx == 1:
                x, y = s - 1 - x, s - 1 - y
            x, y = y, x
        x += s * rx
        y += s * ry
        n >>= 2
        s <<= 1
    return np.array([x, y, 0])
```

---

## Deep Fractal And Shader Patterns Extracted

The deeper lesson of these files is not just "render fractals". It is how 3b1b turns iterative rules into viewable structure.

- Iteration becomes color.
  Escape time, attracting root, convergence speed, or cycle behavior are encoded as immediately readable color fields.

- Parameter space and state space are separated on purpose.
  `holomorphic_dynamics.py` repeatedly distinguishes the variable being iterated from the parameter controlling the rule. This is a very reusable visualization principle.

- Local repetition explains global complexity.
  Orbit diagrams, repeated application arrows, and tiny-disk evolution scenes show how a simple update rule compounds into fractal boundaries.

- GPU shaders are used where every pixel follows the same rule.
  `newton_fractal.py` and `holomorphic_dynamics.py` are strong examples of "pixel-parallel math". When Community Manim cannot match that directly, the conceptual fallback is still useful: precompute per-pixel data and display it as an image field.

- Fractal scenes often need both ambient and analytic views.
  The repo pairs gorgeous full-frame renders with small explanatory inserts: rule labels, root markers, center-of-mass points, disk evolution, or polynomial graphs.

- Recursive geometry is shown as growth through order.
  The older Koch, Hilbert, and box-counting files rely on order-by-order buildup so self-similarity becomes visually undeniable.

## Reusable High-Level Moves

- Encode iterative behavior into color, opacity, or local texture.
- Separate parameter-choice visuals from orbit-evolution visuals.
- Pair a full-field render with one or two tiny analytical inserts.
- Use order growth or zoom depth to reveal self-similarity.
- If true shaders are unavailable, preserve the conceptual structure with offline computation plus `ImageMobject`.

## Best Source Files For Future Ingestion

- `_2021/newton_fractal.py`
- `_2021/holomorphic_dynamics.py`
- `_2017/fractal_dimension.py`
- `_2016/fractal_charm.py`
- `_2016/hilbert/`

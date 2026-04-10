---
title: Equation and Text Patterns
related: [_overview.md, ../mobjects/text_and_tex.md, ../_differences.md]
---

# Equation and Text Patterns

## Writing Equations

### Basic equation reveal
```python
eq = MathTex(r"E = mc^2")
self.play(Write(eq))
self.wait()
```

### Multi-line derivation
```python
steps = VGroup(
    MathTex(r"(a + b)^2"),
    MathTex(r"= a^2 + 2ab + b^2"),
    MathTex(r"= a^2 + b^2 + 2ab"),
).arrange(DOWN, aligned_edge=LEFT, buff=0.4)

for step in steps:
    self.play(Write(step), run_time=0.8)
    self.wait(0.5)
```

### Build an equation left-to-right
```python
lhs = MathTex(r"f(x)")
eq = MathTex(r"=")
rhs = MathTex(r"x^2 + 2x + 1")

group = VGroup(lhs, eq, rhs).arrange(RIGHT, buff=0.2)

self.play(Write(lhs))
self.play(Write(eq))
self.play(Write(rhs))
```

## Color-Coded Formulas (3b1b Style)

### Method 1: t2c dict
```python
formula = MathTex(
    r"F = ma",
    t2c={"F": YELLOW, "m": RED, "a": BLUE},
)
```

### Method 2: set_color_by_tex
```python
formula = MathTex(r"F = m \cdot a")
formula.set_color_by_tex("F", YELLOW)
formula.set_color_by_tex("m", RED)
formula.set_color_by_tex("a", BLUE)
```

### Method 3: Split into parts, color individually
```python
formula = MathTex(r"E", r"=", r"m", r"c", r"^2")
formula[0].set_color(YELLOW)   # E
formula[2].set_color(RED)      # m
formula[3].set_color(BLUE)     # c
```

**Best practice**: split at the variables you want to color:
```python
formula = MathTex(
    r"E",          # [0] → yellow
    r"=",          # [1]
    r"m",          # [2] → red
    r"c^2",        # [3] → blue
)
colors = [YELLOW, WHITE, RED, BLUE]
for part, color in zip(formula, colors):
    part.set_color(color)
```

## Transforming Equations

### Morph one equation into another
```python
eq1 = MathTex(r"x^2 + 2x + 1")
eq2 = MathTex(r"(x + 1)^2")
self.play(Write(eq1))
self.wait()
self.play(TransformMatchingTex(eq1, eq2))
```

### Substitute a value
```python
general = MathTex(r"f(", r"x", r") = ", r"x", r"^2")
specific = MathTex(r"f(", r"3", r") = ", r"3", r"^2")
self.play(Write(general))
self.play(TransformMatchingTex(general, specific))
# "x" → "3" animates, the rest stays
```

### Highlight and replace
```python
eq = MathTex(r"a + b = c")
self.play(Write(eq))

# Highlight 'a + b'
box = SurroundingRectangle(eq[0][:3], color=YELLOW)
self.play(Create(box))
self.wait()

# Show the simplified form
new_eq = MathTex(r"c = c")
self.play(FadeOut(box), TransformMatchingTex(eq, new_eq))
```

## Labels and Annotations

### Brace with label
```python
eq = MathTex(r"a + b + c + d")
brace = Brace(eq, DOWN)
label = brace.get_text("4 terms")   # text label
# or:
label = brace.get_tex(r"n = 4")     # LaTeX label

self.play(Write(eq))
self.play(GrowFromCenter(brace), FadeIn(label))
```

### Arrow annotation
```python
eq = MathTex(r"e^{i\pi} + 1 = 0")
self.play(Write(eq))

# Point to specific part
arrow = Arrow(
    start=DOWN * 1.5 + LEFT * 0.5,
    end=eq.get_bottom() + DOWN * 0.1,
    color=YELLOW,
)
note = Text("Euler's number", font_size=24).next_to(arrow.get_start(), DOWN)
self.play(GrowArrow(arrow), Write(note))
```

### Box around result
```python
result = MathTex(r"x = \frac{-b \pm \sqrt{b^2 - 4ac}}{2a}")
box = SurroundingRectangle(result, color=GOLD, buff=0.2)
self.play(Write(result))
self.play(Create(box))
```

## Text + Math Mixed
```python
line = Tex(r"By the Pythagorean theorem: $a^2 + b^2 = c^2$")
# Note: Tex (not MathTex) for mixed content

# Multi-line:
explanation = VGroup(
    Text("Step 1: Set up the equation", font_size=32),
    MathTex(r"x^2 - 5x + 6 = 0"),
    Text("Step 2: Factor", font_size=32),
    MathTex(r"(x-2)(x-3) = 0"),
    Text("Step 3: Solve", font_size=32),
    MathTex(r"x = 2 \text{ or } x = 3"),
).arrange(DOWN, aligned_edge=LEFT, buff=0.3)
```

## Common LaTeX Snippets

```python
# Fractions
MathTex(r"\frac{numerator}{denominator}")
MathTex(r"\frac{d}{dx} f(x)")

# Sums and products
MathTex(r"\sum_{n=1}^{\infty} \frac{1}{n^2} = \frac{\pi^2}{6}")
MathTex(r"\prod_{p \text{ prime}} \frac{1}{1-p^{-2}}")

# Integrals
MathTex(r"\int_a^b f(x)\, dx")
MathTex(r"\int_0^\infty e^{-x^2} dx = \frac{\sqrt{\pi}}{2}")

# Limits
MathTex(r"\lim_{x \to 0} \frac{\sin x}{x} = 1")

# Vectors / matrices
MathTex(r"\vec{v} = \begin{pmatrix} 1 \\ 2 \\ 3 \end{pmatrix}")

# Greek letters
MathTex(r"\alpha, \beta, \gamma, \delta, \epsilon, \theta, \lambda, \mu, \pi, \sigma, \phi, \psi, \omega")
MathTex(r"\Gamma, \Delta, \Theta, \Lambda, \Pi, \Sigma, \Phi, \Psi, \Omega")
```

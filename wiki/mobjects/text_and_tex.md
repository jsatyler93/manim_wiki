---
title: Text and LaTeX Mobjects
manim_module: manim.mobject.text, manim.mobject.svg.tex_mobject
3b1b_equivalent: Tex -> MathTex, TexText -> Tex
related: [_overview.md, geometry.md, matrix.md, table.md, ../animations/transform.md, ../patterns/equations.md, ../catalog/calculus.md, ../catalog/data_and_ml.md, ../catalog/abstract_algebra.md]
---

# Text and LaTeX

This page covers the daily-use text family in official Manim Community:

- `MathTex`
- `Tex`
- `Text`
- `MarkupText`
- braces and brace labels

## Which Class To Use

- use `MathTex` for pure math mode
- use `Tex` for prose mixed with inline LaTeX
- use `Text` for plain text when LaTeX is unnecessary
- use `MarkupText` when you need rich styled text without full LaTeX

## Critical 3b1b To Community Rename

| 3b1b (manimgl) | Community (manim) | Use for |
|----------------|-------------------|---------|
| `Tex(r"\frac{1}{2}")` | `MathTex(r"\frac{1}{2}")` | Pure math mode |
| `TexText("Hello $x$")` | `Tex("Hello $x$")` | Mixed text + inline math |
| `Text("Hello")` | `Text("Hello")` | Plain text |

## MathTex

```python
eq = MathTex(r"a^2", r"+", r"b^2", r"=", r"c^2")
```

Use `MathTex` when the expression is mathematically structured and you want reliable targeting of parts.

Useful patterns:

```python
eq.set_color_by_tex("b", RED)
eq.set_color_by_tex("c", BLUE)
```

Reliable rule:

- split expressions into explicit parts at creation time when you know you will animate or recolor them later

## Tex

```python
sentence = Tex(r"Let $f(x) = x^2$, then $f'(x) = 2x$")
```

Use `Tex` when you need mixed prose and inline mathematics in one object.

## Text

```python
title = Text("Important Result", font_size=48, color=BLUE)
```

Use `Text` when:

- you do not need LaTeX layout
- speed matters
- the content is mostly prose or labels

## MarkupText

```python
label = MarkupText('<span foreground="blue">blue</span> and <b>bold</b>')
```

Use `MarkupText` when you need richer styling than `Text`, but do not want full LaTeX.

## Braces

```python
eq = MathTex(r"a + b + c")
brace = Brace(eq, DOWN)
label = brace.get_text("three terms")
```

Braces are one of the highest-value explanatory tools in the whole library. They are used constantly in 3b1b-style explanations to expose grouping and semantic structure.

## BraceBetweenPoints

```python
brace = BraceBetweenPoints(point1, point2, direction=DOWN)
```

Use this when the brace should explain a geometric length rather than a mobject group.

## Reliable Text Workflow

1. decide whether the object is mathematical, prose, or mixed
2. pick `MathTex`, `Tex`, or `Text` accordingly
3. isolate subparts early if you will transform or recolor them
4. use matching transforms for equation evolution

## Practical Patterns

### Equation buildup

```python
lhs = MathTex(r"f(x)")
equals = MathTex(r"=")
rhs = MathTex(r"x^2 + 2x + 1")
equation = VGroup(lhs, equals, rhs).arrange(RIGHT, buff=0.2)
self.play(Write(equation))
```

### Color-coded formula

```python
formula = MathTex(r"F", r"=", r"m", r"a")
formula.set_color_by_tex("F", YELLOW)
formula.set_color_by_tex("m", RED)
formula.set_color_by_tex("a", BLUE)
```

### Preserve shared terms across rewrites

```python
eq1 = MathTex(r"x^2 + 2x + 1 = 0")
eq2 = MathTex(r"(x + 1)^2 = 0")
self.play(TransformMatchingTex(eq1, eq2))
```

## Common Failure Modes

- using `Tex` where `MathTex` would provide cleaner targeting
- creating one giant unsplit formula, then trying to animate meaningful subparts later
- using `Text` for math-heavy content that really needs LaTeX
- overusing raw submobject indexing instead of isolating parts intentionally

## Best Companion Pages

- `../animations/transform.md`
- `../patterns/equations.md`
- `matrix.md`
- `table.md`

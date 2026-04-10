---
title: Matrix Mobjects
manim_module: manim.mobject.matrix
related: [_overview.md, text_and_tex.md, table.md, ../animations/transform.md, ../catalog/linear_algebra.md, ../catalog/data_and_ml.md, ../catalog/abstract_algebra.md]
---

# Matrix

Visual matrices with brackets.

This page covers the official matrix-display family:

- `Matrix`
- `IntegerMatrix`
- `DecimalMatrix`
- `MobjectMatrix`

Use these when the structure is algebraic and bracketed. Use `Table` when row/column semantics matter more than linear-algebra identity.

## Matrix

```python
Matrix([[1, 2], [3, 4]])
Matrix([[r"\sin\theta", r"\cos\theta"], [r"-\cos\theta", r"\sin\theta"]])
```

Useful accessors:

```python
m = Matrix([[1, 2], [3, 4]])
m.get_entries()
m.get_rows()
m.get_columns()
m.get_brackets()
```

Decision rule:

- choose `Matrix` for symbolic or mixed entries
- choose `IntegerMatrix` for clean integer displays
- choose `DecimalMatrix` for numerical approximations
- choose `MobjectMatrix` when entries must be arbitrary mobjects

## IntegerMatrix

```python
IntegerMatrix([[1, 2, 3], [4, 5, 6]])
```

## DecimalMatrix

```python
DecimalMatrix([[1.5, 2.3], [3.14, 0.5]])
```

## MobjectMatrix

```python
MobjectMatrix([
    [Circle(), Square()],
    [Triangle(), Dot()],
])
```

## Reliable Matrix Uses

- linear systems
- transformation matrices
- coordinate columns
- ML displays where vectors or arrays must look algebraic
- symbolic algebra displays where row or column grouping matters

## Matrix Vs Table

- use `Matrix` when the audience should read "this is an algebraic object"
- use `Table` when the audience should read "this is a structured layout of values"

## Practical Patterns

### Matrix equation

```python
lhs = Matrix([[2, 1], [1, 3]])
x_vec = Matrix([["x"], ["y"]])
equals = MathTex("=")
rhs = Matrix([["5"], ["7"]])

equation = VGroup(lhs, x_vec, equals, rhs).arrange(RIGHT, buff=0.3)
self.play(Write(equation))
```

### Highlight a row or column

```python
m = Matrix([[1, 2, 3], [4, 5, 6], [7, 8, 9]])
self.play(Write(m))
self.play(m.get_rows()[1].animate.set_color(YELLOW))
```

### Transformation matrix display

```python
plane = NumberPlane()
matrix = [[2, 1], [0, 1]]
matrix_mob = Matrix(matrix).to_edge(UL)

self.add(plane)
self.play(Write(matrix_mob))
self.play(plane.animate.apply_matrix(matrix))
```

## Common Failure Modes

- using `Matrix` for probability or dataset layouts that would be clearer as `Table`
- mixing too many entry styles inside one matrix without a clear reason
- forgetting to highlight rows or columns when the explanation depends on them

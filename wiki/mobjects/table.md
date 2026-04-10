---
title: Tables
manim_module: manim.mobject.table
related: [_overview.md, matrix.md, text_and_tex.md, ../catalog/probability_stats.md, ../catalog/data_and_ml.md, ../catalog/combinatorics_and_information.md]
---

# Tables

Use tables when the layout is row-column explanatory structure rather than an algebraic matrix.

This page covers:

- `Table`
- `MathTable`
- `IntegerTable`
- `DecimalTable`

## Which Table Class To Use

- use `Table` for mixed or generic content
- use `MathTable` for mathematical entries
- use `IntegerTable` for clean integer displays
- use `DecimalTable` for numerical values with decimals

## Basic Example

```python
table = Table(
    [["A", "B"], ["1", "2"]],
    row_labels=[Text("r1"), Text("r2")],
    col_labels=[Text("c1"), Text("c2")],
    include_outer_lines=True,
)
self.play(Create(table))
```

## Why Tables Matter

Tables are better than matrices when:

- row and column labels matter semantically
- the layout is explanatory rather than algebraic
- cells need mixed content or heterogeneous styling

## Core Variants

### MathTable

```python
table = MathTable(
    [[r"1", r"x"], [r"x^2", r"\sin x"]],
    include_outer_lines=True,
)
```

### IntegerTable

```python
table = IntegerTable([[1, 2], [3, 4]], include_outer_lines=True)
```

### DecimalTable

```python
table = DecimalTable([[0.125, 0.25], [0.5, 0.75]], include_outer_lines=True)
```

## Reliable Table Strategy

1. decide whether the object is algebraic (`Matrix`) or explanatory (`Table`)
2. add row and column labels if they carry meaning
3. highlight cells, rows, or columns only after the base layout is readable
4. use tables to summarize or compress, not to overload the screen

## Common Patterns

### Highlight a specific cell

```python
cell = table.get_cell((2, 2))
highlight = SurroundingRectangle(cell, color=YELLOW)
self.play(Create(highlight))
```

### Highlight a row or column

```python
row = table.get_rows()[1]
col = table.get_columns()[0]
self.play(row.animate.set_color(BLUE))
```

## Common Failure Modes

- using `Matrix` where `Table` would communicate meaning better
- adding too many labels and decorations before the base grid is readable
- treating tables as passive dumps instead of explanatory layouts with emphasis

## Best Companion Pages

- `matrix.md`
- `text_and_tex.md`
- `../catalog/probability_stats.md`
- `../catalog/data_and_ml.md`

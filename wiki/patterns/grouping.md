---
title: Grouping and Layout Patterns
related: [_overview.md, ../mobjects/types.md, scene_structure.md]
---

# Grouping and Layout Patterns

## VGroup Basics

```python
# Create and group in one step
group = VGroup(circle, square, triangle)

# Add later
group = VGroup()
group.add(circle)
group.add(square)

# Manipulate as one unit
group.shift(RIGHT * 2)
group.scale(0.8)
group.set_color(BLUE)
```

## arrange: Auto Layout

```python
# Horizontal row
row = VGroup(*items).arrange(RIGHT, buff=0.3)

# Vertical column
col = VGroup(*items).arrange(DOWN, buff=0.3)

# Aligned
col = VGroup(*items).arrange(DOWN, aligned_edge=LEFT, buff=0.4)
col = VGroup(*items).arrange(DOWN, aligned_edge=RIGHT, buff=0.4)

# With center control
row = VGroup(*items).arrange(RIGHT, center=True)   # center horizontally
```

## arrange_in_grid

```python
grid = VGroup(*[Dot() for _ in range(12)])
grid.arrange_in_grid(rows=3, cols=4, buff=0.3)

# Auto-calculate rows/cols
grid.arrange_in_grid(4, 3, buff=0.4)
```

## Nested Layouts

```python
# Row of columns
rows = VGroup(*[
    VGroup(*[Circle(radius=0.2) for _ in range(4)]).arrange(RIGHT, buff=0.2)
    for _ in range(3)
]).arrange(DOWN, buff=0.3)

# Column of rows (same thing, different orientation)
data_table = VGroup(*[
    VGroup(*[MathTex(str(i*j)) for j in range(5)]).arrange(RIGHT, buff=0.5)
    for i in range(1, 5)
]).arrange(DOWN, buff=0.3)
```

## Position Relative to Screen

```python
group.to_edge(UP, buff=0.3)      # top of screen
group.to_edge(DOWN)               # bottom of screen
group.to_edge(LEFT)               # left of screen
group.to_corner(UL)               # upper-left corner
group.to_corner(DR, buff=0.2)     # lower-right corner
group.move_to(ORIGIN)             # center
```

## Position Relative to Other Objects

```python
b.next_to(a, RIGHT, buff=0.3)    # b is to the right of a
b.next_to(a, DOWN, buff=0.5)     # b is below a
b.align_to(a, LEFT)              # left edges aligned
b.align_to(a, UP)                # top edges aligned
```

## SurroundingRectangle

```python
box = SurroundingRectangle(mob, color=YELLOW, buff=0.15)
box = SurroundingRectangle(group, color=RED, corner_radius=0.1, buff=0.2)
```

**Updating box when content changes**:
```python
box = always_redraw(
    lambda: SurroundingRectangle(dynamic_mob, color=YELLOW)
)
```

## Layering

```python
self.add(background)     # added first = bottom layer
self.add(foreground)     # added last = top layer

# Bring to front/back:
self.bring_to_front(mob)
self.bring_to_back(mob)
mob.set_z_index(2)       # z-index control
```

## Removing from Scene

```python
self.remove(mob)                             # instant remove
self.play(FadeOut(mob))                      # animated remove
self.play(*[FadeOut(m) for m in self.mobjects])  # clear all
self.clear()                                 # instant clear all
```

## Copying for Effects

```python
# Keep original, animate copy
copy = mob.copy()
self.play(ReplacementTransform(copy, target))
# original mob still on screen unchanged
```

## Typical 3b1b Group Patterns

### Labeled diagram
```python
def make_labeled_circle(label_text, color):
    circle = Circle(radius=0.5, color=color)
    label = Text(label_text, font_size=24).move_to(circle)
    return VGroup(circle, label)

a = make_labeled_circle("A", BLUE)
b = make_labeled_circle("B", RED)
arrow = Arrow(a.get_right(), b.get_left(), buff=0.1)
diagram = VGroup(a, arrow, b).arrange(RIGHT, buff=0.5)
```

### Info panel (title + content)
```python
title = Text("Key Concept", font_size=40).to_edge(UP)
content = VGroup(
    MathTex(r"f(x) = x^2"),
    Text("This is a parabola"),
).arrange(DOWN, buff=0.3).move_to(ORIGIN)

self.play(Write(title))
self.play(FadeIn(content))
```

### Grid of colored squares (data visualization)
```python
def colored_square(value, vmin, vmax):
    t = (value - vmin) / (vmax - vmin)
    color = interpolate_color(BLUE, RED, t)
    return Square(side_length=0.5, fill_color=color, fill_opacity=0.8)

data = [[1, 3, 2], [4, 6, 5], [7, 2, 9]]
grid = VGroup(*[
    VGroup(*[colored_square(v, 1, 9) for v in row]).arrange(RIGHT, buff=0.05)
    for row in data
]).arrange(DOWN, buff=0.05)
```

## Regrouping By Invariant

Extracted from algebra and Burnside-style sources: first show raw objects, then reorganize them by an invariant or symmetry class.

```python
groups = VGroup(
    VGroup(items[i] for i in index_group)
    for index_group in [[0], [1, 2, 4, 8], [3, 6, 9, 12]]
)

groups.target = groups.generate_target()
for group in groups.target:
    group.arrange(RIGHT, buff=0.25)
groups.target.arrange(RIGHT, buff=0.5)

self.play(MoveToTarget(groups, path_arc=45 * DEGREES))
```

Use this when:

- raw ordering hides structure
- you want orbit classes, residue classes, or search partitions to become visible
- counting only makes sense after regrouping

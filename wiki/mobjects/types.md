---
title: Mobject Types — VGroup, VMobject, Group
manim_module: manim.mobject.types
related: [_overview.md, geometry.md, patterns/grouping.md]
---

# Mobject Types

## VGroup

The workhorse container. Groups multiple VMobjects and treats them as one.

```python
circle = Circle()
square = Square()
group = VGroup(circle, square)

# Manipulate as one
group.shift(RIGHT)
group.scale(2)
group.set_color(BLUE)
group.arrange(RIGHT, buff=0.5)   # auto-position children
```

### arrange

Automatically positions children in a line.

```python
dots = VGroup(*[Dot() for _ in range(5)])
dots.arrange(RIGHT, buff=0.3)         # horizontal row
dots.arrange(DOWN, buff=0.3)          # vertical column
dots.arrange(RIGHT, center=False)     # left-align
dots.arrange(RIGHT, aligned_edge=DOWN) # bottom-align

# 2D grid:
rows = VGroup(*[
    VGroup(*[Dot() for _ in range(4)]).arrange(RIGHT)
    for _ in range(3)
]).arrange(DOWN)
```

### Indexing

```python
group[0]         # first element
group[-1]        # last element
group[1:3]       # slice (returns VGroup)
group[::2]       # every other
```

### Adding / Removing

```python
group.add(new_obj)
group.remove(obj)
group.submobjects   # list of all direct children
```

## Group

Like VGroup but for mixed types (including non-VMobjects like ImageMobject).

```python
image = ImageMobject("photo.png")
caption = Text("Caption")
group = Group(image, caption)
```

## VMobject

Base class for all vector-based objects. Use directly when creating custom shapes.

```python
class CustomShape(VMobject):
    def construct_path(self):
        self.set_points_as_corners([
            LEFT, UP, RIGHT, DOWN, LEFT
        ])
```

**Important methods**:
```python
mob.get_num_points()
mob.get_all_points()
mob.get_anchors()          # bezier anchor points
mob.get_points_defining_boundary()
mob.is_closed()
mob.close_path()
```

## VDict

A dictionary-like VGroup where items have string keys.

```python
vdict = VDict({
    "circle": Circle(),
    "text": Text("hello"),
})
vdict["circle"].set_color(BLUE)
```

## Practical Patterns

### Arrange a list of equations
```python
equations = VGroup(
    MathTex(r"x + y = 5"),
    MathTex(r"2x - y = 1"),
    MathTex(r"x = 2, y = 3"),
).arrange(DOWN, aligned_edge=LEFT, buff=0.4)
```

### Nested groups for animation
```python
title = Text("Title").to_edge(UP)
content = VGroup(
    VGroup(Circle(), MathTex("circle")).arrange(RIGHT),
    VGroup(Square(), MathTex("square")).arrange(RIGHT),
).arrange(DOWN, buff=0.5)

# Animate title first, then content
self.play(Write(title))
self.play(LaggedStart(*[FadeIn(row) for row in content], lag_ratio=0.3))
```

### Grid layout
```python
n_rows, n_cols = 3, 4
grid = VGroup(*[
    VGroup(*[
        Circle(radius=0.3, color=random_bright_color())
        for _ in range(n_cols)
    ]).arrange(RIGHT, buff=0.2)
    for _ in range(n_rows)
]).arrange(DOWN, buff=0.2)
```

### Quick cleanup
```python
# Remove all current objects
self.play(*[FadeOut(mob) for mob in self.mobjects])
# or:
self.clear()  # instant remove
```

### Group copy for transform effects
```python
original = VGroup(circle, label)
copy_for_transform = original.copy()
# ... transform copy while keeping original
```

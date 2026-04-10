---
title: SVG and Image Mobjects
manim_module: manim.mobject.svg, manim.mobject.image
related: [_overview.md, types.md]
---

# SVG and Image Mobjects

## SVGMobject

Load an SVG file as a Manim mobject.

```python
svg = SVGMobject("path/to/file.svg")
svg.scale(2)
svg.set_color(BLUE)
```

**Path resolution**: by default looks relative to the script location. For absolute paths use full path.

**Color**: by default inherits the SVG colors. To override:
```python
svg.set_color(WHITE)           # all paths
svg.set_stroke(WHITE, width=2)
svg.set_fill(BLUE, opacity=0.8)
```

**Submobjects**: each SVG path becomes a submobject:
```python
svg[0].set_color(RED)     # first path
svg[1].set_color(BLUE)    # second path
```

## ImageMobject

Display a raster image (PNG, JPG).

```python
img = ImageMobject("path/to/image.png")
img.scale(3)
img.move_to(ORIGIN)
```

**Opacity**:
```python
img.set_opacity(0.5)
```

## Practical Patterns

### Logo animation
```python
logo = SVGMobject("logo.svg")
logo.move_to(ORIGIN)
self.play(DrawBorderThenFill(logo), run_time=3)
```

### Annotating an image
```python
image = ImageMobject("diagram.png").scale(4)
arrow = Arrow(RIGHT * 3, RIGHT * 1.5, color=YELLOW)
label = Text("Key region").next_to(arrow.get_start(), RIGHT)
self.add(image)
self.play(GrowArrow(arrow), Write(label))
```

### SVG as a shape template
```python
star = SVGMobject("star.svg")
self.play(
    LaggedStart(
        *[
            DrawBorderThenFill(star.copy().move_to(pos))
            for pos in [LEFT * 2, ORIGIN, RIGHT * 2]
        ],
        lag_ratio=0.3,
    )
)
```

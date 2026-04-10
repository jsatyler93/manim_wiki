---
title: Frame Mobjects
manim_module: manim.mobject.frame
related: [_overview.md, geometry.md, ../camera/moving_camera.md]
---

# Frame Mobjects

This page covers full-screen and screen-framing helpers used for layout and overlays.

## Useful Classes

- `FullScreenRectangle`
- `ScreenRectangle`

## FullScreenRectangle

Good for backgrounds, fades, and darkened overlays.

```python
bg = FullScreenRectangle(fill_color=BLACK, fill_opacity=1, stroke_width=0)
```

## ScreenRectangle

Useful for frame mocks, inset callouts, or indicating a viewport region.

```python
screen = ScreenRectangle(height=4)
screen.set_stroke(WHITE, 2)
```

## Common Uses

- title-card backgrounds
- vignette or spotlight overlays
- framing sub-scenes or mock screens

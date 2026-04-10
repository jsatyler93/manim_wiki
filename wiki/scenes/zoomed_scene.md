---
title: ZoomedScene
manim_module: manim.scene.zoomed_scene
related: [_overview.md, moving_camera_scene.md]
---

# ZoomedScene

Provides a picture-in-picture zoomed window panel alongside the main scene.

## Basic Usage

```python
from manim import *

class ZoomedExample(ZoomedScene):
    def __init__(self, **kwargs):
        ZoomedScene.__init__(
            self,
            zoom_factor=3,
            zoomed_display_height=3,
            zoomed_display_width=3,
            image_frame_stroke_width=2,
            zoomed_camera_config={
                "default_frame_stroke_width": 3,
                "background_opacity": 1,
            },
            **kwargs
        )

    def construct(self):
        dot = Dot().shift(UL)
        image = ImageMobject("some_image.png")
        self.add(image, dot)

        # Activate the zoom
        self.activate_zooming(animate=True)

        # Move zoom window to the dot
        self.play(self.zoomed_camera.frame.animate.move_to(dot))
        self.wait(2)
```

## Key Properties

```python
self.zoomed_camera           # the zoom camera
self.zoomed_camera.frame     # the viewfinder rectangle
self.zoomed_display          # the display panel showing zoomed view
```

## Activating the Zoom

```python
self.activate_zooming(animate=False)  # instant
self.activate_zooming(animate=True)   # animated activation
```

## Moving the Zoomed Frame

```python
# Focus on a specific point
self.play(self.zoomed_camera.frame.animate.move_to(target_point))

# Follow a moving object
self.zoomed_camera.frame.add_updater(
    lambda m: m.move_to(dot.get_center())
)
```

## Configuration Parameters

```python
ZoomedScene(
    zoom_factor=3,                    # how much zoom
    zoomed_display_height=3,          # panel height
    zoomed_display_width=3,           # panel width
    zoomed_display_center=None,       # panel position (default: lower right)
    image_frame_stroke_width=2,       # border of the zoomed area in main scene
)
```

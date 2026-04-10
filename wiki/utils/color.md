---
title: Colors
manim_module: manim.utils.color
3b1b_equivalent: manimlib.constants (same color names)
related: [rate_functions.md, ../mobjects/_overview.md]
---

# Colors

## Built-in Color Constants

Manim provides a rich set of named colors. All available via `from manim import *`.

### Primary Colors
```python
RED         # #FC6255
GREEN       # #58C4DD
BLUE        # #58C4DD
YELLOW      # #FFFF00
ORANGE      # #FF862F
PURPLE      # #9A72AC
WHITE       # #FFFFFF
BLACK       # #000000
GREY        # #888888 (also GRAY)
```

### Color Shades (A=lightest, E=darkest)
```python
RED_A, RED_B, RED_C, RED_D, RED_E
BLUE_A, BLUE_B, BLUE_C, BLUE_D, BLUE_E
GREEN_A, GREEN_B, GREEN_C, GREEN_D, GREEN_E
YELLOW_A, YELLOW_B, YELLOW_C, YELLOW_D, YELLOW_E
ORANGE_A ... ORANGE_E
PURPLE_A ... PURPLE_E
GREY_A ... GREY_E  (also GRAY_A ... GRAY_E)
TEAL_A ... TEAL_E
PINK, LIGHT_PINK
GOLD_A ... GOLD_E
MAROON_A ... MAROON_E
```

### Special
```python
TRANSPARENT  # fully transparent
PURE_RED, PURE_GREEN, PURE_BLUE   # exact #FF0000 etc.
DARK_BLUE, DARK_BROWN, DARK_GREY
LIGHT_GREY, LIGHT_BROWN
```

## Using Colors

```python
obj.set_color(BLUE)
obj.set_color(BLUE_D)               # darker shade
obj.set_fill(BLUE, opacity=0.5)
obj.set_stroke(WHITE, width=2)

# Hex color
obj.set_color("#FF5733")

# ManimColor from hex
from manim import ManimColor
custom = ManimColor("#4A90D9")
```

## Color Gradient

```python
from manim import color_gradient, interpolate_color

# Gradient across a list of colors
palette = color_gradient([BLUE, GREEN, YELLOW], 10)  # 10 steps

# Interpolate between two colors
mid = interpolate_color(BLUE, RED, 0.5)  # purple-ish

# Apply gradient to mobject submobjects
for mob, color in zip(group, color_gradient([RED, BLUE], len(group))):
    mob.set_color(color)
```

## 3b1b Color Conventions

From examining the 3b1b source code:

```python
# Math variable colors (3b1b style)
# Variables: BLUE, RED
# Results/highlights: YELLOW
# Secondary: GREEN, TEAL
# Background: DARK_GREY, BLACK

# Common pairings:
# Earth/water: BLUE
# Sun/energy: YELLOW
# Positive: GREEN
# Negative/error: RED
# Neutral: GREY
```

## text-to-color (t2c)

Apply colors to specific substrings in Text/MathTex:

```python
Text("red blue green", t2c={"red": RED, "blue": BLUE, "green": GREEN})

MathTex(r"E = mc^2", t2c={"E": YELLOW, "m": RED, "c": BLUE})
```

## random_bright_color / random_color

```python
from manim import random_bright_color, random_color
obj.set_color(random_bright_color())
```

## Color List Pattern (3b1b style)

Cycle through colors for multiple objects:

```python
colors = [BLUE, RED, GREEN, YELLOW, PURPLE, ORANGE]

for i, obj in enumerate(objects):
    obj.set_color(colors[i % len(colors)])
```

## Background Color

```python
config.background_color = DARK_GREY  # global config
# or in a scene:
self.camera.background_color = "#1C1C1C"
```

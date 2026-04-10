---
title: LaTeX / TeX Templates
manim_module: manim.utils.tex_templates
related: [../mobjects/text_and_tex.md]
---

# TeX Templates

Control which LaTeX packages and preamble are used when rendering `MathTex` and `Tex`.

## Default Behavior

By default, Manim uses a minimal LaTeX preamble. Most standard math symbols work without configuration.

## Custom Template

```python
from manim import TexTemplate

my_template = TexTemplate()
my_template.add_to_preamble(r"\usepackage{physics}")
my_template.add_to_preamble(r"\usepackage{amsmath}")

eq = MathTex(r"\dv{f}{x}", tex_template=my_template)
```

## TexTemplateLibrary

Pre-built templates for common use cases:

```python
from manim import TexTemplateLibrary

# Simple template (minimal packages)
eq = MathTex(r"x^2", tex_template=TexTemplateLibrary.simple)

# ctex (for Chinese characters)
eq = Tex("你好", tex_template=TexTemplateLibrary.ctex)
```

## Common Packages to Add

```python
template = TexTemplate()
template.add_to_preamble(r"""
\usepackage{amsmath}
\usepackage{amssymb}
\usepackage{physics}
\usepackage{bm}
\usepackage{mathrsfs}
""")
```

## Setting Global Template

```python
# Apply to all Tex/MathTex in the scene
MathTex.set_default(tex_template=my_template)
```

## Useful Physics Package Shortcuts

If using `\usepackage{physics}`:

```python
MathTex(r"\dv{f}{x}")          # derivative
MathTex(r"\pdv{f}{x}")         # partial derivative
MathTex(r"\grad f")            # gradient
MathTex(r"\curl \vec{F}")      # curl
MathTex(r"\div \vec{F}")       # divergence
MathTex(r"\ket{\psi}")         # Dirac bra-ket
MathTex(r"\bra{\phi}")
MathTex(r"\braket{\phi|\psi}")
```

## Font Size

```python
MathTex(r"f(x)", font_size=72)  # large
MathTex(r"f(x)", font_size=24)  # small
# Default is 48
```

## Troubleshooting LaTeX

If LaTeX rendering fails:
1. Check that LaTeX is installed: `latex --version`
2. Test the LaTeX string outside Manim
3. Escape backslashes with raw strings: `r"\frac{1}{2}"` not `"\\frac{1}{2}"`
4. Check for missing packages — add them via `TexTemplate`

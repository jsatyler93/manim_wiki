---
title: Capability Catalog - What Can Be Built
related: [../_index.md, physics_simulation.md, fractals_and_shaders.md, fourier_signals.md, 3d_and_geometry.md, data_and_ml.md, linear_algebra.md, complex_analysis.md, probability_stats.md, calculus.md, abstract_algebra.md, topology.md, combinatorics_and_information.md, number_theory.md, concept_expansion_map.md, concept_inventory_generated.md]
---

# Capability Catalog

Extracted from **12 years** of 3Blue1Brown source code (2015-2026), now indexed both by capability and by concept.
Each page shows what's been done and how to replicate it in Manim Community Edition.

## The Full Catalog

| Page | What Can Be Built |
|------|-------------------|
| [[physics_simulation]] | Pendulums, SIR epidemics, colliding blocks, Galton board, springs |
| [[fractals_and_shaders]] | Newton fractals, Mandelbrot, holomorphic dynamics (GPU shaders) |
| [[fourier_signals]] | Rotating vectors, Fourier series, convolutions, wave decomposition |
| [[3d_and_geometry]] | Wave machines, spheres, hairy ball, stereographic projections |
| [[data_and_ml]] | Neural networks, transformer attention, word embeddings |
| [[linear_algebra]] | Basis vectors, matrix transforms, eigenvalues, diagonalization |
| [[complex_analysis]] | Riemann zeta, complex plane mapping, winding numbers |
| [[probability_stats]] | CLT, Galton board, Bayes theorem, binomial distributions |
| [[calculus]] | Riemann rectangles, tangent-line motion, differential equations, Laplace intuition |
| [[abstract_algebra]] | Roots and coefficients, symmetric polynomials, group actions, symmetry |
| [[topology]] | Inscribed-square loops, tangent vector fields, stereographic bridges |
| [[combinatorics_and_information]] | Binary state spaces, Hamming grids, Wordle entropy, puzzle search |
| [[number_theory]] | Prime spirals, sequence dynamics, arithmetic point clouds |

## Reference-First Reading Paths

The catalog is concept-first, but the library you will actually use is the Manim Community reference.

Use this reading order when you want code that maps cleanly onto the official API:

- dynamics and simulations:
  - `[[physics_simulation]]`
  - `[[calculus]]`
  - then `[[../animations/updaters]]`, `[[../mobjects/value_tracker]]`, `[[../animations/movement]]`

- plane-based math and transforms:
  - `[[linear_algebra]]`
  - `[[complex_analysis]]`
  - `[[topology]]`
  - then `[[../mobjects/graphing]]`, `[[../scenes/vector_scene]]`, `[[../scenes/linear_transformation_scene]]`, `[[../animations/transform]]`

- probability, data, and structured layouts:
  - `[[probability_stats]]`
  - `[[data_and_ml]]`
  - then `[[../mobjects/table]]`, `[[../mobjects/matrix]]`, `[[../mobjects/text_and_tex]]`, `[[../animations/numbers]]`

- 3D geometry:
  - `[[3d_and_geometry]]`
  - `[[topology]]`
  - then `[[../scenes/three_d_scene]]`, `[[../camera/three_d_camera]]`, `[[../mobjects/three_d]]`

- fields and flows:
  - `[[physics_simulation]]`
  - `[[calculus]]`
  - `[[linear_algebra]]`
  - then `[[../mobjects/vector_field]]`, `[[../animations/movement]]`

## Concept-First Expansion

Use these pages before deep-reading source files:

- [[concept_expansion_map]] - curated view of the strongest concepts to mine next
- [[concept_inventory_generated]] - generated low-token inventory of the full repo by concept

## How To Use This Catalog Well

- Start here when you know the mathematical idea but not yet the Manim class.
- Jump from a catalog page into the related API pages before writing code.
- Use `patterns/` when the same storytelling move appears across multiple topics.
- Treat the official Manim reference as the canonical source for names and signatures, and this vault as the specialized interpretation layer.

## Source Coverage Snapshot

The older year-by-year view is still useful as a source map, but it should not drive ingestion priority.

| Year | Representative Topics |
|------|-----------------------|
| 2015 | Pythagorean theorem, complex multiplication, Euler formula, binary counting |
| 2016 | Brachistochrone, linear algebra (EOLA), Hilbert curve, Towers of Hanoi, Riemann zeta |
| 2017 | Essence of Calculus, neural networks, high-dimensional geometry, crypto |
| 2018 | Fourier transform, winding number, quaternions, probability/EOP |
| 2019 | Differential equations, colliding blocks, Bayes, spirals |
| 2020 | Hamming codes, SIR epidemic model, COVID/contact tracing, chess |
| 2021 | Newton fractal, holomorphic dynamics, matrix exponential, quick eigenvalues |
| 2022 | Convolutions, Wordle, Fourier on piano music, quintic equations, Galois |
| 2023 | CLT, Galton board, optics/waves, Gaussian integral, convolutions 2 |
| 2024 | Transformer attention, hologram diffraction, inscribed rectangle, eigenvalue tricks |
| 2025 | Laplace transform, Grover visuals, colliding blocks v2, cosmic distance |
| 2026 | Hairy ball theorem, monthly puzzles, conformal maps, print gallery |

## Technique Tags

Search these tags across catalog pages:

- `#shader` - GPU-rendered fractals and fields
- `#physics` - differential equations, particle simulation
- `#3d` - ThreeDScene, surfaces, camera orbiting
- `#updaters` - ValueTracker-driven dynamic animations
- `#custom-animation` - Animation subclasses with custom `interpolate()`
- `#scipy` - FFT, numerical integration, ODE solving
- `#svg-import` - custom SVG assets
- `#data-driven` - external data files, text books
- `#parametric` - ParametricFunction, rotating vector chains
- `#interactive` - InteractiveScene (3b1b only, no community equivalent)

## Inventory Workflow

- Refresh generated concept inventory: `python wiki/tools/build_3b1b_concept_inventory.py`
- Use [[concept_inventory_generated]] to find broad concept coverage
- Use [[concept_expansion_map]] to decide which source files deserve full ingestion

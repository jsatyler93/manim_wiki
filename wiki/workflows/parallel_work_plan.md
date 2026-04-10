---
title: Parallel Work Plan
related: [_overview.md, repo_local_policy.md, scene_build_workflow.md, ../catalog/concept_expansion_map.md, ../sources/manim_reference_map.md]
---

# Parallel Work Plan

This note defines disjoint workstreams so multiple agents can improve the vault without stepping on each other.

## Critical Path

Local priority:

1. official-reference-aligned API layer
2. camera and scene crosswalks
3. tighter links between official docs and concept pages

These pages should be treated as the current main-thread ownership area:

- `camera/`
- `scenes/`
- `sources/manim_reference_map.md`
- root navigation files only when required for integration

## Active Ownership

### Main Thread - In Progress

Owned now by the current Codex session:

- `camera/`
- `scenes/vector_scene.md`
- `scenes/linear_transformation_scene.md`
- `mobjects/vector_field.md`
- `mobjects/table.md`
- `mobjects/frame.md`
- `animations/rotation.md`
- `animations/numbers.md`
- `utils/_overview.md`
- `sources/manim_reference_map.md`
- `catalog/topology.md`
- `catalog/abstract_algebra.md`
- `catalog/combinatorics_and_information.md`
- `catalog/number_theory.md`
- `catalog/complex_analysis.md`
- `catalog/calculus.md`
- `catalog/physics_simulation.md`
- `catalog/fourier_signals.md`
- `catalog/data_and_ml.md`
- `catalog/linear_algebra.md`
- `catalog/3d_and_geometry.md`
- `catalog/fractals_and_shaders.md`
- `patterns/3b1b_extracted.md`

Current focus:

1. finish high-value specialized concept extraction from `manim_3b1b`
2. keep API/reference pages usable
3. keep root navigation coherent
4. deepen the remaining capability-heavy catalog pages with higher-level reusable patterns
5. keep the plan readable even though work is currently single-threaded

### Open For Parallel Agents

Safe to claim now:
 
No major high-value concept lane is still open.
Future work should be refinement, cross-linking, or new-source ingestion rather than first-pass gap filling.
At the moment, no other agent is assumed to be active, but this file should still reflect live ownership in case future collaboration starts.

## API/Reference Backlog

These are the next highest-value API/reference pages after the initial camera work:

1. `scenes/vector_scene.md`
2. `scenes/linear_transformation_scene.md`
3. `mobjects/vector_field.md`
4. `mobjects/table.md`
5. `mobjects/frame.md`
6. `animations/rotation.md`
7. `animations/numbers.md`
8. `utils/_overview.md`

These pages are parallel-safe with concept mining, but should stay in the API/reference lane.

## Parallel Workstreams

### Workstream A: Probability And Statistics

- ownership:
  - `catalog/probability_stats.md`
  - related source notes under `projects/` if needed
- likely sources:
  - `_2018/eop/chapter1/morph_brick_row_into_histogram.py`
  - `_2018/eop/chapter1/area_model_bayes.py`
  - `_2018/eop/reusables/coin_stacks.py`

### Workstream B: Calculus

- ownership:
  - `catalog/calculus.md`
  - `patterns/coordinate_systems.md` only if a new pattern truly belongs there
  - `patterns/updater_patterns.md` if state-evolution patterns become reusable beyond calculus
- likely sources:
  - `_2017/eoc/chapter1.py`
  - `_2017/eoc/chapter2.py`
  - `_2019/diffyq/part1/phase_space.py`
  - `_2019/diffyq/part1/pendulum.py`
  - `_2019/diffyq/part3/discrete_case.py`
  - `_2025/laplace/derivatives.py`
  - `_2025/laplace/integration.py`

### Workstream C: Topology

- ownership:
  - `catalog/topology.md`
  - `patterns/coordinate_systems.md` only for reusable constraint-on-curve or projection patterns
- likely sources:
  - `_2024/inscribed_rect/loops.py`
  - `_2024/inscribed_rect/helpers.py`
  - `_2026/hairy_ball/spheres.py`
  - `_2026/hairy_ball/model3d.py`
  - `_2026/print_gallery/conformal_maps.py`

### Workstream D: Abstract Algebra

- ownership:
  - `catalog/abstract_algebra.md`
  - `patterns/grouping.md` only if a reusable permutation/grouping pattern emerges
- likely sources:
  - `_2022/quintic/roots_and_coefs.py`
  - `_2022/quintic/polynomial_baisics.py`
  - `_2022/quintic/cubic.py`
  - `_2022/galois/groups.py`
  - `_2025/guest_videos/burnside.py`

### Workstream E: Combinatorics And Information

- ownership:
  - `catalog/combinatorics_and_information.md`
  - `patterns/scene_structure.md` only for reusable search-space presentation patterns
- likely sources:
  - `_2015/counting_in_binary.py`
  - `_2020/hamming.py`
  - `_2022/wordle/scenes.py`
  - `_2022/wordle/simulations.py`
  - `_2026/monthly_mindbenders/subsets.py`
  - `_2026/monthly_mindbenders/strings.py`

### Workstream F: Number Theory

- ownership:
  - `catalog/number_theory.md`
  - `patterns/3b1b_extracted.md` only for durable arithmetic-visualization patterns
- likely sources:
  - `_2016/zeta.py`
  - `_2019/aliquot.py`
  - `_2019/spirals.py`
  - `_2023/numberphile/prime_race.py`
  - `_2025/zeta/play.py`

### Workstream G: Complex Analysis

- ownership:
  - `catalog/complex_analysis.md`
  - `patterns/coordinate_systems.md` only for reusable complex-plane mapping patterns
- likely sources:
  - `_2015/complex_multiplication_article.py`
  - `_2018/holomorphic.py`
  - `_2018/WindingNumber.py`
  - `_2018/WindingNumber_G.py`
  - `_2019/diffyq/part4/complex_functions.py`
  - `_2026/print_gallery/conformal_maps.py`

## Coordination Rules

- One workstream owns one main destination page.
- Avoid editing `_index.md`, `_overview.md`, or `_schema.md` from side work unless integration requires it.
- If a source file deserves a temporary scratch note, place it under `projects/` or use a source-note template.
- Merge durable knowledge into its destination page, not into ad hoc files.

## Recommended Parallel Order

To reduce collisions between concept contributors:

1. abstract algebra
2. combinatorics and information
3. number theory
4. complex analysis
5. topology
6. calculus

## Integration Order

1. finish local critical-path API/reference work
2. pull in completed parallel concept expansions
3. update navigation only after content exists

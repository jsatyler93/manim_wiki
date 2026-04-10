---
title: Combinatorics, Search, and Information
tags: [#data-driven, #updaters, #custom-animation]
source_files:
  - _2015/counting_in_binary.py
  - _2020/hamming.py
  - _2022/wordle/scenes.py
  - _2022/wordle/simulations.py
  - _2026/monthly_mindbenders/subsets.py
  - _2026/monthly_mindbenders/strings.py
related: [_overview.md, probability_stats.md, data_and_ml.md, ../mobjects/table.md, ../mobjects/text_and_tex.md, ../patterns/grouping.md, ../patterns/scene_structure.md]
---

# Combinatorics, Search, and Information

The repo is strong at state spaces, discrete structure, and information-reduction visuals.
Its deeper pattern is to turn invisible search spaces into manipulable visual objects: bits, grids, subset families, pattern matrices, endpoint joins, and candidate-pruning processes.

---

## 1. Binary And Discrete State Displays

Source family: `_2015/counting_in_binary.py`, `_2025/grover/state_vectors.py`

```python
def set_bits(group, value):
    for mob, bit in zip(group, f"{value:08b}"):
        mob.set_value(int(bit))
```

This underlies binary counting, registers, code words, and quantum-basis displays.

---

## 2. Grid-Based Constraint Reasoning

Source: `_2020/hamming.py`

```python
cells = VGroup(*[Square(side_length=0.4) for _ in range(16)]).arrange_in_grid(4, 4, buff=0.08)
```

Grids plus selective highlights make parity checks and combinatorial constraints legible.

---

## 3. Search-Space Reduction With Possibility Sets

Source: `_2022/wordle/scenes.py`

```python
possibilities = get_possible_words(guess, pattern, possibilities)
entropy = entropy_of_distributions(get_weights(possibilities, priors))
```

The reusable idea is:

- show a hypothesis space
- apply one observation
- visibly shrink the remaining candidate set

---

## 4. Pattern Matrices As Precomputed Search Infrastructure

Source: `_2022/wordle/simulations.py`

One of the strongest ideas in the repo is not a visible scene object, but a computational backbone used to support the scene.

```python
def generate_pattern_matrix(words1, words2):
    equality_grid = np.zeros((nw1, nw2, nl, nl), dtype=bool)
    # green pass
    # yellow pass
    pattern_matrix = np.dot(full_pattern_matrix, (3**np.arange(nl)).astype(np.uint8))
    return pattern_matrix
```

High-level lesson:

- if a visual explanation needs many repeated comparisons, precompute the combinatorial relation once
- store it compactly
- make the scene about interpreting search structure rather than recomputing it live

This pattern generalizes to:

- puzzle solvers
- coding theory
- state filtering
- search demos

---

## 5. Entropy As A Scene Design Principle

Source: `_2022/wordle/simulations.py`

The repo uses entropy to motivate why one move is more informative than another.

```python
from scipy.stats import entropy

def safe_log2(x):
    return math.log2(x) if x > 0 else 0
```

The key reusable narrative:

- current uncertainty is a visible object
- each move partitions the remaining state space
- better moves are the ones that induce more informative partitions

That is a broad design pattern for algorithmic explanation, not just a Wordle trick.

---

## 6. Equal-Sum Collision Search

Source: `_2026/monthly_mindbenders/subsets.py`

The subsets file turns an existence statement into a visible search over subset sums.

```python
def find_a_match(group):
    sums_to_subsets = dict()
    subsets = it.chain(*(it.combinations(values, n) for n in range(len(values))))
    for subset in subsets:
        sub_sum = sum(subset)
        if sub_sum in sums_to_subsets:
            return match
        sums_to_subsets[sub_sum] = subset
```

High-level knowledge:

- generate candidate subsets
- map each candidate to an invariant
- detect collisions
- visualize the collision as the proof pivot

This is a general puzzle-video pattern.

---

## 7. Reorganize Before Explaining

Source: `_2026/monthly_mindbenders/subsets.py`

The scene first samples from a large grid, then reorganizes selected objects into a cleaner layout before reasoning about them.

That is an important reusable rule:

- sampling layout is good for showing origin
- organized layout is better for argument structure

Switch layouts when the reasoning task changes.

---

## 8. Join Operations As Connectivity Dynamics

Source: `_2026/monthly_mindbenders/strings.py`

The strings file models repeated joins of endpoints into longer chains or loops.

High-level pattern:

- each piece has endpoints and internal identity
- local join operations alter global connectivity
- the visualization should preserve piece identity while connectivity evolves

This is useful for:

- graph-process explanations
- connectivity puzzles
- constructive proofs
- DSU-like merge narratives

---

## 9. Deep Combinatorics Patterns Extracted

- precompute expensive relation tables when the scene will query them many times
- make uncertainty visible as a candidate set, not just a number
- use entropy or partition quality to motivate decisions
- search for collisions by mapping candidates to invariant values
- reorganize objects when moving from sampling to proof
- treat joins and merges as evolving connectivity, not just geometry

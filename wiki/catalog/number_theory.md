---
title: Number Theory and Sequences
tags: [#parametric, #data-driven]
source_files:
  - _2016/zeta.py
  - _2019/spirals.py
  - _2019/aliquot.py
  - _2023/numberphile/prime_race.py
related: [_overview.md, complex_analysis.md, combinatorics_and_information.md, ../mobjects/graphing.md, ../patterns/grouping.md, ../patterns/coordinate_systems.md]
---

# Number Theory and Sequences

Number theory appears in the repo as arithmetic point clouds, iterative sequences, factor-based layouts, and comparative races.
The deeper pattern is to make arithmetic structure visible by choosing a deterministic placement rule and then letting number-theoretic properties control color, grouping, or motion.

---

## 1. Prime And Integer Scatter On Spirals

Source: `_2019/spirals.py`

```python
points = [
    np.array([scale * np.sqrt(n) * np.cos(n), scale * np.sqrt(n) * np.sin(n), 0])
    for n in range(1, n_max + 1)
]
```

The visual payoff comes from deterministic placement followed by arithmetic coloring.

High-level pattern:

- map every integer to a point by one fixed rule
- do not pre-separate primes or special values
- let the arithmetic structure emerge from the placement

---

## 2. Factor Geometry

Source: `_2019/aliquot.py`

`aliquot.py` uses factor rectangles built from dot arrays.

```python
def get_all_factor_rectangles(dot_group):
    n = len(dot_group)
    factors = get_factors(n)
    result = VGroup()
    for k in factors:
        group = dot_group.copy()
        group.arrange_in_grid(n_rows=k, buff=SMALL_BUFF)
        result.add(group)
    return result
```

This is a strong number-theory visualization pattern:

- represent an integer as a population of dots
- rearrange the same dots into factor-compatible grids
- use geometry to reveal divisibility structure

This works well for divisors, aliquot sums, and amicable-number stories.

---

## 3. Sequence Dynamics

Source: `_2019/aliquot.py`

Number-theory scenes get stronger when each iterate is shown both as a value and as a structural transformation.

High-level rule:

- text alone is too weak
- geometry alone may hide the arithmetic meaning
- pair a numeric sequence with a structural re-layout

That makes iteration feel mathematical instead of purely decorative.

---

## 4. Prime Races As Comparative Count Processes

Source: `_2023/numberphile/prime_race.py`

`prime_race.py` treats number theory as a competition between two count processes.

```python
for p in primes:
    index = int((p % 4) == 3)
    square = Square(side_length=1)
    square.set_fill(colors[index], 0.5)
```

This is useful because the mathematical object is not one number, but a difference of counts over time.

High-level pattern:

- process integers in natural order
- assign each event to a team or residue class
- visualize the lead, deficit, and reversals

---

## 5. Difference Graphs

Source: `_2023/numberphile/prime_race.py`

The second scene turns the race into a graph of cumulative difference.

```python
diff = diffs[-1] + (p % 4 - 2)
graph.set_points_as_corners([
    axes.c2p(i, diff)
    for i, diff in enumerate(diffs)
])
```

This is a good general pattern when arithmetic behavior is about relative advantage:

- translate a discrete event stream into a cumulative difference
- color the curve by sign or magnitude
- make sign changes and long biases visible

---

## 6. Zeta As A Bridge Topic

Source: `_2016/zeta.py`

Zeta belongs partly in complex analysis and partly here.
Its number-theoretic role is to connect integer sums, analytic continuation, and zero distributions.

The high-level reason it belongs in this page:

- it starts from arithmetic
- it grows into geometry on the complex plane
- it shows how number theory can require a more analytic visual language

---

## 7. Deep Number-Theory Patterns Extracted

- choose one deterministic placement rule and let arithmetic structure emerge
- represent divisibility by rearranging the same dots into factor-compatible shapes
- pair iterative sequences with structural layouts, not just labels
- turn residue classes into race participants
- graph cumulative differences when the story is about who leads
- use zeta-style examples to bridge arithmetic and analysis

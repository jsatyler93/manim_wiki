---
title: Probability and Statistics
tags: [#physics, #data-driven, #updaters]
source_files:
  - _2018/eop/ (entire series)
  - _2019/bayes/part1.py
  - _2020/beta/
  - _2023/clt/main.py
  - _2023/clt/galton_board.py
related: [_overview.md, physics_simulation.md, data_and_ml.md, combinatorics_and_information.md, ../mobjects/table.md, ../mobjects/graphing.md, ../animations/numbers.md, ../mobjects/value_tracker.md, ../patterns/scene_structure.md]
---

# Probability and Statistics Visualization

One of the strongest sources in the repo is `_2018/eop/`.
It adds a full visual grammar for probability: segmented area models, grouped outcome tables, coin-flip trees, brick rows, histogram morphs, stack-based tally encodings, and expectation-as-area.

---

## 1. Probability Distribution as Bars

The most common representation: a list of values -> a bar chart.

```python
from manim import *
import numpy as np

def get_distribution_bars(axes, probs, colors=None):
    if colors is None:
        colors = [BLUE] * len(probs)
    bars = VGroup()
    for i, (p, color) in enumerate(zip(probs, colors)):
        bar = Rectangle(
            width=axes.x_axis.unit_size * 0.8,
            height=axes.y_axis.unit_size * p,
            fill_color=color,
            fill_opacity=0.8,
            stroke_width=1,
        )
        bar.move_to(axes.c2p(i, 0), DOWN)
        bars.add(bar)
    return bars
```

For simple distributions, `BarChart` is enough.
For probability-specific morphs, custom rectangles are more flexible.

---

## 2. Segmented Area Model for Discrete Probabilities

Source: `_2018/eop/chapter1/prob_dist_visuals.py`

**What it shows**: a single unit rectangle divided into outcome regions, where width encodes probability.

```python
unit_rect = Rectangle(height=3, width=3)
p_rain = 0.23

rain_rect = unit_rect.copy().stretch(p_rain, 0)
rain_rect.align_to(unit_rect, LEFT)
rain_rect.set_fill(BLUE, opacity=0.7).set_stroke(width=0)

sun_rect = unit_rect.copy().stretch(1 - p_rain, 0)
sun_rect.next_to(rain_rect, RIGHT, buff=0)
sun_rect.set_fill(YELLOW, opacity=0.7).set_stroke(width=0)
```

This is a reusable pattern for forecasts, binary events, categorical priors, and area-based probability explanations.

---

## 3. Grouped Outcome Table for Two Dice

Source: `_2018/eop/chapter1/prob_dist_visuals.py`, `_2018/eop/reusables/dice.py`

**What it shows**: a 6x6 sample space colored by outcome sum, then grouped by diagonals to reveal the distribution.

```python
class TwoDiceTable(VGroup):
    def __init__(self, cell_size=0.6, label_scale=0.7, **kwargs):
        super().__init__(**kwargs)
        colors = color_gradient([RED, ORANGE, YELLOW, GREEN, BLUE, PURPLE], 13)
        cells = VGroup()
        labels = VGroup()
        for i in range(1, 7):
            for j in range(1, 7):
                cell = Square(side_length=cell_size)
                cell.set_fill(colors[i + j], opacity=0.8)
                cell.move_to(i * cell_size * DOWN + j * cell_size * RIGHT)
                label = Integer(i + j).scale(label_scale).move_to(cell)
                cells.add(cell)
                labels.add(label)
        self.add(cells, labels)
```

The key knowledge is structural: group cells by equal sum, not just by row/column.
That makes the distribution visible before any formula appears.

---

## 4. Coin-Flip Tree with Sorted Leaves

Source: `_2018/eop/reusables/coin_flip_tree.py`

**What it shows**: a branching process whose leaves can be sorted by tally instead of raw sequence order.

```python
def build_coin_flip_tree(nb_levels=4, total_width=12, level_height=0.8):
    rows = [[(ORIGIN, 0, ORIGIN)]]
    for level in range(1, nb_levels + 1):
        prev = rows[-1]
        row = []
        dx = total_width / (2 ** level)
        x = -0.5 * total_width + 0.5 * dx
        y = -level_height * level
        for point, tally, parent in prev:
            for increment in [0, 1]:
                leaf = x * RIGHT + y * UP
                row.append((leaf, tally + increment, point))
                x += dx
        rows.append(row)
    return rows
```

The valuable idea is not only the tree itself.
It is the option to reorder leaves by number of heads, bridging sequence space and distribution space.

---

## 5. Brick Row / Binomial Wall

Source: `_2018/eop/reusables/brick_row.py`

**What it shows**: binomial coefficients as contiguous rectangles whose widths equal probability mass.

```python
def get_binomial_row(n, total_width=8, height=1):
    row = VGroup()
    for k in range(n + 1):
        proportion = math.comb(n, k) / (2 ** n)
        rect = Rectangle(
            width=proportion * total_width,
            height=height,
            fill_opacity=1,
            stroke_width=0,
        )
        if len(row) > 0:
            rect.next_to(row, RIGHT, buff=0)
        row.add(rect)
    row.add(SurroundingRectangle(row, buff=0, color=WHITE))
    return row
```

This is one of the cleanest visual bridges from combinatorics to probability:

- each micro-outcome has equal weight
- grouped outcomes merge into wider bars
- Pascal/binomial structure becomes geometric

---

## 6. Morph Brick Row Into Histogram

Source: `_2018/eop/chapter1/morph_brick_row_into_histogram.py`

This file turns one of the repo’s strongest probability ideas into a transformation pattern:

- horizontal mass grouped by combinatorial class
- rotate and separate the pieces
- restack them vertically into histogram bars

```python
self.row = BrickRow(self.level, height=self.bar_width, width=10)
self.bars = OutlineableBars(*[self.row.rects[i] for i in range(self.level + 1)])
```

High-level lesson:

- do not introduce the histogram as an unrelated chart
- derive it from a combinatorial layout the viewer already understands
- use geometric continuity to preserve meaning across representation changes

This is a major pattern for explanatory visualization: morph representation, keep semantics.

---

## 7. Expectation as Area

Source: `_2018/eop/chapter1/area_model_expectation.py`

**What it shows**: expected value as a histogram flattened into a rectangle of equal area.

```python
probabilities = np.array([1/8, 3/8, 3/8, 1/8])
values = np.array([0, 1, 2, 3])

hist = Histogram(probabilities, values, mode="widths", x_scale=5.0, y_scale=1.0)
average = np.dot(probabilities, values)
avg_hist = Histogram(
    probabilities,
    average * np.ones_like(values),
    mode="widths",
    x_scale=5.0,
    y_scale=1.0,
)
```

This is a high-value pattern because it turns `E[X]` into a visible conservation law:
reshape the area, keep the area.

---

## 8. Conditional Probability as Deforming Area

Source: `_2018/eop/chapter1/area_model_bayes.py`

The EOP Bayes file adds a stronger version of the area-model idea than a static rectangle partition.
It explicitly deforms the `B` portion inside the `A` slice to become `P(B | A)`.

```python
rect_A_and_B.target = Rectangle(
    width=p_of_A * sample_space_width,
    height=p_of_B_knowing_A * sample_space_height,
)
```

High-level pattern:

- start from an independence-style rectangular partition
- deform one conditional slice
- keep the global sample space visible
- turn conditional probability into a geometric reallocation, not just a formula rewrite

That is one of the strongest reusable Bayes-explanation patterns in the repo.

---

## 9. Histogram Utility with Non-Uniform Bin Widths

Source: `_2018/eop/reusables/histograms.py`

The EOP histogram helper is stronger than a basic bar chart because it supports:

- widths-mode input
- posts-mode input
- automatic x-mid labels
- outline generation for the whole histogram

```python
class Histogram(VGroup):
    def __init__(self, widths, heights, x_scale=1.0, y_scale=1.0, **kwargs):
        super().__init__(**kwargs)
        posts = np.insert(np.cumsum(widths), 0, 0)
        mids = 0.5 * (posts[:-1] + posts[1:])
        bars = VGroup()
        for width, height, mid in zip(widths, heights, mids):
            bar = Rectangle(width=x_scale * width, height=y_scale * max(height, 0.01))
            bars.add(bar)
        bars.arrange(RIGHT, buff=0, aligned_edge=DOWN)
        self.add(bars)
```

Use this whenever probabilities are encoded as widths or when you want a probability histogram to morph into another area-based object.

---

## 10. Coin Stacks and Tally Glyphs

Source: `_2018/eop/reusables/coin_stacks.py`, `_2018/eop/reusables/upright_coins.py`

The repo also includes a strong microstate-encoding vocabulary:

```python
class CoinStack(VGroup):
    def init_points(self):
        for n in range(self.size):
            coin = self.face(thickness=self.coin_thickness)
            coin.shift(n * self.coin_thickness * UP)
            self.add(coin)

class TallyStack(VGroup):
    def __init__(self, h, t, anchor=ORIGIN, **kwargs):
        self.nb_heads = h
        self.nb_tails = t
```

High-level pattern:

- represent counts with stacked physical tokens, not only numerals
- combine stack geometry with compact text tallies
- preserve heads/tails identity through color and symbol conventions

This is useful when the viewer needs to feel multiplicity, not just read it.

---

## 11. Binomial Distribution -> Central Limit Theorem

Source: `_2023/clt/main.py`

```python
import scipy.stats as stats

def get_binomial_distribution(n, p):
    k_values = np.arange(0, n + 1)
    probs = stats.binom.pmf(k_values, n, p)
    return k_values, probs

def get_normal_approximation(n, p, x_range):
    mu = n * p
    sigma = np.sqrt(n * p * (1 - p))
    x = np.linspace(*x_range, 200)
    y = stats.norm.pdf(x, mu, sigma)
    return x, y
```

This is the later, more analytic counterpart to the earlier EOP brick-row intuition.

---

## 12. Bayes Area Model

Source: `_2019/bayes/part1.py`

**What it shows**: posterior probability as relative area inside a partitioned rectangle.

```python
prior = 0.1
sensitivity = 0.9
false_pos = 0.09

disease_width = rect.get_width() * prior
tp_height = rect.get_height() * sensitivity
healthy_width = rect.get_width() * (1 - prior)
fp_height = rect.get_height() * false_pos
posterior = (disease_width * tp_height) / (
    disease_width * tp_height + healthy_width * fp_height
)
```

This combines naturally with the EOP segmented-area style.

---

## 13. Beta Distribution for Updating Uncertainty

Source: `_2020/beta/`

```python
alpha = ValueTracker(1)
beta_v = ValueTracker(1)

curve = always_redraw(lambda: axes.plot(
    lambda x: stats.beta.pdf(x, alpha.get_value(), beta_v.get_value()),
    x_range=[0.001, 0.999],
    color=BLUE,
))
```

This is the continuous-distribution analogue of the discrete update visuals above.

---

## 14. Deep Probability Patterns Extracted

- segment a unit rectangle when probability should feel like proportion of total area
- group sample-space cells by derived outcome, not by raw event tuple
- reorder tree leaves by tally to bridge branching processes and distributions
- use brick rows when equal-probability microstates must merge into binomial masses
- morph combinatorial layouts into histograms instead of introducing histograms from nowhere
- flatten histograms into equal-area rectangles to explain expectation
- deform area partitions to show conditional probability updates
- use stacked tokens when multiplicity should be felt, not just counted

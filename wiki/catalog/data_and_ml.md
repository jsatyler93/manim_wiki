---
title: Data Visualization and ML
tags: [#data-driven, #updaters, #custom-animation]
source_files:
  - _2024/transformers/attention.py
  - _2024/transformers/helpers.py
  - _2017/nn/part1.py
  - _2017/nn/part2.py
related: [_overview.md, linear_algebra.md, ../mobjects/matrix.md, ../mobjects/table.md, ../mobjects/text_and_tex.md, ../mobjects/value_tracker.md, ../animations/numbers.md, ../patterns/scene_structure.md, ../patterns/updater_patterns.md]
---

# Data Visualization and Machine Learning

---

## 1. Neural Network Diagram (2017)

Source: `_2017/nn/part1.py`

**What it shows**: Layered network with nodes, edges, and activation animations.

```python
from manim import *
import numpy as np

def get_network_diagram(layer_sizes, node_radius=0.2, h_spacing=2.0, v_spacing=0.6):
    """Build a visual neural network."""
    layers = VGroup()
    all_edges = VGroup()

    node_groups = []
    for i, n_nodes in enumerate(layer_sizes):
        layer = VGroup(*[
            Circle(radius=node_radius, fill_opacity=1,
                   fill_color=BLUE_E, stroke_color=WHITE, stroke_width=1)
            for _ in range(n_nodes)
        ])
        layer.arrange(DOWN, buff=v_spacing - node_radius * 2)
        layer.shift(RIGHT * i * h_spacing)
        layers.add(layer)
        node_groups.append(layer)

    # Edges
    for i in range(len(node_groups) - 1):
        for src in node_groups[i]:
            for dst in node_groups[i + 1]:
                edge = Line(
                    src.get_right(), dst.get_left(),
                    stroke_width=0.5, stroke_opacity=0.3, color=WHITE
                )
                all_edges.add(edge)

    all_edges.set_z_index(-1)
    network = VGroup(all_edges, layers)
    network.move_to(ORIGIN)
    return network, node_groups, all_edges


class NeuralNetScene(Scene):
    def construct(self):
        net, nodes, edges = get_network_diagram([4, 6, 6, 3])
        self.play(LaggedStart(
            *[Create(edge) for edge in edges],
            lag_ratio=0.01,
        ))
        self.play(LaggedStart(
            *[GrowFromCenter(node) for layer in nodes for node in layer],
            lag_ratio=0.05,
        ))
```

**Activating a layer** (forward pass animation):
```python
def activate_layer(self, layer_nodes, activations, run_time=1):
    """Color nodes by their activation value."""
    self.play(LaggedStart(*[
        node.animate.set_fill(
            interpolate_color(BLUE_E, YELLOW, act),
            opacity=1,
        )
        for node, act in zip(layer_nodes, activations)
    ], lag_ratio=0.1, run_time=run_time))
```

---

## 2. Transformer Attention (2024)

Source: `_2024/transformers/attention.py`, `helpers.py`

**What it shows**: Attention weights between tokens; word embeddings.

**softmax utility**:
```python
import numpy as np

def softmax(logits, temperature=1.0):
    """Numerically stable softmax."""
    logits = np.array(logits, dtype=float)
    logits -= np.max(logits)   # numerical stability
    exps = np.exp(logits / max(temperature, 1e-10))
    return exps / exps.sum()
```

**Color by value** (positive=blue, negative=red):
```python
def value_to_color(value, min_value=-10, max_value=10):
    """Map scalar → color. Positive = blue, negative = red."""
    alpha = np.clip(abs(value) / max(abs(min_value), abs(max_value)), 0, 1)
    if value >= 0:
        return interpolate_color(BLUE_E, BLUE_B, alpha)
    else:
        return interpolate_color(RED_E, RED_B, alpha)
```

**Matrix × vector product animation**:
```python
def show_matrix_vector_product(self, matrix_mob, vector_mob):
    """Animate each row of matrix dotting with vector."""
    result_entries = []
    for row_i, row in enumerate(matrix_mob.get_rows()):
        # Flash row and vector simultaneously
        self.play(
            row.animate.set_color(YELLOW),
            vector_mob.animate.set_color(YELLOW),
            run_time=0.3,
        )
        # Show result value
        dot_val = np.dot(
            [float(e.get_value()) for e in row],
            [float(e.get_value()) for e in vector_mob],
        )
        result_entries.append(Integer(int(dot_val)))
        self.play(
            row.animate.set_color(WHITE),
            vector_mob.animate.set_color(WHITE),
            run_time=0.2,
        )
    return VGroup(*result_entries).arrange(DOWN)
```

**Text paragraph with word wrapping**:
```python
def get_paragraph(words, line_len=40, font_size=36):
    """Wrap list of words into a Text object with line breaks."""
    lines, line, length = [], [], 0
    for word in words:
        if length + len(word) > line_len and line:
            lines.append(" ".join(line))
            line, length = [], 0
        line.append(word)
        length += len(word) + 1
    if line:
        lines.append(" ".join(line))
    return Text("\n".join(lines), alignment="LEFT", font_size=font_size)
```

**Attention weight visualization**:
```python
def show_attention(self, tokens, weights):
    """Show attention heatmap between tokens."""
    n = len(tokens)
    grid = VGroup()
    for i in range(n):
        for j in range(n):
            w = weights[i][j]
            cell = Square(
                side_length=0.5,
                fill_color=interpolate_color(WHITE, BLUE, w),
                fill_opacity=w,
                stroke_width=0.5,
            )
            cell.move_to(RIGHT * j * 0.5 + DOWN * i * 0.5)
            grid.add(cell)
    grid.move_to(ORIGIN)
    self.play(FadeIn(grid, lag_ratio=0.02))
```

---

## 3. Embedding Space Visualization

Source: `_2024/transformers/embedding.py`

**What it shows**: High-dimensional word vectors projected into 2D/3D.

```python
# Project embeddings to 2D with PCA
from sklearn.decomposition import PCA
import numpy as np

def project_embeddings(embeddings, n_components=2):
    pca = PCA(n_components=n_components)
    return pca.fit_transform(embeddings)

# Show as dots with labels
def show_word_cloud(self, words, embeddings_2d, colors=None):
    dots_and_labels = VGroup()
    for word, (x, y) in zip(words, embeddings_2d):
        dot = Dot(np.array([x, y, 0]) * 3, color=random_bright_color())
        label = Text(word, font_size=20).next_to(dot, UR, buff=0.05)
        dots_and_labels.add(VGroup(dot, label))
    self.play(LaggedStart(
        *[FadeIn(d) for d in dots_and_labels],
        lag_ratio=0.1,
    ))
```

---

## 4. Custom Animation: RandomSampling (2025 Grover)

Source: `_2025/grover/state_vectors.py`

An Animation subclass that cycles through random states — shows quantum superposition visually.

```python
from manim import *
import random

class RandomSampling(Animation):
    """Flicker between random states to suggest superposition."""
    def __init__(self, mobject, samples, weights=None, **kwargs):
        self.samples = samples
        self.weights = weights
        super().__init__(mobject, **kwargs)

    def interpolate(self, alpha):
        if self.weights:
            target = random.choices(self.samples, self.weights)[0]
        else:
            target = random.choice(self.samples)
        self.mobject.become(target)

# Usage: flicker between 0 and 1
bit_zero = Integer(0).scale(2)
bit_one = Integer(1).scale(2)
display = bit_zero.copy()

self.add(display)
self.play(RandomSampling(display, [bit_zero, bit_one], run_time=3))
```

---

## 5. Data Loading Patterns

From `_2024/transformers/helpers.py`:

```python
from pathlib import Path

DATA_DIR = Path("path/to/data/")

def read_book(name="tale_of_two_cities"):
    return Path(DATA_DIR, name).with_suffix(".txt").read_text()

def tokenize(text, vocab_size=1000):
    words = text.lower().split()
    # ... tokenization logic
    return words

# Load and display
text = read_book()
words = text.split()[:50]
paragraph = get_paragraph(words, line_len=35, font_size=28)
self.play(FadeIn(paragraph))
```

---

## Bit Display Pattern (Grover 2025)

```python
class BitString(VGroup):
    """Visual binary number."""
    def __init__(self, value, length=8, buff=SMALL_BUFF):
        super().__init__()
        for bit_char in bin(value)[2:].zfill(length):
            self.add(Integer(int(bit_char)))
        self.arrange(RIGHT, buff=buff)

    def set_value(self, value):
        bits = bin(value)[2:].zfill(len(self))
        for mob, bit in zip(self, bits):
            mob.set_value(int(bit))

# Quantum ket notation
class Ket(Tex):
    def __init__(self, label_mob, scale=1.25, buff=SMALL_BUFF):
        super().__init__(R"| \rangle")
        h = label_mob.height * scale
        self.set_height(h)
        self[0].next_to(label_mob, LEFT, buff)
        self[1].next_to(label_mob, RIGHT, buff)
```

---

## Deep Data And ML Patterns Extracted

The strongest lesson from the neural-net, transformer, embedding, and Grover files is that 3b1b rarely shows ML as a black box. He repeatedly turns abstract arrays into spatial, inspectable objects.

- Arrays become geometry.
  Weight matrices become visible grids, embedding vectors become arrows in idea-space, and attention weights become heatmaps or connection strengths.

- High-dimensional systems are explained through local slices.
  `nn/part1.py` isolates one neuron, one row of a matrix, one digit, or one edge pattern. `embedding.py` isolates a few semantic directions before returning to the larger space.

- Forward-pass storytelling is staged.
  The repo often shows: input example -> activation propagation -> output interpretation -> failure case -> parameter meaning. This is a reusable sequence for any learned system.

- Learning is shown as parameter motion, not hidden code.
  `nn/part2.py` repeatedly turns optimization into visible motion on graphs, surfaces, arrows, and edge colors.

- Large state spaces require aggregation.
  `attention.py`, `embedding.py`, and `grover/state_vectors.py` avoid equal emphasis on every primitive. They summarize with bars, heatmaps, sampled states, and small representative subspaces.

- Symbolic notation is built from the displayed object, not pasted on top.
  `Ket`, `BitString`, and matrix-vector product scenes all derive notation from the underlying visual state.

## Reusable High-Level Moves

- Convert tensors or vectors into geometry before explaining the math.
- Zoom into one row, token, neuron, or basis direction when the full object is too large.
- Show parameter updates as motion in a landscape or as changing edge/weight displays.
- Pair raw examples with abstract summaries: image plus activation, tokens plus attention matrix, state vector plus probability bars.
- Use custom lightweight display classes when the notation should stay synchronized with live values.

## Best Source Files For Future Ingestion

- `_2017/nn/part1.py`
- `_2017/nn/part2.py`
- `_2024/transformers/attention.py`
- `_2024/transformers/embedding.py`
- `_2025/grover/state_vectors.py`

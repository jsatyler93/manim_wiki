---
title: Ingest Pipeline - Scalable Knowledge Generation
type: operating-instructions
---

# Ingest Pipeline

This document tells Claude **how to grow this wiki** systematically without hitting token limits. Read this before ingesting a new source file.

---

## The Three Operations (Karpathy Pattern)

### 1. INGEST - Adding new source knowledge

When given a new `.py` file from `manim_3b1b/`:

```
INGEST PROTOCOL:
1. Read the first 100-150 lines (get class definitions + helpers)
2. Identify:
   - What math/visual topic it covers
   - Any novel classes or helper functions
   - Any techniques not yet in the wiki
3. Route to the right catalog page:
   - Physics? -> catalog/physics_simulation.md
   - Fractals/shaders? -> catalog/fractals_and_shaders.md
   - Fourier/waves/signals? -> catalog/fourier_signals.md
   - 3D geometry? -> catalog/3d_and_geometry.md
   - Neural nets/ML/data? -> catalog/data_and_ml.md
   - Linear algebra? -> catalog/linear_algebra.md
   - Complex analysis? -> catalog/complex_analysis.md
   - Probability/stats? -> catalog/probability_stats.md
   - Calculus? -> catalog/calculus.md
   - Abstract algebra? -> catalog/abstract_algebra.md
   - Topology? -> catalog/topology.md
   - Combinatorics/information? -> catalog/combinatorics_and_information.md
   - Number theory? -> catalog/number_theory.md
4. Add a new section to that catalog page with:
   - Source file reference
   - 3-line description
   - Key code pattern (translated to community edition)
5. Update catalog/_overview.md if a new capability is found
```

**If token limit is near**: Write this to a file instead of in-context:
```
WRITE TO: wiki/INGEST_QUEUE.md
FORMAT:
## Pending: _2019/filename.py
Topic: [one line]
Novelty: [what's new]
Target page: catalog/X.md
Key pattern: [paste first 20 lines]
```
Then continue in the next session by reading `INGEST_QUEUE.md` first.

---

### 2. QUERY - Answering a Manim question

When user asks how to do something:
```
QUERY PROTOCOL:
1. Check wiki/_index.md for the relevant section
2. Read the most specific page (e.g., animations/transform.md)
3. If not found -> check catalog pages for examples
4. If still not found -> check _differences.md for manimgl -> community translation
5. If answer reveals a gap: ADD IT to the relevant page before responding
```

---

### 3. LINT - Periodic wiki health check

Run this when wiki seems stale:
```
LINT PROTOCOL:
1. Check all [[links]] in _index.md -> do the pages exist?
2. For each catalog page, verify: do the referenced source files exist?
3. Scan for outdated API: grep for "ShowCreation" (renamed to "Create")
4. Check: do all high-value concepts have destination pages?
5. Note any orphaned pages (not linked from _index.md)
```

---

## Inventory-First, Concept-First Workflow

Before deep-reading source files, refresh the low-token concept inventory:

```bash
python wiki/tools/build_3b1b_concept_inventory.py
```

Then read:

1. `wiki/catalog/concept_inventory_generated.md`
2. `wiki/catalog/concept_expansion_map.md`
3. Pick the highest-value concept
4. Only then open representative source files

This keeps the system scalable: generated inventory first, curated extraction second.

---

## Ingesting a Full Bucket of Files

If you do need to inspect a whole year or folder efficiently:

```bash
# Step 1: List all files in the bucket
find c:/Users/Admin/manim_skills/manim_3b1b/_2022 -name "*.py" | grep -v __init__

# Step 2: For each file, read just the first 30 lines to classify it
head -30 FILENAME.py

# Step 3: Group by concept, then read the most representative file fully

# Step 4: Write findings to the appropriate catalog page
```

**Batch processing** - when there are many files, use this prompt pattern:
```
Read these files (first 50 lines each) and classify each by concept and novelty:
- _2022/borwein/main.py
- _2022/convolutions/discrete.py
- ...
Return: FILENAME | CONCEPT | NOVELTY (new/known) | TARGET_CATALOG_PAGE
```

---

## Current Coverage Status

| Concept | Status | Notes |
|------|--------|-------|
| Physics/simulation | Good | Pendulum, SIR, Galton, colliding blocks |
| Fractals/shaders | Good | Newton fractal, holomorphic dynamics |
| Fourier/signals | Good | Fourier series, convolutions, wave decomposition |
| 3D geometry | Good | Spheres, wave machines, hairy ball, shadows |
| Linear algebra | Good | EOLA, matrix exp, eigenlecture |
| Complex analysis | Good | Zeta, winding, spirals, conformal maps |
| Probability/stats | Partial | Strong base, but EOP still under-ingested |
| Data and ML | Good | Neural nets, transformers, Grover visuals |
| Calculus | Partial | Destination page exists, needs deeper EoC ingestion |
| Abstract algebra | Partial | Destination page exists, needs Galois/Burnside extraction |
| Topology | Partial | Destination page exists, needs inscribed-rect helper extraction |
| Combinatorics/information | Partial | Destination page exists, needs Wordle and puzzle expansion |
| Number theory | Partial | Destination page exists, needs aliquot and prime-race expansion |

**Next files to ingest**:
- `_2017/eoc/` - expand `catalog/calculus.md`
- `_2018/eop/` - expand `catalog/probability_stats.md`
- `_2022/wordle/` - expand `catalog/combinatorics_and_information.md`
- `_2022/quintic/` and `_2022/galois/` - expand `catalog/abstract_algebra.md`
- `_2024/inscribed_rect/` - expand `catalog/topology.md`
- `_2019/aliquot.py` and `_2023/numberphile/prime_race.py` - expand `catalog/number_theory.md`

---

## When You're Near Token Limit

**Do NOT try to fit everything in context.** Instead:

1. Write a summary to `wiki/SESSION_LOG.md`:
```markdown
## Session [date]
- Ingested: [list of files]
- Added to: [list of wiki pages]
- Remaining: [files not yet processed]
- Next: [what to do next session]
```

2. The wiki pages themselves ARE the persistent memory. Each catalog page accumulates knowledge across sessions.

3. Future sessions: start by reading `wiki/_index.md` and `wiki/INGEST_PIPELINE.md`.

---

## Template for New Catalog Pages

When a topic needs a new catalog page:

```markdown
---
title: [Topic Name]
tags: [#relevant, #tags]
source_files:
  - _YEAR/filename.py
related: [_overview.md, ../relevant/page.md]
---

# [Topic Name]

Brief description of what this visualization type achieves.

---

## 1. [First Technique]

Source: `_YEAR/filename.py`

**What it shows**: [1 sentence]

[Code example - community edition]
```

---

## File Map (Quick Reference)

```
wiki/
|-- _schema.md
|-- _index.md
|-- _differences.md
|-- INGEST_PIPELINE.md
|-- SESSION_LOG.md
|
|-- animations/
|-- mobjects/
|-- scenes/
|-- utils/
|-- patterns/
|
`-- catalog/
    |-- _overview.md
    |-- concept_expansion_map.md
    |-- concept_inventory_generated.md
    |-- calculus.md
    |-- abstract_algebra.md
    |-- topology.md
    |-- combinatorics_and_information.md
    `-- ...
```

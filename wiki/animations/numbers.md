---
title: Number Animations
manim_module: manim.animation.numbers
related: [_overview.md, updaters.md, ../mobjects/value_tracker.md, ../mobjects/text_and_tex.md, ../catalog/probability_stats.md, ../catalog/calculus.md, ../catalog/data_and_ml.md]
---

# Number Animations

These animations are useful when a displayed number should change smoothly instead of being replaced abruptly.

This page mainly covers:

- `ChangeDecimalToValue`
- `ChangingDecimal`

## Which Pattern To Use

- use `ChangeDecimalToValue` when one displayed `DecimalNumber` should change over one animation
- use a `ValueTracker` plus updater when the displayed number is part of a larger dynamic system

## ChangeDecimalToValue

```python
number = DecimalNumber(0)
self.add(number)
self.play(ChangeDecimalToValue(number, 10, run_time=2))
```

## ChangingDecimal

Use this when you need a custom interpolation rule for a displayed decimal over one animation span.

## Reliable Number Strategy

Use `ChangeDecimalToValue` when:

- the number is mostly standalone
- the animation is one clear transition

Use `ValueTracker` when:

- the number is tied to other moving objects
- many views depend on the same changing parameter
- the displayed number should stay synchronized with a larger scene state

## Practical Pattern

```python
tracker = ValueTracker(0)
number = DecimalNumber(0)
number.add_updater(lambda m: m.set_value(tracker.get_value()))
self.add(number)
self.play(tracker.animate.set_value(10), run_time=2)
```

## Common Failure Modes

- using standalone number animations when the value should really be synchronized with the rest of the scene via a tracker
- rebuilding numeric labels inconsistently instead of keeping one stable number display

## Best Companion Pages

- `updaters.md`
- `../mobjects/value_tracker.md`
- `../mobjects/text_and_tex.md`

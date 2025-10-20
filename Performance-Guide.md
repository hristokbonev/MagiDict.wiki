# Performance Guide

MagiDict is built for **convenience and safety**, not raw speed — but that doesn’t mean it’s slow.
With a few best practices, you can achieve **excellent performance** while keeping your code clean and readable.

---

## Understanding MagiDict’s Overhead

MagiDict is a subclass of Python’s built-in `dict`, but it adds features such as:

* Attribute-style access (`md.user.name`)
* Safe chaining (no `KeyError`)
* Recursive type conversion
* Smart handling of `None`, missing keys, and circular references

Each of these features adds a small layer of logic on top of a normal dictionary.
This means MagiDict is **slightly slower** than `dict` for low-level operations — but in most real-world scenarios, the difference is negligible.

However, MagiDict's initialization and recursive conversion are very fast due to the core hooks being not only implemented in C, but also memoized.

---

## Baseline Comparison

Here’s a rough comparison of typical access times:

| Operation               | `dict`                  | `MagiDict`                   | Notes                     |
| ----------------------- | ----------------------- | ---------------------------- | ------------------------- |
| Key lookup (`obj['a']`) | ✅ Fastest               | ⚡ ~1.2–1.5× slower           | Negligible difference     |
| Safe nested lookup      | ❌ Manual `.get()` chain | ✅ Constant time              | Major code simplification |
| Missing key             | Raises `KeyError`       | Returns empty MagiDict       | Safer, small overhead     |
| Deep copy               | Standard recursive copy | Circular-safe recursive copy | Slightly slower but safer |

In short: MagiDict trades a small performance cost for dramatically simpler and safer code.

---

## Performance Checklist

| Goal                        | Recommendation                                   |
| --------------------------- | ------------------------------------------------ |
| Speed up loops              | Use `disenchant()` to convert to dict            |
| Avoid redundant conversions | Reuse or cache MagiDicts                         |
| Serialize efficiently       | Use `pickle` for best performance                |
| Work with JSON safely       | Call `disenchant()` first                        |
| Readability vs. speed       | Use dot access for clarity, dict access for bulk |
| Handle large data           | Enchant only what you need                       |
| Safe recursion              | Let memoization handle circular references       |

---
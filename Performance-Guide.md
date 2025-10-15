# Performance Guide

MagiDict is built for **convenience and safety**, not raw speed — but that doesn’t mean it’s slow.
With a few best practices, you can achieve **excellent performance** while keeping your code clean and readable.

This guide explains how MagiDict works internally, where the main performance trade-offs are, and how to optimize it for large or demanding workloads.

---

## Understanding MagiDict’s Overhead

MagiDict is a subclass of Python’s built-in `dict`, but it adds features such as:

* Attribute-style access (`md.user.name`)
* Safe chaining (no `KeyError`)
* Recursive type conversion
* Smart handling of `None`, missing keys, and circular references

Each of these features adds a small layer of logic on top of a normal dictionary.
This means MagiDict is **slightly slower** than `dict` for low-level operations — but in most real-world scenarios, the difference is negligible.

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

## Tip 1: Use `disenchant()` for Heavy Loops

If you’re processing data in a **tight loop** or doing heavy numeric computations, convert your MagiDict to a regular dict first.

```python
raw = md.disenchant()
for item in raw['records']:
    process(item)
```

Then, when you’re done processing:

```python
from magidict import enchant
md = enchant(raw)
```

✅ Keep readability and safety in high-level code
⚡ Use plain dicts in performance-critical code

---

## Tip 2: Avoid Repeated Recursive Wrapping

Each time you wrap a nested dict in `MagiDict()`, it recursively converts all nested structures.
If you’re doing this repeatedly, cache or reuse converted objects.

```python
# ❌ Inefficient
for user in users:
    md = MagiDict(user)  # repeated recursive conversion

# ✅ Efficient
md_users = MagiDict({'users': users})
for user in md_users.users:
    ...
```

MagiDict automatically handles deep conversions once — no need to re-wrap.

---

## Tip 3: Convert Late, Access Early

Only wrap data in MagiDict **when you need its features** — e.g., during access or transformation.

```python
# ✅ Lazy conversion
def get_user_name(user_dict):
    md = MagiDict(user_dict)
    return md.profile.name or "Unknown"
```

Avoid converting early in pipelines if most steps don’t require MagiDict features.

---

## Tip 4: Use Attribute Access for Readability, Not Bulk Access

Attribute access is perfect for code clarity — but if you’re iterating over large datasets, stick to standard dict-style lookups inside loops.

```python
# ✅ Readable high-level access
print(md.database.connection.host)

# ⚡ Fast loop
for item in md['records']:
    value = item['field']
```

This gives you both elegant code and strong performance.

---

## Tip 5: Benchmark Your Specific Case

Performance varies based on:

* Depth of nesting
* Frequency of access
* Data size
* Python version (3.9+ recommended)

Use the built-in `timeit` module to benchmark typical operations in your environment.

```python
import timeit

setup = """
from magidict import MagiDict
md = MagiDict({'user': {'profile': {'name': 'Alice'}}})
"""

print(timeit.timeit("md.user.profile.name", setup=setup, number=1_000_000))
```

---

## Tip 6: Safe Access vs. Speed Trade-offs

MagiDict ensures that `md.user.profile.name` never crashes — but that safety comes with an extra check at each level.

If you absolutely need raw speed and can tolerate potential errors, you can temporarily drop down to plain dicts using `disenchant()`.

```python
data = md.disenchant()
host = data['database']['connection']['host']
```

---

## Tip 7: Serialization Efficiency

When serializing large MagiDicts:

* Use `pickle` for fastest round-tripping.
* Use `json` only after calling `disenchant()`.
* Avoid serializing circular references directly into JSON.

```python
import json, pickle

# Fastest: Pickle
serialized = pickle.dumps(md)
restored = pickle.loads(serialized)

# Safe for JSON
json_str = json.dumps(md.disenchant())
```

Pickle maintains all MagiDict properties, while JSON strips them to plain dicts.

---

## Tip 8: Combine MagiDict with Caching

If you frequently re-access the same nested data, use Python’s `functools.lru_cache` or store intermediate MagiDicts.

```python
from functools import lru_cache
from magidict import MagiDict

@lru_cache
def get_config():
    return MagiDict(load_config_from_file())
```

This avoids redundant recursive wrapping and speeds up repeated lookups.

---

## Tip 9: Disable Logging or Debug Hooks

If you’ve subclassed MagiDict or added custom logging/debug prints, remember that they can dramatically affect speed — especially in large loops.
Keep MagiDict’s internal operations lightweight for production.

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

## Summary

* MagiDict adds minimal overhead for massive gains in safety and readability.
* For most applications (APIs, configs, JSON parsing), it’s fast enough by default.
* In data-heavy or performance-critical loops, temporarily switch back to plain dicts with `disenchant()`.
* Use `pickle` for fast serialization, and `json` only after conversion.

---

## Next Steps

* Learn about **[[Circular References](https://chatgpt.com/c/Circular-References)](Circular-References)** to see how MagiDict prevents recursion errors
* See **[[Converting Back to Dict](https://chatgpt.com/c/Converting-Back-to-Dict)](Converting-Back-to-Dict)** for efficient disenchantment
* Review **[[Best Practices](https://chatgpt.com/c/Best-Practices)](Best-Practices)** to balance readability and performance

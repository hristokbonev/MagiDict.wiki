# Safe Access Methods

MagiDict was built to make working with nested data structures _safe by default_.
This page covers all the built-in safety mechanisms and helper methods that protect you from `KeyError`, `TypeError`, and `NoneType` crashes — while keeping your code clean and readable.

---

## Overview

Traditional Python dictionaries can be error-prone when accessing nested keys:

```python
config = {'database': {'connection': {'host': 'localhost'}}}
host = config.get('database', {}).get('connection', {}).get('host', 'unknown')
```

With MagiDict, you can access the same value safely and intuitively:

```python
from magidict import MagiDict

config = MagiDict({'database': {'connection': {'host': 'localhost'}}})
print(config.database.connection.host)  # 'localhost'
```

If any key along the way is missing or `None`, MagiDict automatically returns an **empty MagiDict** instead of raising an error — allowing the chain to continue safely.

---

## The Magic of Safe Chaining

When a key or nested path doesn’t exist, MagiDict returns a **protected empty MagiDict** rather than throwing a `KeyError` or `AttributeError`.

```python
md = MagiDict({'user': {'name': 'Alice'}})

print(md.user.settings.theme.dark_mode)  # MagiDict({})
```

✅ No `KeyError` <br>
✅ No `AttributeError` <br>
✅ No crashes

You can safely test for values, even when they don’t exist:

```python
if md.user.settings.theme.dark_mode:
    print("Dark mode is enabled")
else:
    print("No theme set, but safe!")  # ✅
```

---

## The `mget()` Method

MagiDict’s `mget()` method is the **safe equivalent** of Python’s built-in `get()`.
It allows you to safely retrieve values, including invalid or dynamic keys, without breaking the chain.

### Syntax

```python
mget(key, default=_MISSING)
```

### Examples

```python
md = MagiDict({'1-key': 'value', 'name': None})

print(md.mget('1-key'))          # 'value'
print(md.mget('missing'))        # MagiDict({})
print(md.mget('missing', 42))    # 42
print(md.mget('name'))           # MagiDict({})
```

If the key doesn’t exist or is `None`, `mget()` returns an **empty MagiDict** unless you provide a custom default value.

---

## Shorthand: `mg()`

For convenience, `mg()` is just a shorthand alias for `mget()`:

```python
md = MagiDict({'data': 123})
print(md.mg('data'))     # 123
print(md.mg('missing'))  # MagiDict({})
```

Same power, shorter name.

---

## Using `none()` for True None Recovery

When MagiDict encounters a missing key or a `None` value, it returns an _empty MagiDict_ for safe chaining.
If you need to convert that back to a real Python `None`, use the `none()` helper function.

```python
from magidict import none, MagiDict

md = MagiDict({'user': None, 'age': 25})

print(none(md.user))       # None
print(none(md.user.name))  # None
print(none(md.age))        # 25
```

This is especially useful when distinguishing between:

- An actually missing value (`None`)
- A legitimate but empty structure (`{}`)

---

## Protected Empty MagiDicts

Empty MagiDicts returned from missing or `None` values are **read-only** by design.
This prevents silent bugs where you accidentally try to write to a non-existent key.

```python
md = MagiDict({'user': None})

md.user['name'] = 'Alice'  # ❌ TypeError
```

✅ Safe from silent overwrites <br>
✅ Prevents accidental mutations <br>
✅ Encourages explicit handling of missing data

If you really need to modify such a structure, you can use the standard `dict` API directly — but it’s discouraged.

---

## Summary

✅ `mget()` — safe key access with optional default <br>
✅ `mg()` — shorthand alias for `mget()` <br>
✅ `none()` — converts empty MagiDicts back to real `None` <br>
✅ Protected empty MagiDicts prevent unsafe writes <br>

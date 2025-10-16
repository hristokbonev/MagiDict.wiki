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

✅ No `KeyError`
✅ No `AttributeError`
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

## Safe Access with Tuples and Lists

MagiDict supports **tuple** and **list** key paths for safe nested access.

If any key in the sequence doesn’t exist, you’ll get an empty MagiDict instead of an error.

```python
md = MagiDict({
    'users': [{'name': 'Alice'}, {'name': 'Keanu'}]
})

print(md['users', 0, 'name'])  # 'Alice'
print(md['users', 2, 'name'])  # MagiDict({})
```

This is great for programmatic key navigation, especially with dynamic structures like API responses or user data.

---

## Strict Access with `strict_get()`

For cases where you want to enforce the presence of a tuple key and raise an error if it’s missing, use `strict_get()` or its shorthand `sg()`.

```python
md = MagiDict({('user', 'name'): 'Alice'})
print(md.strict_get('user', 'name'))  # 'Alice'
print(md.sg('user', 'age'))            # Raises KeyError
```

## Protected Empty MagiDicts

Empty MagiDicts returned from missing or `None` values are **read-only** by design.
This prevents silent bugs where you accidentally try to write to a non-existent key.

```python
md = MagiDict({'user': None})

md.user['name'] = 'Alice'  # ❌ TypeError
```

✅ Safe from silent overwrites
✅ Prevents accidental mutations
✅ Encourages explicit handling of missing data

If you really need to modify such a structure, you can use the standard `dict` API directly — but it’s discouraged.

---

## Best Practices

✅ Use `mget()` for keys that may be invalid or dynamic (e.g. `"1-key"`, `"my key"`)
✅ Use `none()` when you need to interpret empty MagiDicts as `None`
✅ Don’t modify protected empty MagiDicts — treat them as placeholders
✅ Combine safe access with standard `if` checks for clarity

---

## Example: Complete Safety in Action

```python
from magidict import MagiDict, none

config = MagiDict({
    'app': {
        'settings': {
            'theme': None
        }
    }
})

# Safe access
theme = config.app.settings.theme.color  # MagiDict({})

# Convert safely back to None
print(none(theme))  # None

# Provide a default with mget
default_theme = config.mget('theme', 'light')
print(default_theme)  # 'light'
```

Even if entire sections of your data are missing or `None`, your code will never crash.

---

## Summary

✅ `mget()` — safe key access with optional default
✅ `mg()` — shorthand alias for `mget()`
✅ `none()` — converts empty MagiDicts back to real `None`
✅ Protected empty MagiDicts prevent unsafe writes
✅ Tuple/list keys enable safe multi-level access

---

## Next Steps

- Learn about **[Recursive Conversion](Recursive-Conversion)** to see how MagiDict handles nested structures automatically
- Explore **[Working with Collections](Working-with-Collections)** for lists, tuples, and sequences
- Check out **[Converting Back to Dict](Converting-Back-to-Dict)** to switch back to standard Python dicts?

# Utility Functions

MagiDict includes several **helper functions** that make it easy to convert between standard dictionaries, safely extract values, and work with JSON data.
These utilities complement the core `MagiDict` class, ensuring smooth transitions between “enchanted” and normal Python objects.

---

## Overview

The MagiDict package exports a small but powerful set of utility functions:

| Function        | Purpose                                                                    |
| --------------- | -------------------------------------------------------------------------- |
| `enchant(d)`    | Converts a standard dict into a MagiDict                                   |
| `disenchant()`  | Converts a MagiDict (and nested ones) back into a dict                     |
| `magi_loads(s)` | Loads a JSON string into a MagiDict                                        |
| `magi_load(fp)` | Loads a JSON file into a MagiDict                                          |
| `none(obj)`     | Converts empty MagiDicts (from missing keys or None) back to actual `None` |

Each of these utilities integrates seamlessly with the rest of the MagiDict ecosystem.

---

## `enchant(d)`

### Description

`enchant()` transforms a standard Python `dict` into a `MagiDict` instance, recursively converting any nested dictionaries as well.

### Syntax

```python
from magidict import enchant
```

### Example

```python
from magidict import enchant

data = {'user': {'name': 'Alice', 'age': 30}}
md = enchant(data)

print(type(md))           # <class 'magidict.MagiDict'>
print(md.user.name)       # 'Alice'
```

If you pass an object that isn’t a dictionary, MagiDict will raise a `TypeError`.

```python
enchant(['not', 'a', 'dict'])  # ❌ TypeError
```

---

## `disenchant()`

The reverse of `enchant()`, this method converts a MagiDict (and all nested MagiDicts) back into plain Python dictionaries.
You can call it on any MagiDict instance.

### Example

```python
from magidict import MagiDict

md = MagiDict({'settings': {'theme': 'dark', 'font': 'monospace'}})
plain = md.disenchant()

print(type(plain))  # <class 'dict'>
print(plain['settings']['theme'])  # 'dark'
```

### Key Features

✅ Recursive — converts nested structures automatically
✅ Type-preserving — lists, tuples, sets, and dicts retain their type
✅ Circular-safe — no recursion errors on self-referential data

---

## `magi_loads(s)`

### Description

Loads a JSON **string** directly into a MagiDict, providing immediate attribute-style access to nested JSON keys.

### Example

```python
from magidict import magi_loads

json_data = '{"user": {"name": "Alice", "active": true}}'
md = magi_loads(json_data)

print(md.user.name)   # 'Alice'
print(md.user.active) # True
```

This works exactly like `json.loads()`, but automatically wraps the result in a MagiDict.

---

## `magi_load(fp)`

### Description

Reads a JSON **file-like object** and converts it into a MagiDict, just like `magi_loads()`.

### Example

```python
from magidict import magi_load

with open('config.json') as f:
    config = magi_load(f)

print(config.database.connection.host)
```

Perfect for working with configuration files or JSON API data.

---

## `none(obj)`

### Description

Converts an empty MagiDict (created as a placeholder for a missing or `None` value) back into a real Python `None`.

This is particularly useful when chaining through safe MagiDicts and you need to distinguish between:

* an *actually missing* value (`None`), and
* an *existing* nested structure (empty dict or MagiDict).

### Example

```python
from magidict import MagiDict, none

md = MagiDict({'user': None, 'settings': {'theme': 'dark'}})

print(none(md.user))          # None
print(none(md.user.profile))  # None
print(none(md.settings))      # {'theme': 'dark'}
```

### Behavior Summary

| Input                              | Output              |
| ---------------------------------- | ------------------- |
| Empty MagiDict (from missing key)  | `None`              |
| Empty MagiDict (from `None` value) | `None`              |
| Non-empty MagiDict                 | The MagiDict itself |
| Any other object                   | Returned unchanged  |

---

## 🧠 Common Workflow Example

Here’s how these utilities often work together:

```python
from magidict import enchant, none, magi_loads

# Load JSON into MagiDict
json_data = '{"user": {"name": "Alice", "details": null}}'
md = magi_loads(json_data)

# Safely access nested data
print(md.user.name)          # 'Alice'
print(md.user.details.info)  # MagiDict({})

# Convert safely to None
print(none(md.user.details.info))  # None

# Convert back to dict
plain = md.disenchant()
print(type(plain))  # <class 'dict'>

# Re-enchant for safe access again
md2 = enchant(plain)
print(md2.user.name)  # 'Alice'
```

This “enchant → manipulate → disenchant” flow lets you easily move between safe attribute-based access and standard Python dictionaries.

---

## Error Handling & Edge Cases

| Scenario                              | Behavior                       |
| ------------------------------------- | ------------------------------ |
| Passing non-dict to `enchant()`       | Raises `TypeError`             |
| Using `magi_load()` with invalid JSON | Raises `JSONDecodeError`       |
| Calling `none()` on a non-MagiDict    | Returns the object unchanged   |
| Circular references                   | Handled safely via memoization |

---

## Tips & Best Practices

✅ Use `magi_loads()` and `magi_load()` when working with JSON APIs or files
✅ Use `none()` whenever you expect missing or optional fields
✅ Use `enchant()` to wrap standard dicts for safe exploration
✅ Use `disenchant()` before serialization or exporting data

---

## Summary

| Function            | Description                   |
| ------------------- | ----------------------------- |
| **`enchant(d)`**    | Convert dict → MagiDict       |
| **`disenchant()`**  | Convert MagiDict → dict       |
| **`magi_loads(s)`** | Load JSON string → MagiDict   |
| **`magi_load(fp)`** | Load JSON file → MagiDict     |
| **`none(obj)`**     | Convert empty MagiDict → None |

---

## Next Steps

* Read **[[Converting Back to Dict](https://chatgpt.com/c/Converting-Back-to-Dict)](Converting-Back-to-Dict)** for details on `disenchant()`
* Learn about **[[Safe Access Methods](https://chatgpt.com/c/Safe-Access-Methods)](Safe-Access-Methods)** and the `none()` function
* Explore **[[Serialization](https://chatgpt.com/c/Serialization)](Serialization)** for saving and restoring MagiDicts

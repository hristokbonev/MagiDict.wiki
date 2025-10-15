## What Is Serialization?

Serialization means converting an object into a format that can be easily stored or transmitted — and later restored back into the same object.

Common use cases:

* Saving configurations to JSON
* Sending data between systems
* Creating deep copies
* Pickling complex objects for caching or multiprocessing

MagiDict supports all these cases out of the box.

---

## JSON Serialization

MagiDict integrates seamlessly with the `json` module using two helper functions:

### `magi_loads()`

Parses a JSON string and returns a MagiDict instead of a regular dict.

```python
from magidict import magi_loads

json_data = '{"user": {"name": "Alice", "age": 30}}'
md = magi_loads(json_data)

print(md.user.name)  # 'Alice'
print(type(md))      # <class 'magidict.MagiDict'>
```

### `magi_load()`

Parses a JSON file-like object and returns a MagiDict.

```python
from magidict import magi_load

with open('config.json') as f:
    config = magi_load(f)

print(config.database.host)
```

Both methods behave like `json.loads()` and `json.load()`, but automatically convert all nested dictionaries into MagiDicts for safe attribute-style access.

---

## Converting Back to Dicts

To convert your MagiDict (and all nested structures) back into a standard Python dictionary, use `disenchant()`:

```python
from magidict import MagiDict

md = MagiDict({'user': {'name': 'Alice'}})
regular_dict = md.disenchant()

print(type(regular_dict))  # <class 'dict'>
print(regular_dict['user']['name'])  # 'Alice'
```

`disenchant()` works recursively — every nested MagiDict is safely converted back into a standard `dict`, handling circular references automatically.

---

## Pickle Support

MagiDict fully supports Python’s built-in `pickle` module for serialization and deserialization.

```python
import pickle
from magidict import MagiDict

md = MagiDict({'data': {'nested': 'value'}})
pickled = pickle.dumps(md)

restored = pickle.loads(pickled)
print(restored.data.nested)  # 'value'
```

### Why It Matters

* Works seamlessly with multiprocessing and caching systems
* Retains special MagiDict flags (like `_from_none` and `_from_missing`)
* Handles circular references correctly

---

## Deep Copy Support

You can safely duplicate MagiDicts using Python’s `copy.deepcopy()`.

```python
from copy import deepcopy
from magidict import MagiDict

md1 = MagiDict({'user': {'name': 'Alice'}})
md2 = deepcopy(md1)

md2.user.name = 'Keanu'

print(md1.user.name)  # 'Alice' (unchanged)
print(md2.user.name)  # 'Keanu'
```

Each copy preserves all MagiDict features, nested conversions, and safety behaviors.

---

## Circular Reference Handling

Circular references are **automatically detected** and handled safely during both pickling and disenchantment.
MagiDict uses memoization internally to prevent infinite loops or recursion errors.

```python
md = MagiDict({'root': 'data'})
md['self'] = md  # circular reference

copy = md.disenchant()
print(copy['self']['root'])  # 'data'
```

✅ No recursion errors
✅ Circular structure preserved
✅ Works with pickle and deepcopy

---

## Example: Save and Restore Configuration

```python
import json
from magidict import MagiDict, magi_loads

# Serialize (convert to JSON)
md = MagiDict({'settings': {'theme': {'mode': 'dark', 'font': 'monospace'}}})
json_str = json.dumps(md.disenchant(), indent=2)
print(json_str)

# Deserialize (load back to MagiDict)
restored = magi_loads(json_str)
print(restored.settings.theme.mode)  # 'dark'
```

Everything remains safe and attribute-accessible even after full serialization and deserialization.

---

## Integration Tip: Hybrid Serialization

For complex applications, you can combine MagiDict serialization with custom encoders:

```python
import json
from magidict import MagiDict

md = MagiDict({'user': {'id': 1, 'name': 'Neo'}})

# Custom encoder: convert automatically
json_str = json.dumps(md.disenchant())
restored = MagiDict(json.loads(json_str))

print(restored.user.name)  # 'Neo'
```

This pattern is perfect for saving and restoring configurations, API responses, or user sessions.

---

## Summary

| Feature               | Description                       |
| --------------------- | --------------------------------- |
| **`magi_loads()`**    | Load JSON string → MagiDict       |
| **`magi_load()`**     | Load JSON file → MagiDict         |
| **`disenchant()`**    | Convert MagiDict → dict           |
| **Pickle Support**    | Safe pickling/unpickling          |
| **Deep Copy**         | Full recursive cloning            |
| **Circular Handling** | Safe recursion-free serialization |

---

## 🔗 Next Steps

* Learn about **[[Circular References](https://chatgpt.com/c/Circular-References)](Circular-References)** to see how MagiDict preserves reference integrity
* Explore **[[Converting Back to Dict](https://chatgpt.com/c/Converting-Back-to-Dict)](Converting-Back-to-Dict)** for detailed examples
* See the **[[Performance Guide](https://chatgpt.com/c/Performance-Guide)](Performance-Guide)** for optimization tips when serializing large structures

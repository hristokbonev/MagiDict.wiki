# Converting Back to Dict

Sometimes, after performing all your magical data manipulations with MagiDict, you’ll want to return your data to its **plain Python dictionary** form — for serialization, APIs, or performance-critical operations.

That’s where the **`disenchant()`** method comes in.
It safely and recursively converts a MagiDict (and all nested MagiDicts) back into standard Python objects.

---

## The `disenchant()` Method

`disenchant()` walks through your entire data structure and converts every MagiDict — even nested ones — into a regular `dict`.
It also preserves lists, tuples, sets, and circular references correctly.

### Example

```python
from magidict import MagiDict

md = MagiDict({
    'user': {'name': 'Alice', 'profile': {'age': 30}},
    'settings': {'theme': 'dark'}
})

regular = md.disenchant()

print(type(regular))         # <class 'dict'>
print(type(regular['user'])) # <class 'dict'>
print(regular['user']['profile']['age'])  # 30
```

✅ Fully recursive
✅ Circular-reference safe
✅ Standard Python dict returned

---

## Why “Disenchant”?

Think of MagiDict as your *enchanted* dictionary 🪄 — full of powers like attribute access and safe chaining.
When you’re done casting spells and need a regular, mortal `dict` again, you simply **disenchant** it.

---

## Recursive Conversion Example

If your data contains multiple nested levels or collections, `disenchant()` will automatically traverse all of them.

```python
md = MagiDict({
    'company': {
        'departments': [
            {'name': 'Engineering', 'employees': [{'name': 'Alice'}, {'name': 'Bob'}]},
            {'name': 'HR'}
        ]
    }
})

plain = md.disenchant()

print(type(plain))                      # <class 'dict'>
print(type(plain['company']['departments']))  # <class 'list'>
print(type(plain['company']['departments'][0]['employees']))  # <class 'list'>
```

Every nested MagiDict becomes a standard `dict`, and collections retain their original types.

---

## Handling Circular References

MagiDict keeps track of already-seen objects using **memoization**, allowing `disenchant()` to safely convert self-referential data.

```python
md = MagiDict({'root': 'data'})
md['self'] = md  # circular reference

converted = md.disenchant()
print(converted['self']['root'])  # 'data'
```

✅ No recursion errors
✅ References preserved
✅ Safe for complex object graphs

---

## Collections & Type Preservation

`disenchant()` preserves the original container types wherever possible.

| Type                | Preserved As    | Example                        |
| ------------------- | --------------- | ------------------------------ |
| `list`              | list            | `[{'a': 1}, {'b': 2}]`         |
| `tuple`             | tuple           | `({'a': 1}, {'b': 2})`         |
| `set` / `frozenset` | set / frozenset | `{('x', 1), ('y', 2)}`         |
| `dict` / `MagiDict` | dict            | `{'key': 'value'}`             |
| `namedtuple`        | namedtuple      | ✅ Converted with fields intact |

If the original type cannot be reconstructed (rare for custom containers), MagiDict defaults to a standard list.

---

## When to Use `disenchant()`

Here are common scenarios where `disenchant()` is useful:

### 1. JSON Serialization

Convert to a plain dict before using `json.dumps()`:

```python
import json

json_str = json.dumps(md.disenchant(), indent=2)
print(json_str)
```

### 2. Performance-Critical Code

Plain dicts are slightly faster for hot loops or large-scale computations:

```python
if performance_mode:
    data = md.disenchant()
    # use data in performance-sensitive logic
```

### 3. API or File Output

Return or write raw dictionaries when integrating with external systems.

```python
def save_config(config: MagiDict, path: str):
    with open(path, 'w') as f:
        json.dump(config.disenchant(), f, indent=2)
```

---

## Example: Full Round Trip

```python
from magidict import MagiDict, magi_loads

# Load JSON directly into MagiDict
json_data = '{"user": {"name": "Alice", "age": 30}}'
md = magi_loads(json_data)

# Modify safely
md.user.age = 31  # ❌ Not allowed via dot (use brackets)
md['user']['age'] = 31  # ✅

# Convert back to dict for export
plain = md.disenchant()

print(type(plain))  # <class 'dict'>
print(plain['user']['age'])  # 31
```

You can seamlessly move between JSON → MagiDict → JSON with full structure preservation.

---

## Limitations

1. **Non-Serializable Objects**
   Some custom objects may not be JSON serializable even after disenchantment — you may need to handle them manually.

2. **Circular References in JSON**
   Although MagiDict can *represent* circular references safely, JSON itself cannot.
   Use `pickle` for serialization if you have circular data.

3. **Mutable Identity**
   While `disenchant()` preserves structure, the returned dict is a copy — changes to it won’t affect the original MagiDict.

---

## Tip: Enchant and Disenchant Workflow

```python
from magidict import enchant

# Convert plain dicts to MagiDicts
md = enchant({'user': {'name': 'Alice'}})

# Work safely
print(md.user.name)

# Convert back to plain dict
plain = md.disenchant()
```

You can freely move between both worlds whenever needed — safe and reversible.

---

## Summary

| Feature                 | Description                          |
| ----------------------- | ------------------------------------ |
| **`disenchant()`**      | Converts MagiDict → dict recursively |
| **Type Preservation**   | Keeps lists, tuples, sets intact     |
| **Circular Safety**     | Prevents recursion errors            |
| **[Serialization](https://chatgpt.com/c/Serialization) Ready** | Perfect for JSON, APIs, files        |
| **Reversible**          | Works seamlessly with `enchant()`    |

---

## Next Steps

* Learn how **[Serialization](Serialization)** builds on `disenchant()`
* Explore **[[Circular References](https://chatgpt.com/c/Circular-References)](Circular-References)** to understand safe reference handling
* Review **[[Safe Access Methods](https://chatgpt.com/c/Safe-Access-Methods)](Safe-Access-Methods)** to keep your code error-free

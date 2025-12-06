# Converting Back to Dict

Sometimes, after performing all your magical data manipulations with MagiDict, you’ll want to return your data to its **plain Python dictionary** form — for serialization, APIs, or performance-critical operations.

That’s where the **`disenchant()`** method comes in.
It safely and recursively converts a MagiDict (and all nested MagiDicts) back into standard Python objects.

---

## The `disenchant()` Method

`disenchant()` walks through your entire data structure and converts every MagiDict — even nested ones — into a regular `dict`.
It also preserves lists, tuples, sets, and circular references correctly.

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

✅ Fully recursive <br>
✅ Circular-reference safe <br>
✅ Standard Python dict returned

---

## Why “Disenchant”?

Think of MagiDict as your _enchanted_ dictionary 🪄 — full of powers like attribute access and safe chaining.
When you’re done casting spells and need a regular, mortal `dict` again, you simply **disenchant** it.

---

## Recursive Conversion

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

✅ No recursion errors <br>
✅ References preserved <br>
✅ Safe for complex object graphs

---

## Collections & Type Preservation

`disenchant()` preserves the original container types wherever possible.

| Type                | Preserved As    | Example                         |
| ------------------- | --------------- | ------------------------------- |
| `list`              | list            | `[{'a': 1}, {'b': 2}]`          |
| `tuple`             | tuple           | `({'a': 1}, {'b': 2})`          |
| `set` / `frozenset` | set / frozenset | `{('x', 1), ('y', 2)}`          |
| `dict` / `MagiDict` | dict            | `{'key': 'value'}`              |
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

## Limitations

1. **Non-Serializable Objects**: <br>
   Some custom objects may not be JSON serializable even after disenchantment — you may need to handle them manually.

2. **Circular References in JSON**: <br>
   Although MagiDict can _represent_ circular references safely, JSON itself cannot.
   Use `pickle` for serialization if you have circular data.

3. **Mutable Identity**: <br>
   While `disenchant()` preserves structure, the returned dict is a copy — changes to it won’t affect the original MagiDict.

---

## Summary

| Feature                                                        | Description                          |
| -------------------------------------------------------------- | ------------------------------------ |
| **`disenchant()`**                                             | Converts MagiDict → dict recursively |
| **Type Preservation**                                          | Keeps lists, tuples, sets intact     |
| **Circular Safety**                                            | Prevents recursion errors            |
| **[Serialization](https://chatgpt.com/c/Serialization) Ready** | Perfect for JSON, APIs, files        |
| **Reversible**                                                 | Works seamlessly with `enchant()`    |

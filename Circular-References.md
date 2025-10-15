# Circular References

MagiDict is designed to handle **circular and self-referential data structures** gracefully — without crashing or causing infinite recursion.
Whether you’re dealing with complex nested configurations or recursive relationships, MagiDict keeps your data safe, consistent, and fully serializable.

---

## What Is a Circular Reference?

A **circular reference** occurs when an object directly or indirectly refers to itself.

For example, a dictionary that contains itself as a value:

```python
data = {}
data['self'] = data  # circular reference
```

This kind of structure can easily cause recursion errors or infinite loops in standard Python code — especially during deep copying, serialization, or conversion to JSON.

---

## MagiDict Handles It Automatically

MagiDict detects and manages circular references automatically using **memoization**.
It tracks objects by ID while recursively converting them, ensuring each unique object is only processed once.

```python
from magidict import MagiDict

md = MagiDict({'name': 'root'})
md['self'] = md  # circular reference

print(md.self.name)       # 'root'
print(md.self.self.name)  # 'root'
```

✅ No recursion errors
✅ Infinite access loops avoided
✅ Safe attribute and bracket access

---

## Safe Access with Circular Data

Circular data structures can still be safely navigated in MagiDict.
Every nested level retains attribute access and type safety.

```python
md = MagiDict({'node': 'A'})
md['next'] = md  # A → A (circular)

print(md.next.node)          # 'A'
print(md.next.next.next.node)  # 'A' (still safe)
```

Even though the reference loops indefinitely, MagiDict’s internal safety mechanisms prevent uncontrolled recursion.

---

## Circular References During Serialization

Circular references are fully supported during:

* **Pickle serialization**
* **Deep copy**
* **Disenchantment (conversion back to dict)**

### Example: Pickle

```python
import pickle
from magidict import MagiDict

md = MagiDict({'id': 1, 'name': 'Alice'})
md['self'] = md

pickled = pickle.dumps(md)
restored = pickle.loads(pickled)

print(restored.name)      # 'Alice'
print(restored.self.name) # 'Alice'
```

### Example: Disenchant

```python
md = MagiDict({'root': 'data'})
md['self'] = md

plain = md.disenchant()
print(plain['self']['root'])  # 'data'
```

The circular relationship is preserved after conversion — safely and predictably.

---

## How It Works Internally

When recursively processing data (for example during `__init__`, `deepcopy`, or `disenchant()`),
MagiDict uses a **memoization dictionary** to track objects it has already seen.

If an object reappears (detected via its `id()`), MagiDict reuses the existing reference instead of descending deeper — preventing infinite recursion.

```python
# Simplified concept
memo = {}
def recursive_hook(item):
    if id(item) in memo:
        return memo[id(item)]
    # otherwise process normally
```

This mechanism applies to:

* Initialization (`MagiDict({...})`)
* Recursive conversion (`_hook_with_memo`)
* Deep copying (`__deepcopy__`)
* Disenchantment (`disenchant()`)

---

## Complex Example: Mutual References

MagiDict also supports **mutually-referential objects**, where two or more dictionaries reference each other.

```python
a = {'name': 'A'}
b = {'name': 'B'}
a['friend'] = b
b['friend'] = a

md = MagiDict(a)

print(md.friend.name)             # 'B'
print(md.friend.friend.name)      # 'A'
print(md.friend.friend.friend.name)  # 'B'
```

✅ Works perfectly
✅ No stack overflow
✅ Preserves identity relationships

---

## Deep Copy Example

Even deep copies of circular MagiDicts remain stable and self-consistent.

```python
from copy import deepcopy
from magidict import MagiDict

md = MagiDict({'name': 'root'})
md['self'] = md

clone = deepcopy(md)
print(clone.self.name)       # 'root'
print(clone is clone.self)   # True
```

The circular relationship is retained after copying — but it remains independent of the original object.

---

## Notes and Caveats

1. **JSON Serialization**
   JSON does not natively support circular references.
   You can safely convert circular MagiDicts back to dicts, but serializing them with `json.dumps()` will raise a `ValueError`.

   ```python
   import json
   md = MagiDict({'name': 'Alice'})
   md['self'] = md
   json.dumps(md.disenchant())  # ❌ ValueError: Circular reference detected
   ```

   For serialization, use `pickle` or remove circular references before converting to JSON.

2. **Equality Comparison**
   Circular MagiDicts compare based on structure, not recursion depth. However, equality may be context-sensitive in heavily self-referential data.

3. **Performance Considerations**
   MagiDict’s memoization makes circular reference handling efficient, but very large cyclic graphs may still incur slight overhead.

---

## Real-World Use Case

Circular references often appear in:

* **Graph-like structures** (nodes referencing each other)
* **Parent-child relationships**
* **Configuration objects** that need back-references

MagiDict handles these scenarios safely without requiring special handling.

```python
graph = MagiDict({
    'node': {'id': 1, 'name': 'root'}
})
graph.node['parent'] = graph  # circular parent reference

print(graph.node.parent.node.name)  # 'root'
```

---

## Summary

| Feature                 | Description                               |
| ----------------------- | ----------------------------------------- |
| **Automatic detection** | Prevents infinite recursion               |
| **Memoization**         | Tracks visited objects by ID              |
| **Safe access**         | No KeyError or RecursionError             |
| **Serialization**       | Fully supports pickle and deepcopy        |
| **Disenchant**          | Converts safely back to dicts             |
| **JSON caution**        | JSON does not support circular references |

---

## Next Steps

* Learn how to **[[Convert Back to Dict](https://chatgpt.com/c/Converting-Back-to-Dict)](Converting-Back-to-Dict)** safely with `disenchant()`
* Explore **[[Serialization](https://chatgpt.com/c/Serialization)](Serialization)** for saving and restoring MagiDicts
* Check out the **[[Performance Guide](https://chatgpt.com/c/Performance-Guide)](Performance-Guide)** for optimization tips when working with large or recursive structures

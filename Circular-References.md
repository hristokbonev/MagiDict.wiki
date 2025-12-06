# Circular References

MagiDict is designed to handle **circular and self-referential data structures** gracefully — without crashing or causing infinite recursion.
Whether you’re dealing with complex nested configurations or recursive relationships, MagiDict keeps your data safe, consistent, and fully serializable.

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

✅ No recursion errors <br>
✅ Infinite access loops avoided <br>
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

- **Pickle serialization**
- **Deep copy**
- **Disenchantment (conversion back to dict)**

### Pickle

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

### Disenchant

```python
md = MagiDict({'root': 'data'})
md['self'] = md

plain = md.disenchant()
print(plain['self']['root'])  # 'data'
```

The circular relationship is preserved after conversion — safely and predictably.

---

## Mutual References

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

✅ Works perfectly <br>
✅ No stack overflow <br>
✅ Preserves identity relationships

---

## Deep Copy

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

## Summary

| Feature                 | Description                               |
| ----------------------- | ----------------------------------------- |
| **Automatic detection** | Prevents infinite recursion               |
| **Memoization**         | Tracks visited objects by ID              |
| **Safe access**         | No KeyError or RecursionError             |
| **Serialization**       | Fully supports pickle and deepcopy        |
| **Disenchant**          | Converts safely back to dicts             |
| **JSON caution**        | JSON does not support circular references |

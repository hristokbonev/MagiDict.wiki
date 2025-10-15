# Working with Collections

MagiDict isn’t just great with nested dictionaries — it also handles **lists**, **tuples**, and other sequences gracefully.
When your data includes arrays of dicts (like JSON responses or configuration lists), MagiDict gives you safe, readable access at every level.

---

## Automatic Conversion Inside Collections

When you wrap a structure in a `MagiDict`, all dictionaries inside **lists**, **tuples**, or other collections** are automatically converted** to MagiDicts too.

```python
from magidict import MagiDict

data = {
    'users': [
        {'name': 'Alice', 'profile': {'active': True}},
        {'name': 'Keanu', 'profile': {'active': False}}
    ]
}

md = MagiDict(data)

print(md.users[0].name)           # 'Alice'
print(md.users[1].profile.active) # False
```

✅ No extra wrapping
✅ Safe attribute access inside lists
✅ Works for any nesting depth

---

## Supported Collection Types

MagiDict automatically handles recursive conversion for these types:

| Collection Type       | Example                      | Supported            |
| --------------------- | ---------------------------- | -------------------- |
| `list`                | `[{'key': 'value'}]`         | ✅                    |
| `tuple`               | `({'a': 1}, {'b': 2})`       | ✅                    |
| `set` / `frozenset`   | `{('x', 1), ('y', 2)}`       | ✅                    |
| `namedtuple`          | `User(name='Alice', age=30)` | ✅ (fields converted) |
| `dict`                | `{'key': {'nested': True}}`  | ✅ (core type)        |
| `Sequence` subclasses | Custom collections           | ✅ (when iterable)    |

If a collection contains nested dicts, those are automatically converted to MagiDicts while preserving the original container type.

---

## Accessing Lists and Tuples

You can access list items normally by index:

```python
print(md.users[0].name)  # 'Alice'
print(md.users[1].name)  # 'Keanu'
```

Or safely using tuple-based paths:

```python
print(md['users', 0, 'profile', 'active'])  # True
print(md['users', 2, 'profile', 'active'])  # MagiDict({})
```

If an index is out of range, MagiDict will return an **empty MagiDict** instead of raising `IndexError`.

---

## Dot Strings for Nested Collections

MagiDict lets you access nested values inside lists using **dot strings** within brackets:

```python
print(md['users.0.profile.active'])  # True
print(md['users.1.name'])            # 'Keanu'
```

If you try to access a non-existent item, you’ll get the expected Python errors for strict mode:

```python
md['users.5.name']  # ❌ IndexError
```

This gives you control over when you want **strict** versus **safe** behavior.

---

## Nested Collections Example

You can safely combine multiple collection types without worrying about crashes:

```python
data = {
    'projects': [
        {
            'title': 'AI Research',
            'contributors': [
                {'name': 'Alice'},
                {'name': 'Keanu'}
            ]
        }
    ]
}

md = MagiDict(data)

print(md.projects[0].title)                    # 'AI Research'
print(md.projects[0].contributors[1].name)     # 'Keanu'
print(md['projects', 0, 'contributors', 2])    # MagiDict({})
```

Everything inside is recursively converted, meaning you can use attribute-style access at any level.

---

## Updating Collections

MagiDict also supports in-place updates while maintaining recursive conversion:

```python
md.users.append({'name': 'Trinity', 'profile': {'active': True}})

print(md.users[2].name)           # 'Trinity'
print(md.users[2].profile.active) # True
```

Even if you modify lists or replace parts of the structure, new dicts automatically become MagiDicts.

---

## Deep Copy and Pickle Support

MagiDict fully supports Python’s `deepcopy()` and `pickle` operations — including when your data contains lists or circular references.

```python
from copy import deepcopy
import pickle

md_copy = deepcopy(md)
print(md_copy.users[0].profile.active)  # True

serialized = pickle.dumps(md)
restored = pickle.loads(serialized)
print(restored.users[1].name)  # 'Keanu'
```

✅ Preserves structure
✅ Safe for serialization
✅ Handles recursive and circular data

---

## Modifying Protected Empty Collections

Empty MagiDicts returned from missing or `None` values are **read-only**.
This applies even when they appear inside lists.

```python
md = MagiDict({'users': None})
md.users[0] = {'name': 'Neo'}  # ❌ TypeError
```

Protected empty MagiDicts exist to prevent you from accidentally mutating paths that don’t exist.

---

## Summary

✅ Automatic recursive conversion for lists, tuples, sets, and namedtuples
✅ Safe access via dot strings, tuples, or indices
✅ Read-only placeholders for missing data
✅ Full support for deepcopy and pickling
✅ No manual wrapping required

---

## Example: API Response Parsing

```python
from magidict import MagiDict

response = MagiDict({
    'data': [
        {'id': 1, 'attributes': {'name': 'Alice', 'role': 'Engineer'}},
        {'id': 2, 'attributes': {'name': 'Keanu', 'role': 'Actor'}}
    ]
})

# Safe, readable, and error-free access
for user in response.data:
    print(f"{user.attributes.name} - {user.attributes.role}")
```

Output:

```
Alice - Engineer
Keanu - Actor
```

---

## Next Steps

* Learn about **[[Serialization](https://chatgpt.com/c/Serialization)](Serialization)** for saving and loading MagiDict objects
* Explore **[[Circular References](https://chatgpt.com/c/Circular-References)](Circular-References)** to see how MagiDict handles recursive data
* See how to **[[Convert Back to Dict](https://chatgpt.com/c/Converting-Back-to-Dict)](Converting-Back-to-Dict)** with `disenchant()`

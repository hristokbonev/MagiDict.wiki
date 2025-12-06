# Working with Collections

MagiDict isn’t just great with nested dictionaries — it also handles **lists**, **tuples**, and other sequences gracefully.
When your data includes arrays of dicts (like JSON responses or configuration lists), MagiDict gives you safe, readable access at every level.

---

## Automatic Conversion Inside Collections

When you wrap a structure in a `MagiDict`, all dictionaries inside **lists**, **tuples**, or other **collections** are **automatically converted** to MagiDicts too.

```python
from magidict import MagiDict

data = {
    'users': [
        {'name': 'Alice', 'profile': {'active': True}},
        {'name': 'Keanu', 'profile': {'active': False}}
    ]
}

md = MagiDict(data)

print(md['users.0.profile.active'])  # True
print(md['users.1.profile.active'])  # False
```

✅ No extra wrapping <br>
✅ Safe attribute access inside lists <br>
✅ Works for any nesting depth <br>

---

## Supported Collection Types

MagiDict automatically handles recursive conversion for these types:

| Collection Type       | Example                      | Supported             |
| --------------------- | ---------------------------- | --------------------- |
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

---

## Dot Strings for Nested Collections

MagiDict lets you access nested values inside lists using **dot strings** within brackets:

```python
print(md['users.0.profile.active'])  # True
print(md['users.1.name'])  # 'Keanu'
```

MagiDict will return None for out-of-bounds indices instead of raising an error:

```python
md['users.5.name']  # None
```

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

✅ Preserves structure <br>
✅ Safe for serialization <br>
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

✅ Automatic recursive conversion for lists, tuples, sets, and namedtuples <br>
✅ Safe access via dot strings and indices <br>
✅ Read-only placeholders for missing data <br>
✅ Full support for deepcopy and pickling <br>
✅ No manual wrapping required <br>

---

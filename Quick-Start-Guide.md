# Quick Start Guide

## Installation

You can install MagiDict directly from PyPI:

```bash
pip install magidict
```

Once installed, import it in your project:

```python
from magidict import MagiDict
```

---

## Creating Your First MagiDict

You can initialize a `MagiDict` just like a normal `dict`:

```python
from magidict import MagiDict

# From a regular dictionary
md = MagiDict({
    'user': {
        'profile': {
            'name': 'Alice',
            'age': 30
        }
    }
})

# From keyword arguments
md = MagiDict(user={'name': 'Alice', 'age': 30})

# From an existing MagiDict
md2 = MagiDict(md)
```

MagiDict automatically converts any nested dictionaries into `MagiDict` instances for you.

---

## Accessing Data with Magic

### Attribute-Style Access

Access nested values safely using dot notation:

```python
print(md.user.profile.name)  # 'Alice'
print(md.user.profile.age)   # 30
```

### Safe Navigation

If a key doesn't exist, you'll get an **empty MagiDict** instead of a `KeyError`:

```python
print(md.user.settings.theme.dark_mode)  # MagiDict({})
```

You can chain as deeply as you want without errors, and safely check for values:

```python
if md.user.settings.theme.dark_mode:
    print("Dark mode enabled!")
else:
    print("Not set, but no crash!")  # ✅ No exceptions
```

### Bracket Access

MagiDict still behaves like a normal dictionary when using bracket syntax:

```python
print(md['user']['profile']['name'])  # 'Alice'
```

You can mix both styles freely:

```python
print(md.user['age'])  # 30
```

### Deep Access with Dots

You can use **dot strings** inside brackets for convenient nested access:

```python
print(md['user.profile.name'])  # 'Alice'
print(md['user.profile.age'])   # 30
```

This is especially useful for safe programmatic access.

---

## Handling Missing or `None` Values

MagiDict makes `None` and missing keys completely safe:

```python
md = MagiDict({'user': {'nickname': None}})

print(md.user.nickname.stage_name)  # MagiDict({})
```

You can safely check or chain further without crashes. If you need to get the real `None` back, use the helper function:

```python
from magidict import none

print(none(md.user.nickname))  # None
```

---

## Safe Key Retrieval

### Using `mget()` - Forgiving Access

The `mget()` method is MagiDict's safer version of `get()`. It lets you handle missing or invalid keys without exceptions:

```python
md = MagiDict({'1-key': 'value', 'name': None})

print(md.mget('1-key'))         # 'value'
print(md.mget('missing'))       # MagiDict({})
print(md.mget('missing', 42))   # 42
```

Use `mg()` as a shorthand:

```python
md.mg('1-key')  # Same as md.mget('1-key')
```

---

## Converting Back to Dict

Need a plain dictionary again? Use `disenchant()` to convert the whole structure back — including nested levels:

```python
data = md.disenchant()
print(type(data))  # <class 'dict'>
```

---

## Working with JSON

You can load JSON data directly into a `MagiDict` using helper functions:

```python
from magidict import magi_loads

json_data = '{"user": {"name": "Alice", "age": 30}}'
md = magi_loads(json_data)

print(md.user.name)  # 'Alice'
```

Or from a file:

```python
from magidict import magi_load

with open('config.json') as f:
    config = magi_load(f)

print(config.database.host)
```

---

## Updating and Copying

MagiDict supports all standard dictionary operations — safely:

```python
md.update({'user': {'country': 'UK'}})
print(md.user.country)  # 'UK'

copy_md = md.copy()
print(copy_md is md)    # False
```

Protected empty MagiDicts (created from missing or None keys) cannot be modified — to prevent silent bugs:

```python
empty = md.user.settings
empty['theme'] = 'dark'  # ❌ TypeError
```

---

## Summary

✅ Safe, chainable attribute-style access  
✅ Seamless dict compatibility with bracket notation  
✅ Automatic nested conversion  
✅ No more `KeyError` or `NoneType` crashes  
✅ Easy conversion back to standard dicts  
✅ Full support for standard dict methods  
✅ Flexible access patterns (forgiving vs strict)

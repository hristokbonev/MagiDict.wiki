# Basic Usage

Now that you’ve installed **MagiDict** and created your first instance, let’s dive deeper into how to use it effectively.
This page covers the essential ways to interact with MagiDict objects, from attribute access to safe lookups and conversions.

---

## Creating a MagiDict

You can initialize a `MagiDict` just like a normal `dict`:

```python
from magidict import MagiDict

# From a regular dictionary
md = MagiDict({'user': {'name': 'Alice', 'age': 30}})

# From keyword arguments
md = MagiDict(user={'name': 'Alice', 'age': 30})

# From an existing MagiDict
md2 = MagiDict(md)
```

MagiDict automatically converts any nested dictionaries into `MagiDict` instances for you.

---

## Attribute Access

The main attraction of MagiDict is that you can use **dot notation** instead of brackets:

```python
print(md.user.name)  # 'Alice'
print(md.user.age)   # 30
```

If a key doesn’t exist, you’ll get an **empty MagiDict** instead of a `KeyError`:

```python
print(md.user.address.city)  # MagiDict({})
```

You can chain as deeply as you want without errors.

---

## Bracket Access

MagiDict still behaves like a normal dictionary when using bracket syntax:

```python
print(md['user']['name'])  # 'Alice'
```

You can mix both styles freely:

```python
print(md.user['age'])  # 30
```

---

## Deep Access with Dots and Tuples

You can use **dot strings** or **key sequences** for convenient nested access.

### Using dot strings

```python
print(md['user.name'])   # 'Alice'
print(md['user.age'])    # 30
```

### Using tuples or lists

```python
print(md['user', 'name'])   # 'Alice'
print(md['user', 'email'])  # MagiDict({})
```

This is especially useful for safe programmatic access.

---

## Safe None and Missing Keys

MagiDict makes `None` and missing keys completely safe:

```python
md = MagiDict({'user': {'nickname': None}})

print(md.user.nickname.stage_name)  # MagiDict({})
```

You can safely check or chain further without crashes.
If you need to get the real `None` back, use the helper function:

```python
from magidict import none

print(none(md.user.nickname))  # None
```

---

## Safe Key Retrieval with `mget()`

The `mget()` method is MagiDict’s safer version of `get()`.
It lets you handle missing or invalid keys without exceptions:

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

## Strict Key Retrieval with `strict_get()`

The `strict_get()` method provides strict access that behaves like standard dictionary bracket access. It raises `KeyError` for missing keys and returns `None` for keys with `None` values:

```python
md = MagiDict({'user': {'name': 'Alice', 'age': None}, ('tuple', 'key'): 'value'})

print(md.strict_get('user'))     # MagiDict({'name': 'Alice', 'age': None})
print(md.strict_get('missing'))  # KeyError: 'missing'
```

This is especially useful when you need to access tuple keys strictly, since tuple access via brackets returns an empty MagiDict if the tuple doesn't exist:

```python
md = MagiDict({('tuple', 'key'): 'value'})

print(md[('tuple', 'missing')])      # MagiDict({}) - forgiving
print(md.strict_get(('tuple', 'missing')))  # KeyError - strict
print(md.strict_get(('tuple', 'key')))      # 'value'
```

Use `sg()` or `sget()` as convenient shorthand:

```python
md.sg('user')  # Same as md.strict_get('user')
md.sget('missing')  # Same as md.strict_get('missing')
```

---

## Converting Back to Dict

Need a plain dictionary again?
Use `disenchant()` to convert the whole structure back — including nested levels:

```python
data = md.disenchant()
print(type(data))  # <class 'dict'>
```

---

## Combining MagiDict with JSON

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

MagiDict supports all standard dictionary operations — safely.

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

✅ Safe attribute-style access
✅ Seamless dict compatibility
✅ Automatic nested conversion
✅ No more `KeyError` or `NoneType` crashes
✅ Easy conversion back to standard dicts

---

## Next Steps

- Explore **[Attribute Access](Attribute-Access)** for detailed rules
- Learn about **[Safe Access Methods](Safe-Access-Methods)** for better error handling
- See how MagiDict works with **[Collections](Working-with-Collections)** and lists

# Advanced Access Patterns

MagiDict gives you multiple powerful ways to access nested data — beyond simple attribute access.
Whether you prefer dot strings, tuples, or hybrid access, these patterns let you navigate complex structures with clarity and safety.

---

## Dot Strings in Bracket Access

You can use **dot-separated strings** inside brackets to access deeply nested data — no loops or chained `.get()` calls required.

```python
from magidict import MagiDict

md = MagiDict({
    'users': [
        {'name': 'Alice', 'id': 1},
        {'name': 'Keanu', 'id': 2}
    ]
})

print(md['users.0.name'])  # 'Alice'
print(md['users.1.id'])    # 2
```

#### Behavior

- Works with **both dict keys and list indices**.
- Missing keys and invalid indices return `None`.

```python
md['users.2.name']   # None
md['users.0.email']  # None
```

This pattern is ideal when you want **safe access** and are okay with `None` for missing data.

---

### Handling Keys That Contain Dots

Sometimes your data has keys that themselves contain dots. MagiDict lets you distinguish between a dotted path and a literal key using **quotes**.

```python
md = MagiDict({
    "settings": {
        "config.version": "1.0",      # Key literally named "config.version"
        "config": {
            "version": "2.0"           # Nested structure
        }
    }
})

# Access the literal key "config.version"
print(md['settings."config.version"'])  # '1.0'

# Access the nested path settings → config → version
print(md['settings.config.version'])    # '2.0'
```

#### Quote Rules

- **Without quotes**: `settings.config.version` is parsed as `['settings']['config']['version']`
- **With quotes**: `settings."config.version"` is parsed as `['settings']['config.version']`

You can use either single or double quotes:

```python
md['settings."config.version"']  # ✅ Works
md["settings.'config.version'"]  # ✅ Also works
```

This feature is essential when working with data from external sources that use dotted naming conventions (like certain config formats or API responses).

---

### Automatic Type Conversion

When using dot notation in brackets, MagiDict intelligently converts key segments to their appropriate types. To prevent conversion and treat the segment as a string, enclose it in quotes, like you would with standard single key dictionary access.

```python
md = MagiDict({'items': {0: 'int zero', True: 'yes', 3.14: 'pi', '0': 'string zero'}})

print(md['items.0'])    # 'int zero'
print(md['items.True'])  # 'yes'
# Use comma for float access
print(md['items.3,14'])   # 'pi'

# Prevent conversion with quotes
print(md['items."0"'])   # 'string zero' (stays as string)
```

### Conversion Rules

| Input        | Converted To | Example             |
| ------------ | ------------ | ------------------- |
| `0`, `42`    | `int`        | `md['items.0']`     |
| `True`       | `bool`       | `md['items.True']`  |
| `3,14`       | `float`      | `md['items.3,14']`  |
| `"0"`, `'0'` | `str`        | `md['items."0"']`   |
| `(1,2)`      | `tuple`      | `md['items.(1,2)']` |

**Note**: Float keys use **commas** instead of dots (e.g., `3,14` not `3.14`) to avoid ambiguity with nested paths.

### Why Use It?

- **Safe chaining** — no try/except needed
- Works with **mixed lists and dicts**
- **Intelligent type conversion** for numeric and boolean keys
- **Quote escaping** for literal dot-containing keys
- Perfect for **data exploration** or uncertain structures (like JSON APIs)

---

## Mixing Access Styles

You can mix and match **dot access** and **bracket access** in the same expression.
MagiDict doesn’t restrict you to one style.

```python
md = MagiDict({'user': {'profile': {'name': 'Alice', 'age': 30}}})

print(md.user['profile'].name)         # 'Alice'
print(md['user.profile.age'])          # 30
```

This flexibility lets you use whichever syntax best fits your situation.

---

## When to Use Which Pattern

| Pattern              | Example                           | Raises Errors? | Use Case                         |
| -------------------- | --------------------------------- | -------------- | -------------------------------- |
| **Attribute access** | `md.user.profile.name`            | ❌ No          | Safe, clean navigation           |
| **Dot string**       | `md['user.profile.name']`         | ❌ No          | Safe, explicit lookups           |
| **Quoted dot**       | `md['settings."config.version"']` | ❌ No          | Keys that literally contain dots |
| **Bracket**          | `md['user']['profile']['name']`   | ✅ Yes         | Standard dict access             |

---

## Key Conflicts & Limitations

### Invalid Keys

- Keys that aren’t valid Python identifiers (e.g. contain spaces, dashes, or start with a digit) **can’t** be accessed with dot notation.
- Use bracket access instead:

```python
md = MagiDict({'1-key': 'value', 'my key': 'another'})
print(md['1-key'])        # ✅ 'value'
print(md['my key'])       # ✅ 'another'
print(md.mget('1-key'))   # ✅ 'value'
```

### Method Name Conflicts

Keys that conflict with dict methods must be accessed using brackets or `mget`:

```python

md = MagiDict({'keys': 'my_value', 'items': 'another_value'})

# These return dict methods, not your values

print(md.keys)   # <built-in method keys...>

print(md.items)  # <built-in method items...>

# Use bracket access or mget instead

print(md['keys'])         # ✅ 'my_value'

print(md.mget('keys'))    # ✅ 'my_value'
```

### Protected Empty MagiDicts

Empty MagiDicts returned from missing or `None` values are **read-only** for safety:

```python
md = MagiDict({'user': None})
md.user['name'] = 'Alice'  # ❌ TypeError
```

---

## Summary

✅ Dot strings for quick, explicit lookups <br>
✅ Quoted segments for keys containing dots <br>
✅ Automatic type conversion with escape hatches <br>
✅ Attribute access for clean chaining <br>
✅ Automatic handling of mixed structures <br>
✅ Fully compatible with standard dict syntax <br>

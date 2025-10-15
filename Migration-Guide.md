# Migration Guide

Thinking of replacing your existing dictionary-handling code with MagiDict?
This guide walks you through the process — from standard Python `dict`s and `.get()` chains to the simplicity of **dot notation and safe access**.

---

## Why Migrate?

If your project uses a lot of code like this:

```python
config.get('database', {}).get('connection', {}).get('host')
```

Or if you’re tired of `KeyError`, `TypeError`, or `NoneType` surprises,
then migrating to MagiDict is a drop-in improvement — giving you:

✅ Cleaner syntax
✅ Safe chaining (no crashes)
✅ Automatic recursive wrapping
✅ Full compatibility with standard `dict` operations

---

## From `dict` to MagiDict

### Before

```python
config = {
    'database': {
        'connection': {
            'host': 'localhost',
            'port': 5432
        }
    }
}

host = config.get('database', {}).get('connection', {}).get('host', 'unknown')
```

### After

```python
from magidict import MagiDict

config = MagiDict({
    'database': {
        'connection': {
            'host': 'localhost',
            'port': 5432
        }
    }
})

host = config.database.connection.host or 'unknown'
```

Same behavior — but far more readable and safe.

---

## 🧙‍♂️ Attribute Access vs. `.get()`

MagiDict replaces long `.get()` chains with **dot notation**, but all dict methods still work.

| Operation        | `dict`                           | `MagiDict`       |
| ---------------- | -------------------------------- | ---------------- |
| Safe key lookup  | `obj.get('a', {})`               | `obj.a`          |
| Default fallback | `obj.get('a', {}).get('b', 'x')` | `obj.a.b or 'x'` |
| Direct access    | `obj['a']['b']`                  | `obj.a.b`        |
| Bracket write    | ✅                                | ✅                |
| Attribute write  | ❌                                | ❌ (by design)    |

MagiDict maintains **dict compatibility**, so most of your old code will “just work.”

---

## Step-by-Step Migration Plan

### Identify Nested Dict Access

Search your codebase for nested `.get()` chains or complex subkey lookups:

```python
data.get('user', {}).get('profile', {}).get('email')
```

### Replace the Root Object

Wrap your root dictionaries in MagiDict:

```python
from magidict import MagiDict
data = MagiDict(data)
```

All nested dicts are automatically converted.

### Replace `.get()` Chains with Attribute Access

Convert nested `.get()` lookups to dot-style access:

```python
# Before
name = data.get('user', {}).get('profile', {}).get('name')

# After
name = data.user.profile.name
```

### Handle Missing Keys Safely

Instead of adding default empty dicts in `.get()` chains, rely on MagiDict’s safe return values:

```python
# Before
settings = data.get('user', {}).get('settings', {}).get('theme', 'default')

# After
settings = data.user.settings.theme or 'default'
```

### Convert to `dict` When Needed

When returning data to APIs, writing to files, or serializing:

```python
plain = data.disenchant()
```

---

## 🪄 Migrating from Other Libraries

If you’ve been using similar tools like **DotMap**, **Box**, or **AttrDict**,
MagiDict offers similar convenience — but with more **safety**, **type integrity**, and **recursion handling**.

| Feature                   | DotMap     | Box   | MagiDict |
| ------------------------- | ---------- | ----- | -------- |
| Safe chaining             | ⚠️ No      | ⚠️ No | ✅ Yes    |
| None protection           | ❌          | ❌     | ✅        |
| Circular references       | ❌          | ❌     | ✅        |
| Pickle / deepcopy support | ⚠️ Partial | ✅     | ✅ Full   |
| Recursive conversion      | ✅          | ✅     | ✅        |
| Read-only empties         | ❌          | ❌     | ✅        |

MagiDict is a **strict superset** of most popular dict-access libraries — with added safety and stability.

---

## Migration Example: API Response Handling

### Before

```python
response = {
    'data': {
        'user': {
            'name': 'Alice',
            'email': 'alice@example.com'
        }
    }
}

email = response.get('data', {}).get('user', {}).get('email', 'unknown')
```

### After

```python
from magidict import MagiDict

response = MagiDict({
    'data': {
        'user': {
            'name': 'Alice',
            'email': 'alice@example.com'
        }
    }
})

email = response.data.user.email or 'unknown'
```

✅ No risk of KeyError
✅ Cleaner and safer
✅ Easier refactoring

---

## Migration Example: Configuration Files

### Before

```python
import json

with open('config.json') as f:
    config = json.load(f)

print(config.get('database', {}).get('port', 3306))
```

### After

```python
from magidict import magi_load

with open('config.json') as f:
    config = magi_load(f)

print(config.database.port or 3306)
```

`magi_load()` automatically wraps JSON data into a MagiDict — no manual conversion needed.

---

## Common Migration Pitfalls

| Pitfall                                       | Solution                                                  |
| --------------------------------------------- | --------------------------------------------------------- |
| Attribute assignment (`md.user.name = "Bob"`) | Use bracket syntax instead (`md['user']['name'] = "Bob"`) |
| JSON serialization fails                      | Call `disenchant()` first                                 |
| Custom object types                           | Wrap only the dict portions                               |
| Iterating over deeply nested MagiDicts        | Convert to dict for speed                                 |
| Comparing MagiDicts to dicts                  | Use `md.disenchant()` for equality checks                 |

---

## Batch Migration Script (Optional)

You can quickly migrate your project with a find-and-replace pattern.
For example, in PowerShell:

```powershell
Get-ChildItem -Recurse -Include *.py |
    ForEach-Object {
        (Get-Content $_.FullName) `
        -replace '\.get\(', '' `
        -replace '\)\.get\(', '.' `
        -replace '\)\)', '' `
        | Set-Content $_.FullName
    }
```

*(Adjust patterns as needed — this is just a starting point.)*

---

## Summary

| Migration Area    | Action                              |
| ----------------- | ----------------------------------- |
| Root objects      | Wrap with `MagiDict()`              |
| `.get()` chains   | Replace with dot notation           |
| Default fallbacks | Use `or <default>`                  |
| Serialization     | Use `.disenchant()`                 |
| Custom classes    | Wrap nested dicts only              |
| JSON loading      | Use `magi_load()` or `magi_loads()` |

---

## Next Steps

* Learn **[[Safe Access Methods](https://chatgpt.com/c/Safe-Access-Methods)](Safe-Access-Methods)** for reliable lookups
* Check **[[Converting Back to Dict](https://chatgpt.com/c/Converting-Back-to-Dict)](Converting-Back-to-Dict)** for export patterns
* Review **[[Best Practices](https://chatgpt.com/c/Best-Practices)](Best-Practices)** for clean and consistent use

# Best Practices

MagiDict gives you the power of safe, elegant access to complex data — but like any good spellbook, it’s best used with care and consistency.
This page covers **recommended usage patterns**, **common pitfalls**, and **performance tips** to help you get the most out of MagiDict in real-world applications.

---

## 1. Use MagiDict for Exploration, Configuration, and APIs

MagiDict shines when you’re working with **nested, semi-structured, or unpredictable data** — like JSON responses, configs, or logs.

### ✅ Good Use Cases

- JSON or REST API responses
- Configuration files (`config.json`, `.env`, etc.)
- Interactive data exploration
- Data transformation scripts
- Safe schema inspection

### ⚠️ Avoid for

- Extremely large datasets
- Performance-critical inner loops
- Simple flat dictionaries where attribute access adds no value

```python
# Great example
config = MagiDict({'database': {'host': 'localhost', 'port': 5432}})
print(config.database.host)  # 'localhost'

# Overkill example
data = MagiDict({'a': 1, 'b': 2})  # Regular dict would be fine here
```

---

## 2. Prefer Attribute Access for Readability

Attribute access (`md.user.profile.name`) makes your code cleaner and safer than long chains of `.get()` or bracket lookups.

```python
# Instead of:
name = data.get('user', {}).get('profile', {}).get('name', 'Unknown')

# Use:
name = data.user.profile.name or 'Unknown'
```

This is especially useful for data inspection and exploratory analysis in notebooks or REPL sessions.

---

## 3. Use Brackets for Assignment

Attribute access is for reading — not writing.
MagiDict prevents attribute assignment to avoid confusion and unintended mutations.

```python
md = MagiDict({'user': {'name': 'Alice'}})

# ❌ Not allowed:
md.user.name = 'Keanu'

# ✅ Correct way:
md['user']['name'] = 'Keanu'
```

This design choice prevents silent overwrites of internal methods or properties.

---

## 4. Handle None and Missing Keys Gracefully

MagiDict returns an **empty MagiDict** for missing or `None` keys — preventing crashes but requiring awareness.

```python
print(md.user.settings.theme.dark_mode)  # MagiDict({})
```

When you need a real `None` instead of a placeholder, use the `none()` helper:

```python
from magidict import none

if none(md.user.settings.theme.dark_mode) is None:
    print("No theme configured")
```

✅ Use `none()` whenever you want to distinguish between "missing" and "empty."

---

## 5. Use `mget()` for Dynamic or Invalid Keys

When keys can’t be accessed with dot notation (e.g., they contain spaces, dashes, or numbers), use `mget()` or its shorthand `mg()`.

```python
md = MagiDict({'1-key': 'value', 'user name': 'Alice'})

print(md.mget('1-key'))      # 'value'
print(md.mg('user name'))    # 'Alice'
```

This also works when keys are determined dynamically at runtime.

---

## 6. Use `strict_get()` for Mandatory Tuple Keys

When you need to ensure a key exists and want to raise an error if it doesn’t, use `strict_get()` or its shorthand `sg()`.

```python
md = MagiDict({('user', 'name'): 'Alice'}
print(md.strict_get('user', 'name'))  # 'Alice'
print(md.sg('user', 'age'))            # Raises KeyError
```

## 7. Convert Back to Dicts for Performance

If you’re working in a performance-critical context, convert your MagiDict to a plain dict using `disenchant()`.

```python
if heavy_computation:
    raw = md.disenchant()
    process(raw)  # Use regular dict for faster operations
```

After processing, you can always “re-enchant” it:

```python
from magidict import enchant
md = enchant(raw)
```

This approach combines **speed** with **safety** when needed.

---

## 8. Work Safely with Collections

You can navigate safely through lists, tuples, and nested collections inside MagiDicts.

```python
data = MagiDict({
    'users': [{'name': 'Alice'}, {'name': 'Keanu'}]
})

print(data.users[0].name)      # 'Alice'
print(data['users', 1, 'name'])  # 'Keanu'
print(data['users', 2, 'name'])  # MagiDict({})
```

For safe programmatic access, use **tuples** instead of dot strings.

---

## 9. Be Mindful of Circular References

Circular and self-referential data structures are supported, but should be used intentionally.

```python
md = MagiDict({'root': 'data'})
md['self'] = md  # circular reference

print(md.self.root)  # 'data'
```

✅ Works safely with `pickle`, `deepcopy`, and `disenchant()`
⚠️ Will not serialize to JSON (`ValueError`)

---

## 10. Combine MagiDict with JSON Utilities

When working with APIs or configurations, use MagiDict’s built-in helpers:

```python
from magidict import magi_loads, magi_load

# Load from string
md = magi_loads('{"user": {"name": "Alice"}}')

# Load from file
with open('config.json') as f:
    config = magi_load(f)

print(config.user.name)
```

These ensure automatic recursive conversion into MagiDicts — no manual wrapping needed.

---

## 11. Keep Protected Empty MagiDicts Read-Only

Empty MagiDicts returned from missing or `None` values are **intentionally immutable**.
Trying to modify them raises a `TypeError` to prevent silent data corruption.

```python
md = MagiDict({'user': None})

# ❌ This fails:
md.user['name'] = 'Neo'  # TypeError

# ✅ Handle safely:
if none(md.user):
    md['user'] = {'name': 'Neo'}
```

---

## 12. Don’t Overuse MagiDict in Hot Paths

While MagiDict is efficient for what it does, it’s not meant to replace `dict` in performance-critical loops.

If you need to process large datasets repeatedly:

- Convert once with `disenchant()`
- Use plain dicts for computation
- Re-wrap later if needed

---

## 🧾 Summary

| Best Practice                            | Description                                 |
| ---------------------------------------- | ------------------------------------------- |
| Use for configs, JSON, and nested data   | Ideal for semi-structured sources           |
| Convert back for speed                   | Use `disenchant()` when performance matters |
| Safe chaining                            | Never worry about `KeyError`                |
| Attribute for reads, brackets for writes | Prevents confusion                          |
| Use `none()`                             | Distinguish between missing and real None   |
| Use `mget()`                             | Handle invalid or dynamic keys              |
| Use `strict_get()`                       | Enforce mandatory keys with errors          |
| Combine with JSON tools                  | Load and save easily                        |

---

## Next Steps

- Deepen your understanding with **[Performance Guide](Performance-Guide)**
- Learn about **[Safe Access Methods](Safe-Access-Methods)** for advanced error handling
- Explore **[Serialization](Serialization)** for storing and restoring data safely

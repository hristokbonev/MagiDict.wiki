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

### Behavior

- Works with **both dict keys and list indices**.
- Missing keys and invalid indices return `None`.

```python
md['users.2.name']   # None
md['users.0.email']  # None
```

This pattern is ideal when you want **safe access** and are okay with `None` for missing data.

---

### Why Use It?

- Safe chaining — no try/except needed
- Works with mixed lists and dicts
- Perfect for data exploration or uncertain structures (like JSON APIs)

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

| Pattern              | Example                         | Raises Errors? | Use Case               |
| -------------------- | ------------------------------- | -------------- | ---------------------- |
| **Attribute access** | `md.user.profile.name`          | ❌ No          | Safe, clean navigation |
| **Dot string**       | `md['user.profile.name']`       | ❌ No          | Safe, explicit lookups |
| **Bracket**          | `md['user']['profile']['name']` | ✅ Yes         | Standard dict access   |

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

### Protected Empty MagiDicts

Empty MagiDicts returned from missing or `None` values are **read-only** for safety:

```python
md = MagiDict({'user': None})
md.user['name'] = 'Alice'  # ❌ TypeError
```

---

## Summary

✅ Dot strings for quick, explicit lookups <br>
✅ Attribute access for clean chaining <br>
✅ Automatic handling of mixed structures <br>
✅ Fully compatible with standard dict syntax <br>

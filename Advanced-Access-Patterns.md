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

* Works with **both dict keys and list indices**.
* Missing keys raise `KeyError`, and invalid indices raise `IndexError`, just like standard dict/list behavior.

```python
md['users.2.name']   # ❌ IndexError
md['users.0.email']  # ❌ KeyError
```

This pattern is ideal when you want **explicit error feedback** for debugging or validation.

---

## Tuple and List Key Paths

For **safe nested access**, you can use a **tuple or list** of keys instead.
If any key or index is missing, MagiDict returns an **empty MagiDict** instead of raising an error.

```python
md = MagiDict({
    'users': [
        {'name': 'Alice', 'id': 1},
        {'name': 'Keanu', 'id': 2}
    ]
})

print(md['users', 0, 'name'])   # 'Alice'
print(md['users', 1, 'id'])     # 2
print(md['users', 2, 'name'])   # MagiDict({})
print(md['users', 0, 'email'])  # MagiDict({})
```

### Why Use It?

* Safe chaining — no try/except needed
* Works with mixed lists and dicts
* Perfect for data exploration or uncertain structures (like JSON APIs)

---

## Tuple Key Priority

If your dictionary actually contains a **tuple key**, MagiDict will prioritize that exact key before treating it as a path.

```python
md = MagiDict({
    ('users', 0, 'name'): 'Overridden',
    'users': [{'name': 'Alice'}]
})

print(md['users', 0, 'name'])  # 'Overridden'
```

This ensures backward compatibility with dicts that use tuples as literal keys.

---

## Mixing Access Styles

You can mix and match **dot access**, **bracket access**, and **tuple access** in the same expression.
MagiDict doesn’t restrict you to one style.

```python
md = MagiDict({'user': {'profile': {'name': 'Alice', 'age': 30}}})

print(md.user['profile'].name)         # 'Alice'
print(md['user', 'profile', 'age'])    # 30
print(md['user.profile.age'])          # 30
```

This flexibility lets you use whichever syntax best fits your situation.

---

## When to Use Which Pattern

| Pattern              | Example                         | Raises Errors? | Use Case                   |
| -------------------- | ------------------------------- | -------------- | -------------------------- |
| **Attribute access** | `md.user.profile.name`          | ❌ No           | Safe, clean navigation     |
| **Dot string**       | `md['user.profile.name']`       | ✅ Yes          | Strict lookups, validation |
| **Tuple/list**       | `md['user', 'profile', 'name']` | ❌ No           | Safe, dynamic access       |
| **Bracket**          | `md['user']['profile']['name']` | ✅ Yes          | Standard dict access       |

---

## Key Conflicts & Limitations

### Invalid Keys

* Keys that aren’t valid Python identifiers (e.g. contain spaces, dashes, or start with a digit) **can’t** be accessed with dot notation.
* Use bracket or tuple access instead:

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

## Example: Real-World Pattern Mix

```python
data = MagiDict({
    'api': {
        'response': [
            {'status': 'ok', 'code': 200},
            {'status': 'error', 'code': 500}
        ]
    }
})

# Attribute-style for readability
print(data.api.response[0].status)  # 'ok'

# Tuple style for safe traversal
print(data['api', 'response', 1, 'error', 'message'])  # MagiDict({})

# Dot string for strict lookup
print(data['api.response.1.code'])  # 500
```

Each method works seamlessly together — you choose between **strictness** and **safety** depending on context.

---

## Summary

✅ Dot strings for quick, explicit lookups
✅ Tuples/lists for safe nested traversal
✅ Attribute access for clean chaining
✅ Automatic handling of mixed structures
✅ Fully compatible with standard dict syntax

---

## Next Steps

* Learn more about **[[Safe Access Methods](https://chatgpt.com/c/Safe-Access-Methods)](Safe-Access-Methods)** for controlled fallbacks
* Explore **[[Recursive Conversion](https://chatgpt.com/c/Recursive-Conversion)](Recursive-Conversion)** to understand how MagiDict handles nested structures
* Read about **[[Working with Collections](https://chatgpt.com/c/Working-with-Collections)](Working-with-Collections)** for lists, tuples, and sets

---

Would you like me to generate this as a `.md` file with proper GitHub Wiki–style internal links (`[[Page-Name]]`) and formatting for upload?
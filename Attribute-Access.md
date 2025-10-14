
# Attribute Access

MagiDict’s most powerful feature is **attribute-style access** — letting you navigate nested dictionaries using **dot notation** instead of brackets.
It’s clean, safe, and automatically handles missing keys and `None` values for you.

---

## What Is Attribute Access?

In a normal Python dictionary, accessing nested keys is often clunky and error-prone:

```python
config = {'user': {'profile': {'name': 'Alice'}}}
name = config.get('user', {}).get('profile', {}).get('name', 'unknown')
```

With **MagiDict**, the same thing becomes elegant and safe:

```python
from magidict import MagiDict

config = MagiDict({'user': {'profile': {'name': 'Alice'}}})
print(config.user.profile.name)  # 'Alice'
```

If any intermediate key doesn’t exist, you’ll simply get an **empty MagiDict** instead of an error — so you can keep chaining freely.

---

## Safe Chaining

Missing or `None` values won’t break your code.
MagiDict will always return a *safe*, empty MagiDict placeholder that allows continued chaining.

```python
md = MagiDict({'user': {'name': 'Alice'}})

# No KeyError or AttributeError!
print(md.user.settings.theme.dark_mode)  # MagiDict({})
```

You can safely check or evaluate without exceptions:

```python
if md.user.settings.theme.dark_mode:
    print("Dark mode is enabled")
else:
    print("Theme not set, but no errors!")  # ✅
```

---

## None Handling

When a value is explicitly `None`, MagiDict also returns an empty MagiDict for safe chaining:

```python
md = MagiDict({'user': {'nickname': None}})
print(md.user.nickname.stage_name)  # MagiDict({})
```

If you want to convert such placeholders back to real `None`, use the helper function `none()`:

```python
from magidict import none

print(none(md.user.nickname))  # None
```

This helps distinguish between actual nested structures and missing values.

---

## Auto-Conversion of Nested Dicts

Whenever you access a nested dictionary, MagiDict automatically converts it into another MagiDict — even if it wasn’t one before.

```python
data = {'company': {'departments': {'engineering': {'employees': 50}}}}
md = MagiDict(data)

print(md.company.departments.engineering.employees)  # 50
```

This conversion happens recursively, so you can treat any nested dict as a MagiDict immediately.

---

## Mixing Attribute and Bracket Access

You can freely mix dot and bracket access styles depending on your needs:

```python
md = MagiDict({'user': {'name': 'Alice', 'details': {'age': 30}}})

print(md.user['name'])       # 'Alice'
print(md['user'].details)    # MagiDict({'age': 30})
print(md.user.details.age)   # 30
```

---

## Handling Invalid Attribute Names

Some keys aren’t valid Python identifiers (e.g., start with a digit or contain spaces or dashes).
Those can’t be accessed with dot notation — but you can still access them safely using brackets or `mget()`.

```python
md = MagiDict({
    '1-key': 'value',
    'my key': 'another',
    'valid': 'ok'
})

# Invalid identifiers → must use brackets or mget
print(md['1-key'])       # 'value'
print(md.mget('my key')) # 'another'

# Valid identifiers → dot notation works
print(md.valid)          # 'ok'
```

---

## Attribute Conflicts with Dict Methods

Some keys share names with built-in dict methods, such as `keys`, `values`, `items`, or `update`.
In these cases, dot notation will return the method itself instead of your value.

```python
md = MagiDict({'keys': 'my_value', 'items': 'another_value'})

print(md.keys)   # <built-in method keys...>
print(md['keys'])  # 'my_value'
print(md.mget('items'))  # 'another_value'
```

**Tip:**
When in doubt, use `mget()` or brackets for any potentially conflicting keys.

---

## Setting Attributes

Setting values via dot notation is **not supported**, to prevent confusion and silent bugs.
You must use standard dictionary syntax for assignment.

```python
md = MagiDict({'user': {'name': 'Alice'}})

md.user.name = 'Keanu'  # ❌ AttributeError
md['user']['name'] = 'Keanu'  # ✅ Works
```

This ensures you never accidentally overwrite internal methods or attributes.

---

## Recap

| Action                    | Example                             | Result         |
| ------------------------- | ----------------------------------- | -------------- |
| Attribute access          | `md.user.profile.name`              | `'Alice'`      |
| Missing key               | `md.user.settings.theme`            | `MagiDict({})` |
| None value                | `md.user.nickname.stage_name`       | `MagiDict({})` |
| Invalid key               | `md['1-key']` or `md.mget('1-key')` | `'value'`      |
| Conflict with dict method | `md['items']` or `md.mget('items')` | `'value'`      |
| Setting attributes        | ❌ Not allowed                       | Use brackets   |

---

## Next Steps

* Explore **[[Advanced Access Patterns](https://chatgpt.com/c/Advanced-Access-Patterns)](Advanced-Access-Patterns)** to learn about tuples, dots, and list indices
* Learn **[[Safe Access Methods](https://chatgpt.com/c/Safe-Access-Methods)](Safe-Access-Methods)** for advanced control
* Understand **[[Recursive Conversion](https://chatgpt.com/c/Recursive-Conversion)](Recursive-Conversion)** to see how MagiDict keeps everything consistent

---

Would you like me to generate this as a Markdown `.md` file with internal wiki-style links (`[[Page-Name]]`) and GitHub-optimized formatting ready for upload?
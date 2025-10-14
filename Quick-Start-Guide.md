Here’s a well-structured **Quick Start Guide** page for your MagiDict wiki — consistent with your main page’s tone, formatting, and section layout:

---

# Quick Start Guide ⚡

Welcome to **MagiDict** — your new favorite way to access nested data without the endless `.get()` chains!
This guide walks you through installing, creating, and using your first `MagiDict` in just a few minutes.

---

## 🧙‍♂️ Installation

You can install MagiDict directly from PyPI:

```bash
pip install magidict
```

Once installed, import it in your project:

```python
from magidict import MagiDict
```

---

## 🚀 Creating Your First MagiDict

Create a `MagiDict` just like a normal dictionary:

```python
from magidict import MagiDict

md = MagiDict({
    'user': {
        'profile': {
            'name': 'Alice',
            'age': 30
        }
    }
})
```

That’s it — you now have a fully functional `MagiDict`!

---

## ✨ Accessing Data with Magic

### 1. Attribute-Style Access

Access nested values safely using dot notation:

```python
print(md.user.profile.name)  # 'Alice'
print(md.user.profile.age)   # 30
```

### 2. Safe Navigation

Missing keys never throw `KeyError` — they return an **empty `MagiDict`** that you can keep chaining:

```python
print(md.user.settings.theme.dark_mode)  # MagiDict({})
```

You can safely check for values:

```python
if md.user.settings.theme.dark_mode:
    print("Dark mode enabled!")
else:
    print("Not set, but no crash!")  # ✅ No exceptions
```

---

## 🪄 Mixed Access Patterns

### Bracket Access Still Works

You can use standard brackets whenever you like:

```python
print(md['user']['profile']['name'])  # 'Alice'
```

### Dot Notation Inside Brackets

For convenience, you can access deeply nested data using dot strings:

```python
print(md['user.profile.age'])  # 30
```

### Tuple or List Key Paths

You can also pass a sequence of keys for safe nested access:

```python
print(md['user', 'profile', 'name'])   # 'Alice'
print(md['user', 'settings', 'theme']) # MagiDict({})
```

---

## 🧩 Handling Missing or `None` Values

`MagiDict` protects you from `NoneType` errors:

```python
md = MagiDict({'user': {'nickname': None}})
print(md.user.nickname.stage_name)  # MagiDict({})
```

If you want the *real* `None` back:

```python
from magidict import none

print(none(md.user.nickname))  # None
```

---

## 🪶 Safe Access with `mget()`

When you need to access keys that aren’t valid attribute names or want a default value:

```python
md = MagiDict({'1-key': 'value', 'name': None})

print(md.mget('1-key'))         # 'value'
print(md.mget('missing'))       # MagiDict({})
print(md.mget('missing', 42))   # 42
```

There’s also a shorthand:

```python
md.mg('1-key')  # Same as md.mget('1-key')
```

---

## 🔄 Converting Back to a Standard Dict

When you’re done and need a regular `dict` again:

```python
data = md.disenchant()
print(type(data))  # <class 'dict'>
```

---

## 💡 Example: Safe Configuration Access

```python
config = MagiDict({
    'database': {
        'connection': {'host': 'localhost'}
    }
})

# Safe and readable
host = config.database.connection.host or 'unknown'
print(host)  # 'localhost'

# Even if connection or host were missing, no errors would occur
```

---

## 🧠 Summary

✅ Safe, chainable attribute access
✅ Works seamlessly with dict syntax
✅ Handles `None` and missing keys gracefully
✅ Converts easily between `dict` and `MagiDict`
✅ Fully compatible with standard dict methods

---

## 🔗 Next Steps

* Learn more about **[[Attribute Access](https://chatgpt.com/c/Attribute-Access)](Attribute-Access)** and **[[Safe Access Methods](https://chatgpt.com/c/Safe-Access-Methods)](Safe-Access-Methods)**
* Explore **[[Advanced Access Patterns](https://chatgpt.com/c/Advanced-Access-Patterns)](Advanced-Access-Patterns)**
* Dive into **[[Recursive Conversion](https://chatgpt.com/c/Recursive-Conversion)](Recursive-Conversion)** to understand how MagiDict handles nested structures

---

Would you like me to format this in Markdown optimized for GitHub Wiki (with internal wiki links, badges, and consistent spacing)? I can provide the final `.md` version ready for upload.
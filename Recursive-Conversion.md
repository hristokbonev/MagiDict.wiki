# Recursive Conversion

One of MagiDict’s most powerful features is its **recursive conversion** system.
It ensures that *every nested dictionary* — no matter how deep — automatically becomes a MagiDict, allowing you to use safe and consistent attribute access throughout your data.

---

## What Is Recursive Conversion?

Recursive conversion means that when you create a `MagiDict`, all nested dictionaries inside it are automatically converted into `MagiDict` instances — **recursively**.

This happens both at initialization and whenever you assign new data.

```python
from magidict import MagiDict

data = {
    'company': {
        'departments': {
            'engineering': {
                'employees': 50
            }
        }
    }
}

md = MagiDict(data)

print(md.company.departments.engineering.employees)  # 50
```

✅ No manual conversions
✅ Works for any nesting depth
✅ Fully automatic

---

## How It Works

When you create or update a MagiDict:

* All nested `dict` objects are automatically wrapped in `MagiDict`.
* Lists, tuples, and other containers are scanned recursively, converting any dictionaries they contain.
* Circular references are tracked internally and safely preserved.

This behavior is handled internally through MagiDict’s `_hook()` and `_hook_with_memo()` methods.

---

## Example: Deeply Nested Data

Recursive conversion allows you to work seamlessly with very deep structures.

```python
md = MagiDict({
    'root': {
        'layer1': {
            'layer2': {
                'layer3': {
                    'value': 123
                }
            }
        }
    }
})

print(md.root.layer1.layer2.layer3.value)  # 123
```

Without MagiDict, this would require multiple `.get()` calls and defensive code — but here, it’s effortless.

---

## Conversion Inside Collections

MagiDict doesn’t stop at dictionaries — it also looks **inside sequences and mappings**.
Lists, tuples, and sets that contain dictionaries will have those dicts converted automatically.

```python
data = {
    'users': [
        {'name': 'Alice', 'role': {'title': 'Engineer'}},
        {'name': 'Keanu', 'role': {'title': 'Actor'}}
    ]
}

md = MagiDict(data)

print(md.users[0].role.title)  # 'Engineer'
print(md.users[1].role.title)  # 'Actor'
```

You can even have tuples, nested lists, or namedtuples — MagiDict handles them all gracefully.

---

## Recursive Conversion on Updates

The conversion logic isn’t limited to initialization — it also applies whenever you modify your MagiDict.

```python
md = MagiDict()
md['settings'] = {'theme': {'dark_mode': True}}

print(type(md.settings))          # <class 'magidict.MagiDict'>
print(md.settings.theme.dark_mode)  # True
```

No matter how you insert new data, nested dicts will always become MagiDicts.

---

## Circular Reference Handling

MagiDict gracefully handles **circular references** during conversion, deepcopy, and disenchantment.
It uses memoization internally to prevent infinite recursion.

```python
md = MagiDict({'name': 'root'})
md['self'] = md  # Circular reference

print(md.self.name)       # 'root'
print(md.self.self.name)  # 'root'
```

Even with recursive or self-referential data, MagiDict behaves predictably.

---

## Integration with `disenchant()`

Recursive conversion works *in both directions*.
Just as nested dicts are turned into MagiDicts, you can convert everything back into standard Python objects using `disenchant()`:

```python
nested_dict = md.disenchant()
print(type(nested_dict))         # <class 'dict'>
print(type(nested_dict['self'])) # <class 'dict'>
```

The `disenchant()` method recursively walks through the structure and converts all MagiDicts back into regular dicts — safely preserving circular references.

---

## Special Considerations

### 1. Performance

Recursive conversion is optimized and memoized, but deep structures with thousands of nested objects may still take noticeable time to convert.
For performance-critical code, you can temporarily convert back to plain dicts:

```python
if need_speed:
    raw = md.disenchant()
    # Use raw dict in performance-sensitive loops
```

### 2. Immutable Sequences

Immutable collections (like tuples or namedtuples) are recreated with converted members, not modified in place.

### 3. Non-Dict Containers

Non-collection objects (ints, strings, floats, etc.) are left untouched.

---

## Recap

| Operation               | Description                                   |
| ----------------------- | --------------------------------------------- |
| **Initialization**      | Converts all nested dicts to MagiDicts        |
| **Assignment / Update** | Automatically hooks nested dicts              |
| **Collections**         | Converts dicts inside lists, tuples, and sets |
| **Circular References** | Safely handled with memoization               |
| **Disenchanting**       | Converts everything back to plain dicts       |

---

## Example: Real-World Usage

```python
from magidict import MagiDict

config = MagiDict({
    'app': {
        'settings': {
            'theme': {
                'color': 'blue',
                'modes': [{'name': 'dark'}, {'name': 'light'}]
            }
        }
    }
})

# Safe and clean access
print(config.app.settings.theme.color)        # 'blue'
print(config.app.settings.theme.modes[1].name)  # 'light'

# Convert back to dict
plain = config.disenchant()
print(type(plain))  # <class 'dict'>
```

Recursive conversion keeps the experience consistent and safe — no matter how complex your data gets.

---

## Next Steps

* Explore **[[Working with Collections](https://chatgpt.com/c/Working-with-Collections)](Working-with-Collections)** to learn how MagiDict handles sequences
* Learn how to **[[Convert Back to Dict](https://chatgpt.com/c/Converting-Back-to-Dict)](Converting-Back-to-Dict)** with `disenchant()`
* Dive into **[[Circular References](https://chatgpt.com/c/Circular-References)](Circular-References)** for more on complex data handling

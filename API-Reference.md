# Complete reference for all MagiDict methods and functions.

## MagiDict Class

### Constructor

#### `MagiDict(*args, **kwargs)`

Creates a new MagiDict instance with automatic recursive conversion of nested dictionaries.

**Parameters:**

- `*args`: Same arguments accepted by the built-in `dict()`
- `**kwargs`: Same keyword arguments accepted by the built-in `dict()`

**Returns:** A new `MagiDict` instance

**Examples:**

```python
# From dict
md = MagiDict({'key': 'value'})

# From keyword arguments
md = MagiDict(name='Alice', age=30)

# From tuple pairs
md = MagiDict([('key1', 'val1'), ('key2', 'val2')])

# Empty MagiDict
md = MagiDict()
```

**Behavior:**

- Recursively converts all nested `dict` objects to `MagiDict`
- Handles circular references using memoization
- Preserves data types for non-dict objects
- Processes nested structures in lists, tuples, and other sequences

---

### Access Methods

#### `__getitem__(keys)`

Standard dictionary item access with extended functionality.

**Parameters:**

- `keys`: Can be:
  - Single key (standard dict behavior)
  - String with dots for nested access
  - List/tuple of keys for safe nested access

**Returns:** The value at the specified key(s)

**Raises:**

- `KeyError`: When key doesn't exist (single key or dot notation)
- `IndexError`: When list index is out of bounds (dot notation)

**Examples:**

```python
md = MagiDict({
    'user': {'name': 'Alice'},
    'items': [{'id': 1}, {'id': 2}]
})

# Standard access
md['user']              # {'name': 'Alice'}

# Dot notation in brackets
md['user.name']         # 'Alice'
md['items.0.id']        # 1

# Tuple/list access (safe - returns empty MagiDict on error)
md['user', 'name']      # 'Alice'
md['user', 'email']     # MagiDict({})
md['items', 5, 'id']    # MagiDict({})
```

#### `__getattr__(name)`

Enables attribute-style access to dictionary keys.

**Parameters:**

- `name`: String key to access

**Returns:**

- The value if key exists and is not `None`
- Empty `MagiDict` if key doesn't exist
- Empty `MagiDict` if value is `None` (for safe chaining)

**Examples:**

```python
md = MagiDict({
    'name': 'Alice',
    'nickname': None,
    'nested': {'value': 42}
})

md.name                    # 'Alice'
md.email                   # MagiDict({}) - missing
md.nickname                # MagiDict({}) - None value
md.nickname.stage_name     # MagiDict({}) - safe chaining
md.nested.value            # 42
```

**Special Attributes:**

- `_from_none`: Boolean flag indicating if MagiDict was created from `None`
- `_from_missing`: Boolean flag indicating if MagiDict was created from missing key

#### `mget(key, default=...)`

Safe get method that returns empty MagiDict for missing keys or None values.

**Parameters:**

- `key`: Key to retrieve
- `default`: (Optional) Default value to return if key doesn't exist

**Returns:**

- The value if key exists and is not `None`
- Empty `MagiDict` if key missing (unless custom default provided)
- Empty `MagiDict` if value is `None` (unless default explicitly set to `None`)

**Examples:**

```python
md = MagiDict({
    'name': 'Alice',
    'nickname': None,
    '1-invalid': 'value'
})

md.mget('name')              # 'Alice'
md.mget('email')             # MagiDict({})
md.mget('nickname')          # MagiDict({})
md.mget('1-invalid')         # 'value' - works with invalid identifiers!
md.mget('missing', 'default') # 'default'
```

#### `mg(key, default=...)`

Shorthand alias for `mget()`. Identical functionality.

**Examples:**

```python
md.mg('key')           # Same as md.mget('key')
md.mg('key', 'default') # Same as md.mget('key', 'default')
```

#### `strict_get(*keys)`

Strict get method that raises `KeyError` for missing keys and returns `None` for keys with `None` values.
**Parameters:**

- `*keys`: Sequence of keys for nested access (supports tuple keys)
  **Returns:**
- The value if all keys exist
- `None` if the final key exists but its value is `None`
- Raises `KeyError` if any key in the sequence is missing
  **Examples:**

```python
md = MagiDict({
    'user': {'name': 'Alice', 'age': None},
    ('tuple', 'key'): 'value'
})
md.strict_get('user')            # MagiDict({'name': 'Alice', 'age': None})
md.strict_get('user', 'name')    # 'Alice'
md.strict_get('user', 'age')     # None
md.strict_get('missing')         # Raises KeyError
md.strict_get(('tuple', 'key'))  # 'value'
md.strict_get(('tuple', 'missing')) # Raises KeyError
```

#### `sg(*keys)`

Shorthand alias for `strict_get()`. Identical functionality.
**Examples:**

````python
md.sg('user')            # Same as md.strict_get('user')
md.sg('user', 'name')    # Same as md.strict_get('user', 'name')
---

### Modification Methods

#### `__setitem__(key, value)`

Sets a key-value pair. Automatically converts nested dicts to MagiDict.

**Parameters:**
- `key`: Key to set
- `value`: Value to set (nested dicts auto-converted)

**Raises:**
- `TypeError`: If called on protected empty MagiDict (from None/missing)

**Examples:**

```python
md = MagiDict()
md['name'] = 'Alice'
md['nested'] = {'key': 'value'}  # Auto-converts to MagiDict
md.nested.key  # 'value'
````

#### `__delitem__(key)`

Deletes a key from the dictionary.

**Parameters:**

- `key`: Key to delete

**Raises:**

- `KeyError`: If key doesn't exist
- `TypeError`: If called on protected empty MagiDict

**Examples:**

```python
md = MagiDict({'name': 'Alice', 'age': 30})
del md['age']
'age' in md  # False
```

#### `update(*args, **kwargs)`

Updates the dictionary with key-value pairs. Auto-converts nested dicts.

**Parameters:**

- Same as `dict.update()`

**Raises:**

- `TypeError`: If called on protected empty MagiDict

**Examples:**

```python
md = MagiDict({'a': 1})
md.update({'b': 2, 'c': 3})
md.update(d=4, e=5)
```

#### `setdefault(key, default=None)`

Gets value or sets default if key doesn't exist.

**Parameters:**

- `key`: Key to get/set
- `default`: Default value (auto-converted if dict)

**Returns:** Value at key, or default if key didn't exist

**Raises:**

- `TypeError`: If called on protected empty MagiDict

**Examples:**

```python
md = MagiDict({'a': 1})
md.setdefault('a', 10)  # 1 (already exists)
md.setdefault('b', 2)   # 2 (newly set)
```

#### `pop(key, *args)`

Removes and returns value at key.

**Parameters:**

- `key`: Key to pop
- `*args`: Optional default value

**Returns:** Value at key, or default if provided

**Raises:**

- `KeyError`: If key doesn't exist and no default
- `TypeError`: If called on protected empty MagiDict

**Examples:**

```python
md = MagiDict({'a': 1, 'b': 2})
md.pop('a')           # 1
md.pop('c', 'default') # 'default'
md.pop('d')           # KeyError
```

#### `popitem()`

Removes and returns arbitrary (key, value) pair.

**Returns:** Tuple of (key, value)

**Raises:**

- `KeyError`: If dict is empty
- `TypeError`: If called on protected empty MagiDict

#### `clear()`

Removes all items from the dictionary.

**Raises:**

- `TypeError`: If called on protected empty MagiDict

#### `search_key(key)`

Searches for a key in the MagiDict and all nested MagiDicts.

**Parameters:**

- `key`: Key to search for

**Returns:** Key's value if found, else `None`

**Examples:**

```python
md = MagiDict({
    'level1': {
        'level2': {
            'target': 'found me!'
        }
    }
})

md.search_key('target')  # 'found me!'
md.search_key('missing') # None
```

#### `search_keys(key)`

Searches for all occurrences of a key in the MagiDict and nested MagiDicts.

**Parameters:**

- `key`: Key to search for

**Returns:** List of all found values

**Examples:**

```python
md = MagiDict({
    'a': {'target': 1},
    'b': {'target': 2},
    'c': {'other': 3}
})

md.search_keys('target')  # [1, 2]
md.search_keys('other')   # [3]
md.search_keys('missing') # []
```

#### `filter(function, drop_empty=False)`

Filters items based on a function. Optionally drops empty MagiDicts. If function is None, filters out None values.

**Parameters:**

- `function`: Function to determine if item is kept. If None, filters out None values. It can accept either one argument (value) or two arguments (key, value).
- `drop_empty`: If True, removes items that are empty MagiDicts

**Returns:** New filtered `MagiDict` instance

**Examples:**

```python
md = MagiDict({
    'a': 1,
    'b': None,
    'c': MagiDict({}),
    'd': 4
})
# Filter out None values
filtered = md.filter(None) # MagiDict({'a': 1, 'c': MagiDict({}), 'd': 4})

# Filter out None values and empty MagiDicts
filtered_drop = md.filter(None, drop_empty=True) # MagiDict({'a': 1, 'd': 4})

# Custom filter function
def is_even(key, value):
    return value is not None and value % 2 == 0
filtered_custom = md.filter(is_even) # MagiDict({'d': 4})
```

---

### Conversion Methods

#### `disenchant()`

Converts MagiDict and all nested MagiDicts back to standard Python dicts.

**Returns:** Standard Python `dict`

**Examples:**

```python
md = MagiDict({
    'user': {
        'name': 'Alice',
        'contacts': {'email': 'alice@example.com'}
    }
})

regular = md.disenchant()
type(regular)                      # <class 'dict'>
type(regular['user'])              # <class 'dict'>
type(regular['user']['contacts'])  # <class 'dict'>
```

**Features:**

- Handles circular references
- Preserves all data types
- Recursively processes all nested structures

#### `copy()`

Creates a shallow copy of the MagiDict.

**Returns:** New `MagiDict` instance

**Examples:**

```python
md1 = MagiDict({'a': 1, 'b': {'c': 2}})
md2 = md1.copy()

md2['a'] = 10
md1['a']  # 1 (unchanged)

md2['b']['c'] = 20
md1['b']['c']  # 20 (shallow copy - nested objects shared)
```

**Note:** Special flags (`_from_none`, `_from_missing`) are preserved.

---

### Standard Dict Methods

All standard dictionary methods are supported:

#### `keys()`

Returns a view of dictionary keys.

```python
md = MagiDict({'a': 1, 'b': 2})
md.keys()  # dict_keys(['a', 'b'])
```

#### `values()`

Returns a view of dictionary values.

```python
md.values()  # dict_values([1, 2])
```

#### `items()`

Returns a view of (key, value) pairs.

```python
md.items()  # dict_items([('a', 1), ('b', 2)])
```

#### `get(key, default=None)`

Standard dict get method.

```python
md.get('a')        # 1
md.get('z', 'def') # 'def'
```

**Note:** This is the standard dict `get()`, not the MagiDict `mget()`.

#### `__contains__(key)`

Check if key exists (via `in` operator).

```python
'a' in md  # True
'z' in md  # False
```

#### `__len__()`

Returns number of items.

```python
len(md)  # 2
```

#### `__iter__()`

Iterates over keys.

```python
for key in md:
    print(key)
```

#### `fromkeys(seq, value=None)`

Class method to create dict from sequence of keys.

**Parameters:**

- `seq`: Sequence of keys
- `value`: Value for all keys (auto-converted if dict)

**Returns:** New `MagiDict`

```python
md = MagiDict.fromkeys(['a', 'b', 'c'], 0)
# MagiDict({'a': 0, 'b': 0, 'c': 0})
```

---

### Special Methods

#### `__repr__()`

String representation of MagiDict.

```python
md = MagiDict({'a': 1})
repr(md)  # "MagiDict({'a': 1})"
```

#### `__dir__()`

Provides auto-completion support.

**Returns:** List of available attributes including:

- Dictionary keys (if valid identifiers)
- Class methods
- Instance attributes
- Dict methods

#### `__deepcopy__(memo)`

Supports deep copying.

```python
from copy import deepcopy

md1 = MagiDict({'a': {'b': 1}})
md2 = deepcopy(md1)

md2['a']['b'] = 2
md1['a']['b']  # 1 (unchanged)
```

#### `__getstate__()` / `__setstate__(state)`

Pickle support.

```python
import pickle

md = MagiDict({'data': 'value'})
pickled = pickle.dumps(md)
restored = pickle.loads(pickled)
restored.data  # 'value'
```

---

## Utility Functions

### `enchant(d)`

Converts a standard dictionary to MagiDict.

**Parameters:**

- `d`: A standard Python `dict`

**Returns:** `MagiDict` instance

**Raises:**

- `TypeError`: If argument is not a dict

**Examples:**

```python
from magidict import enchant

regular_dict = {'user': {'name': 'Alice'}}
md = enchant(regular_dict)
md.user.name  # 'Alice'
```

### `magi_loads(s, **kwargs)`

Deserializes JSON string directly into MagiDict.

**Parameters:**

- `s`: JSON string
- `**kwargs`: Additional arguments for `json.loads()`

**Returns:** `MagiDict` instance

**Examples:**

```python
from magidict import magi_loads

json_str = '{"user": {"name": "Alice", "age": 30}}'
md = magi_loads(json_str)
md.user.name  # 'Alice'
```

### `magi_load(fp, **kwargs)`

Deserializes JSON file into MagiDict.

**Parameters:**

- `fp`: File-like object containing JSON
- `**kwargs`: Additional arguments for `json.load()`

**Returns:** `MagiDict` instance

**Examples:**

```python
from magidict import magi_load

with open('data.json', 'r') as f:
    md = magi_load(f)
    md.user.name  # Access data
```

### `none(obj)`

Converts empty MagiDict (from None/missing) back to None.

**Parameters:**

- `obj`: Any object to check

**Returns:**

- `None` if obj is empty MagiDict created from None or missing key
- The original `obj` otherwise

**Examples:**

```python
from magidict import none

md = MagiDict({'user': None, 'age': 25})

none(md.user)       # None (empty MagiDict from None)
none(md.user.name)  # None (empty MagiDict from missing)
none(md.age)        # 25 (regular value)
none(md['age'])     # 25 (not an empty MagiDict)

# Useful for processing
value = none(md.config.setting)
if value is None:
    print("Setting is missing or None")
```

---

## Protected MagiDict Behavior

Empty MagiDict instances created from `None` values or missing keys are protected from modification:

**Protected Operations:**

- `__setitem__`
- `__delitem__`
- `update()`
- `setdefault()`
- `pop()`
- `popitem()`
- `clear()`

**Checking Protection Status:**

```python
md = MagiDict({'user': None})

# Check if protected
md.user._from_none      # True
md.user._from_missing   # False

# These will raise TypeError
md.user['key'] = 'value'  # TypeError
md.user.update({})        # TypeError

# Bypass using dict methods (not recommended)
dict.__setitem__(md.user, 'key', 'value')  # Works but defeats purpose
```

---

## Method Summary Table

| Method          | Protected? | Auto-converts? | Description           |
| --------------- | ---------- | -------------- | --------------------- |
| `__init__()`    | No         | Yes            | Constructor           |
| `__getitem__()` | No         | No             | Bracket access        |
| `__getattr__()` | No         | No             | Dot access (safe)     |
| `__setitem__()` | Yes        | Yes            | Set value             |
| `__delitem__()` | Yes        | No             | Delete key            |
| `mget()`/`mg()` | No         | No             | Safe get              |
| `update()`      | Yes        | Yes            | Update dict           |
| `setdefault()`  | Yes        | Yes            | Get or set default    |
| `pop()`         | Yes        | No             | Remove and return     |
| `popitem()`     | Yes        | No             | Remove arbitrary item |
| `clear()`       | Yes        | No             | Remove all            |
| `copy()`        | No         | No             | Shallow copy          |
| `disenchant()`  | No         | No             | Convert to dict       |
| `get()`         | No         | No             | Standard dict get     |
| `keys()`        | No         | No             | Get keys              |
| `values()`      | No         | No             | Get values            |
| `items()`       | No         | No             | Get items             |

---

## Type Hints

MagiDict provides basic type hint support:

```python
from typing import Any
from magidict import MagiDict

def process_config(config: MagiDict) -> str:
    return config.user.name or "Unknown"

# Creating with type hints
data: MagiDict = MagiDict({'key': 'value'})
```

**Note:** Due to dynamic attribute access, full type checking for nested attributes is limited. Consider using `# type: ignore` for complex nested access if needed.

---

## Performance Notes

- **Access**: Dot notation (`md.key`) is slightly slower than bracket notation (`md['key']`)
- **Creation**: Initial conversion has overhead for deeply nested structures
- **Memory**: MagiDict instances use slightly more memory than regular dicts due to class overhead
- **Best for**: Configuration, API responses, data exploration
- **Avoid for**: High-performance loops, large-scale data processing

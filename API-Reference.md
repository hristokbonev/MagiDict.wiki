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

---

### Modification Methods

#### `filter(predicate)`

Returns a new MagiDict containing only items that satisfy the given predicate function.

**Parameters:**

- `predicate`: A function that takes a key and value, returning `True` to include the item or `False` to exclude it. If `None`, includes items whose values are not None.

**Returns:** A new `MagiDict` instance with filtered items

**Examples:**

```python
md = MagiDict({
    'name': 'Alice',
    'age': None,
    'email': '',
    'city': 'Wonderland'
})

# Filter out items with None values
filtered_md = md.filter(None)
# Result: MagiDict({'name': 'Alice', 'email': '', 'city': 'Wonderland'})

# Filter items where value length > 5
filtered_md = md.filter(lambda k, v: isinstance(v, str) and len(v) > 5)
# Result: MagiDict({'country': 'Wonderland'})
```

---

### Lookup Methods

#### `search_key(key)`

Recursively searches for the first occurrence of the specified key in the MagiDict and its nested structures.

**Parameters:**

- `key`: The key to search for

**Returns:**

- The value associated with the first occurrence of the key, or `None` if not found

**Examples:**

```python
md = MagiDict({
    'user': {
        'name': 'Alice',
        'details': {
            'age': 30,
            'email': ''
        }
    },
    'settings': {
        'theme': 'dark',
        'email': ''
    }
})
md.search_key('email')  # '' (from user.details)
md.search_key('age')    # 30
md.search_key('theme')  # 'dark'
md.search_key('missing') # None
```

#### `search_keys(key)`

Recursively searches for all occurrences of the specified key in the MagiDict and its nested structures.

**Parameters:**

- `key`: The key to search for

**Returns:**

- A list of all values associated with the specified key, or an empty list if not found

**Examples:**

```python
md = MagiDict({
    'user': {
        'name': 'Alice',
        'details': {
            'age': 30,
            'email': ''
        }
    },
    'settings': {
        'theme': 'dark',
        'email': ''
    }
})
md.search_keys('email')  # ['', ''] (from user.details and settings)
md.search_keys('age')    # [30]
md.search_keys('theme')  # ['dark']
md.search_keys('missing') # []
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

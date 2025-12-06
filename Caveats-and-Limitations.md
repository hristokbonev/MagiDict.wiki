# Caveats and Limitations

Important things to know before using MagiDict in production.

## 1. Key Conflicts with Dict Methods

### The Problem

Keys that match standard `dict` method names cannot be accessed via dot notation.

### Affected Keys

Common conflicting keys include:

- `keys`, `values`, `items`
- `get`, `pop`, `popitem`
- `update`, `clear`, `copy`
- `setdefault`, `fromkeys`

### Example

```python
md = MagiDict({
    'keys': 'my_value',
    'items': 'another_value',
    'get': 'yet_another'
})

# These return methods, NOT your values!
md.keys   # <built-in method keys of MagiDict object>
md.items  # <built-in method items of MagiDict object>
md.get    # <built-in method get of MagiDict object>
```

### Solutions

**Use bracket notation:**

```python
md['keys']   # 'my_value' ✓
md['items']  # 'another_value' ✓
md['get']    # 'yet_another' ✓
```

**Use `mget()` method:**

```python
md.mget('keys')   # 'my_value' ✓
md.mget('items')  # 'another_value' ✓
```

### Prevention

When designing data structures, avoid using dict method names as keys:

```python
# Bad
config = {'keys': [...], 'values': [...]}

# Good
config = {'api_keys': [...], 'default_values': [...]}
```

---

## 2. Invalid Python Identifiers

### The Problem

Keys that aren't valid Python identifiers cannot be accessed via dot notation.

### Invalid Patterns

- Starting with numbers: `'1st'`, `'2nd'`
- Containing spaces: `'my key'`, `'user name'`
- Containing hyphens: `'my-key'`, `'user-id'`
- Containing special characters: `'user@email'`, `'price$'`
- Python keywords: `'class'`, `'def'`, `'return'`

### Example

```python
md = MagiDict({
    '1-key': 'value1',
    'my key': 'value2',
    'my-key': 'value3',
    'user@email': 'value4',
    'class': 'value5'
})

# These cause SyntaxError!
md.1-key        # SyntaxError
md.my key       # SyntaxError
md.my-key       # SyntaxError
md.user@email   # SyntaxError
md.class        # SyntaxError
```

### Solutions

**Use bracket notation:**

```python
md['1-key']        # 'value1' ✓
md['my key']       # 'value2' ✓
md['my-key']       # 'value3' ✓
md['user@email']   # 'value4' ✓
md['class']        # 'value5' ✓
```

**Use `mget()`:**

```python
md.mget('1-key')      # 'value1' ✓
md.mget('my key')     # 'value2' ✓
```

**Use dot notation in brackets:**

```python
md['users.0.user@email']  # Works for nested access
```

---

## 3. Non-String Keys

### The Problem

Non-string keys (integers, tuples, etc.) can only be accessed via bracket notation.

### Example

```python
md = MagiDict({
    1: 'one',
    2: 'two',
    (2, 3): 'tuple_key',
    True: 'boolean_key'
})

# Bracket notation works
md[1]        # 'one' ✓
md[2]        # 'two' ✓
md[(2, 3)]   # 'tuple_key' ✓
md[True]     # 'boolean_key' ✓

# Dot notation doesn't work
md.1         # SyntaxError
md.(2, 3)    # SyntaxError
```

### Solution

Always use brackets or `mget()` for non-string keys:

```python
md[1]           # ✓
md.mget(1)      # ✓
md.get(1)       # ✓ (standard dict get)
```

---

## 4. Protected Empty MagiDicts

### The Problem

Empty MagiDicts created from `None` values or missing keys are protected from modification to prevent silent bugs.

### Example

```python
md = MagiDict({'user': None, 'config': {'theme': 'dark'}})

# These raise TypeError!
md.user['name'] = 'Alice'           # TypeError
md.settings['language'] = 'en'      # TypeError
md.missing.nested['key'] = 'value'  # TypeError
```

### Why This Exists

Prevents silent bugs where you accidentally try to set values on non-existent paths:

```python
# Without protection, this would silently fail to persist
md.settings.theme.color = 'blue'  # Settings doesn't exist!
# Data is lost - no error raised

# With protection, you get immediate feedback
md.settings['theme'] = {'color': 'blue'}  # TypeError - settings missing!
# You realize you need to create the structure first
```

### Solutions

**Initialize the structure first:**

```python
md = MagiDict({'user': None})

# Initialize before setting
md['user'] = {}
md['user']['name'] = 'Alice'  # ✓

# Or in one go
md['user'] = {'name': 'Alice', 'age': 30}  # ✓
```

**Check before setting:**

```python
if 'user' not in md or md['user'] is None:
    md['user'] = {}

md['user']['name'] = 'Alice'  # ✓
```

---

## 5. Setting Attributes Not Supported

### The Problem

You cannot set or update values using dot notation, only bracket notation.

### Example

```python
md = MagiDict({'user': {'name': 'Alice'}})

# These DON'T work!
md.user.name = 'Bob'       # AttributeError
md.user.age = 30           # AttributeError
md.new_key = 'value'       # AttributeError
```

### Why

This is intentional to avoid confusion and potential bugs. It matches standard Python dict behavior.

### Solution

Use bracket notation for all modifications:

```python
md['user']['name'] = 'Bob'   # ✓
md['user']['age'] = 30       # ✓
md['new_key'] = 'value'      # ✓

# Or use update
md.update({'new_key': 'value'})  # ✓
```

### Reading vs Writing

```python
# Reading: Both work
value = md.user.name      # ✓
value = md['user']['name'] # ✓

# Writing: Only brackets work
md['user']['name'] = 'Bob'  # ✓
md.user.name = 'Bob'        # ✗ AttributeError
```

---

## 6. None Value Handling

### The Problem

Dot notation access on `None` values returns empty MagiDict for safe chaining, but bracket notation returns actual `None`.

### Example

```python
md = MagiDict({'user': {'nickname': None}})

# Dot notation returns empty MagiDict
md.user.nickname               # MagiDict({})
md.user.nickname.stage_name    # MagiDict({}) - safe chaining

# Bracket notation returns actual None
md['user']['nickname']         # None
md.user['nickname']            # None
```

### When This Matters

```python
md = MagiDict({'value': None})

# Be careful with conditionals
if md.value:
    print("Has value")  # Doesn't execute (empty MagiDict is falsy)

if md['value'] is None:
    print("Value is None")  # Executes

# Use none() helper for clarity
from magidict import none
if none(md.value) is None:
    print("Value is None or missing")  # Executes
```

---

## Summary Checklist

Before using MagiDict, ensure:

- [ ] Your keys don't conflict with dict method names
- [ ] Your keys are valid Python identifiers (or you're OK using brackets)
- [ ] You understand None value behavior differences
- [ ] You won't need to set values via dot notation
- [ ] Performance is acceptable for your use case
- [ ] You know how to handle JSON serialization
- [ ] You're prepared to handle protected empty MagiDicts

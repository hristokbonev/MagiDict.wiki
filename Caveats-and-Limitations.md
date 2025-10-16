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

**Use tuple access:**

```python
md['keys',]  # 'my_value' ✓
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

### Best Practice

Design your data structures with valid identifiers:

```python
# Bad
data = {'user-name': 'Alice', 'user-id': 123}

# Good
data = {'user_name': 'Alice', 'user_id': 123}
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

### Best Practice

Use string keys when possible for maximum flexibility:

```python
# Good
data = {'id_1': 'one', 'id_2': 'two'}

# Can access multiple ways
data.id_1
data['id_1']
data.mget('id_1')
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

### Bypassing Protection (Not Recommended)

```python
# You can bypass using dict methods, but don't!
dict.__setitem__(md.user, 'key', 'value')  # Works but defeats purpose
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

### Best Practice

**For checking None:**

```python
# Use bracket access
if md['key'] is None:
    ...

# Or use none() helper
from magidict import none
if none(md.key) is None:
    ...
```

**For safe chaining:**

```python
# Use dot notation
value = md.user.settings.theme.color or 'default'
```

## 7. Tuple Keys and strict_get()

### The Problem

Tuple keys cannot be accessed via dot notation, only bracket notation. For missing tuple keys, bracket access returns an empty MagiDict instead of raising KeyError. This is an inevitable trade-off for the list and tuple safe navigation feature. To enforce strict access that raises KeyError for missing keys, use the `strict_get()` method.

### Example

```python
md = MagiDict({('user', 'name'): 'Alice'})
print(md[('user', 'name')])        # 'Alice' ✓
print(md['user', 'name'])           # 'Alice' ✓
print(md['user', 'age'])            # MagiDict({}) - safe navigation, no error
print(md.strict_get('user', 'name'))  # 'Alice' ✓
print(md.sg('user', 'age'))            # Raises KeyError ✗
```

---

## 7. Performance Considerations

### MagiDict is Slower

```python
import timeit

regular = {'a': {'b': {'c': 1}}}
magi = MagiDict({'a': {'b': {'c': 1}}})

# Regular dict is faster
timeit.timeit(lambda: regular['a']['b']['c'])  # ~0.05 µs
timeit.timeit(lambda: magi['a']['b']['c'])     # ~0.08 µs
timeit.timeit(lambda: magi.a.b.c)              # ~0.15 µs
```

### Memory Overhead

MagiDict uses more memory due to class overhead:

```python
import sys

regular = {'key': 'value'}
magi = MagiDict({'key': 'value'})

sys.getsizeof(regular)  # ~240 bytes
sys.getsizeof(magi)     # ~240 bytes (dict) + class overhead
```

### When to Avoid

- High-performance inner loops
- Processing millions of records
- Real-time systems with strict latency requirements
- Memory-constrained environments

### Optimization Tips

```python
# Convert to regular dict for performance-critical sections
regular = md.disenchant()
for item in large_list:
    # Fast processing with regular dict
    result = process(regular['key'])

# Convert back if needed
md = enchant(regular)
```

---

## 8. Serialization Limitations

### JSON Serialization

MagiDict needs special handling for JSON:

```python
import json

md = MagiDict({'key': 'value'})

# This fails!
json.dumps(md)  # TypeError: Object of type MagiDict is not JSON serializable

# Solutions:
# 1. Convert to dict first
json.dumps(md.disenchant())  # ✓

# 2. Use default parameter
json.dumps(md, default=dict)  # ✓

# 3. Create custom encoder
class MagiDictEncoder(json.JSONEncoder):
    def default(self, obj):
        if isinstance(obj, MagiDict):
            return dict(obj)
        return super().default(obj)

json.dumps(md, cls=MagiDictEncoder)  # ✓
```

### Loading Back

```python
# When loading, use magi_loads to get MagiDict back
from magidict import magi_loads

json_str = json.dumps(md.disenchant())
md = magi_loads(json_str)  # ✓
```

### Pickle Works Fine

```python
import pickle

md = MagiDict({'key': 'value'})
pickled = pickle.dumps(md)      # ✓
restored = pickle.loads(pickled) # ✓ Returns MagiDict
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

## Next Steps

- Review [Best Practices](Best-Practices) for optimal usage
- Check [Troubleshooting](Troubleshooting) for common issues
- See [Performance Guide](Performance-Guide) for optimization tips

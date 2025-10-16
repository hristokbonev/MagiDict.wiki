# Troubleshooting

Quick solutions to common MagiDict issues.

## TypeError: Cannot Modify NoneType or Missing Keys

**Problem:**

```python
md = MagiDict({'user': None})
md.user['name'] = 'Alice'  # TypeError!
```

**Why:** Empty MagiDicts from None/missing keys are protected to prevent silent bugs.

**Fix:**

```python
# Initialize the structure first
md['user'] = {'name': 'Alice'}

# Or check and initialize
if 'user' not in md or md['user'] is None:
    md['user'] = {}
md['user']['name'] = 'Alice'
```

---

## Getting Method Instead of My Value

**Problem:**

```python
md = MagiDict({'keys': 'my_value', 'items': 'data'})
md.keys    # <built-in method> - wrong!
md.items   # <built-in method> - wrong!
```

**Why:** Key names conflict with dict methods.

**Fix:**

```python
md['keys']        # 'my_value' ✓
md.mget('keys')   # 'my_value' ✓
md['items']       # 'data' ✓
```

**Conflicting names to avoid:**
`keys`, `values`, `items`, `get`, `pop`, `update`, `clear`, `copy`, `setdefault`, `fromkeys`, `popitem`

---

## SyntaxError When Accessing Keys

**Problem:**

```python
md = MagiDict({'user-name': 'Alice', '1st-item': 'x'})
md.user-name   # SyntaxError!
md.1st-item    # SyntaxError!
```

**Why:** Keys aren't valid Python identifiers (hyphens, spaces, start with numbers).

**Fix:**

```python
md['user-name']    # ✓
md['1st-item']     # ✓
md.mget('user-name')  # ✓

# Nested access
md['user-name.first-name']  # ✓
```

---

## Getting Empty MagiDict Instead of None

**Problem:**

```python
md = MagiDict({'nickname': None})
md.nickname  # MagiDict({}) - not None!
```

**Why:** Dot notation returns empty MagiDict for safe chaining.

**Fix:**

```python
# Use brackets for actual None
md['nickname']  # None ✓

# Use none() helper
from magidict import none
none(md.nickname)  # None ✓

# Check for None
if md['nickname'] is None:
    print("It's None")
```

---

## AttributeError: Can't Set Attribute

**Problem:**

```python
md = MagiDict({'user': {'name': 'Alice'}})
md.user.name = 'Bob'  # AttributeError!
md.new_field = 'value'  # AttributeError!
```

**Why:** Dot notation is read-only by design.

**Fix:**

```python
# Use bracket notation for all writes
md['user']['name'] = 'Bob'  # ✓
md['new_field'] = 'value'   # ✓
```

---

## KeyError When Accessing Nested Keys

**Problem:**

```python
md = MagiDict({'user': {'name': 'Alice'}})
md['user']['email']  # KeyError!
```

**Why:** Bracket notation behaves like standard dict.

**Fix:**

```python
# Use dot notation (safe)
md.user.email  # MagiDict({}) ✓

# Use tuple access (safe)
md['user', 'email']  # MagiDict({}) ✓

# Use standard get()
md.get('user', {}).get('email')  # None ✓
```

---

## Missing Tuple Key Doesn't Raise KeyError

**Problem:**

```python
md = MagiDict({('user', 'name'): 'Alice'})
md['user', 'age']  # MagiDict({}) - not KeyError!
```

**Why:** Tuple access is safe by default.
**Fix:**

```python
# Use strict_get() to enforce presence
md.strict_get('user', 'name')  # 'Alice' ✓
md.strict_get('user', 'age')   # KeyError ✓
```

## JSON Serialization Fails

**Problem:**

```python
import json
md = MagiDict({'key': 'value'})
json.dumps(md)  # TypeError!
```

**Fix:**

```python
# Method 1: Convert to dict
json.dumps(md.disenchant())  # ✓

# Method 2: Use default
json.dumps(md, default=dict)  # ✓

# Loading back as MagiDict
from magidict import magi_loads
md = magi_loads(json_string)  # ✓
```

---

## Slow Performance

**Problem:**

```python
# Slow in loops
for i in range(100000):
    value = md.deep.nested.value
```

**Fix:**

```python
# Extract before loop
value = md.deep.nested.value
for i in range(100000):
    result = process(value)

# Or convert to dict
data = md.disenchant()
for i in range(100000):
    result = data['deep']['nested']['value']
```

---

## ModuleNotFoundError

**Problem:**

```python
from magidict import MagiDict  # ModuleNotFoundError!
```

**Fix:**

```bash
# Check if installed
pip list | grep magidict

# Install/reinstall
pip install magidict

# Use correct Python
python3 -m pip install magidict

# Check environment
which python
which pip
```

---

## Auto-completion Not Working

**Issue:** IDE doesn't suggest key names.

**Limitation:** Dynamic attributes limit type inference.

**Partial fixes:**

```python
# Use valid identifiers
md = MagiDict({'user_name': 'Alice'})  # May autocomplete
md.user_  # Tab completion might work

# Document structure
def process(config: MagiDict) -> str:
    """Args:
        config: Keys: 'host', 'port', 'timeout'
    """
    return config.host
```

---

## Deep Copy Changes Original

**Problem:**

```python
md1 = MagiDict({'nested': {'val': 1}})
md2 = md1.copy()  # Shallow copy
md2['nested']['val'] = 2
md1['nested']['val']  # 2 - changed!
```

**Fix:**

```python
from copy import deepcopy
md2 = deepcopy(md1)  # Deep copy ✓
```

---

## List Key Returns Method

**Problem:**

```python
md = MagiDict({'items': [1, 2, 3]})
md.items  # <method> not [1, 2, 3]!
```

**Fix:**

```python
md['items']  # [1, 2, 3] ✓

# Better: avoid 'items' as key name
md = MagiDict({'item_list': [1, 2, 3]})
md.item_list  # [1, 2, 3] ✓
```

---

## Checking for Missing vs None

**Problem:** Need to distinguish between missing keys and None values.

**Solution:**

```python
md = MagiDict({'active': True, 'inactive': None})

# Check existence
'inactive' in md  # True
'missing' in md   # False

# Check if None
md['inactive'] is None  # True
md.get('inactive') is None  # True

# Use none() helper
from magidict import none
none(md.inactive)  # None (exists, is None)
none(md.missing)   # None (doesn't exist)
none(md.active)    # True (exists, not None)
```

---

## Working with Non-String Keys

**Problem:**

```python
md = MagiDict({1: 'one', (2, 3): 'tuple'})
md.1  # SyntaxError!
```

**Fix:**

```python
# Use brackets only
md[1]        # 'one' ✓
md[(2, 3)]   # 'tuple' ✓
md.mget(1)   # 'one' ✓

# Prefer string keys when possible
md = MagiDict({'id_1': 'one', 'key_23': 'tuple'})
md.id_1  # Works with dot notation ✓
```

---

## Pickle/Unpickle Issues

**Problem:** MagiDict doesn't unpickle correctly.

**Note:** Pickle support is built-in and should work.

**If issues occur:**

```python
import pickle

# This should work
md = MagiDict({'key': 'value'})
pickled = pickle.dumps(md)
restored = pickle.loads(pickled)

# If fails, convert to dict first
regular = md.disenchant()
pickled = pickle.dumps(regular)
restored = pickle.loads(pickled)
md_restored = enchant(restored)
```

---

## Circular References Causing Issues

**Good news:** MagiDict handles circular references automatically!

```python
md = MagiDict({'name': 'root'})
md['self'] = md  # Circular reference

# All work fine
md.self.name          # 'root' ✓
md.disenchant()       # Works ✓
deepcopy(md)          # Works ✓
pickle.dumps(md)      # Works ✓
```

---

## Quick Reference Table

| Error/Issue                       | Quick Fix                              |
| --------------------------------- | -------------------------------------- |
| `TypeError: Cannot modify`        | Initialize structure: `md['key'] = {}` |
| Getting method not value          | Use brackets: `md['keys']`             |
| `SyntaxError` on access           | Use brackets: `md['my-key']`           |
| Getting `MagiDict({})` not `None` | Use brackets: `md['key']`              |
| Can't set with dots               | Use brackets: `md['key'] = val`        |
| `KeyError` on access              | Use dots: `md.key` or `md['key',]`     |
| JSON won't serialize              | Convert: `json.dumps(md.disenchant())` |
| Slow performance                  | Extract values or use regular dict     |
| Module not found                  | `pip install magidict`                 |

---

## Still Stuck?

1. **Check documentation:**

   - [Caveats and Limitations](Caveats-and-Limitations)
   - [API Reference](API-Reference)
   - [Best Practices](Best-Practices)

2. **Search issues:**
   - [GitHub Issues](https://github.com/hristokbonev/MagiDict/issues)
3. **Report bug:**

   - [New Issue](https://github.com/hristokbonev/MagiDict/issues/new)

4. **Check version:**
   ```python
   from magidict import __version__
   print(__version__)
   ```

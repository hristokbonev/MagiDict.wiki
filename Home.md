# Welcome to the MagiDict Wiki! 🪄

<p align="center">
  <img src="http://raw.githubusercontent.com/hristokbonev/MagiDict/refs/heads/main/docs/assets/MagiDictLogo.png" alt="MagiDict Logo" width="200">
</p>

MagiDict is a powerful Python dictionary subclass that provides simple, safe, and convenient attribute-style access to nested data structures. Say goodbye to endless `.get()` chains and hello to clean, readable code!

## Quick Start

```python
from magidict import MagiDict

# Create a MagiDict
md = MagiDict({'user': {'profile': {'name': 'Alice', 'age': 30}}})

# Access with dot notation
print(md.user.profile.name)  # 'Alice'

# Safe chaining - no errors!
print(md.user.settings.theme.dark_mode)  # MagiDict({})
```

## Navigation

### Getting Started
- **[Installation](Installation)**
- **[Quick Start Guide](Quick-Start-Guide)**
- **[Basic Usage](Basic-Usage)**

### Core Features
- **[Attribute Access](Attribute-Access)**
- **[Advanced Access Patterns](Advanced-Access-Patterns)**
- **[Safe Access Methods](Safe-Access-Methods)**
- **[Recursive Conversion](Recursive-Conversion)**
### Advanced Topics
- **[Working with Collections](Working-with-Collections)**
- **[Serialization](Serialization)**
- **[Circular References](Circular-References)**
- **[Converting Back to Dict](Converting-Back-to-Dict)**

### Reference
- **[API Reference](API-Reference)**
- **[Utility Functions](Utility-Functions)**
- **[Caveats and Limitations](Caveats-and-Limitations)**

### Guides
- **[[Best Practices](https://claude.ai/chat/Best-Practices)](Best-Practices)** - Recommended usage patterns
- **[[Performance Guide](https://claude.ai/chat/Performance-Guide)](Performance-Guide)** - Optimization tips and benchmarks
- **[[Migration Guide](https://claude.ai/chat/Migration-Guide)](Migration-Guide)** - Moving from dict or other libraries
- **[[Troubleshooting](https://claude.ai/chat/Troubleshooting)](Troubleshooting)** - Common issues and solutions

### Use Cases
- **[[Configuration Management](https://claude.ai/chat/Use-Case-Configuration)](Use-Case-Configuration)** - Managing config files
- **[[API Response Handling](https://claude.ai/chat/Use-Case-API-Responses)](Use-Case-API-Responses)** - Working with JSON APIs
- **[[Data Exploration](https://claude.ai/chat/Use-Case-Data-Exploration)](Use-Case-Data-Exploration)** - Interactive data analysis

## Why MagiDict?

### The Problem
```python
# Traditional dict access is verbose and error-prone
config = {'database': {'connection': {'host': 'localhost'}}}
host = config.get('database', {}).get('connection', {}).get('host', 'unknown')
```

### The Solution
```python
# MagiDict makes it clean and safe
config = MagiDict({'database': {'connection': {'host': 'localhost'}}})
host = config.database.connection.host or 'unknown'
```

## Key Features at a Glance

✅ **Attribute-style access** - Use dot notation instead of brackets  
✅ **Safe chaining** - Missing keys return empty MagiDict, not errors  
✅ **None handling** - Gracefully handle None values  
✅ **Recursive conversion** - Nested dicts auto-convert  
✅ **Multiple access patterns** - Dots, brackets, tuples, all supported  
✅ **Standard dict compatible** - All dict methods work normally  
✅ **Pickle & deepcopy support** - Full serialization support  
✅ **Circular reference handling** - No infinite loops  
✅ **Type preservation** - Maintains data integrity  
✅ **Auto-completion friendly** - Works with IDEs and notebooks  

## Quick Links

- **[[GitHub Repository](https://github.com/hristokbonev/MagiDict)](https://github.com/hristokbonev/MagiDict)**
- **[[PyPI Package](https://pypi.org/project/magidict/)](https://pypi.org/project/magidict/)**
- **[[Performance Benchmarks](https://hristokbonev.github.io/magidict/)](https://hristokbonev.github.io/magidict/)**
- **[[Issue Tracker](https://github.com/hristokbonev/MagiDict/issues)](https://github.com/hristokbonev/MagiDict/issues)**

## Community & Support

- Found a bug? [[Open an issue](https://github.com/hristokbonev/MagiDict/issues/new)](https://github.com/hristokbonev/MagiDict/issues/new)
- Have a question? Check the [[Troubleshooting](https://claude.ai/chat/Troubleshooting)](Troubleshooting) guide
- Want to contribute? See our [[Contributing Guidelines](https://github.com/hristokbonev/MagiDict/blob/main/CONTRIBUTING.md)](https://github.com/hristokbonev/MagiDict/blob/main/CONTRIBUTING.md)

## Version Information

This wiki is maintained for the latest stable version of MagiDict. Check the [[releases page](https://github.com/hristokbonev/MagiDict/releases)](https://github.com/hristokbonev/MagiDict/releases) for version-specific information.

---

**License:** MIT | **Python:** 3.7+ | **Status:** Production Ready
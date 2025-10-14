# Installation

## Quick Install

```bash
pip install magidict
```

## Requirements

- Python 3.7+
- No external dependencies

## Installation Methods

### From PyPI

```bash
# Latest version
pip install magidict

# Specific version
pip install magidict==1.0.0

# Upgrade
pip install --upgrade magidict
```

### From Source

```bash
# Via Git
pip install git+https://github.com/hristokbonev/MagiDict.git

# Clone and install
git clone https://github.com/hristokbonev/MagiDict.git
cd MagiDict
pip install -e .
```

## Virtual Environment (Recommended)

```bash
# Create and activate
python -m venv venv
source venv/bin/activate  # Linux/macOS
venv\Scripts\activate     # Windows

# Install
pip install magidict
```

## Verify Installation

```python
from magidict import MagiDict

md = MagiDict({'test': 'success'})
print(md.test)  # Should print: success
```

## Common Issues

**Permission Error:**
```bash
pip install --user magidict
```

**SSL Certificate Error:**
```bash
pip install --trusted-host pypi.org --trusted-host files.pythonhosted.org magidict
```

**Outdated pip:**
```bash
pip install --upgrade pip
pip install magidict
```

**Module Not Found:**
```bash
python3 -m pip install magidict
```

## IDE Setup

- **VS Code**: Install Python extension, works automatically
- **PyCharm**: Configure project interpreter
- **Jupyter**: `!pip install magidict` or install in notebook environment

## Development Install

```bash
git clone https://github.com/hristokbonev/MagiDict.git
cd MagiDict
pip install -e ".[dev]"
pytest
```

## Uninstall

```bash
pip uninstall magidict
```

## Next Steps

- [[Quick Start Guide](https://claude.ai/chat/Quick-Start-Guide)](Quick-Start-Guide)
- [[API Reference](https://claude.ai/chat/API-Reference)](API-Reference)
- [[Caveats and Limitations](https://claude.ai/chat/Caveats-and-Limitations)](Caveats-and-Limitations)
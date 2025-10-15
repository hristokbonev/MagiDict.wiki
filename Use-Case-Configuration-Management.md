# Use Case: Configuration Management

Learn how to use MagiDict for managing application configuration files.

## Why MagiDict for Config?

**Before (Regular Dict):**
```python
config = json.load(open('config.json'))
db_host = config.get('database', {}).get('host', 'localhost')
db_port = config.get('database', {}).get('port', 5432)
api_key = config.get('api', {}).get('credentials', {}).get('key', '')
```

**After (MagiDict):**
```python
config = magi_load(open('config.json'))
db_host = config.database.host or 'localhost'
db_port = config.database.port or 5432
api_key = config.api.credentials.key or ''
```

## Loading Configuration Files

### From JSON

```python
from magidict import magi_load

# Load config
with open('config.json') as f:
    config = magi_load(f)

# Or from string
from magidict import magi_loads
config = magi_loads('{"database": {"host": "localhost"}}')
```

### From YAML

```python
import yaml
from magidict import enchant

with open('config.yaml') as f:
    raw_config = yaml.safe_load(f)
    config = enchant(raw_config)

# Now use dot notation
db_host = config.database.host
```

### From Environment Variables

```python
import os
from magidict import MagiDict

config = MagiDict({
    'database': {
        'host': os.getenv('DB_HOST', 'localhost'),
        'port': int(os.getenv('DB_PORT', '5432')),
        'name': os.getenv('DB_NAME', 'mydb')
    },
    'debug': os.getenv('DEBUG', 'false').lower() == 'true'
})
```

### From Multiple Sources

```python
from magidict import MagiDict, magi_load

# Load base config
with open('config.json') as f:
    config = magi_load(f)

# Override with environment-specific config
env = os.getenv('ENV', 'development')
env_file = f'config.{env}.json'
if os.path.exists(env_file):
    with open(env_file) as f:
        env_config = magi_load(f)
        config.update(env_config)

# Override with environment variables
if os.getenv('DB_HOST'):
    config['database']['host'] = os.getenv('DB_HOST')
```

## Example Configuration Structure

**config.json:**
```json
{
  "app": {
    "name": "MyApp",
    "version": "1.0.0",
    "debug": false
  },
  "database": {
    "host": "localhost",
    "port": 5432,
    "name": "mydb",
    "credentials": {
      "user": "admin",
      "password": "secret"
    },
    "pool": {
      "min_connections": 5,
      "max_connections": 20
    }
  },
  "api": {
    "base_url": "https://api.example.com",
    "timeout": 30,
    "retries": 3,
    "endpoints": {
      "users": "/api/v1/users",
      "posts": "/api/v1/posts"
    }
  },
  "cache": {
    "enabled": true,
    "backend": "redis",
    "ttl": 3600
  },
  "logging": {
    "level": "INFO",
    "format": "json",
    "handlers": ["console", "file"]
  }
}
```

## Accessing Configuration

### Basic Access

```python
from magidict import magi_load

with open('config.json') as f:
    config = magi_load(f)

# Simple access
app_name = config.app.name
debug_mode = config.app.debug

# Nested access
db_host = config.database.host
db_user = config.database.credentials.user
max_conn = config.database.pool.max_connections
```

### With Defaults

```python
# Safe access with fallbacks
api_timeout = config.api.timeout or 30
cache_ttl = config.cache.ttl or 3600
log_level = config.logging.level or 'INFO'

# Multiple fallbacks
primary_url = (
    config.api.primary_url or
    config.api.base_url or
    'https://default.com'
)
```

### Conditional Features

```python
# Check optional features
if config.cache.enabled:
    setup_cache(
        backend=config.cache.backend or 'memory',
        ttl=config.cache.ttl or 3600
    )

if config.app.debug:
    enable_debug_toolbar()
    set_log_level('DEBUG')
```

## Configuration Class Pattern

```python
from magidict import MagiDict, magi_load
from typing import Optional

class Config:
    """Application configuration manager."""
    
    def __init__(self, config_file: str = 'config.json'):
        with open(config_file) as f:
            self._config = magi_load(f)
    
    @property
    def database_url(self) -> str:
        """Build database connection URL."""
        db = self._config.database
        host = db.host or 'localhost'
        port = db.port or 5432
        name = db.name or 'mydb'
        user = db.credentials.user or 'postgres'
        password = db.credentials.password or ''
        
        return f"postgresql://{user}:{password}@{host}:{port}/{name}"
    
    @property
    def debug(self) -> bool:
        """Get debug mode."""
        return self._config.app.debug or False
    
    def get(self, key: str, default=None):
        """Get config value with dot notation."""
        try:
            return self._config[key]
        except KeyError:
            return default
    
    def get_api_endpoint(self, name: str) -> Optional[str]:
        """Get API endpoint URL."""
        base = self._config.api.base_url or ''
        endpoint = self._config.api.endpoints.mget(name)
        
        if not endpoint or len(endpoint) == 0:
            return None
        
        return f"{base}{endpoint}"

# Usage
config = Config('config.json')
db_url = config.database_url
debug = config.debug
users_endpoint = config.get_api_endpoint('users')
```

## Validation Pattern

```python
from magidict import MagiDict

class ConfigValidator:
    """Validate configuration structure."""
    
    REQUIRED_FIELDS = [
        'database.host',
        'database.port',
        'database.name',
        'api.base_url'
    ]
    
    @staticmethod
    def validate(config: MagiDict) -> None:
        """Validate required configuration fields."""
        errors = []
        
        for field in ConfigValidator.REQUIRED_FIELDS:
            try:
                value = config[field]
                if value is None:
                    errors.append(f"Field '{field}' is None")
            except (KeyError, IndexError):
                errors.append(f"Missing required field: '{field}'")
        
        if errors:
            raise ValueError(f"Configuration errors:\n" + "\n".join(errors))
    
    @staticmethod
    def validate_types(config: MagiDict) -> None:
        """Validate field types."""
        # Check port is integer
        if not isinstance(config.database.port, int):
            raise TypeError("database.port must be integer")
        
        # Check debug is boolean
        if not isinstance(config.app.debug, bool):
            raise TypeError("app.debug must be boolean")

# Usage
with open('config.json') as f:
    config = magi_load(f)

try:
    ConfigValidator.validate(config)
    ConfigValidator.validate_types(config)
except (ValueError, TypeError) as e:
    print(f"Invalid configuration: {e}")
    exit(1)
```

## Environment-Based Configuration

```python
import os
from magidict import MagiDict, magi_load

def load_config() -> MagiDict:
    """Load configuration based on environment."""
    # Get environment
    env = os.getenv('ENV', 'development')
    
    # Load base config
    with open('config.json') as f:
        config = magi_load(f)
    
    # Load environment-specific overrides
    env_file = f'config.{env}.json'
    if os.path.exists(env_file):
        with open(env_file) as f:
            env_config = magi_load(f)
            # Merge configs (env_config overrides base)
            for key, value in env_config.items():
                config[key] = value
    
    # Apply environment variable overrides
    apply_env_overrides(config)
    
    return config

def apply_env_overrides(config: MagiDict) -> None:
    """Override config with environment variables."""
    env_mappings = {
        'DB_HOST': ('database', 'host'),
        'DB_PORT': ('database', 'port'),
        'DB_NAME': ('database', 'name'),
        'DB_USER': ('database', 'credentials', 'user'),
        'DB_PASSWORD': ('database', 'credentials', 'password'),
        'DEBUG': ('app', 'debug'),
        'API_URL': ('api', 'base_url'),
    }
    
    for env_var, path in env_mappings.items():
        value = os.getenv(env_var)
        if value is not None:
            # Navigate to the nested location
            current = config
            for key in path[:-1]:
                if key not in current:
                    current[key] = {}
                current = current[key]
            
            # Set the value (with type conversion)
            final_key = path[-1]
            if env_var == 'DEBUG':
                current[final_key] = value.lower() in ('true', '1', 'yes')
            elif env_var == 'DB_PORT':
                current[final_key] = int(value)
            else:
                current[final_key] = value

# Usage
config = load_config()
```

## Secrets Management

```python
from magidict import MagiDict, magi_load

def load_config_with_secrets() -> MagiDict:
    """Load config and inject secrets."""
    with open('config.json') as f:
        config = magi_load(f)
    
    # Load secrets from separate file
    secrets_file = os.getenv('SECRETS_FILE', 'secrets.json')
    if os.path.exists(secrets_file):
        with open(secrets_file) as f:
            secrets = magi_load(f)
            
            # Inject secrets
            if 'database' in secrets:
                config['database']['credentials'] = secrets.database.disenchant()
            
            if 'api' in secrets:
                config['api']['credentials'] = secrets.api.disenchant()
    
    return config

# Or use environment variables for secrets
def inject_secrets_from_env(config: MagiDict) -> None:
    """Inject sensitive values from environment."""
    # Database password
    db_pass = os.getenv('DB_PASSWORD')
    if db_pass:
        config['database']['credentials']['password'] = db_pass
    
    # API key
    api_key = os.getenv('API_KEY')
    if api_key:
        if 'credentials' not in config['api']:
            config['api']['credentials'] = {}
        config['api']['credentials']['key'] = api_key
```

## Configuration Export

```python
def export_config(config: MagiDict, output_file: str) -> None:
    """Export configuration to file."""
    import json
    
    # Convert to regular dict and save
    with open(output_file, 'w') as f:
        json.dump(config.disenchant(), f, indent=2)

def export_env_template(config: MagiDict) -> str:
    """Generate .env template from config."""
    lines = [
        "# Environment Configuration",
        f"DB_HOST={config.database.host}",
        f"DB_PORT={config.database.port}",
        f"DB_NAME={config.database.name}",
        f"DB_USER={config.database.credentials.user}",
        "DB_PASSWORD=<your-password>",
        f"DEBUG={str(config.app.debug).lower()}",
        f"API_URL={config.api.base_url}",
    ]
    return "\n".join(lines)

# Usage
template = export_env_template(config)
with open('.env.template', 'w') as f:
    f.write(template)
```

## Testing Configuration

```python
import pytest
from magidict import MagiDict

@pytest.fixture
def test_config():
    """Create test configuration."""
    return MagiDict({
        'database': {
            'host': 'localhost',
            'port': 5432,
            'name': 'test_db'
        },
        'api': {
            'base_url': 'http://localhost:8000',
            'timeout': 5
        },
        'debug': True
    })

def test_database_url(test_config):
    """Test database URL construction."""
    config_manager = Config()
    config_manager._config = test_config
    
    url = config_manager.database_url
    assert 'localhost' in url
    assert '5432' in url
    assert 'test_db' in url

def test_missing_config_values(test_config):
    """Test handling of missing values."""
    # Missing values should return empty MagiDict
    assert len(test_config.cache.enabled) == 0
    
    # With defaults
    cache_enabled = test_config.cache.enabled or False
    assert cache_enabled == False
```

## Best Practices

### ✅ Do

```python
# Use dot notation for clean access
host = config.database.host or 'localhost'

# Provide sensible defaults
timeout = config.api.timeout or 30

# Validate on startup
validate_config(config)

# Use separate files for secrets
secrets = load_secrets()
config.update(secrets)

# Document expected structure
"""
Expected config structure:
{
  "database": {"host": str, "port": int},
  "api": {"base_url": str}
}
"""
```

### ❌ Don't

```python
# Don't rely on auto-complete for config keys
# (they're data, not code)

# Don't store config as MagiDict if you need performance
# Convert to dict for hot paths

# Don't use dict method names as config keys
config = {'keys': [...]}  # Bad! Use 'api_keys'

# Don't modify config after loading (treat as immutable)
config.database.host = 'new_host'  # Won't work anyway!
```

## Real-World Example

```python
# app/config.py
from magidict import magi_load, MagiDict
import os

class AppConfig:
    """Application configuration."""
    
    def __init__(self):
        config_file = os.getenv('CONFIG_FILE', 'config.json')
        with open(config_file) as f:
            self._config = magi_load(f)
        
        self._validate()
    
    def _validate(self):
        """Validate configuration."""
        required = ['database.host', 'database.port', 'api.base_url']
        for field in required:
            try:
                value = self._config[field]
                if value is None:
                    raise ValueError(f"Config field '{field}' is None")
            except KeyError:
                raise ValueError(f"Missing config field: '{field}'")
    
    @property
    def database(self):
        """Database configuration."""
        return {
            'host': self._config.database.host,
            'port': self._config.database.port or 5432,
            'database': self._config.database.name or 'mydb',
            'user': self._config.database.credentials.user or 'postgres',
            'password': os.getenv('DB_PASSWORD') or self._config.database.credentials.password,
            'min_connections': self._config.database.pool.min_connections or 5,
            'max_connections': self._config.database.pool.max_connections or 20,
        }
    
    @property
    def is_debug(self):
        """Debug mode enabled."""
        return self._config.app.debug or False
    
    def get_api_url(self, endpoint):
        """Get full API URL."""
        base = self._config.api.base_url
        path = self._config.api.endpoints.mget(endpoint)
        return f"{base}{path}" if path else base

# Usage
config = AppConfig()
db_config = config.database
if config.is_debug:
    print("Debug mode enabled")
```

## See Also

- [[Basic Usage](https://claude.ai/chat/Basic-Usage)](Basic-Usage)
- [[API Reference](https://claude.ai/chat/API-Reference)](API-Reference)
- [[Best Practices](https://claude.ai/chat/Best-Practices)](Best-Practices)
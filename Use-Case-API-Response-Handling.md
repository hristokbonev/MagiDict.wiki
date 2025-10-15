# Use Case: API Response Handling

Learn how to use MagiDict for working with JSON API responses.

## Why MagiDict for APIs?

**Before (Regular Dict):**
```python
response = requests.get('https://api.github.com/users/octocat').json()
avatar = response.get('avatar_url', 'default.png')
bio = response.get('bio', 'No bio')
location = response.get('location', {}).get('city', 'Unknown')
company_name = response.get('company', {}).get('name', 'N/A')
```

**After (MagiDict):**
```python
response = enchant(requests.get('https://api.github.com/users/octocat').json())
avatar = response.avatar_url or 'default.png'
bio = response.bio or 'No bio'
location = response.location.city or 'Unknown'
company_name = response.company.name or 'N/A'
```

## Basic API Response Handling

### Simple GET Request

```python
import requests
from magidict import enchant

# Fetch data
response = requests.get('https://api.example.com/users/123')
user = enchant(response.json())

# Access with dot notation
print(f"Name: {user.name}")
print(f"Email: {user.email}")
print(f"Avatar: {user.profile.avatar_url}")

# Safe access to optional fields
bio = user.profile.bio or 'No bio available'
website = user.profile.website or 'N/A'
```

### Handling Nested Responses

```python
from magidict import enchant

response = requests.get('https://api.example.com/posts/1')
post = enchant(response.json())

# Navigate deeply nested structures
author_name = post.author.profile.name or 'Anonymous'
author_avatar = post.author.profile.avatar.url or 'default.png'
comment_count = post.meta.engagement.comments.count or 0

# Access array elements
if post.comments:
    first_comment = post.comments[0].text
    first_author = post.comments[0].author.name or 'Unknown'
```

### Multiple API Calls

```python
from magidict import enchant

def fetch_user_data(user_id):
    """Fetch and combine data from multiple endpoints."""
    # Get user profile
    profile_resp = requests.get(f'https://api.example.com/users/{user_id}')
    profile = enchant(profile_resp.json())
    
    # Get user posts
    posts_resp = requests.get(f'https://api.example.com/users/{user_id}/posts')
    posts = enchant(posts_resp.json())
    
    # Combine data
    return {
        'name': profile.name or 'Unknown',
        'email': profile.email or 'N/A',
        'bio': profile.bio or '',
        'post_count': posts.meta.total or 0,
        'posts': [p.title for p in posts.data] if posts.data else []
    }
```

## API Wrapper Class

```python
import requests
from magidict import enchant, MagiDict
from typing import Optional

class APIClient:
    """Generic API client with MagiDict responses."""
    
    def __init__(self, base_url: str, api_key: Optional[str] = None):
        self.base_url = base_url.rstrip('/')
        self.api_key = api_key
    
    def _headers(self):
        """Build request headers."""
        headers = {'Content-Type': 'application/json'}
        if self.api_key:
            headers['Authorization'] = f'Bearer {self.api_key}'
        return headers
    
    def get(self, endpoint: str, **params) -> MagiDict:
        """GET request returning MagiDict."""
        url = f"{self.base_url}/{endpoint.lstrip('/')}"
        response = requests.get(url, headers=self._headers(), params=params)
        response.raise_for_status()
        return enchant(response.json())
    
    def post(self, endpoint: str, data: dict) -> MagiDict:
        """POST request returning MagiDict."""
        url = f"{self.base_url}/{endpoint.lstrip('/')}"
        response = requests.post(url, headers=self._headers(), json=data)
        response.raise_for_status()
        return enchant(response.json())

# Usage
api = APIClient('https://api.example.com', api_key='your-key')

# Simple GET
user = api.get('/users/123')
print(user.name, user.email)

# With query parameters
users = api.get('/users', page=1, limit=10)
for user in users.data:
    print(user.name or 'Unknown')

# POST request
result = api.post('/users', {'name': 'Alice', 'email': 'alice@example.com'})
print(f"Created user: {result.data.id}")
```

## GitHub API Example

```python
import requests
from magidict import enchant

class GitHubAPI:
    """GitHub API client."""
    
    BASE_URL = 'https://api.github.com'
    
    def __init__(self, token=None):
        self.token = token
    
    def _headers(self):
        headers = {'Accept': 'application/vnd.github.v3+json'}
        if self.token:
            headers['Authorization'] = f'token {self.token}'
        return headers
    
    def get_user(self, username):
        """Get user profile."""
        url = f'{self.BASE_URL}/users/{username}'
        response = requests.get(url, headers=self._headers())
        return enchant(response.json())
    
    def get_repos(self, username):
        """Get user repositories."""
        url = f'{self.BASE_URL}/users/{username}/repos'
        response = requests.get(url, headers=self._headers())
        return [enchant(repo) for repo in response.json()]
    
    def get_repo(self, owner, repo):
        """Get repository details."""
        url = f'{self.BASE_URL}/repos/{owner}/{repo}'
        response = requests.get(url, headers=self._headers())
        return enchant(response.json())

# Usage
gh = GitHubAPI()

# Get user info
user = gh.get_user('octocat')
print(f"Name: {user.name or user.login}")
print(f"Bio: {user.bio or 'No bio'}")
print(f"Location: {user.location or 'Unknown'}")
print(f"Public repos: {user.public_repos or 0}")

# Get repositories
repos = gh.get_repos('octocat')
for repo in repos:
    print(f"- {repo.name}: {repo.description or 'No description'}")
    print(f"  Stars: {repo.stargazers_count or 0}")
    print(f"  Language: {repo.language or 'Unknown'}")

# Get repo details
repo = gh.get_repo('octocat', 'Hello-World')
print(f"Default branch: {repo.default_branch or 'main'}")
print(f"Open issues: {repo.open_issues_count or 0}")
print(f"License: {repo.license.name or 'No license'}")
```

## REST API CRUD Operations

```python
from magidict import enchant, MagiDict
import requests

class ResourceAPI:
    """Generic CRUD API client."""
    
    def __init__(self, base_url: str, resource: str):
        self.base_url = base_url
        self.resource = resource
    
    def list(self, **filters) -> list[MagiDict]:
        """List resources."""
        url = f"{self.base_url}/{self.resource}"
        response = requests.get(url, params=filters)
        response.raise_for_status()
        
        data = response.json()
        # Handle different response formats
        if isinstance(data, list):
            return [enchant(item) for item in data]
        elif 'data' in data:
            return [enchant(item) for item in data['data']]
        return [enchant(data)]
    
    def get(self, id: int) -> MagiDict:
        """Get single resource."""
        url = f"{self.base_url}/{self.resource}/{id}"
        response = requests.get(url)
        response.raise_for_status()
        
        data = response.json()
        # Some APIs wrap in 'data' key
        return enchant(data.get('data', data))
    
    def create(self, data: dict) -> MagiDict:
        """Create resource."""
        url = f"{self.base_url}/{self.resource}"
        response = requests.post(url, json=data)
        response.raise_for_status()
        return enchant(response.json())
    
    def update(self, id: int, data: dict) -> MagiDict:
        """Update resource."""
        url = f"{self.base_url}/{self.resource}/{id}"
        response = requests.put(url, json=data)
        response.raise_for_status()
        return enchant(response.json())
    
    def delete(self, id: int) -> bool:
        """Delete resource."""
        url = f"{self.base_url}/{self.resource}/{id}"
        response = requests.delete(url)
        return response.status_code == 204

# Usage
users_api = ResourceAPI('https://api.example.com', 'users')

# List users
users = users_api.list(status='active', limit=10)
for user in users:
    print(f"{user.name} ({user.email})")

# Get user
user = users_api.get(123)
print(f"User: {user.profile.name or 'Unknown'}")
print(f"Joined: {user.created_at}")

# Create user
new_user = users_api.create({
    'name': 'Alice',
    'email': 'alice@example.com'
})
print(f"Created: {new_user.id}")

# Update user
updated = users_api.update(123, {'name': 'Alice Smith'})
print(f"Updated: {updated.name}")
```

## Pagination Handling

```python
from magidict import enchant

def fetch_all_pages(base_url, endpoint, **params):
    """Fetch all pages from paginated API."""
    all_items = []
    page = 1
    
    while True:
        response = requests.get(
            f"{base_url}/{endpoint}",
            params={**params, 'page': page}
        )
        data = enchant(response.json())
        
        # Extract items (handle different formats)
        items = data.data or data.results or data.items or []
        if not items:
            break
        
        all_items.extend(items)
        
        # Check if more pages
        has_next = (
            data.meta.has_next or
            data.pagination.has_next or
            (page < (data.meta.total_pages or 0))
        )
        
        if not has_next:
            break
        
        page += 1
    
    return all_items

# Usage
all_users = fetch_all_pages('https://api.example.com', 'users', status='active')
print(f"Fetched {len(all_users)} users")
```

## Error Handling

```python
from magidict import enchant
import requests

class APIError(Exception):
    """Custom API error."""
    def __init__(self, status_code, message, details=None):
        self.status_code = status_code
        self.message = message
        self.details = details
        super().__init__(self.message)

def safe_api_call(url, **kwargs):
    """Make API call with error handling."""
    try:
        response = requests.get(url, **kwargs)
        response.raise_for_status()
        return enchant(response.json())
    
    except requests.exceptions.HTTPError as e:
        # Parse error response
        try:
            error_data = enchant(e.response.json())
            message = (
                error_data.error.message or
                error_data.message or
                str(e)
            )
            details = error_data.error.details or None
        except:
            message = str(e)
            details = None
        
        raise APIError(e.response.status_code, message, details)
    
    except requests.exceptions.RequestException as e:
        raise APIError(0, f"Request failed: {str(e)}")

# Usage
try:
    user = safe_api_call('https://api.example.com/users/123')
    print(user.name)
except APIError as e:
    print(f"API Error ({e.status_code}): {e.message}")
    if e.details:
        print(f"Details: {e.details}")
```

## Response Transformation

```python
from magidict import enchant

def transform_api_response(raw_response):
    """Transform API response to app format."""
    data = enchant(raw_response)
    
    return {
        'user_id': data.id or data.user_id or 0,
        'display_name': data.profile.display_name or data.name or 'Unknown',
        'avatar': data.profile.avatar.large or data.avatar_url or 'default.png',
        'email': data.contact.email or data.email or '',
        'verified': data.verification.email_verified or False,
        'member_since': data.created_at or data.registered_at or '',
        'settings': {
            'theme': data.preferences.theme or 'light',
            'language': data.preferences.locale or 'en',
            'notifications': data.settings.notifications.enabled or True
        }
    }

# Usage
response = requests.get('https://api.example.com/users/123').json()
user_data = transform_api_response(response)
```

## GraphQL API Example

```python
from magidict import enchant
import requests

class GraphQLClient:
    """GraphQL API client."""
    
    def __init__(self, endpoint: str, token: str = None):
        self.endpoint = endpoint
        self.token = token
    
    def _headers(self):
        headers = {'Content-Type': 'application/json'}
        if self.token:
            headers['Authorization'] = f'Bearer {self.token}'
        return headers
    
    def query(self, query: str, variables: dict = None):
        """Execute GraphQL query."""
        payload = {'query': query}
        if variables:
            payload['variables'] = variables
        
        response = requests.post(
            self.endpoint,
            json=payload,
            headers=self._headers()
        )
        response.raise_for_status()
        
        result = enchant(response.json())
        
        # Check for GraphQL errors
        if result.errors:
            error_msg = result.errors[0].message or 'GraphQL error'
            raise Exception(error_msg)
        
        return result.data

# Usage
client = GraphQLClient('https://api.example.com/graphql')

query = """
query GetUser($id: ID!) {
  user(id: $id) {
    name
    email
    profile {
      bio
      avatar {
        url
      }
    }
  }
}
"""

result = client.query(query, variables={'id': '123'})
user = result.user

print(f"Name: {user.name}")
print(f"Email: {user.email}")
print(f"Bio: {user.profile.bio or 'No bio'}")
print(f"Avatar: {user.profile.avatar.url or 'default.png'}")
```

## Caching API Responses

```python
from magidict import enchant, MagiDict
import requests
from functools import lru_cache
from datetime import datetime, timedelta

class CachedAPIClient:
    """API client with response caching."""
    
    def __init__(self, base_url: str):
        self.base_url = base_url
        self._cache = {}
    
    def get(self, endpoint: str, ttl: int = 300) -> MagiDict:
        """GET with cache (ttl in seconds)."""
        cache_key = endpoint
        
        # Check cache
        if cache_key in self._cache:
            cached_data, cached_time = self._cache[cache_key]
            if datetime.now() - cached_time < timedelta(seconds=ttl):
                return cached_data
        
        # Fetch fresh data
        url = f"{self.base_url}/{endpoint.lstrip('/')}"
        response = requests.get(url)
        response.raise_for_status()
        
        data = enchant(response.json())
        
        # Cache it
        self._cache[cache_key] = (data, datetime.now())
        
        return data
    
    def clear_cache(self, endpoint: str = None):
        """Clear cache for endpoint or all."""
        if endpoint:
            self._cache.pop(endpoint, None)
        else:
            self._cache.clear()

# Usage
api = CachedAPIClient('https://api.example.com')

# First call - hits API
user1 = api.get('/users/123', ttl=300)

# Second call within 5min - uses cache
user2 = api.get('/users/123', ttl=300)

# Clear cache
api.clear_cache('/users/123')
```

## Real-World Example: Weather API

```python
from magidict import enchant
import requests

class WeatherAPI:
    """OpenWeatherMap API client."""
    
    BASE_URL = 'https://api.openweathermap.org/data/2.5'
    
    def __init__(self, api_key: str):
        self.api_key = api_key
    
    def get_current(self, city: str):
        """Get current weather."""
        url = f"{self.BASE_URL}/weather"
        params = {'q': city, 'appid': self.api_key, 'units': 'metric'}
        
        response = requests.get(url, params=params)
        response.raise_for_status()
        
        return enchant(response.json())
    
    def format_weather(self, data):
        """Format weather data."""
        return {
            'city': data.name or 'Unknown',
            'country': data.sys.country or '',
            'temperature': data.main.temp or 0,
            'feels_like': data.main.feels_like or 0,
            'humidity': data.main.humidity or 0,
            'pressure': data.main.pressure or 0,
            'description': data.weather[0].description or 'N/A',
            'icon': data.weather[0].icon or '',
            'wind_speed': data.wind.speed or 0,
            'clouds': data.clouds.all or 0,
            'visibility': data.visibility or 0
        }

# Usage
weather = WeatherAPI('your-api-key')
data = weather.get_current('London')
formatted = weather.format_weather(data)

print(f"Weather in {formatted['city']}, {formatted['country']}")
print(f"Temperature: {formatted['temperature']}°C")
print(f"Feels like: {formatted['feels_like']}°C")
print(f"Description: {formatted['description']}")
print(f"Humidity: {formatted['humidity']}%")
```

## Best Practices

### ✅ Do

```python
# Use enchant for responses
response = enchant(requests.get(url).json())

# Provide defaults for optional fields
bio = user.profile.bio or 'No bio'

# Handle different response formats
items = data.data or data.results or []

# Extract data before loops
user_name = response.user.name
for post in response.posts:
    print(f"{user_name}: {post.title}")

# Transform to app format
def to_app_format(api_data):
    data = enchant(api_data)
    return {'id': data.id, 'name': data.profile.name or 'Unknown'}
```

### ❌ Don't

```python
# Don't keep as MagiDict in long-running processes
# (Convert to dict for storage)

# Don't ignore error responses
# (Handle API errors properly)

# Don't assume field existence
# (Always provide defaults or check)

# Don't use in performance-critical loops
# (Extract values first)
```

## See Also

- [[Basic Usage](https://claude.ai/chat/Basic-Usage)](Basic-Usage)
- [[Use Case: Configuration](https://claude.ai/chat/Use-Case-Configuration)](Use-Case-Configuration)
- [[Best Practices](https://claude.ai/chat/Best-Practices)](Best-Practices)
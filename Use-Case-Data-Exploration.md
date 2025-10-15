<html>
<body>
<h1>Use Case: Data Exploration</h1>
<h3>Simplify working with nested JSON, API responses, and datasets</h3>
<p>Data exploration often involves deeply nested dictionaries, optional fields, missing keys, and inconsistent data formats.<br>
<strong>MagiDict</strong> makes it easy to navigate, inspect, and manipulate complex datasets without endless <code inline="">.get()</code> chains or KeyError worries.</p>
<hr>
<h2> The Challenge</h2>
<p>Consider a JSON dataset from an API:</p>
<pre><code class="language-python">data = {
    "users": [
        {"id": 1, "profile": {"name": "Alice", "age": 30}},
        {"id": 2, "profile": {"name": "Bob"}},  # age missing
        {"id": 3}  # profile missing
    ]
}
</code></pre>
<p>Traditional access requires multiple checks:</p>
<pre><code class="language-python">for user in data.get("users", []):
    name = user.get("profile", {}).get("name", "Unknown")
    age = user.get("profile", {}).get("age", None)
    print(name, age)
</code></pre>
<p>✅ Works, but verbose and error-prone<br>
❌ Hard to read for large datasets<br>
❌ Repetitive <code inline="">.get()</code> chains clutter logic</p>
<hr>
<h2> The MagiDict Way</h2>
<p>Wrap the data in MagiDict:</p>
<pre><code class="language-python">from magidict import MagiDict

md = MagiDict(data)

for user in md.users:
    name = user.profile.name or "Unknown"
    age = user.profile.age or "N/A"
    print(name, age)
</code></pre>
<p>✅ Safe navigation<br>
✅ Handles missing keys gracefully<br>
✅ Clean, readable code</p>
<hr>
<h2> Access Nested Collections</h2>
<p>MagiDict works seamlessly with lists, tuples, and sequences:</p>
<pre><code class="language-python">first_user_name = md.users[0].profile.name
all_ages = [user.profile.age or "N/A" for user in md.users]
</code></pre>
<p>Even if <code inline="">profile</code> is missing:</p>
<pre><code class="language-python">print(md.users[2].profile.age)  # MagiDict({})
</code></pre>
<p>No error — just a safe empty placeholder.</p>
<hr>
<h2> Filtering and Mapping Data</h2>
<p>Combine MagiDict with Python list comprehensions for data exploration:</p>
<pre><code class="language-python"># Users with a known age
users_with_age = [u for u in md.users if u.profile.age]

# Extract names
names = [u.profile.name or "Unknown" for u in md.users]
print(names)  # ['Alice', 'Bob', 'Unknown']
</code></pre>
<p>✅ Works even when nested keys are missing<br>
✅ Keeps loops clean and readable</p>
<hr>
<h2> Handling Missing Values</h2>
<p>Use the <code inline="">none()</code> helper to detect truly missing values:</p>
<pre><code class="language-python">from magidict import none

for user in md.users:
    if none(user.profile.age):
        print(f"Missing age for user {user.profile.name or 'Unknown'}")
</code></pre>
<hr>
<h2> Merging and Transforming Data</h2>
<p>You can safely merge or update datasets:</p>
<pre><code class="language-python">updates = MagiDict({
    "users": [
        {"id": 2, "profile": {"age": 25}},
        {"id": 3, "profile": {"name": "Charlie", "age": 22}}
    ]
})

for u in updates.users:
    for user in md.users:
        if user.id == u.id:
            user.profile.update(u.profile)
</code></pre>
<p>Now <code inline="">md</code> reflects updated user profiles safely.</p>
<hr>
<h2> Converting for Analysis</h2>
<p>When working with Pandas or NumPy, convert MagiDict to plain dicts:</p>
<pre><code class="language-python">import pandas as pd

df = pd.DataFrame(md.disenchant()["users"])
print(df)
</code></pre>
<p>✅ Safe for external libraries<br>
✅ Retains all nested data<br>
✅ Avoids MagiDict-specific behavior in numeric operations</p>
<hr>
<h2> Real-World Example</h2>
<pre><code class="language-python">api_response = MagiDict({
    "projects": [
        {"id": 101, "metrics": {"stars": 50, "forks": 10}},
        {"id": 102},  # metrics missing
        {"id": 103, "metrics": {"stars": 75}}
    ]
})

for p in api_response.projects:
    stars = p.metrics.stars or 0
    forks = p.metrics.forks or 0
    print(f"Project {p.id}: {stars} stars, {forks} forks")
</code></pre>
<p>✅ Handles missing metrics without crashes<br>
✅ Easy to compute summaries, averages, and other analytics</p>
<hr>
<h2>🧾 Summary</h2>

Goal | MagiDict Feature
-- | --
Safe nested data access | Dot notation + safe chaining
Missing values | Returns empty MagiDict placeholder
Detecting missing keys | none() helper
Lists / sequences | Indexable, iterable like Python lists
Updating / merging | update() works on nested structures
Exporting for analysis | .disenchant() to plain dict


<hr>
<h2> Next Steps</h2>
<ul>
<li>
<p>Check <strong>[Safe Access Methods](Safe-Access-Methods)</strong> for reliable missing key handling</p>
</li>
<li>
<p>Learn <strong>[Working with Collections](Working-with-Collections)</strong> for nested list and sequence operations</p>
</li>
<li>
<p>Explore <strong>[Performance Guide](Performance-Guide)</strong> for optimizing large datasets</p>
</li>
</ul>
# Queries API

Queries are saved issue filters that can be reused. This read-only API returns available queries for the current user.

## Endpoints Overview

| Method | Path | Description |
|--------|------|-------------|
| GET | /queries.json | List available queries |

---

## Query Object

### Fields

| Field | Type | Description |
|-------|------|-------------|
| id | integer | Unique identifier |
| name | string | Query name |
| is_public | boolean | Whether query is public |
| project_id | integer | Associated project (null = all projects) |

---

## List Queries

Returns queries visible to the current user.

### Request

`GET /queries.json`

### Query Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| offset | integer | Pagination offset |
| limit | integer | Results per page |

### Examples

**curl**
```bash
curl -H "X-Redmine-API-Key: YOUR_API_KEY" \
  "https://redmine.example.com/queries.json"
```

**Node.js**
```javascript
const response = await client.get('/queries.json');
const queries = response.data.queries;

queries.forEach(query => {
  const scope = query.project_id ? `Project #${query.project_id}` : 'All projects';
  console.log(`${query.id}: ${query.name} (${scope})`);
});
```

**Python**
```python
response = requests.get(
    f"{base_url}/queries.json",
    headers={'X-Redmine-API-Key': api_key}
)

for query in response.json()['queries']:
    scope = f"Project #{query['project_id']}" if query['project_id'] else 'All projects'
    print(f"{query['id']}: {query['name']} ({scope})")
```

### Response

```json
{
  "queries": [
    {
      "id": 1,
      "name": "My Open Issues",
      "is_public": false,
      "project_id": null
    },
    {
      "id": 2,
      "name": "High Priority Bugs",
      "is_public": true,
      "project_id": 1
    },
    {
      "id": 3,
      "name": "Assigned to Me",
      "is_public": true,
      "project_id": null
    },
    {
      "id": 4,
      "name": "Overdue Issues",
      "is_public": true,
      "project_id": null
    }
  ],
  "total_count": 4,
  "offset": 0,
  "limit": 25
}
```

---

## Using Queries

Queries can be used to filter issues via the Issues API.

### Apply Query to Issue List

Use the `query_id` parameter when listing issues:

**curl**
```bash
# Get issues matching saved query
curl -H "X-Redmine-API-Key: YOUR_API_KEY" \
  "https://redmine.example.com/issues.json?query_id=2"
```

**Node.js**
```javascript
// List issues using a saved query
const response = await client.get('/issues.json', {
  params: { query_id: 2 }
});

console.log(`Found ${response.data.total_count} issues`);
```

**Python**
```python
# Get issues for a specific query
response = requests.get(
    f'{base_url}/issues.json',
    headers={'X-Redmine-API-Key': api_key},
    params={'query_id': 2}
)

issues = response.json()['issues']
print(f"Found {len(issues)} issues")
```

---

## Common Use Cases

### Build Query Dropdown

Create a query selector for issue views:

```javascript
async function getQueryOptions(projectId = null) {
  const response = await client.get('/queries.json');

  return response.data.queries
    .filter(q => {
      // Include global queries and project-specific ones
      return q.project_id === null || q.project_id === projectId;
    })
    .map(q => ({
      value: q.id,
      label: q.name,
      isPublic: q.is_public
    }));
}

// Usage
const options = await getQueryOptions(1);
// [{ value: 1, label: 'My Open Issues', isPublic: false }, ...]
```

### Find Query by Name

Look up a query ID for automation:

```python
def find_query_by_name(name):
    response = requests.get(
        f'{base_url}/queries.json',
        headers={'X-Redmine-API-Key': api_key}
    )

    for query in response.json()['queries']:
        if query['name'].lower() == name.lower():
            return query

    return None

# Usage
query = find_query_by_name('High Priority Bugs')
if query:
    # Get issues for this query
    issues_response = requests.get(
        f'{base_url}/issues.json',
        headers={'X-Redmine-API-Key': api_key},
        params={'query_id': query['id']}
    )
    print(f"Found {issues_response.json()['total_count']} issues")
```

### Cache Queries

Load queries once and reuse:

```javascript
class QueryCache {
  constructor(client) {
    this.client = client;
    this.queries = [];
    this.loaded = false;
  }

  async load() {
    const response = await this.client.get('/queries.json');
    this.queries = response.data.queries;
    this.loaded = true;
    return this.queries;
  }

  async getQueries() {
    if (!this.loaded) {
      await this.load();
    }
    return this.queries;
  }

  async getById(id) {
    const queries = await this.getQueries();
    return queries.find(q => q.id === id);
  }

  async getByName(name) {
    const queries = await this.getQueries();
    return queries.find(q =>
      q.name.toLowerCase() === name.toLowerCase()
    );
  }

  async getGlobalQueries() {
    const queries = await this.getQueries();
    return queries.filter(q => q.project_id === null);
  }

  async getProjectQueries(projectId) {
    const queries = await this.getQueries();
    return queries.filter(q =>
      q.project_id === null || q.project_id === projectId
    );
  }
}

// Usage
const cache = new QueryCache(client);
const globalQueries = await cache.getGlobalQueries();
```

### Get Issues from Multiple Queries

Combine results from multiple saved queries:

```python
def get_issues_from_queries(query_ids):
    """Get unique issues from multiple queries."""
    all_issues = {}

    for query_id in query_ids:
        response = requests.get(
            f'{base_url}/issues.json',
            headers={'X-Redmine-API-Key': api_key},
            params={'query_id': query_id, 'limit': 100}
        )

        for issue in response.json()['issues']:
            # Use dict to deduplicate by issue ID
            all_issues[issue['id']] = issue

    return list(all_issues.values())

# Usage - combine "High Priority" and "Overdue" queries
issues = get_issues_from_queries([2, 4])
print(f"Found {len(issues)} unique issues")
```

---

## Notes

- Queries are **read-only** via the API; create/update via Redmine UI
- Only queries visible to the current user are returned
- Private queries (`is_public: false`) are only visible to their creator
- Public queries are visible to all users with project access
- Global queries (`project_id: null`) apply to all projects

---

## Related Resources

- [Authentication](REST-API-Authentication) - API keys and auth methods
- [Issues API](REST-API-Issues) - Filtering issues with queries

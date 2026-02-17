# Search API

The Search API allows you to search across all Redmine content including issues, news, documents, wiki pages, and changesets.

## Endpoints Overview

| Method | Path | Description |
|--------|------|-------------|
| GET | /search.json | Global search |

---

## Search Result Object

### Fields

| Field | Type | Description |
|-------|------|-------------|
| id | integer | Resource ID |
| title | string | Result title |
| type | string | Resource type (issue, news, document, etc.) |
| url | string | Full URL to the resource |
| description | string | Result excerpt/description |
| datetime | datetime | Created or updated timestamp |

---

## Search

Searches across all accessible content.

### Request

`GET /search.json`

### Query Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| q | string | Search query (required) |
| offset | integer | Pagination offset |
| limit | integer | Results per page |
| scope | string | all, my_projects, subprojects (with project_id) |
| all_words | boolean | Match all words (default: true) |
| titles_only | boolean | Search titles only (default: false) |
| issues | boolean | Include issues (default: true) |
| news | boolean | Include news (default: true) |
| documents | boolean | Include documents (default: true) |
| changesets | boolean | Include changesets (default: true) |
| wiki_pages | boolean | Include wiki pages (default: true) |
| messages | boolean | Include forum messages (default: true) |
| projects | boolean | Include projects (default: true) |

### Examples

**curl**
```bash
# Basic search
curl -H "X-Redmine-API-Key: YOUR_API_KEY" \
  "https://redmine.example.com/search.json?q=authentication"

# Search issues only
curl -H "X-Redmine-API-Key: YOUR_API_KEY" \
  "https://redmine.example.com/search.json?q=bug&issues=1&news=0&documents=0&wiki_pages=0"

# Search in project scope
curl -H "X-Redmine-API-Key: YOUR_API_KEY" \
  "https://redmine.example.com/projects/myproject/search.json?q=api"
```

**Node.js**
```javascript
const response = await client.get('/search.json', {
  params: {
    q: 'authentication',
    issues: 1,
    wiki_pages: 1,
    news: 0,
    documents: 0
  }
});

const results = response.data.results;
console.log(`Found ${response.data.total_count} results`);

results.forEach(result => {
  console.log(`[${result.type}] ${result.title}`);
});
```

**Python**
```python
response = requests.get(
    f"{base_url}/search.json",
    headers={'X-Redmine-API-Key': api_key},
    params={
        'q': 'authentication',
        'limit': 50
    }
)

data = response.json()
print(f"Found {data['total_count']} results")

for result in data['results']:
    print(f"[{result['type']}] {result['title']}")
```

### Response

```json
{
  "results": [
    {
      "id": 42,
      "title": "Bug #42: Authentication fails on login",
      "type": "issue",
      "url": "https://redmine.example.com/issues/42",
      "description": "Users report authentication errors when...",
      "datetime": "2026-02-15T10:30:00Z"
    },
    {
      "id": 3,
      "title": "Authentication Guide",
      "type": "wiki-page",
      "url": "https://redmine.example.com/projects/myproject/wiki/Authentication_Guide",
      "description": "This guide covers authentication methods...",
      "datetime": "2026-02-10T14:00:00Z"
    },
    {
      "id": 5,
      "title": "New Authentication System Released",
      "type": "news",
      "url": "https://redmine.example.com/news/5",
      "description": "We are pleased to announce the new...",
      "datetime": "2026-02-01T09:00:00Z"
    }
  ],
  "total_count": 15,
  "offset": 0,
  "limit": 25
}
```

---

## Project-Scoped Search

Search within a specific project:

### Request

`GET /projects/:project_id/search.json`

### Examples

**curl**
```bash
curl -H "X-Redmine-API-Key: YOUR_API_KEY" \
  "https://redmine.example.com/projects/myproject/search.json?q=api"
```

**Node.js**
```javascript
const response = await client.get('/projects/myproject/search.json', {
  params: { q: 'api' }
});

console.log(`Found ${response.data.total_count} results in project`);
```

---

## Common Use Cases

### Find Related Issues

Search for issues mentioning a keyword:

```javascript
async function findRelatedIssues(keyword) {
  const response = await client.get('/search.json', {
    params: {
      q: keyword,
      issues: 1,
      news: 0,
      documents: 0,
      wiki_pages: 0,
      changesets: 0,
      messages: 0,
      projects: 0,
      limit: 100
    }
  });

  // Extract issue IDs
  return response.data.results.map(r => {
    // Parse issue ID from title like "Bug #42: Title"
    const match = r.title.match(/#(\d+)/);
    return match ? parseInt(match[1]) : null;
  }).filter(id => id !== null);
}

// Usage
const relatedIds = await findRelatedIssues('authentication');
console.log('Related issues:', relatedIds);
```

### Search and Display Results

Build a search interface:

```python
def search_redmine(query, types=None, project_id=None, limit=25):
    """
    Search Redmine and format results.

    Args:
        query: Search string
        types: List of types to include ['issues', 'wiki_pages', etc.]
        project_id: Optional project scope
        limit: Max results
    """
    params = {'q': query, 'limit': limit}

    # Disable all types by default if specific types requested
    if types:
        for t in ['issues', 'news', 'documents', 'wiki_pages', 'changesets', 'messages', 'projects']:
            params[t] = 1 if t in types else 0

    # Build URL
    if project_id:
        url = f'{base_url}/projects/{project_id}/search.json'
    else:
        url = f'{base_url}/search.json'

    response = requests.get(
        url,
        headers={'X-Redmine-API-Key': api_key},
        params=params
    )

    return response.json()

def format_results(data):
    """Format search results for display."""
    print(f"\nFound {data['total_count']} results:\n")

    for result in data['results']:
        print(f"[{result['type'].upper():12}] {result['title']}")
        if result.get('description'):
            desc = result['description'][:80] + '...' if len(result['description']) > 80 else result['description']
            print(f"              {desc}")
        print(f"              {result['url']}\n")

# Usage
results = search_redmine('authentication', types=['issues', 'wiki_pages'])
format_results(results)
```

### Autocomplete Search

Implement search-as-you-type:

```javascript
class RedmineSearch {
  constructor(client) {
    this.client = client;
    this.cache = new Map();
    this.debounceTimer = null;
  }

  async search(query, options = {}) {
    // Return cached result if available
    const cacheKey = JSON.stringify({ query, ...options });
    if (this.cache.has(cacheKey)) {
      return this.cache.get(cacheKey);
    }

    const response = await this.client.get('/search.json', {
      params: {
        q: query,
        limit: options.limit || 10,
        titles_only: options.titlesOnly ? 1 : 0,
        issues: options.issues !== false ? 1 : 0,
        wiki_pages: options.wikiPages !== false ? 1 : 0,
        news: options.news || 0,
        documents: options.documents || 0
      }
    });

    const results = response.data;
    this.cache.set(cacheKey, results);

    return results;
  }

  debounced(query, options = {}, delay = 300) {
    return new Promise((resolve) => {
      clearTimeout(this.debounceTimer);
      this.debounceTimer = setTimeout(async () => {
        const results = await this.search(query, options);
        resolve(results);
      }, delay);
    });
  }
}

// Usage
const search = new RedmineSearch(client);

// In your UI event handler
inputElement.addEventListener('input', async (e) => {
  const query = e.target.value;
  if (query.length < 2) return;

  const results = await search.debounced(query, { titlesOnly: true });
  displaySuggestions(results.results);
});
```

### Search Across All Projects

Find content matching a term globally:

```python
def global_search_report(query):
    """Generate a report of all content matching a search term."""
    response = requests.get(
        f'{base_url}/search.json',
        headers={'X-Redmine-API-Key': api_key},
        params={'q': query, 'limit': 100}
    )

    results = response.json()['results']

    # Group by type
    by_type = {}
    for result in results:
        t = result['type']
        if t not in by_type:
            by_type[t] = []
        by_type[t].append(result)

    # Print report
    print(f"\nSearch Report: '{query}'\n{'='*50}")
    for type_name, items in sorted(by_type.items()):
        print(f"\n{type_name.upper()} ({len(items)} results)")
        print('-' * 30)
        for item in items[:5]:  # Show top 5 per type
            print(f"  - {item['title']}")
        if len(items) > 5:
            print(f"  ... and {len(items) - 5} more")

# Usage
global_search_report('authentication')
```

---

## Notes

- Search requires the user to have access to searched content
- Results are filtered by project visibility and permissions
- Search uses full-text search on database content
- For large result sets, use pagination with offset/limit
- The `all_words` parameter controls AND vs OR matching

---

## Related Resources

- [Authentication](REST-API-Authentication) - API keys and auth methods
- [Issues API](REST-API-Issues) - Issue management
- [Wiki API](REST-API-Wiki) - Wiki page management

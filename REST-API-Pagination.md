# Pagination

List endpoints return paginated results. This page explains how to navigate large result sets efficiently.

## Parameters

| Parameter | Type | Default | Maximum | Description |
|-----------|------|---------|---------|-------------|
| `offset` | integer | 0 | - | Number of items to skip |
| `limit` | integer | 25 | 100 | Number of items to return per request |

## Response Metadata

Every list response includes pagination metadata:

```json
{
  "issues": [...],
  "total_count": 150,
  "offset": 0,
  "limit": 25
}
```

| Field | Description |
|-------|-------------|
| `total_count` | Total number of items matching your query |
| `offset` | Current offset (items skipped) |
| `limit` | Current limit (items per page) |

---

## Basic Examples

### First Page (Default)

**curl**
```bash
curl -H "X-Redmine-API-Key: YOUR_API_KEY" \
  "https://redmine.example.com/issues.json"
```

Returns items 1-25 (offset=0, limit=25).

### Custom Page Size

**curl**
```bash
curl -H "X-Redmine-API-Key: YOUR_API_KEY" \
  "https://redmine.example.com/issues.json?limit=50"
```

Returns items 1-50.

### Second Page

**curl**
```bash
curl -H "X-Redmine-API-Key: YOUR_API_KEY" \
  "https://redmine.example.com/issues.json?limit=25&offset=25"
```

Returns items 26-50.

### Maximum Page Size

**curl**
```bash
curl -H "X-Redmine-API-Key: YOUR_API_KEY" \
  "https://redmine.example.com/issues.json?limit=100"
```

Returns up to 100 items (maximum allowed per request).

---

## Calculating Pages

```
total_pages = ceil(total_count / limit)
current_page = floor(offset / limit) + 1
```

**Example:** With `total_count=150` and `limit=25`:
- Total pages: 6
- Page 1: offset=0
- Page 2: offset=25
- Page 3: offset=50
- Page 6: offset=125

---

## Fetching All Items

### Node.js

```javascript
const axios = require('axios');

const client = axios.create({
  baseURL: process.env.REDMINE_URL,
  headers: { 'X-Redmine-API-Key': process.env.REDMINE_API_KEY }
});

async function fetchAllIssues(params = {}) {
  const allIssues = [];
  const limit = 100; // Maximum per request
  let offset = 0;

  while (true) {
    const response = await client.get('/issues.json', {
      params: { ...params, offset, limit }
    });

    const { issues, total_count } = response.data;
    allIssues.push(...issues);

    console.log(`Fetched ${allIssues.length} of ${total_count} issues`);

    if (allIssues.length >= total_count) {
      break;
    }

    offset += limit;
  }

  return allIssues;
}

// Usage
const allIssues = await fetchAllIssues({ status_id: 'open' });
console.log(`Total: ${allIssues.length} open issues`);
```

### Python

```python
import requests
import os

def fetch_all_issues(params=None):
    base_url = os.environ['REDMINE_URL'].rstrip('/')
    headers = {'X-Redmine-API-Key': os.environ['REDMINE_API_KEY']}

    all_issues = []
    limit = 100  # Maximum per request
    offset = 0
    params = params or {}

    while True:
        response = requests.get(
            f'{base_url}/issues.json',
            headers=headers,
            params={**params, 'offset': offset, 'limit': limit}
        )
        response.raise_for_status()
        data = response.json()

        issues = data['issues']
        total_count = data['total_count']
        all_issues.extend(issues)

        print(f"Fetched {len(all_issues)} of {total_count} issues")

        if len(all_issues) >= total_count:
            break

        offset += limit

    return all_issues

# Usage
all_issues = fetch_all_issues({'status_id': 'open'})
print(f"Total: {len(all_issues)} open issues")
```

### Bash

```bash
#!/bin/bash

REDMINE_URL="https://redmine.example.com"
API_KEY="your_api_key"

fetch_all_issues() {
    local limit=100
    local offset=0
    local all_issues="[]"

    while true; do
        response=$(curl -s \
            -H "X-Redmine-API-Key: $API_KEY" \
            "$REDMINE_URL/issues.json?limit=$limit&offset=$offset")

        issues=$(echo "$response" | jq '.issues')
        total_count=$(echo "$response" | jq '.total_count')
        current_count=$(echo "$all_issues" | jq 'length')

        # Merge arrays
        all_issues=$(echo "$all_issues $issues" | jq -s 'add')

        new_count=$(echo "$all_issues" | jq 'length')
        echo "Fetched $new_count of $total_count issues" >&2

        if [ "$new_count" -ge "$total_count" ]; then
            break
        fi

        offset=$((offset + limit))
    done

    echo "$all_issues"
}

# Usage
issues=$(fetch_all_issues)
echo "$issues" | jq '.[].subject'
```

---

## Parallel Fetching (Advanced)

For very large datasets, fetch pages in parallel:

### Node.js

```javascript
async function fetchAllIssuesParallel(params = {}) {
  const limit = 100;

  // First, get total count
  const firstResponse = await client.get('/issues.json', {
    params: { ...params, limit: 1 }
  });
  const totalCount = firstResponse.data.total_count;

  // Calculate number of pages
  const totalPages = Math.ceil(totalCount / limit);

  // Fetch all pages in parallel
  const pagePromises = [];
  for (let page = 0; page < totalPages; page++) {
    pagePromises.push(
      client.get('/issues.json', {
        params: { ...params, offset: page * limit, limit }
      })
    );
  }

  const responses = await Promise.all(pagePromises);

  // Combine results
  return responses.flatMap(r => r.data.issues);
}

// Usage
const allIssues = await fetchAllIssuesParallel({ project_id: 'my-project' });
```

### Python (with asyncio)

```python
import asyncio
import aiohttp
import os
import math

async def fetch_all_issues_parallel(params=None):
    base_url = os.environ['REDMINE_URL'].rstrip('/')
    api_key = os.environ['REDMINE_API_KEY']
    headers = {'X-Redmine-API-Key': api_key}
    limit = 100
    params = params or {}

    async with aiohttp.ClientSession(headers=headers) as session:
        # Get total count first
        async with session.get(
            f'{base_url}/issues.json',
            params={**params, 'limit': 1}
        ) as response:
            data = await response.json()
            total_count = data['total_count']

        # Calculate pages
        total_pages = math.ceil(total_count / limit)

        # Fetch all pages in parallel
        async def fetch_page(page):
            async with session.get(
                f'{base_url}/issues.json',
                params={**params, 'offset': page * limit, 'limit': limit}
            ) as response:
                data = await response.json()
                return data['issues']

        tasks = [fetch_page(page) for page in range(total_pages)]
        pages = await asyncio.gather(*tasks)

        return [issue for page in pages for issue in page]

# Usage
all_issues = asyncio.run(fetch_all_issues_parallel({'project_id': 'my-project'}))
```

---

## Generator/Iterator Pattern

For memory efficiency with very large datasets, use generators:

### Node.js

```javascript
async function* issueIterator(params = {}) {
  const limit = 100;
  let offset = 0;

  while (true) {
    const response = await client.get('/issues.json', {
      params: { ...params, offset, limit }
    });

    const { issues, total_count } = response.data;

    for (const issue of issues) {
      yield issue;
    }

    offset += limit;
    if (offset >= total_count) {
      break;
    }
  }
}

// Usage - processes one issue at a time
for await (const issue of issueIterator({ status_id: 'open' })) {
  console.log(issue.subject);
  // Process issue without loading all into memory
}
```

### Python

```python
def issue_iterator(params=None):
    base_url = os.environ['REDMINE_URL'].rstrip('/')
    headers = {'X-Redmine-API-Key': os.environ['REDMINE_API_KEY']}
    limit = 100
    offset = 0
    params = params or {}

    while True:
        response = requests.get(
            f'{base_url}/issues.json',
            headers=headers,
            params={**params, 'offset': offset, 'limit': limit}
        )
        response.raise_for_status()
        data = response.json()

        for issue in data['issues']:
            yield issue

        offset += limit
        if offset >= data['total_count']:
            break

# Usage - processes one issue at a time
for issue in issue_iterator({'status_id': 'open'}):
    print(issue['subject'])
    # Process issue without loading all into memory
```

---

## Combining with Filters

Pagination works with all query parameters:

```bash
# Get page 3 of high-priority open bugs
curl -H "X-Redmine-API-Key: YOUR_API_KEY" \
  "https://redmine.example.com/issues.json?\
tracker_id=1&\
status_id=open&\
priority_id=5&\
limit=25&\
offset=50"
```

```javascript
// Node.js
const response = await client.get('/issues.json', {
  params: {
    tracker_id: 1,        // Bugs
    status_id: 'open',
    priority_id: 5,       // High priority
    limit: 25,
    offset: 50            // Page 3
  }
});
```

---

## Sorting

Combine pagination with sorting for consistent results:

```bash
# Sort by updated date, newest first
curl -H "X-Redmine-API-Key: YOUR_API_KEY" \
  "https://redmine.example.com/issues.json?sort=updated_on:desc&limit=100"
```

Available sort fields depend on the resource. Common fields for issues:
- `id`, `project`, `tracker`, `status`, `priority`
- `subject`, `author`, `assigned_to`, `category`
- `created_on`, `updated_on`, `start_date`, `due_date`
- `done_ratio`, `estimated_hours`

**Multiple sort fields:**
```bash
# Sort by priority desc, then by due date
curl "https://redmine.example.com/issues.json?sort=priority:desc,due_date:asc"
```

---

## Best Practices

### 1. Use Maximum Limit for Bulk Operations

When fetching all items, use `limit=100` to minimize API calls:
```bash
# 150 items = 2 requests instead of 6
curl "...?limit=100&offset=0"
curl "...?limit=100&offset=100"
```

### 2. Cache Total Count

If making multiple requests, cache `total_count` from the first response to avoid recalculating:
```javascript
const firstPage = await client.get('/issues.json', { params: { limit: 100 } });
const totalCount = firstPage.data.total_count; // Cache this
```

### 3. Handle Edge Cases

```javascript
async function fetchPage(offset, limit) {
  const response = await client.get('/issues.json', {
    params: { offset, limit }
  });

  // Handle empty results
  if (response.data.issues.length === 0) {
    return { issues: [], hasMore: false };
  }

  const hasMore = offset + response.data.issues.length < response.data.total_count;
  return { issues: response.data.issues, hasMore };
}
```

### 4. Add Consistent Sorting

For predictable pagination, always sort:
```bash
# Without sorting, order may vary between requests
curl "...?sort=id:asc&limit=100&offset=0"
```

### 5. Rate Limiting Consideration

Even though Redmine doesn't enforce rate limits, be considerate with parallel requests:
```javascript
// Limit concurrent requests
const pLimit = require('p-limit');
const limit = pLimit(5); // Max 5 concurrent

const results = await Promise.all(
  pages.map(page => limit(() => fetchPage(page)))
);
```

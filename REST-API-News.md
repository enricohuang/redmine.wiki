# News API

News items are project announcements. This API allows you to create and manage news posts for your projects.

## Endpoints Overview

| Method | Path | Description |
|--------|------|-------------|
| GET | /news.json | List all visible news |
| GET | /projects/:project_id/news.json | List project news |
| GET | /news/:id.json | Get a specific news item |
| POST | /projects/:project_id/news.json | Create news |
| PUT | /news/:id.json | Update news |
| DELETE | /news/:id.json | Delete news |

---

## News Object

### Fields

| Field | Type | Description | Writable |
|-------|------|-------------|----------|
| id | integer | Unique identifier | No |
| project | object | `{id, name}` | No |
| author | object | `{id, name}` | No |
| title | string | Title (max 60 chars) | Yes |
| summary | string | Summary (max 255 chars) | Yes |
| description | string | Full content | Yes |
| created_on | datetime | Creation timestamp | No |

### Include Options

| Include | Description |
|---------|-------------|
| comments | Include comments |
| attachments | Include file attachments |

---

## List News

Returns news items with pagination.

### Request

`GET /news.json` or `GET /projects/:project_id/news.json`

### Query Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| offset | integer | Pagination offset |
| limit | integer | Results per page |
| include | string | Include: comments, attachments |

### Examples

**curl**
```bash
# All visible news
curl -H "X-Redmine-API-Key: YOUR_API_KEY" \
  "https://redmine.example.com/news.json"

# Project-specific news
curl -H "X-Redmine-API-Key: YOUR_API_KEY" \
  "https://redmine.example.com/projects/myproject/news.json"
```

**Node.js**
```javascript
const response = await client.get('/projects/myproject/news.json');
console.log(response.data.news);
```

**Python**
```python
response = requests.get(
    f"{base_url}/projects/myproject/news.json",
    headers={'X-Redmine-API-Key': api_key}
)
print(response.json()['news'])
```

### Response

```json
{
  "news": [
    {
      "id": 1,
      "project": {
        "id": 1,
        "name": "My Project"
      },
      "author": {
        "id": 3,
        "name": "Admin User"
      },
      "title": "Project Launch",
      "summary": "We are excited to announce...",
      "description": "Full announcement details here...",
      "created_on": "2026-02-17T10:00:00Z"
    }
  ],
  "total_count": 1,
  "offset": 0,
  "limit": 25
}
```

---

## Get News

Returns a single news item.

### Request

`GET /news/:id.json`

### Examples

**curl**
```bash
curl -H "X-Redmine-API-Key: YOUR_API_KEY" \
  "https://redmine.example.com/news/1.json?include=comments"
```

### Response with Comments

```json
{
  "news": {
    "id": 1,
    "project": {
      "id": 1,
      "name": "My Project"
    },
    "author": {
      "id": 3,
      "name": "Admin User"
    },
    "title": "Project Launch",
    "summary": "We are excited to announce...",
    "description": "Full announcement details here...",
    "created_on": "2026-02-17T10:00:00Z",
    "comments": [
      {
        "id": 1,
        "author": {
          "id": 5,
          "name": "John Smith"
        },
        "content": "Great news!"
      }
    ]
  }
}
```

---

## Create News

Creates a news item in a project.

### Request

`POST /projects/:project_id/news.json`

### Request Body

```json
{
  "news": {
    "title": "New Release Available",
    "summary": "Version 2.0 is now available",
    "description": "Full release notes and download links..."
  }
}
```

### Required Fields

| Field | Type | Description |
|-------|------|-------------|
| title | string | Title (max 60 chars) |
| description | string | Full content |

### Examples

**curl**
```bash
curl -X POST \
  -H "X-Redmine-API-Key: YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "news": {
      "title": "New Release",
      "summary": "Version 2.0 released",
      "description": "We are pleased to announce version 2.0..."
    }
  }' \
  "https://redmine.example.com/projects/myproject/news.json"
```

**Node.js**
```javascript
await client.post('/projects/myproject/news.json', {
  news: {
    title: 'New Release',
    summary: 'Version 2.0 released',
    description: 'We are pleased to announce version 2.0...'
  }
});
```

**Python**
```python
requests.post(
    f"{base_url}/projects/myproject/news.json",
    headers={
        'X-Redmine-API-Key': api_key,
        'Content-Type': 'application/json'
    },
    json={
        'news': {
            'title': 'New Release',
            'summary': 'Version 2.0 released',
            'description': 'We are pleased to announce version 2.0...'
        }
    }
)
```

### Response

**204 No Content**

---

## Update News

Updates an existing news item.

### Request

`PUT /news/:id.json`

### Examples

**curl**
```bash
curl -X PUT \
  -H "X-Redmine-API-Key: YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"news": {"title": "Updated Title"}}' \
  "https://redmine.example.com/news/1.json"
```

### Response

**204 No Content**

---

## Delete News

Deletes a news item.

### Request

`DELETE /news/:id.json`

### Examples

**curl**
```bash
curl -X DELETE \
  -H "X-Redmine-API-Key: YOUR_API_KEY" \
  "https://redmine.example.com/news/1.json"
```

### Response

**204 No Content**

---

## Common Use Cases

### Announce Release

Post a release announcement:

```javascript
async function announceRelease(projectId, version, releaseNotes) {
  await client.post(`/projects/${projectId}/news.json`, {
    news: {
      title: `Version ${version} Released`,
      summary: `Version ${version} is now available for download`,
      description: releaseNotes
    }
  });
  console.log(`Release ${version} announced`);
}
```

### Get Recent Announcements

Fetch latest news across all projects:

```python
def get_recent_announcements(limit=10):
    response = requests.get(
        f'{base_url}/news.json',
        headers={'X-Redmine-API-Key': api_key},
        params={'limit': limit}
    )
    return response.json()['news']

# Usage
for news in get_recent_announcements():
    print(f"[{news['project']['name']}] {news['title']}")
```

---

## Permissions

| Permission | Description |
|------------|-------------|
| :view_news | View news items |
| :manage_news | Create, edit, delete news |
| :comment_news | Add comments to news |

---

## Related Resources

- [Authentication](REST-API-Authentication) - API keys and auth methods
- [Projects API](REST-API-Projects) - Managing projects

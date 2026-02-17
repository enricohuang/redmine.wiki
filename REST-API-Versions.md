# Versions API

Versions represent releases or milestones in a project. This API allows you to manage versions - create roadmaps, track progress, and organize issues by release.

## Endpoints Overview

| Method | Path | Description |
|--------|------|-------------|
| GET | /projects/:project_id/versions.json | List project versions |
| GET | /versions/:id.json | Get a specific version |
| POST | /projects/:project_id/versions.json | Create a version |
| PUT | /versions/:id.json | Update a version |
| DELETE | /versions/:id.json | Delete a version |

---

## Version Object

### Fields

| Field | Type | Description | Writable |
|-------|------|-------------|----------|
| id | integer | Unique identifier | No |
| project | object | `{id, name}` | No |
| name | string | Version name (max 60 chars) | Yes |
| description | string | Description (max 255 chars) | Yes |
| status | string | Status: open, locked, closed | Yes |
| due_date | date | Target date (YYYY-MM-DD) | Yes |
| sharing | string | Sharing scope | Yes |
| wiki_page_title | string | Linked wiki page | Yes |
| estimated_hours | float | Total estimated hours | No |
| spent_hours | float | Total spent hours | No |
| created_on | datetime | Creation timestamp | No |
| updated_on | datetime | Last update timestamp | No |

### Status Values

| Status | Description |
|--------|-------------|
| open | Active development |
| locked | Cannot add/remove issues |
| closed | Completed |

### Sharing Values

| Value | Description |
|-------|-------------|
| none | This project only (default) |
| descendants | Project and subprojects |
| hierarchy | Project and ancestors |
| tree | Full project tree |
| system | System-wide (admin only) |

---

## List Versions

Returns all versions for a project.

### Request

`GET /projects/:project_id/versions.json`

### Examples

**curl**
```bash
curl -H "X-Redmine-API-Key: YOUR_API_KEY" \
  "https://redmine.example.com/projects/myproject/versions.json"
```

**Node.js**
```javascript
const response = await client.get('/projects/myproject/versions.json');
console.log(response.data.versions);
```

**Python**
```python
response = requests.get(
    f"{base_url}/projects/myproject/versions.json",
    headers={'X-Redmine-API-Key': api_key}
)
print(response.json()['versions'])
```

### Response

```json
{
  "versions": [
    {
      "id": 1,
      "project": {
        "id": 1,
        "name": "My Project"
      },
      "name": "1.0",
      "description": "First release",
      "status": "open",
      "due_date": "2026-03-31",
      "sharing": "none",
      "wiki_page_title": "Release_1_0",
      "created_on": "2026-02-01T00:00:00Z",
      "updated_on": "2026-02-15T00:00:00Z"
    },
    {
      "id": 2,
      "project": {
        "id": 1,
        "name": "My Project"
      },
      "name": "2.0",
      "description": "Major update",
      "status": "open",
      "due_date": "2026-06-30",
      "sharing": "none",
      "wiki_page_title": null,
      "created_on": "2026-02-15T00:00:00Z",
      "updated_on": "2026-02-15T00:00:00Z"
    }
  ],
  "total_count": 2
}
```

---

## Get Version

Returns a single version with additional statistics.

### Request

`GET /versions/:id.json`

### Examples

**curl**
```bash
curl -H "X-Redmine-API-Key: YOUR_API_KEY" \
  "https://redmine.example.com/versions/1.json"
```

**Node.js**
```javascript
const response = await client.get('/versions/1.json');
const version = response.data.version;
console.log(`${version.name}: ${version.spent_hours}h spent of ${version.estimated_hours}h estimated`);
```

**Python**
```python
response = requests.get(
    f"{base_url}/versions/1.json",
    headers={'X-Redmine-API-Key': api_key}
)
version = response.json()['version']
print(f"{version['name']}: {version['spent_hours']}h spent")
```

### Response

```json
{
  "version": {
    "id": 1,
    "project": {
      "id": 1,
      "name": "My Project"
    },
    "name": "1.0",
    "description": "First release",
    "status": "open",
    "due_date": "2026-03-31",
    "sharing": "none",
    "wiki_page_title": "Release_1_0",
    "estimated_hours": 100.0,
    "spent_hours": 45.5,
    "created_on": "2026-02-01T00:00:00Z",
    "updated_on": "2026-02-15T00:00:00Z"
  }
}
```

---

## Create Version

Creates a new version in a project.

### Request

`POST /projects/:project_id/versions.json`

### Request Body

```json
{
  "version": {
    "name": "1.0",
    "description": "First release",
    "status": "open",
    "due_date": "2026-03-31",
    "sharing": "none",
    "wiki_page_title": "Release_1_0"
  }
}
```

### Required Fields

| Field | Type | Description |
|-------|------|-------------|
| name | string | Version name (max 60 chars, unique per project) |

### Examples

**curl**
```bash
curl -X POST \
  -H "X-Redmine-API-Key: YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "version": {
      "name": "1.0",
      "description": "First release",
      "due_date": "2026-03-31"
    }
  }' \
  "https://redmine.example.com/projects/myproject/versions.json"
```

**Node.js**
```javascript
const response = await client.post('/projects/myproject/versions.json', {
  version: {
    name: '1.0',
    description: 'First release',
    due_date: '2026-03-31'
  }
});

const version = response.data.version;
console.log(`Created version #${version.id}: ${version.name}`);
```

**Python**
```python
response = requests.post(
    f"{base_url}/projects/myproject/versions.json",
    headers={
        'X-Redmine-API-Key': api_key,
        'Content-Type': 'application/json'
    },
    json={
        'version': {
            'name': '1.0',
            'description': 'First release',
            'due_date': '2026-03-31'
        }
    }
)

version = response.json()['version']
print(f"Created version #{version['id']}: {version['name']}")
```

### Response

**201 Created**

```json
{
  "version": {
    "id": 5,
    "project": {
      "id": 1,
      "name": "My Project"
    },
    "name": "1.0",
    "description": "First release",
    "status": "open",
    "due_date": "2026-03-31",
    "sharing": "none",
    "wiki_page_title": null,
    "estimated_hours": 0.0,
    "spent_hours": 0.0,
    "created_on": "2026-02-17T10:00:00Z",
    "updated_on": "2026-02-17T10:00:00Z"
  }
}
```

---

## Update Version

Updates an existing version.

### Request

`PUT /versions/:id.json`

### Examples

**curl**
```bash
curl -X PUT \
  -H "X-Redmine-API-Key: YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "version": {
      "status": "closed",
      "description": "Released on 2026-02-17"
    }
  }' \
  "https://redmine.example.com/versions/1.json"
```

**Node.js**
```javascript
await client.put('/versions/1.json', {
  version: {
    status: 'closed'
  }
});
console.log('Version closed');
```

**Python**
```python
response = requests.put(
    f"{base_url}/versions/1.json",
    headers={
        'X-Redmine-API-Key': api_key,
        'Content-Type': 'application/json'
    },
    json={
        'version': {
            'status': 'closed'
        }
    }
)
if response.status_code == 204:
    print('Version updated')
```

### Response

**204 No Content**

---

## Delete Version

Deletes a version.

### Request

`DELETE /versions/:id.json`

### Examples

**curl**
```bash
curl -X DELETE \
  -H "X-Redmine-API-Key: YOUR_API_KEY" \
  "https://redmine.example.com/versions/1.json"
```

### Response

**204 No Content**

---

## Common Use Cases

### Create Release Roadmap

Create multiple versions for a release plan:

```javascript
async function createRoadmap(projectId, releases) {
  const versions = [];

  for (const release of releases) {
    const response = await client.post(
      `/projects/${projectId}/versions.json`,
      { version: release }
    );
    versions.push(response.data.version);
    console.log(`Created: ${release.name}`);
  }

  return versions;
}

// Usage
const releases = [
  { name: '1.0-alpha', due_date: '2026-03-01', description: 'Alpha release' },
  { name: '1.0-beta', due_date: '2026-04-01', description: 'Beta release' },
  { name: '1.0', due_date: '2026-05-01', description: 'Stable release' }
];

await createRoadmap('myproject', releases);
```

### Close Completed Version

Close a version when all issues are done:

```python
def close_version_if_complete(version_id):
    # Get version details
    response = requests.get(
        f'{base_url}/versions/{version_id}.json',
        headers={'X-Redmine-API-Key': api_key}
    )
    version = response.json()['version']

    # Check for open issues
    issues_response = requests.get(
        f'{base_url}/issues.json',
        headers={'X-Redmine-API-Key': api_key},
        params={
            'fixed_version_id': version_id,
            'status_id': 'open',
            'limit': 1
        }
    )

    if issues_response.json()['total_count'] == 0:
        # Close the version
        requests.put(
            f'{base_url}/versions/{version_id}.json',
            headers={
                'X-Redmine-API-Key': api_key,
                'Content-Type': 'application/json'
            },
            json={'version': {'status': 'closed'}}
        )
        print(f"Version {version['name']} closed")
        return True
    else:
        print(f"Version {version['name']} has open issues")
        return False
```

### Version Progress Report

Get progress for all open versions:

```javascript
async function getVersionProgress(projectId) {
  const response = await client.get(`/projects/${projectId}/versions.json`);
  const versions = response.data.versions.filter(v => v.status === 'open');

  const progress = [];
  for (const version of versions) {
    // Get detailed version info
    const detailResponse = await client.get(`/versions/${version.id}.json`);
    const detail = detailResponse.data.version;

    // Get issue counts
    const openIssues = await client.get('/issues.json', {
      params: { fixed_version_id: version.id, status_id: 'open', limit: 1 }
    });
    const closedIssues = await client.get('/issues.json', {
      params: { fixed_version_id: version.id, status_id: 'closed', limit: 1 }
    });

    progress.push({
      name: version.name,
      due_date: version.due_date,
      estimated_hours: detail.estimated_hours,
      spent_hours: detail.spent_hours,
      open_issues: openIssues.data.total_count,
      closed_issues: closedIssues.data.total_count
    });
  }

  return progress;
}
```

---

## Related Resources

- [Authentication](REST-API-Authentication) - API keys and auth methods
- [Projects API](REST-API-Projects) - Managing projects
- [Issues API](REST-API-Issues) - Managing issues with versions

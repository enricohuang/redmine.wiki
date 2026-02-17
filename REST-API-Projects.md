# Projects API

Projects are containers for issues, wiki pages, files, and other resources. This API allows you to manage projects and their lifecycle - create, update, archive, close, and delete projects programmatically.

## Endpoints Overview

| Method | Path | Description |
|--------|------|-------------|
| GET | /projects.json | List visible projects |
| GET | /projects/:id.json | Get a specific project |
| POST | /projects.json | Create a new project |
| PUT | /projects/:id.json | Update a project |
| DELETE | /projects/:id.json | Delete a project |

**Lifecycle endpoints:**
| Method | Path | Description |
|--------|------|-------------|
| PUT | /projects/:id/archive.json | Archive project (admin) |
| PUT | /projects/:id/unarchive.json | Unarchive project (admin) |
| PUT | /projects/:id/close.json | Close project |
| PUT | /projects/:id/reopen.json | Reopen project |

---

## Project Object

### Core Fields

| Field | Type | Description | Writable |
|-------|------|-------------|----------|
| id | integer | Unique identifier | No |
| name | string | Project name (max 255 chars) | Yes |
| identifier | string | URL-safe identifier (max 100 chars) | Create only |
| description | string | Project description | Yes |
| homepage | string | Project homepage URL | Yes |
| status | integer | Status code (see below) | No |
| is_public | boolean | Public visibility | Yes |
| inherit_members | boolean | Inherit members from parent | Yes |
| parent | object | `{id, name}` of parent project | Yes (parent_id) |
| created_on | datetime | Creation timestamp (ISO 8601) | No |
| updated_on | datetime | Last update timestamp | No |

### Status Codes

| Code | Name | Description |
|------|------|-------------|
| 1 | Active | Normal active state (default) |
| 5 | Closed | Read-only, still visible |
| 9 | Archived | Hidden from most views |

### Optional Fields (Writable)

| Field | Type | Description |
|-------|------|-------------|
| tracker_ids | array | IDs of enabled trackers |
| enabled_module_names | array | Names of enabled modules |
| issue_custom_field_ids | array | IDs of enabled issue custom fields |
| custom_field_values | object | Project custom field values by ID |
| default_version_id | integer | Default version for new issues |
| default_assigned_to_id | integer | Default assignee for new issues |

### Include Options

Use `include` parameter to fetch related data:

| Include | Type | Description |
|---------|------|-------------|
| trackers | array | Enabled trackers |
| issue_categories | array | Issue categories |
| enabled_modules | array | Enabled modules |
| time_entry_activities | array | Time tracking activities |
| issue_custom_fields | array | Enabled issue custom fields |

---

## List Projects

Returns a paginated list of visible projects.

### Request

`GET /projects.json`

### Query Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| offset | integer | 0 | Pagination offset |
| limit | integer | 25 | Results per page (max: 100) |
| include | string | - | Comma-separated associations |

### Examples

#### Basic List

**curl**
```bash
curl -H "X-Redmine-API-Key: YOUR_API_KEY" \
  "https://redmine.example.com/projects.json"
```

**Node.js**
```javascript
const axios = require('axios');

const client = axios.create({
  baseURL: process.env.REDMINE_URL,
  headers: { 'X-Redmine-API-Key': process.env.REDMINE_API_KEY }
});

const response = await client.get('/projects.json');
console.log(response.data.projects);
```

**Python**
```python
import requests
import os

response = requests.get(
    f"{os.environ['REDMINE_URL']}/projects.json",
    headers={'X-Redmine-API-Key': os.environ['REDMINE_API_KEY']}
)
print(response.json()['projects'])
```

#### With Includes

```bash
curl -H "X-Redmine-API-Key: YOUR_API_KEY" \
  "https://redmine.example.com/projects.json?include=trackers,enabled_modules"
```

#### All Projects with Pagination

```bash
curl -H "X-Redmine-API-Key: YOUR_API_KEY" \
  "https://redmine.example.com/projects.json?limit=100&offset=0"
```

### Response

```json
{
  "projects": [
    {
      "id": 1,
      "name": "Test Project",
      "identifier": "test-project",
      "description": "A sample project",
      "homepage": "",
      "status": 1,
      "is_public": true,
      "inherit_members": false,
      "created_on": "2026-02-16T05:14:28Z",
      "updated_on": "2026-02-16T05:14:28Z"
    }
  ],
  "total_count": 1,
  "offset": 0,
  "limit": 25
}
```

---

## Get Project

Returns a single project by ID or identifier.

### Request

`GET /projects/:id.json`

The `:id` parameter can be either the numeric ID or the project identifier string.

### Query Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| include | string | Comma-separated list of associations |

### Examples

#### Get by ID

**curl**
```bash
curl -H "X-Redmine-API-Key: YOUR_API_KEY" \
  "https://redmine.example.com/projects/1.json"
```

#### Get by Identifier

**curl**
```bash
curl -H "X-Redmine-API-Key: YOUR_API_KEY" \
  "https://redmine.example.com/projects/test-project.json"
```

**Node.js**
```javascript
const response = await client.get('/projects/test-project.json');
const project = response.data.project;
console.log(`${project.name} (${project.identifier})`);
```

**Python**
```python
response = requests.get(
    f"{base_url}/projects/test-project.json",
    headers={'X-Redmine-API-Key': api_key}
)
project = response.json()['project']
print(f"{project['name']} ({project['identifier']})")
```

#### With All Includes

```bash
curl -H "X-Redmine-API-Key: YOUR_API_KEY" \
  "https://redmine.example.com/projects/1.json?include=trackers,issue_categories,enabled_modules,time_entry_activities"
```

### Response

```json
{
  "project": {
    "id": 1,
    "name": "Test Project",
    "identifier": "test-project",
    "description": "A sample project",
    "homepage": "",
    "status": 1,
    "is_public": true,
    "inherit_members": false,
    "trackers": [
      {"id": 1, "name": "Bug"},
      {"id": 2, "name": "Feature"},
      {"id": 3, "name": "Support"}
    ],
    "issue_categories": [
      {"id": 1, "name": "Backend"},
      {"id": 2, "name": "Frontend"}
    ],
    "enabled_modules": [
      {"id": 1, "name": "issue_tracking"},
      {"id": 2, "name": "time_tracking"},
      {"id": 3, "name": "news"},
      {"id": 4, "name": "documents"},
      {"id": 5, "name": "files"},
      {"id": 6, "name": "wiki"},
      {"id": 7, "name": "repository"},
      {"id": 8, "name": "boards"},
      {"id": 9, "name": "calendar"},
      {"id": 10, "name": "gantt"}
    ],
    "created_on": "2026-02-16T05:14:28Z",
    "updated_on": "2026-02-16T05:14:28Z"
  }
}
```

---

## Create Project

Creates a new project.

### Request

`POST /projects.json`

### Request Body

```json
{
  "project": {
    "name": "New Project",
    "identifier": "new-project",
    "description": "Project description",
    "homepage": "https://example.com",
    "is_public": true,
    "parent_id": 1,
    "inherit_members": true,
    "tracker_ids": [1, 2, 3],
    "enabled_module_names": [
      "issue_tracking",
      "time_tracking",
      "wiki"
    ],
    "issue_custom_field_ids": [1, 2],
    "custom_field_values": {
      "1": "value"
    }
  }
}
```

### Required Fields

| Field | Type | Description |
|-------|------|-------------|
| name | string | Project name (max 255 chars) |
| identifier | string | URL-safe identifier (max 100 chars) |

### Identifier Rules

- Lowercase letters, digits, dashes (`-`), and underscores (`_`) only
- Cannot be all digits
- Maximum 100 characters
- Must be unique across all projects
- Cannot be `new` (reserved word)
- **Cannot be changed after creation**

### Available Modules

| Module | Description |
|--------|-------------|
| issue_tracking | Issue/bug tracking |
| time_tracking | Time logging |
| news | Project announcements |
| documents | Document management |
| files | File uploads |
| wiki | Wiki pages |
| repository | Source code repository |
| boards | Discussion forums |
| calendar | Issue calendar view |
| gantt | Gantt chart view |

### Examples

#### Minimal Project

**curl**
```bash
curl -X POST \
  -H "X-Redmine-API-Key: YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "project": {
      "name": "My Project",
      "identifier": "my-project"
    }
  }' \
  "https://redmine.example.com/projects.json"
```

**Node.js**
```javascript
const response = await client.post('/projects.json', {
  project: {
    name: 'My Project',
    identifier: 'my-project'
  }
});

const project = response.data.project;
console.log(`Created project #${project.id}: ${project.name}`);
```

**Python**
```python
response = requests.post(
    f"{base_url}/projects.json",
    headers={
        'X-Redmine-API-Key': api_key,
        'Content-Type': 'application/json'
    },
    json={
        'project': {
            'name': 'My Project',
            'identifier': 'my-project'
        }
    }
)

project = response.json()['project']
print(f"Created project #{project['id']}: {project['name']}")
```

#### Full Project with All Options

```bash
curl -X POST \
  -H "X-Redmine-API-Key: YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "project": {
      "name": "Full Project",
      "identifier": "full-project",
      "description": "A fully configured project",
      "homepage": "https://example.com/project",
      "is_public": false,
      "tracker_ids": [1, 2],
      "enabled_module_names": [
        "issue_tracking",
        "time_tracking",
        "wiki",
        "repository",
        "gantt"
      ]
    }
  }' \
  "https://redmine.example.com/projects.json"
```

#### Create Subproject

```bash
curl -X POST \
  -H "X-Redmine-API-Key: YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "project": {
      "name": "Subproject",
      "identifier": "subproject",
      "parent_id": 1,
      "inherit_members": true
    }
  }' \
  "https://redmine.example.com/projects.json"
```

### Response

**201 Created**

```json
{
  "project": {
    "id": 2,
    "name": "My Project",
    "identifier": "my-project",
    "description": null,
    "homepage": "",
    "status": 1,
    "is_public": true,
    "inherit_members": false,
    "created_on": "2026-02-17T10:00:00Z",
    "updated_on": "2026-02-17T10:00:00Z"
  }
}
```

### Error Response

**422 Unprocessable Entity**

```json
{
  "errors": [
    "Identifier has already been taken",
    "Identifier is invalid"
  ]
}
```

---

## Update Project

Updates an existing project.

### Request

`PUT /projects/:id.json`

### Request Body

Only include fields you want to change:

```json
{
  "project": {
    "name": "Updated Name",
    "description": "New description"
  }
}
```

**Note:** The `identifier` cannot be changed after creation.

### Examples

#### Update Name and Description

**curl**
```bash
curl -X PUT \
  -H "X-Redmine-API-Key: YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "project": {
      "name": "Renamed Project",
      "description": "Updated description"
    }
  }' \
  "https://redmine.example.com/projects/1.json"
```

**Node.js**
```javascript
await client.put('/projects/my-project.json', {
  project: {
    name: 'Renamed Project',
    description: 'Updated description'
  }
});
console.log('Project updated');
```

**Python**
```python
response = requests.put(
    f"{base_url}/projects/my-project.json",
    headers={
        'X-Redmine-API-Key': api_key,
        'Content-Type': 'application/json'
    },
    json={
        'project': {
            'name': 'Renamed Project',
            'description': 'Updated description'
        }
    }
)
if response.status_code == 204:
    print('Project updated')
```

#### Change Parent Project

```bash
curl -X PUT \
  -H "X-Redmine-API-Key: YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"project": {"parent_id": 2}}' \
  "https://redmine.example.com/projects/my-project.json"
```

#### Enable/Disable Modules

```bash
curl -X PUT \
  -H "X-Redmine-API-Key: YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "project": {
      "enabled_module_names": [
        "issue_tracking",
        "wiki"
      ]
    }
  }' \
  "https://redmine.example.com/projects/my-project.json"
```

### Response

**204 No Content** - Success (no body)

---

## Delete Project

Deletes a project and all its data (issues, wiki, files, etc.).

### Request

`DELETE /projects/:id.json`

**Warning:** This action is irreversible. The project and all associated data will be permanently deleted.

### Examples

**curl**
```bash
curl -X DELETE \
  -H "X-Redmine-API-Key: YOUR_API_KEY" \
  "https://redmine.example.com/projects/my-project.json"
```

**Node.js**
```javascript
await client.delete('/projects/my-project.json');
console.log('Project deleted');
```

**Python**
```python
response = requests.delete(
    f"{base_url}/projects/my-project.json",
    headers={'X-Redmine-API-Key': api_key}
)
if response.status_code == 204:
    print('Project deleted')
```

### Response

**204 No Content** - Success (deletion scheduled)

**Note:** Deletion is performed asynchronously. The project status changes to "Scheduled for Deletion" and is removed by a background job.

---

## Project Lifecycle

Projects can be in different states. Use these endpoints to manage project lifecycle.

```
Active (1) ──► Closed (5) ──► Archived (9)
    │              │              │
    │              ▼              │
    │          Reopen ◄───────────┘
    │              │
    ▼              ▼
Archive ─────► Unarchive
```

### Archive Project

Archives a project. Archived projects are hidden from most views but can be restored.

**Endpoint:** `PUT /projects/:id/archive.json`

**Permission:** Admin only

**curl**
```bash
curl -X PUT \
  -H "X-Redmine-API-Key: ADMIN_API_KEY" \
  "https://redmine.example.com/projects/my-project/archive.json"
```

**Node.js**
```javascript
await client.put('/projects/my-project/archive.json');
console.log('Project archived');
```

**Response:** 204 No Content

---

### Unarchive Project

Restores an archived project to active status.

**Endpoint:** `PUT /projects/:id/unarchive.json`

**Permission:** Admin only

**curl**
```bash
curl -X PUT \
  -H "X-Redmine-API-Key: ADMIN_API_KEY" \
  "https://redmine.example.com/projects/my-project/unarchive.json"
```

**Response:** 204 No Content

---

### Close Project

Closes a project. Closed projects are read-only but still visible.

**Endpoint:** `PUT /projects/:id/close.json`

**Permission:** Close Project permission

**curl**
```bash
curl -X PUT \
  -H "X-Redmine-API-Key: YOUR_API_KEY" \
  "https://redmine.example.com/projects/my-project/close.json"
```

**Node.js**
```javascript
await client.put('/projects/my-project/close.json');
console.log('Project closed');
```

**Response:** 204 No Content

---

### Reopen Project

Reopens a closed project.

**Endpoint:** `PUT /projects/:id/reopen.json`

**Permission:** Close Project permission

**curl**
```bash
curl -X PUT \
  -H "X-Redmine-API-Key: YOUR_API_KEY" \
  "https://redmine.example.com/projects/my-project/reopen.json"
```

**Response:** 204 No Content

---

## Common Use Cases

### Bootstrap New Project

Create a project with standard configuration:

```javascript
async function createStandardProject(name, identifier, options = {}) {
  const response = await client.post('/projects.json', {
    project: {
      name,
      identifier,
      description: options.description || '',
      is_public: options.isPublic ?? false,
      parent_id: options.parentId || null,
      inherit_members: options.parentId ? true : false,
      tracker_ids: options.trackerIds || [1, 2, 3],
      enabled_module_names: options.modules || [
        'issue_tracking',
        'time_tracking',
        'wiki',
        'repository',
        'gantt',
        'calendar'
      ]
    }
  });

  return response.data.project;
}

// Usage
const project = await createStandardProject('Q1 Sprint', 'q1-sprint', {
  description: 'Q1 2026 development sprint',
  parentId: 1
});
console.log(`Created: ${project.name} (#${project.id})`);
```

### List Projects with Issue Counts

Get all active projects with their open issue counts:

```python
def get_projects_with_stats():
    # Get all projects
    response = requests.get(
        f'{base_url}/projects.json',
        headers={'X-Redmine-API-Key': api_key},
        params={'limit': 100}
    )
    projects = response.json()['projects']

    # Filter active projects only
    active_projects = [p for p in projects if p['status'] == 1]

    # Get issue counts
    for project in active_projects:
        issues_resp = requests.get(
            f'{base_url}/issues.json',
            headers={'X-Redmine-API-Key': api_key},
            params={
                'project_id': project['identifier'],
                'status_id': 'open',
                'limit': 1
            }
        )
        project['open_issues'] = issues_resp.json()['total_count']

    return active_projects

# Usage
for project in get_projects_with_stats():
    print(f"{project['name']}: {project['open_issues']} open issues")
```

### Archive Completed Projects

Automatically archive projects with no open issues:

```javascript
async function archiveCompletedProjects() {
  // Get all projects
  const response = await client.get('/projects.json', {
    params: { limit: 100 }
  });

  // Filter closed projects (status 5)
  const closedProjects = response.data.projects.filter(p => p.status === 5);

  const archived = [];
  for (const project of closedProjects) {
    // Check for open issues
    const issuesResponse = await client.get('/issues.json', {
      params: {
        project_id: project.identifier,
        status_id: 'open',
        limit: 1
      }
    });

    if (issuesResponse.data.total_count === 0) {
      await client.put(`/projects/${project.identifier}/archive.json`);
      archived.push(project.name);
      console.log(`Archived: ${project.name}`);
    }
  }

  return archived;
}
```

### Clone Project Structure

Copy project settings to create a new project:

```python
def clone_project(source_id, new_name, new_identifier):
    """Clone a project's configuration without copying issues."""

    # Get source project with full details
    source_resp = requests.get(
        f'{base_url}/projects/{source_id}.json',
        headers={'X-Redmine-API-Key': api_key},
        params={'include': 'trackers,enabled_modules,issue_categories'}
    )
    source = source_resp.json()['project']

    # Create new project with same configuration
    create_resp = requests.post(
        f'{base_url}/projects.json',
        headers={
            'X-Redmine-API-Key': api_key,
            'Content-Type': 'application/json'
        },
        json={
            'project': {
                'name': new_name,
                'identifier': new_identifier,
                'description': source.get('description', ''),
                'is_public': source['is_public'],
                'tracker_ids': [t['id'] for t in source.get('trackers', [])],
                'enabled_module_names': [
                    m['name'] for m in source.get('enabled_modules', [])
                ]
            }
        }
    )
    new_project = create_resp.json()['project']

    # Copy issue categories
    for category in source.get('issue_categories', []):
        requests.post(
            f'{base_url}/projects/{new_identifier}/issue_categories.json',
            headers={
                'X-Redmine-API-Key': api_key,
                'Content-Type': 'application/json'
            },
            json={'issue_category': {'name': category['name']}}
        )

    return new_project

# Usage
new_project = clone_project('template-project', 'New Sprint', 'new-sprint')
print(f"Created {new_project['name']} from template")
```

### Batch Create Projects

Create multiple projects from a configuration:

```javascript
async function createProjectsFromConfig(projectsConfig) {
  const results = [];

  for (const config of projectsConfig) {
    try {
      const response = await client.post('/projects.json', {
        project: config
      });
      results.push({
        identifier: config.identifier,
        success: true,
        id: response.data.project.id
      });
    } catch (error) {
      results.push({
        identifier: config.identifier,
        success: false,
        errors: error.response?.data?.errors || [error.message]
      });
    }
  }

  return results;
}

// Usage
const projects = [
  { name: 'Backend', identifier: 'backend', tracker_ids: [1, 2] },
  { name: 'Frontend', identifier: 'frontend', tracker_ids: [1, 2] },
  { name: 'DevOps', identifier: 'devops', tracker_ids: [3] }
];

const results = await createProjectsFromConfig(projects);
results.forEach(r => {
  if (r.success) {
    console.log(`Created: ${r.identifier} (#${r.id})`);
  } else {
    console.log(`Failed: ${r.identifier} - ${r.errors.join(', ')}`);
  }
});
```

---

## Related Resources

- [Authentication](REST-API-Authentication) - API keys and auth methods
- [Pagination](REST-API-Pagination) - Navigating large result sets
- [Error Handling](REST-API-Errors) - HTTP status codes and errors
- [Issues API](REST-API-Issues) - Managing project issues
- [Memberships API](REST-API-Memberships) - Project membership management
- [Versions API](REST-API-Versions) - Release/milestone management

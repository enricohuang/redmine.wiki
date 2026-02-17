# Issues API

Issues are the core of Redmine - they represent tasks, bugs, features, or any trackable work item. This API allows you to create, read, update, and delete issues programmatically.

## Endpoints Overview

| Method | Path | Description |
|--------|------|-------------|
| GET | /issues.json | List issues with optional filters |
| GET | /issues/:id.json | Get a specific issue by ID |
| POST | /issues.json | Create a new issue |
| PUT | /issues/:id.json | Update an existing issue |
| DELETE | /issues/:id.json | Delete an issue |

**Watcher endpoints:**
| Method | Path | Description |
|--------|------|-------------|
| POST | /issues/:id/watchers.json | Add a watcher |
| DELETE | /issues/:id/watchers/:user_id.json | Remove a watcher |

---

## Issue Object

The issue object contains these fields:

### Core Fields

| Field | Type | Description | Writable |
|-------|------|-------------|----------|
| id | integer | Unique identifier | No |
| project | object | `{id, name}` | Yes (project_id) |
| tracker | object | `{id, name}` | Yes (tracker_id) |
| status | object | `{id, name, is_closed}` | Yes (status_id) |
| priority | object | `{id, name}` | Yes (priority_id) |
| author | object | `{id, name}` | No |
| assigned_to | object | `{id, name}` | Yes (assigned_to_id) |
| subject | string | Issue title (max 255 chars) | Yes |
| description | string | Full description (Textile/Markdown) | Yes |
| start_date | date | Start date (YYYY-MM-DD) | Yes |
| due_date | date | Due date (YYYY-MM-DD) | Yes |
| done_ratio | integer | Completion percentage (0-100) | Yes |
| is_private | boolean | Private issue flag | Yes |
| estimated_hours | float | Estimated work hours | Yes |
| created_on | datetime | Creation timestamp (ISO 8601) | No |
| updated_on | datetime | Last update timestamp | No |
| closed_on | datetime | Closure timestamp | No |

### Optional Fields

| Field | Type | Description | Writable |
|-------|------|-------------|----------|
| category | object | `{id, name}` | Yes (category_id) |
| fixed_version | object | `{id, name}` | Yes (fixed_version_id) |
| parent | object | `{id}` | Yes (parent_issue_id) |
| total_estimated_hours | float | Including subtasks | No |
| spent_hours | float | Logged time | No |
| total_spent_hours | float | Including subtasks | No |
| custom_fields | array | Custom field values | Yes |
| labels | array | Issue labels (fork feature) | Yes (label_ids) |

### Include Options

Use `include` parameter to fetch related data:

| Include | Type | Description |
|---------|------|-------------|
| journals | array | Comments and change history |
| attachments | array | File attachments |
| relations | array | Issue links (blocks, relates, etc.) |
| changesets | array | Related repository commits |
| watchers | array | Users watching this issue |
| children | array | Subtasks |
| allowed_statuses | array | Valid workflow transitions |

---

## List Issues

Returns a paginated list of issues.

### Request

`GET /issues.json`

### Query Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| offset | integer | 0 | Pagination offset |
| limit | integer | 25 | Results per page (max: 100) |
| sort | string | - | Sort field and direction |
| include | string | - | Comma-separated associations |
| project_id | int/string | - | Filter by project ID or identifier |
| subproject_id | string | - | Include subprojects: `!*` to exclude |
| tracker_id | integer | - | Filter by tracker |
| status_id | string | open | `open`, `closed`, `*`, or status ID |
| assigned_to_id | int/string | - | User ID, `me`, or empty for unassigned |
| parent_id | integer | - | Filter by parent issue |
| cf_X | string | - | Filter by custom field X |

### Examples

#### Basic List

**curl**
```bash
curl -H "X-Redmine-API-Key: YOUR_API_KEY" \
  "https://redmine.example.com/issues.json"
```

**Node.js**
```javascript
const axios = require('axios');

const client = axios.create({
  baseURL: process.env.REDMINE_URL,
  headers: { 'X-Redmine-API-Key': process.env.REDMINE_API_KEY }
});

const response = await client.get('/issues.json');
console.log(response.data.issues);
```

**Python**
```python
import requests
import os

response = requests.get(
    f"{os.environ['REDMINE_URL']}/issues.json",
    headers={'X-Redmine-API-Key': os.environ['REDMINE_API_KEY']}
)
print(response.json()['issues'])
```

#### With Pagination

```bash
curl -H "X-Redmine-API-Key: YOUR_API_KEY" \
  "https://redmine.example.com/issues.json?limit=50&offset=100"
```

#### Filter by Project

```bash
curl -H "X-Redmine-API-Key: YOUR_API_KEY" \
  "https://redmine.example.com/issues.json?project_id=myproject"
```

#### Filter by Status

```bash
# Open issues only (default)
curl "https://redmine.example.com/issues.json?status_id=open"

# Closed issues only
curl "https://redmine.example.com/issues.json?status_id=closed"

# All issues regardless of status
curl "https://redmine.example.com/issues.json?status_id=*"

# Specific status ID
curl "https://redmine.example.com/issues.json?status_id=2"
```

#### Filter by Assignee

```bash
# Assigned to me
curl -H "X-Redmine-API-Key: YOUR_API_KEY" \
  "https://redmine.example.com/issues.json?assigned_to_id=me"

# Assigned to specific user
curl "https://redmine.example.com/issues.json?assigned_to_id=5"

# Unassigned issues
curl "https://redmine.example.com/issues.json?assigned_to_id="
```

#### Multiple Filters

```bash
# High-priority open bugs in my project assigned to me
curl -H "X-Redmine-API-Key: YOUR_API_KEY" \
  "https://redmine.example.com/issues.json?\
project_id=myproject&\
tracker_id=1&\
status_id=open&\
priority_id=4&\
assigned_to_id=me"
```

#### Sort Results

```bash
# Sort by updated date, newest first
curl "https://redmine.example.com/issues.json?sort=updated_on:desc"

# Sort by priority (desc), then due date (asc)
curl "https://redmine.example.com/issues.json?sort=priority:desc,due_date:asc"
```

#### Include Related Data

```bash
# Include attachments and relations
curl "https://redmine.example.com/issues.json?include=attachments,relations"
```

### Response

```json
{
  "issues": [
    {
      "id": 1,
      "project": {
        "id": 1,
        "name": "Test Project"
      },
      "tracker": {
        "id": 1,
        "name": "Bug"
      },
      "status": {
        "id": 1,
        "name": "New",
        "is_closed": false
      },
      "priority": {
        "id": 2,
        "name": "Normal"
      },
      "author": {
        "id": 3,
        "name": "Admin User"
      },
      "subject": "Test Issue",
      "description": "This is a test issue",
      "start_date": null,
      "due_date": null,
      "done_ratio": 0,
      "is_private": false,
      "estimated_hours": null,
      "total_estimated_hours": null,
      "spent_hours": 0.0,
      "total_spent_hours": 0.0,
      "created_on": "2026-02-16T05:14:29Z",
      "updated_on": "2026-02-17T02:59:29Z",
      "closed_on": null
    }
  ],
  "total_count": 25,
  "offset": 0,
  "limit": 25
}
```

---

## Get Issue

Returns a single issue by ID.

### Request

`GET /issues/:id.json`

### Query Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| include | string | Comma-separated list of associations |

### Examples

#### Basic Get

**curl**
```bash
curl -H "X-Redmine-API-Key: YOUR_API_KEY" \
  "https://redmine.example.com/issues/1.json"
```

**Node.js**
```javascript
const response = await client.get('/issues/1.json');
const issue = response.data.issue;
console.log(`#${issue.id}: ${issue.subject}`);
```

**Python**
```python
response = requests.get(
    f"{base_url}/issues/1.json",
    headers={'X-Redmine-API-Key': api_key}
)
issue = response.json()['issue']
print(f"#{issue['id']}: {issue['subject']}")
```

#### With Journals (Comments)

```bash
curl -H "X-Redmine-API-Key: YOUR_API_KEY" \
  "https://redmine.example.com/issues/1.json?include=journals"
```

**Response with journals:**
```json
{
  "issue": {
    "id": 1,
    "subject": "Test Issue",
    "journals": [
      {
        "id": 1,
        "user": {
          "id": 3,
          "name": "Admin User"
        },
        "notes": "This is a comment",
        "created_on": "2026-02-17T10:30:00Z",
        "private_notes": false,
        "details": []
      },
      {
        "id": 2,
        "user": {
          "id": 3,
          "name": "Admin User"
        },
        "notes": "",
        "created_on": "2026-02-17T11:00:00Z",
        "private_notes": false,
        "details": [
          {
            "property": "attr",
            "name": "status_id",
            "old_value": "1",
            "new_value": "2"
          }
        ]
      }
    ]
  }
}
```

#### With Multiple Includes

```bash
curl -H "X-Redmine-API-Key: YOUR_API_KEY" \
  "https://redmine.example.com/issues/1.json?include=journals,attachments,watchers,relations"
```

#### Get Allowed Status Transitions

```bash
curl -H "X-Redmine-API-Key: YOUR_API_KEY" \
  "https://redmine.example.com/issues/1.json?include=allowed_statuses"
```

**Response:**
```json
{
  "issue": {
    "id": 1,
    "status": {"id": 1, "name": "New"},
    "allowed_statuses": [
      {"id": 2, "name": "In Progress"},
      {"id": 3, "name": "Resolved"},
      {"id": 5, "name": "Closed"}
    ]
  }
}
```

---

## Create Issue

Creates a new issue.

### Request

`POST /issues.json`

### Request Body

```json
{
  "issue": {
    "project_id": 1,
    "tracker_id": 1,
    "status_id": 1,
    "priority_id": 2,
    "subject": "Issue title",
    "description": "Detailed description",
    "assigned_to_id": 5,
    "category_id": 1,
    "fixed_version_id": 1,
    "parent_issue_id": 10,
    "start_date": "2026-02-17",
    "due_date": "2026-03-01",
    "estimated_hours": 8.0,
    "done_ratio": 0,
    "is_private": false,
    "custom_field_values": {
      "1": "value1",
      "2": ["multi", "values"]
    },
    "watcher_user_ids": [1, 2, 3],
    "label_ids": [1, 2]
  }
}
```

### Required Fields

| Field | Type | Description |
|-------|------|-------------|
| project_id | int/string | Project ID or identifier |
| subject | string | Issue title (max 255 chars) |

### Optional Fields

| Field | Type | Description |
|-------|------|-------------|
| tracker_id | integer | Tracker ID (defaults to project default) |
| status_id | integer | Status ID (defaults to initial status) |
| priority_id | integer | Priority ID |
| description | string | Full description |
| assigned_to_id | integer | Assignee user ID |
| category_id | integer | Category ID |
| fixed_version_id | integer | Target version ID |
| parent_issue_id | integer | Parent issue ID (creates subtask) |
| start_date | date | YYYY-MM-DD |
| due_date | date | YYYY-MM-DD |
| estimated_hours | float | Estimated work hours |
| done_ratio | integer | Completion percentage (0-100) |
| is_private | boolean | Private issue flag |
| custom_field_values | object | Custom field values by ID |
| watcher_user_ids | array | User IDs to add as watchers |
| uploads | array | File attachments (see Attachments API) |
| label_ids | array | Label IDs (fork feature) |

### Examples

#### Minimal Issue

**curl**
```bash
curl -X POST \
  -H "X-Redmine-API-Key: YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "issue": {
      "project_id": "myproject",
      "subject": "New bug report"
    }
  }' \
  "https://redmine.example.com/issues.json"
```

**Node.js**
```javascript
const response = await client.post('/issues.json', {
  issue: {
    project_id: 'myproject',
    subject: 'New bug report'
  }
});

const issue = response.data.issue;
console.log(`Created issue #${issue.id}`);
```

**Python**
```python
response = requests.post(
    f"{base_url}/issues.json",
    headers={
        'X-Redmine-API-Key': api_key,
        'Content-Type': 'application/json'
    },
    json={
        'issue': {
            'project_id': 'myproject',
            'subject': 'New bug report'
        }
    }
)

issue = response.json()['issue']
print(f"Created issue #{issue['id']}")
```

#### Full Issue with All Fields

```bash
curl -X POST \
  -H "X-Redmine-API-Key: YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "issue": {
      "project_id": 1,
      "tracker_id": 1,
      "status_id": 1,
      "priority_id": 4,
      "subject": "Complete bug report",
      "description": "## Steps to Reproduce\n1. Step one\n2. Step two\n\n## Expected Result\nShould work\n\n## Actual Result\nDoes not work",
      "assigned_to_id": 5,
      "category_id": 2,
      "fixed_version_id": 3,
      "start_date": "2026-02-17",
      "due_date": "2026-02-24",
      "estimated_hours": 4.5,
      "done_ratio": 0,
      "is_private": false,
      "watcher_user_ids": [1, 3]
    }
  }' \
  "https://redmine.example.com/issues.json"
```

#### Create Subtask

```bash
curl -X POST \
  -H "X-Redmine-API-Key: YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "issue": {
      "project_id": 1,
      "subject": "Subtask of issue #10",
      "parent_issue_id": 10
    }
  }' \
  "https://redmine.example.com/issues.json"
```

#### With Custom Fields

```bash
curl -X POST \
  -H "X-Redmine-API-Key: YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "issue": {
      "project_id": 1,
      "subject": "Issue with custom fields",
      "custom_field_values": {
        "1": "Single value",
        "2": ["Multiple", "Values"],
        "3": "2026-02-17"
      }
    }
  }' \
  "https://redmine.example.com/issues.json"
```

### Response

**201 Created**

```json
{
  "issue": {
    "id": 42,
    "project": {
      "id": 1,
      "name": "My Project"
    },
    "tracker": {
      "id": 1,
      "name": "Bug"
    },
    "status": {
      "id": 1,
      "name": "New",
      "is_closed": false
    },
    "priority": {
      "id": 4,
      "name": "High"
    },
    "author": {
      "id": 3,
      "name": "Admin User"
    },
    "subject": "Complete bug report",
    "description": "## Steps to Reproduce\n...",
    "start_date": "2026-02-17",
    "due_date": "2026-02-24",
    "done_ratio": 0,
    "is_private": false,
    "estimated_hours": 4.5,
    "created_on": "2026-02-17T10:30:00Z",
    "updated_on": "2026-02-17T10:30:00Z"
  }
}
```

### Error Response

**422 Unprocessable Entity**

```json
{
  "errors": [
    "Subject cannot be blank",
    "Tracker is invalid"
  ]
}
```

---

## Update Issue

Updates an existing issue. Only include fields you want to change.

### Request

`PUT /issues/:id.json`

### Request Body

```json
{
  "issue": {
    "status_id": 2,
    "assigned_to_id": 5,
    "done_ratio": 50
  },
  "notes": "Comment added with update",
  "private_notes": false
}
```

### Fields

| Field | Type | Description |
|-------|------|-------------|
| issue | object | Fields to update |
| notes | string | Add a comment with the update |
| private_notes | boolean | Make the comment private (default: false) |

### Examples

#### Update Single Field

**curl**
```bash
curl -X PUT \
  -H "X-Redmine-API-Key: YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"issue": {"done_ratio": 50}}' \
  "https://redmine.example.com/issues/1.json"
```

**Node.js**
```javascript
await client.put('/issues/1.json', {
  issue: { done_ratio: 50 }
});
console.log('Issue updated');
```

**Python**
```python
response = requests.put(
    f"{base_url}/issues/1.json",
    headers={
        'X-Redmine-API-Key': api_key,
        'Content-Type': 'application/json'
    },
    json={'issue': {'done_ratio': 50}}
)
if response.status_code == 204:
    print('Issue updated')
```

#### Change Status

```bash
curl -X PUT \
  -H "X-Redmine-API-Key: YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"issue": {"status_id": 2}}' \
  "https://redmine.example.com/issues/1.json"
```

#### Reassign Issue

```bash
curl -X PUT \
  -H "X-Redmine-API-Key: YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"issue": {"assigned_to_id": 5}}' \
  "https://redmine.example.com/issues/1.json"
```

#### Add Comment with Update

```bash
curl -X PUT \
  -H "X-Redmine-API-Key: YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "issue": {"status_id": 3},
    "notes": "Fixed in commit abc123"
  }' \
  "https://redmine.example.com/issues/1.json"
```

#### Add Private Comment

```bash
curl -X PUT \
  -H "X-Redmine-API-Key: YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "notes": "Internal note - not visible to reporters",
    "private_notes": true
  }' \
  "https://redmine.example.com/issues/1.json"
```

#### Update Multiple Fields

```bash
curl -X PUT \
  -H "X-Redmine-API-Key: YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "issue": {
      "status_id": 5,
      "done_ratio": 100,
      "assigned_to_id": ""
    },
    "notes": "Completed and closing"
  }' \
  "https://redmine.example.com/issues/1.json"
```

### Response

**204 No Content** - Success (no body)

---

## Delete Issue

Deletes an issue permanently.

### Request

`DELETE /issues/:id.json`

### Query Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| todo | string | How to handle time entries: `destroy`, `nullify`, `reassign` |
| reassign_to_id | integer | Target issue ID (required when todo=reassign) |

### Examples

#### Simple Delete

**curl**
```bash
curl -X DELETE \
  -H "X-Redmine-API-Key: YOUR_API_KEY" \
  "https://redmine.example.com/issues/1.json"
```

**Node.js**
```javascript
await client.delete('/issues/1.json');
console.log('Issue deleted');
```

**Python**
```python
response = requests.delete(
    f"{base_url}/issues/1.json",
    headers={'X-Redmine-API-Key': api_key}
)
if response.status_code == 204:
    print('Issue deleted')
```

#### Delete and Destroy Time Entries

```bash
curl -X DELETE \
  -H "X-Redmine-API-Key: YOUR_API_KEY" \
  "https://redmine.example.com/issues/1.json?todo=destroy"
```

#### Delete and Reassign Time Entries

```bash
curl -X DELETE \
  -H "X-Redmine-API-Key: YOUR_API_KEY" \
  "https://redmine.example.com/issues/1.json?todo=reassign&reassign_to_id=10"
```

#### Delete and Nullify Time Entries

```bash
# Time entries remain but are no longer linked to any issue
curl -X DELETE \
  -H "X-Redmine-API-Key: YOUR_API_KEY" \
  "https://redmine.example.com/issues/1.json?todo=nullify"
```

### Response

**204 No Content** - Success (no body)

---

## Watchers

### Add Watcher

`POST /issues/:id/watchers.json`

**curl**
```bash
curl -X POST \
  -H "X-Redmine-API-Key: YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"user_id": 5}' \
  "https://redmine.example.com/issues/1/watchers.json"
```

**Node.js**
```javascript
await client.post('/issues/1/watchers.json', { user_id: 5 });
```

**Python**
```python
requests.post(
    f"{base_url}/issues/1/watchers.json",
    headers={'X-Redmine-API-Key': api_key, 'Content-Type': 'application/json'},
    json={'user_id': 5}
)
```

**Response:** 204 No Content

### Remove Watcher

`DELETE /issues/:id/watchers/:user_id.json`

**curl**
```bash
curl -X DELETE \
  -H "X-Redmine-API-Key: YOUR_API_KEY" \
  "https://redmine.example.com/issues/1/watchers/5.json"
```

**Response:** 204 No Content

---

## Filtering Reference

### Available Filters

| Filter | Operators | Example |
|--------|-----------|---------|
| status_id | =, !, o, c, * | `status_id=open` |
| tracker_id | =, ! | `tracker_id=1` |
| priority_id | =, ! | `priority_id=4` |
| author_id | =, ! | `author_id=1` |
| assigned_to_id | =, !, *, !* | `assigned_to_id=me` |
| project_id | =, ! | `project_id=myproject` |
| category_id | =, !, *, !* | `category_id=1` |
| fixed_version_id | =, !, *, !* | `fixed_version_id=1` |
| subject | ~, !~ | `subject=~bug` |
| description | ~, !~ | `description=~error` |
| created_on | >=, <=, ><, t, ld, w, lw, l2w, m, lm, y | `created_on=>=2026-01-01` |
| updated_on | (same as created_on) | `updated_on=t` |
| due_date | (same as created_on) | `due_date=w` |
| cf_X | (depends on field type) | `cf_1=value` |

### Operators

| Operator | Meaning | Example |
|----------|---------|---------|
| `=` | Equals | `status_id=1` |
| `!` | Not equals | `status_id=!1` |
| `o` | Open statuses | `status_id=o` |
| `c` | Closed statuses | `status_id=c` |
| `*` | Any value | `assigned_to_id=*` |
| `!*` | No value | `assigned_to_id=!*` |
| `~` | Contains | `subject=~bug` |
| `!~` | Doesn't contain | `subject=!~test` |
| `>=` | Greater or equal | `created_on=>=2026-01-01` |
| `<=` | Less or equal | `due_date=<=2026-03-01` |
| `><` | Between | `created_on=><2026-01-01|2026-02-01` |

### Date Shortcuts

| Shortcut | Meaning |
|----------|---------|
| `t` | Today |
| `ld` | Yesterday (last day) |
| `w` | This week |
| `lw` | Last week |
| `l2w` | Last 2 weeks |
| `m` | This month |
| `lm` | Last month |
| `y` | This year |

### Filter Examples

```bash
# Issues updated today
curl "...?updated_on=t"

# Issues created in the last 2 weeks
curl "...?created_on=l2w"

# Issues due this week
curl "...?due_date=w"

# Issues with no assignee
curl "...?assigned_to_id=!*"

# Issues containing "bug" in subject
curl "...?subject=~bug"

# Issues created between dates
curl "...?created_on=><2026-01-01|2026-01-31"

# Multiple filters combined
curl "...?project_id=1&status_id=open&priority_id=4&assigned_to_id=me"
```

---

## Sorting

### Format

`sort=field:direction` or `sort=field1:direction,field2:direction`

### Available Fields

- `id`, `project`, `tracker`, `status`, `priority`
- `subject`, `author`, `assigned_to`, `category`
- `created_on`, `updated_on`, `start_date`, `due_date`
- `done_ratio`, `estimated_hours`

### Examples

```bash
# Sort by updated date, newest first
curl "...?sort=updated_on:desc"

# Sort by priority (high first), then due date
curl "...?sort=priority:desc,due_date:asc"

# Sort by assignee, then status
curl "...?sort=assigned_to:asc,status:asc"
```

---

## Common Use Cases

### CI/CD: Create Bug on Test Failure

Automatically create a bug when CI tests fail:

```javascript
const axios = require('axios');

async function createBugFromTestFailure(testName, errorMessage, buildUrl) {
  const client = axios.create({
    baseURL: process.env.REDMINE_URL,
    headers: {
      'X-Redmine-API-Key': process.env.REDMINE_API_KEY,
      'Content-Type': 'application/json'
    }
  });

  const response = await client.post('/issues.json', {
    issue: {
      project_id: 'myproject',
      tracker_id: 1, // Bug
      priority_id: 4, // High
      subject: `[CI] Test failure: ${testName}`,
      description: [
        '## Error',
        '```',
        errorMessage,
        '```',
        '',
        `## Build URL`,
        buildUrl
      ].join('\n')
    }
  });

  return response.data.issue;
}

// Usage in CI script
const issue = await createBugFromTestFailure(
  'test_user_login',
  'AssertionError: Expected 200, got 401',
  process.env.CI_BUILD_URL
);
console.log(`Created bug #${issue.id}`);
```

### Daily Status Report

Generate a report of today's activity:

```python
import requests
from datetime import date
import os

def get_daily_report(project_id):
    base_url = os.environ['REDMINE_URL']
    api_key = os.environ['REDMINE_API_KEY']
    today = date.today().isoformat()

    # Get issues updated today
    response = requests.get(
        f'{base_url}/issues.json',
        headers={'X-Redmine-API-Key': api_key},
        params={
            'project_id': project_id,
            'updated_on': f'>={today}',
            'status_id': '*',
            'sort': 'updated_on:desc',
            'limit': 100
        }
    )

    issues = response.json()['issues']

    # Build report
    report = [f"# Daily Report - {today}", "", f"**{len(issues)} issues updated**", ""]

    # Group by status
    by_status = {}
    for issue in issues:
        status = issue['status']['name']
        if status not in by_status:
            by_status[status] = []
        by_status[status].append(issue)

    for status, status_issues in by_status.items():
        report.append(f"## {status} ({len(status_issues)})")
        for issue in status_issues:
            assignee = issue.get('assigned_to', {}).get('name', 'Unassigned')
            report.append(f"- #{issue['id']} {issue['subject']} ({assignee})")
        report.append("")

    return "\n".join(report)

# Usage
print(get_daily_report('myproject'))
```

### Bulk Close Issues in Version

Close all issues when releasing a version:

```javascript
async function closeVersionIssues(versionId, closeStatusId = 5) {
  // Get all open issues for the version
  const listResponse = await client.get('/issues.json', {
    params: {
      fixed_version_id: versionId,
      status_id: 'open',
      limit: 100
    }
  });

  const issues = listResponse.data.issues;
  console.log(`Found ${issues.length} open issues in version`);

  // Close each issue
  const results = [];
  for (const issue of issues) {
    try {
      await client.put(`/issues/${issue.id}.json`, {
        issue: { status_id: closeStatusId },
        notes: 'Automatically closed on version release'
      });
      results.push({ id: issue.id, success: true });
      console.log(`Closed #${issue.id}`);
    } catch (error) {
      results.push({ id: issue.id, success: false, error: error.message });
      console.error(`Failed to close #${issue.id}: ${error.message}`);
    }
  }

  return results;
}

// Usage
await closeVersionIssues(3);
```

### Sync Issues from External System

Import issues from another tracker:

```python
def sync_external_issues(external_issues, project_id, tracker_id):
    """
    Sync issues from an external system to Redmine.
    external_issues: list of dicts with 'external_id', 'title', 'description', 'status'
    """
    base_url = os.environ['REDMINE_URL']
    api_key = os.environ['REDMINE_API_KEY']
    headers = {
        'X-Redmine-API-Key': api_key,
        'Content-Type': 'application/json'
    }

    # Assume custom field ID 1 stores external ID
    external_id_field = 1

    results = []
    for ext_issue in external_issues:
        # Check if issue already exists
        response = requests.get(
            f'{base_url}/issues.json',
            headers=headers,
            params={
                'project_id': project_id,
                f'cf_{external_id_field}': ext_issue['external_id']
            }
        )

        existing = response.json()['issues']

        if existing:
            # Update existing issue
            issue_id = existing[0]['id']
            requests.put(
                f'{base_url}/issues/{issue_id}.json',
                headers=headers,
                json={
                    'issue': {
                        'subject': ext_issue['title'],
                        'description': ext_issue['description']
                    }
                }
            )
            results.append({'action': 'updated', 'id': issue_id})
        else:
            # Create new issue
            response = requests.post(
                f'{base_url}/issues.json',
                headers=headers,
                json={
                    'issue': {
                        'project_id': project_id,
                        'tracker_id': tracker_id,
                        'subject': ext_issue['title'],
                        'description': ext_issue['description'],
                        'custom_field_values': {
                            str(external_id_field): ext_issue['external_id']
                        }
                    }
                }
            )
            issue = response.json()['issue']
            results.append({'action': 'created', 'id': issue['id']})

    return results
```

### Time Tracking Integration

Log time when closing an issue:

```python
def close_with_time(issue_id, hours, activity_id, comment):
    """Close an issue and log time spent."""
    response = requests.put(
        f'{base_url}/issues/{issue_id}.json',
        headers={
            'X-Redmine-API-Key': api_key,
            'Content-Type': 'application/json'
        },
        json={
            'issue': {
                'status_id': 5,  # Closed
                'done_ratio': 100
            },
            'notes': comment
        }
    )

    if response.status_code == 204:
        # Log time entry separately
        requests.post(
            f'{base_url}/time_entries.json',
            headers={
                'X-Redmine-API-Key': api_key,
                'Content-Type': 'application/json'
            },
            json={
                'time_entry': {
                    'issue_id': issue_id,
                    'hours': hours,
                    'activity_id': activity_id,
                    'comments': comment
                }
            }
        )
        return True

    return False

# Usage
close_with_time(42, 2.5, 9, 'Fixed login bug')
```

---

## Related Resources

- [Authentication](REST-API-Authentication) - API keys and auth methods
- [Pagination](REST-API-Pagination) - Navigating large result sets
- [Error Handling](REST-API-Errors) - HTTP status codes and errors
- [Time Entries API](REST-API-Time-Entries) - Logging time on issues
- [Attachments API](REST-API-Attachments) - File uploads
- [Journals API](REST-API-Journals) - Direct comment management
- [Labels API](REST-API-Labels) - Issue tagging (fork feature)

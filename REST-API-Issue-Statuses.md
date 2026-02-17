# Issue Statuses API

Issue statuses define workflow states (New, In Progress, Closed, etc.). This read-only API returns all configured statuses.

## Endpoints Overview

| Method | Path | Description |
|--------|------|-------------|
| GET | /issue_statuses.json | List all statuses |

---

## Issue Status Object

### Fields

| Field | Type | Description |
|-------|------|-------------|
| id | integer | Unique identifier |
| name | string | Status name |
| is_closed | boolean | Whether issues with this status are considered closed |
| description | string | Status description |

---

## List Issue Statuses

Returns all issue statuses configured in Redmine.

### Request

`GET /issue_statuses.json`

### Examples

**curl**
```bash
curl -H "X-Redmine-API-Key: YOUR_API_KEY" \
  "https://redmine.example.com/issue_statuses.json"
```

**Node.js**
```javascript
const response = await client.get('/issue_statuses.json');
const statuses = response.data.issue_statuses;

statuses.forEach(status => {
  const closed = status.is_closed ? '(closed)' : '(open)';
  console.log(`${status.id}: ${status.name} ${closed}`);
});
```

**Python**
```python
response = requests.get(
    f"{base_url}/issue_statuses.json",
    headers={'X-Redmine-API-Key': api_key}
)

for status in response.json()['issue_statuses']:
    state = 'closed' if status['is_closed'] else 'open'
    print(f"{status['id']}: {status['name']} ({state})")
```

### Response

```json
{
  "issue_statuses": [
    {
      "id": 1,
      "name": "New",
      "is_closed": false,
      "description": "Newly created issues"
    },
    {
      "id": 2,
      "name": "In Progress",
      "is_closed": false,
      "description": "Work has started"
    },
    {
      "id": 3,
      "name": "Resolved",
      "is_closed": false,
      "description": "Fix implemented, pending verification"
    },
    {
      "id": 4,
      "name": "Feedback",
      "is_closed": false,
      "description": null
    },
    {
      "id": 5,
      "name": "Closed",
      "is_closed": true,
      "description": "Issue completed and verified"
    },
    {
      "id": 6,
      "name": "Rejected",
      "is_closed": true,
      "description": "Issue will not be addressed"
    }
  ]
}
```

---

## Common Use Cases

### Separate Open and Closed Statuses

Group statuses by their closed flag:

```javascript
async function getStatusesByState() {
  const response = await client.get('/issue_statuses.json');
  const statuses = response.data.issue_statuses;

  return {
    open: statuses.filter(s => !s.is_closed),
    closed: statuses.filter(s => s.is_closed)
  };
}

// Usage
const { open, closed } = await getStatusesByState();
console.log('Open statuses:', open.map(s => s.name).join(', '));
console.log('Closed statuses:', closed.map(s => s.name).join(', '));
```

### Build Status Dropdown

Create a status selector for issue updates:

```python
def get_status_options():
    response = requests.get(
        f'{base_url}/issue_statuses.json',
        headers={'X-Redmine-API-Key': api_key}
    )

    options = []
    for status in response.json()['issue_statuses']:
        label = status['name']
        if status['is_closed']:
            label += ' (closed)'
        options.append({
            'value': status['id'],
            'label': label
        })

    return options
```

### Find Status by Name

Look up a status ID by name:

```javascript
async function findStatusByName(name) {
  const response = await client.get('/issue_statuses.json');

  for (const status of response.data.issue_statuses) {
    if (status.name.toLowerCase() === name.toLowerCase()) {
      return status;
    }
  }

  return null;
}

// Usage
const closedStatus = await findStatusByName('Closed');
if (closedStatus) {
  await client.put(`/issues/${issueId}.json`, {
    issue: { status_id: closedStatus.id }
  });
}
```

### Count Open vs Closed Issues

Use status IDs to filter issues:

```python
def count_issues_by_state(project_id):
    # Get statuses
    status_response = requests.get(
        f'{base_url}/issue_statuses.json',
        headers={'X-Redmine-API-Key': api_key}
    )
    statuses = status_response.json()['issue_statuses']

    closed_ids = [s['id'] for s in statuses if s['is_closed']]

    # Count open issues
    open_response = requests.get(
        f'{base_url}/issues.json',
        headers={'X-Redmine-API-Key': api_key},
        params={
            'project_id': project_id,
            'status_id': 'open',
            'limit': 1
        }
    )
    open_count = open_response.json()['total_count']

    # Count closed issues
    closed_response = requests.get(
        f'{base_url}/issues.json',
        headers={'X-Redmine-API-Key': api_key},
        params={
            'project_id': project_id,
            'status_id': 'closed',
            'limit': 1
        }
    )
    closed_count = closed_response.json()['total_count']

    return {'open': open_count, 'closed': closed_count}
```

---

## Notes

- Statuses are **read-only** via the API; configuration is done in Redmine admin
- The `is_closed` flag determines if an issue is considered resolved
- When filtering issues, use `status_id=open` or `status_id=closed` as shortcuts
- You can also filter by specific status IDs: `status_id=1` or `status_id=1|2|3`
- Workflow transitions between statuses are configured in Redmine admin

---

## Related Resources

- [Authentication](REST-API-Authentication) - API keys and auth methods
- [Issues API](REST-API-Issues) - Updating issue status
- [Trackers API](REST-API-Trackers) - Issue types

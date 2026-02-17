# Trackers API

Trackers define issue types (Bug, Feature, Support, etc.). This read-only API returns the list of available trackers.

## Endpoints Overview

| Method | Path | Description |
|--------|------|-------------|
| GET | /trackers.json | List all trackers |

---

## Tracker Object

### Fields

| Field | Type | Description |
|-------|------|-------------|
| id | integer | Unique identifier |
| name | string | Tracker name |
| default_status | object | `{id, name}` - Default status for new issues |
| description | string | Tracker description |
| enabled_standard_fields | array | List of enabled standard fields |

### Standard Fields

Trackers can enable/disable these standard issue fields:

| Field | Description |
|-------|-------------|
| assigned_to_id | Assignee |
| category_id | Issue category |
| fixed_version_id | Target version |
| parent_issue_id | Parent issue (subtasks) |
| start_date | Start date |
| due_date | Due date |
| estimated_hours | Estimated time |
| done_ratio | % Done |
| description | Description |
| priority_id | Priority |

---

## List Trackers

Returns all trackers configured in Redmine.

### Request

`GET /trackers.json`

### Examples

**curl**
```bash
curl -H "X-Redmine-API-Key: YOUR_API_KEY" \
  "https://redmine.example.com/trackers.json"
```

**Node.js**
```javascript
const response = await client.get('/trackers.json');
const trackers = response.data.trackers;

trackers.forEach(tracker => {
  console.log(`${tracker.id}: ${tracker.name}`);
});
```

**Python**
```python
response = requests.get(
    f"{base_url}/trackers.json",
    headers={'X-Redmine-API-Key': api_key}
)

for tracker in response.json()['trackers']:
    print(f"{tracker['id']}: {tracker['name']}")
```

### Response

```json
{
  "trackers": [
    {
      "id": 1,
      "name": "Bug",
      "default_status": {
        "id": 1,
        "name": "New"
      },
      "description": "Bug reports and defects",
      "enabled_standard_fields": [
        "assigned_to_id",
        "category_id",
        "fixed_version_id",
        "parent_issue_id",
        "start_date",
        "due_date",
        "estimated_hours",
        "done_ratio",
        "description",
        "priority_id"
      ]
    },
    {
      "id": 2,
      "name": "Feature",
      "default_status": {
        "id": 1,
        "name": "New"
      },
      "description": "New feature requests",
      "enabled_standard_fields": [
        "assigned_to_id",
        "category_id",
        "fixed_version_id",
        "start_date",
        "due_date",
        "estimated_hours",
        "done_ratio",
        "description",
        "priority_id"
      ]
    },
    {
      "id": 3,
      "name": "Support",
      "default_status": {
        "id": 1,
        "name": "New"
      },
      "description": null,
      "enabled_standard_fields": [
        "assigned_to_id",
        "description",
        "priority_id"
      ]
    }
  ]
}
```

---

## Common Use Cases

### Build Tracker Dropdown

Populate a tracker selector for issue creation:

```javascript
async function getTrackerOptions() {
  const response = await client.get('/trackers.json');
  return response.data.trackers.map(t => ({
    value: t.id,
    label: t.name,
    description: t.description
  }));
}

// Usage in a form
const options = await getTrackerOptions();
// [{ value: 1, label: 'Bug', description: '...' }, ...]
```

### Check Required Fields

Determine which fields are available for a tracker:

```python
def get_tracker_fields(tracker_id):
    response = requests.get(
        f'{base_url}/trackers.json',
        headers={'X-Redmine-API-Key': api_key}
    )

    for tracker in response.json()['trackers']:
        if tracker['id'] == tracker_id:
            return tracker.get('enabled_standard_fields', [])

    return []

# Usage
fields = get_tracker_fields(1)
if 'due_date' in fields:
    print("Due date is available for this tracker")
```

### Map Tracker Names to IDs

Create a lookup map:

```javascript
async function createTrackerMap() {
  const response = await client.get('/trackers.json');
  const map = {};

  for (const tracker of response.data.trackers) {
    map[tracker.name.toLowerCase()] = tracker.id;
  }

  return map;
}

// Usage
const trackers = await createTrackerMap();
const bugTrackerId = trackers['bug']; // 1
```

---

## Notes

- Trackers are **read-only** via the API; configuration is done in Redmine admin
- Use tracker IDs when creating/updating issues
- Different trackers may have different custom fields enabled
- The `enabled_standard_fields` array helps you build dynamic forms

---

## Related Resources

- [Authentication](REST-API-Authentication) - API keys and auth methods
- [Issues API](REST-API-Issues) - Creating issues with trackers
- [Custom Fields API](REST-API-Custom-Fields) - Tracker-specific custom fields

# Time Entries API

Time entries track time spent on issues and projects. This API allows you to log, view, update, and delete time entries.

## Endpoints Overview

| Method | Path | Description |
|--------|------|-------------|
| GET | /time_entries.json | List time entries |
| GET | /time_entries/:id.json | Get a specific time entry |
| POST | /time_entries.json | Create a time entry |
| PUT | /time_entries/:id.json | Update a time entry |
| DELETE | /time_entries/:id.json | Delete a time entry |

---

## Time Entry Object

### Fields

| Field | Type | Description | Writable |
|-------|------|-------------|----------|
| id | integer | Unique identifier | No |
| project | object | `{id, name}` | Yes (project_id) |
| issue | object | `{id}` | Yes (issue_id) |
| user | object | `{id, name}` | Yes (user_id) |
| activity | object | `{id, name}` | Yes (activity_id) |
| hours | float | Hours logged | Yes |
| comments | string | Comments (max 1024 chars) | Yes |
| spent_on | date | Date of work (YYYY-MM-DD) | Yes |
| created_on | datetime | Creation timestamp | No |
| updated_on | datetime | Last update timestamp | No |
| custom_fields | array | Custom field values | Yes |

---

## List Time Entries

Returns a paginated list of time entries.

### Request

`GET /time_entries.json`

### Query Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| offset | integer | Pagination offset |
| limit | integer | Results per page (max: 100) |
| project_id | integer | Filter by project |
| user_id | integer | Filter by user |
| activity_id | integer | Filter by activity |
| issue_id | integer | Filter by issue |
| spent_on | date | Filter by exact date |
| from | date | Filter from date (inclusive) |
| to | date | Filter to date (inclusive) |

### Examples

#### Basic List

**curl**
```bash
curl -H "X-Redmine-API-Key: YOUR_API_KEY" \
  "https://redmine.example.com/time_entries.json"
```

**Node.js**
```javascript
const response = await client.get('/time_entries.json');
console.log(response.data.time_entries);
```

**Python**
```python
response = requests.get(
    f"{base_url}/time_entries.json",
    headers={'X-Redmine-API-Key': api_key}
)
print(response.json()['time_entries'])
```

#### Filter by Project

```bash
curl -H "X-Redmine-API-Key: YOUR_API_KEY" \
  "https://redmine.example.com/time_entries.json?project_id=1"
```

#### Filter by Date Range

```bash
curl -H "X-Redmine-API-Key: YOUR_API_KEY" \
  "https://redmine.example.com/time_entries.json?from=2026-02-01&to=2026-02-28"
```

#### Filter by User

```bash
curl -H "X-Redmine-API-Key: YOUR_API_KEY" \
  "https://redmine.example.com/time_entries.json?user_id=3"
```

### Response

```json
{
  "time_entries": [
    {
      "id": 1,
      "project": {
        "id": 1,
        "name": "My Project"
      },
      "issue": {
        "id": 5
      },
      "user": {
        "id": 3,
        "name": "John Smith"
      },
      "activity": {
        "id": 9,
        "name": "Development"
      },
      "hours": 2.5,
      "comments": "Fixed login bug",
      "spent_on": "2026-02-17",
      "created_on": "2026-02-17T10:00:00Z",
      "updated_on": "2026-02-17T10:00:00Z"
    }
  ],
  "total_count": 1,
  "offset": 0,
  "limit": 25
}
```

---

## Get Time Entry

Returns a single time entry by ID.

### Request

`GET /time_entries/:id.json`

### Examples

**curl**
```bash
curl -H "X-Redmine-API-Key: YOUR_API_KEY" \
  "https://redmine.example.com/time_entries/1.json"
```

**Node.js**
```javascript
const response = await client.get('/time_entries/1.json');
const entry = response.data.time_entry;
console.log(`${entry.hours}h on ${entry.spent_on}`);
```

**Python**
```python
response = requests.get(
    f"{base_url}/time_entries/1.json",
    headers={'X-Redmine-API-Key': api_key}
)
entry = response.json()['time_entry']
print(f"{entry['hours']}h on {entry['spent_on']}")
```

### Response

```json
{
  "time_entry": {
    "id": 1,
    "project": {
      "id": 1,
      "name": "My Project"
    },
    "issue": {
      "id": 5
    },
    "user": {
      "id": 3,
      "name": "John Smith"
    },
    "activity": {
      "id": 9,
      "name": "Development"
    },
    "hours": 2.5,
    "comments": "Fixed login bug",
    "spent_on": "2026-02-17",
    "created_on": "2026-02-17T10:00:00Z",
    "updated_on": "2026-02-17T10:00:00Z"
  }
}
```

---

## Create Time Entry

Creates a new time entry.

### Request

`POST /time_entries.json`

### Request Body

```json
{
  "time_entry": {
    "project_id": 1,
    "issue_id": 5,
    "spent_on": "2026-02-17",
    "hours": 2.5,
    "activity_id": 9,
    "comments": "Worked on feature implementation"
  }
}
```

### Required Fields

| Field | Type | Description |
|-------|------|-------------|
| project_id | integer | Project ID (required if no issue_id) |
| hours | float | Hours spent |
| spent_on | date | Date of work (YYYY-MM-DD) |
| activity_id | integer | Activity ID |

### Optional Fields

| Field | Type | Description |
|-------|------|-------------|
| issue_id | integer | Issue ID (sets project automatically) |
| user_id | integer | User ID (requires permission) |
| comments | string | Comments (max 1024 chars) |
| custom_field_values | object | Custom field values |

### Examples

#### Log Time on Issue

**curl**
```bash
curl -X POST \
  -H "X-Redmine-API-Key: YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "time_entry": {
      "issue_id": 5,
      "spent_on": "2026-02-17",
      "hours": 2.5,
      "activity_id": 9,
      "comments": "Bug fix"
    }
  }' \
  "https://redmine.example.com/time_entries.json"
```

**Node.js**
```javascript
const response = await client.post('/time_entries.json', {
  time_entry: {
    issue_id: 5,
    spent_on: '2026-02-17',
    hours: 2.5,
    activity_id: 9,
    comments: 'Bug fix'
  }
});

const entry = response.data.time_entry;
console.log(`Created time entry #${entry.id}`);
```

**Python**
```python
response = requests.post(
    f"{base_url}/time_entries.json",
    headers={
        'X-Redmine-API-Key': api_key,
        'Content-Type': 'application/json'
    },
    json={
        'time_entry': {
            'issue_id': 5,
            'spent_on': '2026-02-17',
            'hours': 2.5,
            'activity_id': 9,
            'comments': 'Bug fix'
        }
    }
)

entry = response.json()['time_entry']
print(f"Created time entry #{entry['id']}")
```

#### Log Time on Project (No Issue)

```bash
curl -X POST \
  -H "X-Redmine-API-Key: YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "time_entry": {
      "project_id": 1,
      "spent_on": "2026-02-17",
      "hours": 1.0,
      "activity_id": 10,
      "comments": "Meeting"
    }
  }' \
  "https://redmine.example.com/time_entries.json"
```

### Response

**201 Created**

```json
{
  "time_entry": {
    "id": 10,
    "project": {
      "id": 1,
      "name": "My Project"
    },
    "issue": {
      "id": 5
    },
    "user": {
      "id": 3,
      "name": "John Smith"
    },
    "activity": {
      "id": 9,
      "name": "Development"
    },
    "hours": 2.5,
    "comments": "Bug fix",
    "spent_on": "2026-02-17",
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
    "Hours cannot be blank",
    "Activity cannot be blank"
  ]
}
```

---

## Update Time Entry

Updates an existing time entry.

### Request

`PUT /time_entries/:id.json`

### Request Body

Only include fields you want to change:

```json
{
  "time_entry": {
    "hours": 3.0,
    "comments": "Updated comments"
  }
}
```

### Examples

**curl**
```bash
curl -X PUT \
  -H "X-Redmine-API-Key: YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "time_entry": {
      "hours": 3.0,
      "comments": "Updated entry"
    }
  }' \
  "https://redmine.example.com/time_entries/1.json"
```

**Node.js**
```javascript
await client.put('/time_entries/1.json', {
  time_entry: {
    hours: 3.0,
    comments: 'Updated entry'
  }
});
console.log('Time entry updated');
```

**Python**
```python
response = requests.put(
    f"{base_url}/time_entries/1.json",
    headers={
        'X-Redmine-API-Key': api_key,
        'Content-Type': 'application/json'
    },
    json={
        'time_entry': {
            'hours': 3.0,
            'comments': 'Updated entry'
        }
    }
)
if response.status_code == 200:
    print('Time entry updated')
```

### Response

**200 OK** (empty body)

---

## Delete Time Entry

Deletes a time entry.

### Request

`DELETE /time_entries/:id.json`

### Examples

**curl**
```bash
curl -X DELETE \
  -H "X-Redmine-API-Key: YOUR_API_KEY" \
  "https://redmine.example.com/time_entries/1.json"
```

**Node.js**
```javascript
await client.delete('/time_entries/1.json');
console.log('Time entry deleted');
```

**Python**
```python
response = requests.delete(
    f"{base_url}/time_entries/1.json",
    headers={'X-Redmine-API-Key': api_key}
)
if response.status_code == 200:
    print('Time entry deleted')
```

### Response

**200 OK** (empty body)

---

## Common Use Cases

### Daily Time Report

Get all time entries for a specific date:

```javascript
async function getDailyTimeReport(date) {
  const response = await client.get('/time_entries.json', {
    params: {
      spent_on: date,
      limit: 100
    }
  });

  const entries = response.data.time_entries;
  const totalHours = entries.reduce((sum, e) => sum + e.hours, 0);

  console.log(`Total hours on ${date}: ${totalHours}`);

  // Group by user
  const byUser = {};
  entries.forEach(e => {
    const userName = e.user.name;
    byUser[userName] = (byUser[userName] || 0) + e.hours;
  });

  return { totalHours, byUser, entries };
}
```

### Weekly Timesheet

Get time entries for a week:

```python
from datetime import date, timedelta

def get_weekly_timesheet(user_id, week_start):
    week_end = week_start + timedelta(days=6)

    response = requests.get(
        f'{base_url}/time_entries.json',
        headers={'X-Redmine-API-Key': api_key},
        params={
            'user_id': user_id,
            'from': week_start.isoformat(),
            'to': week_end.isoformat(),
            'limit': 100
        }
    )

    entries = response.json()['time_entries']

    # Group by day
    by_day = {(week_start + timedelta(days=i)).isoformat(): 0 for i in range(7)}
    for entry in entries:
        by_day[entry['spent_on']] = by_day.get(entry['spent_on'], 0) + entry['hours']

    total = sum(by_day.values())

    return {'total': total, 'by_day': by_day, 'entries': entries}

# Usage
timesheet = get_weekly_timesheet(3, date(2026, 2, 17))
```

### Bulk Time Entry Creation

Log time for multiple issues:

```javascript
async function logTimeMultiple(entries) {
  const results = [];

  for (const entry of entries) {
    try {
      const response = await client.post('/time_entries.json', {
        time_entry: entry
      });
      results.push({
        success: true,
        id: response.data.time_entry.id,
        issue_id: entry.issue_id
      });
    } catch (error) {
      results.push({
        success: false,
        issue_id: entry.issue_id,
        errors: error.response?.data?.errors || [error.message]
      });
    }
  }

  return results;
}

// Usage
const entries = [
  { issue_id: 1, hours: 1.5, spent_on: '2026-02-17', activity_id: 9, comments: 'Code review' },
  { issue_id: 2, hours: 2.0, spent_on: '2026-02-17', activity_id: 9, comments: 'Bug fix' },
  { issue_id: 3, hours: 0.5, spent_on: '2026-02-17', activity_id: 10, comments: 'Meeting' }
];

const results = await logTimeMultiple(entries);
```

### Project Time Summary

Get total time spent on a project:

```python
def get_project_time_summary(project_id, from_date=None, to_date=None):
    params = {'project_id': project_id, 'limit': 100}
    if from_date:
        params['from'] = from_date
    if to_date:
        params['to'] = to_date

    all_entries = []
    offset = 0

    while True:
        params['offset'] = offset
        response = requests.get(
            f'{base_url}/time_entries.json',
            headers={'X-Redmine-API-Key': api_key},
            params=params
        )
        data = response.json()
        all_entries.extend(data['time_entries'])

        if len(all_entries) >= data['total_count']:
            break
        offset += 100

    # Summarize
    total_hours = sum(e['hours'] for e in all_entries)
    by_activity = {}
    by_user = {}

    for e in all_entries:
        activity = e['activity']['name']
        user = e['user']['name']
        by_activity[activity] = by_activity.get(activity, 0) + e['hours']
        by_user[user] = by_user.get(user, 0) + e['hours']

    return {
        'total_hours': total_hours,
        'by_activity': by_activity,
        'by_user': by_user,
        'entry_count': len(all_entries)
    }
```

---

## Permissions

| Permission | Description |
|------------|-------------|
| :view_time_entries | View time entries |
| :log_time | Create time entries |
| :edit_own_time_entries | Edit own time entries |
| :edit_time_entries | Edit any time entry |
| :log_time_for_other_users | Log time for other users |

---

## Related Resources

- [Authentication](REST-API-Authentication) - API keys and auth methods
- [Pagination](REST-API-Pagination) - Navigating large result sets
- [Error Handling](REST-API-Errors) - HTTP status codes and errors
- [Issues API](REST-API-Issues) - Managing issues
- [Projects API](REST-API-Projects) - Managing projects
- [Enumerations API](REST-API-Enumerations) - Time entry activities

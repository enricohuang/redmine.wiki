# Enumerations API

Enumerations are configurable value lists used throughout Redmine. This read-only API returns issue priorities, time entry activities, and document categories.

## Endpoints Overview

| Method | Path | Description |
|--------|------|-------------|
| GET | /enumerations/issue_priorities.json | List issue priorities |
| GET | /enumerations/time_entry_activities.json | List time entry activities |
| GET | /enumerations/document_categories.json | List document categories |

---

## Enumeration Object

### Fields

| Field | Type | Description |
|-------|------|-------------|
| id | integer | Unique identifier |
| name | string | Display name |
| is_default | boolean | Default selection |
| active | boolean | Whether it's available for use |
| custom_fields | array | Custom field values (activities only) |

---

## Issue Priorities

Returns the list of issue priority levels.

### Request

`GET /enumerations/issue_priorities.json`

### Examples

**curl**
```bash
curl -H "X-Redmine-API-Key: YOUR_API_KEY" \
  "https://redmine.example.com/enumerations/issue_priorities.json"
```

**Node.js**
```javascript
const response = await client.get('/enumerations/issue_priorities.json');
const priorities = response.data.issue_priorities;

priorities.forEach(p => {
  const defaultMark = p.is_default ? ' (default)' : '';
  console.log(`${p.id}: ${p.name}${defaultMark}`);
});
```

**Python**
```python
response = requests.get(
    f"{base_url}/enumerations/issue_priorities.json",
    headers={'X-Redmine-API-Key': api_key}
)

for priority in response.json()['issue_priorities']:
    default = ' (default)' if priority['is_default'] else ''
    print(f"{priority['id']}: {priority['name']}{default}")
```

### Response

```json
{
  "issue_priorities": [
    {
      "id": 1,
      "name": "Low",
      "is_default": false,
      "active": true
    },
    {
      "id": 2,
      "name": "Normal",
      "is_default": true,
      "active": true
    },
    {
      "id": 3,
      "name": "High",
      "is_default": false,
      "active": true
    },
    {
      "id": 4,
      "name": "Urgent",
      "is_default": false,
      "active": true
    },
    {
      "id": 5,
      "name": "Immediate",
      "is_default": false,
      "active": true
    }
  ]
}
```

---

## Time Entry Activities

Returns the list of time tracking activities.

### Request

`GET /enumerations/time_entry_activities.json`

### Examples

**curl**
```bash
curl -H "X-Redmine-API-Key: YOUR_API_KEY" \
  "https://redmine.example.com/enumerations/time_entry_activities.json"
```

**Node.js**
```javascript
const response = await client.get('/enumerations/time_entry_activities.json');
const activities = response.data.time_entry_activities;

// Filter active only
const active = activities.filter(a => a.active);
console.log('Active activities:', active.map(a => a.name).join(', '));
```

**Python**
```python
response = requests.get(
    f"{base_url}/enumerations/time_entry_activities.json",
    headers={'X-Redmine-API-Key': api_key}
)

for activity in response.json()['time_entry_activities']:
    if activity['active']:
        default = ' (default)' if activity['is_default'] else ''
        print(f"{activity['id']}: {activity['name']}{default}")
```

### Response

```json
{
  "time_entry_activities": [
    {
      "id": 1,
      "name": "Design",
      "is_default": false,
      "active": true,
      "custom_fields": [
        {
          "id": 7,
          "name": "Billable",
          "value": null
        }
      ]
    },
    {
      "id": 2,
      "name": "Development",
      "is_default": true,
      "active": true,
      "custom_fields": [
        {
          "id": 7,
          "name": "Billable",
          "value": "1"
        }
      ]
    },
    {
      "id": 3,
      "name": "QA",
      "is_default": false,
      "active": true,
      "custom_fields": [
        {
          "id": 7,
          "name": "Billable",
          "value": "1"
        }
      ]
    }
  ]
}
```

---

## Document Categories

Returns the list of document categories.

### Request

`GET /enumerations/document_categories.json`

### Examples

**curl**
```bash
curl -H "X-Redmine-API-Key: YOUR_API_KEY" \
  "https://redmine.example.com/enumerations/document_categories.json"
```

**Node.js**
```javascript
const response = await client.get('/enumerations/document_categories.json');
const categories = response.data.document_categories;

categories.forEach(cat => {
  console.log(`${cat.id}: ${cat.name}`);
});
```

**Python**
```python
response = requests.get(
    f"{base_url}/enumerations/document_categories.json",
    headers={'X-Redmine-API-Key': api_key}
)

for category in response.json()['document_categories']:
    print(f"{category['id']}: {category['name']}")
```

### Response

```json
{
  "document_categories": [
    {
      "id": 1,
      "name": "Uncategorized",
      "is_default": false,
      "active": true
    },
    {
      "id": 2,
      "name": "User documentation",
      "is_default": false,
      "active": true
    },
    {
      "id": 3,
      "name": "Technical documentation",
      "is_default": false,
      "active": true
    }
  ]
}
```

---

## Common Use Cases

### Build Priority Dropdown

Create a priority selector for issue forms:

```javascript
async function getPriorityOptions() {
  const response = await client.get('/enumerations/issue_priorities.json');

  return response.data.issue_priorities
    .filter(p => p.active)
    .map(p => ({
      value: p.id,
      label: p.name,
      isDefault: p.is_default
    }));
}

// Find default priority
const options = await getPriorityOptions();
const defaultPriority = options.find(o => o.isDefault);
```

### Get Active Activities Only

Filter to active time entry activities:

```python
def get_active_activities():
    response = requests.get(
        f'{base_url}/enumerations/time_entry_activities.json',
        headers={'X-Redmine-API-Key': api_key}
    )

    return [
        a for a in response.json()['time_entry_activities']
        if a['active']
    ]

# Usage
activities = get_active_activities()
print(f"Found {len(activities)} active activities")
```

### Check Billable Activities

Filter activities by custom field value:

```javascript
async function getBillableActivities() {
  const response = await client.get('/enumerations/time_entry_activities.json');

  return response.data.time_entry_activities.filter(activity => {
    if (!activity.active) return false;

    const billableField = activity.custom_fields?.find(
      cf => cf.name === 'Billable'
    );

    return billableField?.value === '1' || billableField?.value === 't';
  });
}

// Usage
const billable = await getBillableActivities();
console.log('Billable activities:', billable.map(a => a.name));
```

### Cache Enumerations

Load all enumerations at startup:

```python
class EnumerationsCache:
    def __init__(self, base_url, api_key):
        self.base_url = base_url
        self.headers = {'X-Redmine-API-Key': api_key}
        self.priorities = []
        self.activities = []
        self.categories = []

    def refresh(self):
        # Load all enumerations
        self.priorities = requests.get(
            f'{self.base_url}/enumerations/issue_priorities.json',
            headers=self.headers
        ).json()['issue_priorities']

        self.activities = requests.get(
            f'{self.base_url}/enumerations/time_entry_activities.json',
            headers=self.headers
        ).json()['time_entry_activities']

        self.categories = requests.get(
            f'{self.base_url}/enumerations/document_categories.json',
            headers=self.headers
        ).json()['document_categories']

    def get_priority_id(self, name):
        for p in self.priorities:
            if p['name'].lower() == name.lower():
                return p['id']
        return None

    def get_default_priority(self):
        for p in self.priorities:
            if p['is_default']:
                return p
        return self.priorities[0] if self.priorities else None

# Usage
cache = EnumerationsCache(base_url, api_key)
cache.refresh()
high_priority_id = cache.get_priority_id('High')
```

---

## Notes

- Enumerations are **read-only** via the API; configuration is done in Redmine admin
- Inactive enumerations (`active: false`) should typically be hidden from users
- The `is_default` flag indicates which value is pre-selected in forms
- Time entry activities may have project-specific overrides
- Custom fields on activities are included in the response

---

## Related Resources

- [Authentication](REST-API-Authentication) - API keys and auth methods
- [Issues API](REST-API-Issues) - Using priorities when creating issues
- [Time Entries API](REST-API-Time-Entries) - Using activities for time logging

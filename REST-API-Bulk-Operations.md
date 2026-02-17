# Bulk Operations API

The Bulk Operations API allows you to update or delete multiple issues in a single request. This is useful for batch migrations, administrative tasks, and workflow automation.

## Bulk Update Issues

Updates multiple issues at once with the same attributes.

```
POST /issues/bulk_update.json
POST /issues/bulk_update.xml
```

### Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| ids | array | Yes | Array of issue IDs to update |
| issue | hash | Yes | Attributes to set on all issues |
| notes | string | No | Comment to add to all updated issues |

### Issue Attributes

Any attribute that can be set on a single issue can be used in bulk update:

| Attribute | Type | Description |
|-----------|------|-------------|
| project_id | integer | Move issues to another project |
| tracker_id | integer | Change issue tracker |
| status_id | integer | Change issue status |
| priority_id | integer | Change priority |
| assigned_to_id | integer | Change assignee |
| category_id | integer | Change category |
| fixed_version_id | integer | Change target version |
| subject | string | Change subject (same for all) |
| description | string | Change description (same for all) |
| start_date | date | Change start date |
| due_date | date | Change due date |
| estimated_hours | float | Change estimated hours |
| done_ratio | integer | Change done percentage (0-100) |
| parent_issue_id | integer | Change parent issue |
| is_private | boolean | Set private flag |
| custom_field_values | hash | Set custom field values |

### Request

```json
{
  "ids": [1, 2, 3],
  "issue": {
    "priority_id": 6,
    "assigned_to_id": 3,
    "status_id": 2
  },
  "notes": "Bulk update via API"
}
```

### Response

**Success (all issues updated)**:
- Status: `204 No Content`

**Partial failure (some issues failed)**:
- Status: `422 Unprocessable Entity`

```json
{
  "bulk_update": {
    "total": 3,
    "succeeded": 2,
    "failed": 1,
    "errors": [
      {
        "id": 3,
        "errors": ["Status is invalid"]
      }
    ]
  }
}
```

### Examples

```bash
# Change priority and assignee for multiple issues
curl -X POST \
  -H "Content-Type: application/json" \
  -H "X-Redmine-API-Key: YOUR_API_KEY" \
  -d '{"ids": [1, 2, 3], "issue": {"priority_id": 6, "assigned_to_id": 3}}' \
  https://redmine.example.com/issues/bulk_update.json

# Close multiple issues with a note
curl -X POST \
  -H "Content-Type: application/json" \
  -H "X-Redmine-API-Key: YOUR_API_KEY" \
  -d '{"ids": [4, 5, 6], "issue": {"status_id": 5}, "notes": "Closing as duplicate"}' \
  https://redmine.example.com/issues/bulk_update.json

# Update custom field on multiple issues
curl -X POST \
  -H "Content-Type: application/json" \
  -H "X-Redmine-API-Key: YOUR_API_KEY" \
  -d '{"ids": [7, 8], "issue": {"custom_field_values": {"1": "value"}}}' \
  https://redmine.example.com/issues/bulk_update.json
```

## Bulk Delete Issues

Deletes multiple issues at once.

```
DELETE /issues.json
DELETE /issues.xml
```

### Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| ids | array | Yes | Array of issue IDs to delete |
| todo | string | No | How to handle time entries (see below) |
| reassign_to_id | integer | No | Issue ID to reassign time entries (when todo=reassign) |

### Time Entry Handling

When deleting issues with logged time, use the `todo` parameter:

| Value | Description |
|-------|-------------|
| `destroy` | Delete time entries along with issues |
| `nullify` | Keep time entries but set issue_id to null |
| `reassign` | Move time entries to another issue (requires `reassign_to_id`) |

**Note**: If `todo` is not specified and there are time entries, the API will automatically use `destroy`.

### Response

- Status: `204 No Content`

### Examples

```bash
# Delete multiple issues
curl -X DELETE \
  -H "X-Redmine-API-Key: YOUR_API_KEY" \
  "https://redmine.example.com/issues.json?ids[]=1&ids[]=2&ids[]=3"

# Delete issues and their time entries
curl -X DELETE \
  -H "X-Redmine-API-Key: YOUR_API_KEY" \
  "https://redmine.example.com/issues.json?ids[]=1&ids[]=2&todo=destroy"

# Delete issues but keep time entries
curl -X DELETE \
  -H "X-Redmine-API-Key: YOUR_API_KEY" \
  "https://redmine.example.com/issues.json?ids[]=1&ids[]=2&todo=nullify"

# Delete issues and reassign time entries
curl -X DELETE \
  -H "X-Redmine-API-Key: YOUR_API_KEY" \
  "https://redmine.example.com/issues.json?ids[]=1&ids[]=2&todo=reassign&reassign_to_id=10"
```

## Python Example

```python
import requests

api_key = "YOUR_API_KEY"
base_url = "https://redmine.example.com"

# Bulk update issues
response = requests.post(
    f"{base_url}/issues/bulk_update.json",
    headers={
        "X-Redmine-API-Key": api_key,
        "Content-Type": "application/json"
    },
    json={
        "ids": [1, 2, 3],
        "issue": {
            "priority_id": 6,
            "assigned_to_id": 3
        },
        "notes": "Bulk update via Python"
    }
)

if response.status_code == 204:
    print("All issues updated successfully")
elif response.status_code == 422:
    result = response.json()
    print(f"Partial failure: {result['bulk_update']['succeeded']} succeeded, {result['bulk_update']['failed']} failed")
```

## Node.js Example

```javascript
const axios = require('axios');

const apiKey = 'YOUR_API_KEY';
const baseUrl = 'https://redmine.example.com';

async function bulkUpdateIssues(ids, attributes, notes) {
  try {
    const response = await axios.post(
      `${baseUrl}/issues/bulk_update.json`,
      {
        ids,
        issue: attributes,
        notes
      },
      {
        headers: {
          'X-Redmine-API-Key': apiKey,
          'Content-Type': 'application/json'
        }
      }
    );
    console.log('All issues updated successfully');
  } catch (error) {
    if (error.response?.status === 422) {
      const result = error.response.data;
      console.log(`Partial failure: ${result.bulk_update.succeeded} succeeded`);
    } else {
      throw error;
    }
  }
}

bulkUpdateIssues([1, 2, 3], { priority_id: 6 }, 'Updated via API');
```

## Permissions

| Action | Required Permission |
|--------|-------------------|
| Bulk Update | `edit_issues` on all affected issues |
| Bulk Delete | `delete_issues` on all affected issues |

**Note**: Users can only bulk update/delete issues they have permission to edit/delete individually.

## Limitations

- Maximum number of issues per request depends on server configuration
- All issues must be visible to the authenticated user
- Status transitions must be valid according to workflow rules
- Custom field values must pass validation

## See Also

- [Issues API](REST-API-Issues) - Single issue operations
- [Time Entries API](REST-API-Time-Entries) - Manage time entries

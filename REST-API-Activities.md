# Activities API

The Activities API provides access to the activity feed, showing recent events across the system or within a specific project.

## List Activities

Returns recent activity events.

```
GET /activity.json
GET /activity.xml
GET /projects/:project_id/activity.json
GET /projects/:project_id/activity.xml
```

### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| from | date | End date for activity range (format: YYYY-MM-DD) |
| user_id | integer | Filter activities by author |
| with_subprojects | boolean | Include subproject activities (1 or 0, default: depends on settings) |
| show_issues | boolean | Include issue events |
| show_changesets | boolean | Include changeset/commit events |
| show_news | boolean | Include news events |
| show_documents | boolean | Include document events |
| show_files | boolean | Include file events |
| show_wiki_edits | boolean | Include wiki edit events |
| show_messages | boolean | Include forum message events |
| show_time_entries | boolean | Include time entry events |
| offset | integer | Skip this number of results (default: 0) |
| limit | integer | Number of results per page (default: 25, max: 100) |

### Response

```json
{
  "activities": [
    {
      "id": 1,
      "type": "issue",
      "title": "Bug #1 (New): Sample issue",
      "description": "Issue description text",
      "datetime": "2026-02-17T12:00:00Z",
      "author": {"id": 1, "name": "Redmine Admin"},
      "project": {"id": 1, "name": "eCookbook"},
      "url": "http://localhost:3000/issues/1"
    },
    {
      "id": 2,
      "type": "issue-note",
      "title": "Bug #1: Sample issue",
      "description": "Comment added to issue",
      "datetime": "2026-02-17T13:00:00Z",
      "author": {"id": 2, "name": "John Smith"},
      "project": {"id": 1, "name": "eCookbook"},
      "url": "http://localhost:3000/issues/1#change-2"
    }
  ],
  "total_count": 50,
  "offset": 0,
  "limit": 25
}
```

### Activity Types

| Type | Description |
|------|-------------|
| issue | New issue created |
| issue-note | Issue updated or commented |
| changeset | Repository commit |
| news | News article |
| document | Document added |
| file | File uploaded |
| wiki-page | Wiki page edited |
| message | Forum message posted |
| time-entry | Time logged |

### Examples

```bash
# Get global activity (last 25 events)
curl -H "X-Redmine-API-Key: YOUR_API_KEY" \
  https://redmine.example.com/activity.json

# Get activity for a specific project
curl -H "X-Redmine-API-Key: YOUR_API_KEY" \
  https://redmine.example.com/projects/myproject/activity.json

# Filter by date (activities before Feb 15, 2026)
curl -H "X-Redmine-API-Key: YOUR_API_KEY" \
  "https://redmine.example.com/activity.json?from=2026-02-15"

# Filter by author
curl -H "X-Redmine-API-Key: YOUR_API_KEY" \
  "https://redmine.example.com/activity.json?user_id=1"

# Only show issues
curl -H "X-Redmine-API-Key: YOUR_API_KEY" \
  "https://redmine.example.com/activity.json?show_issues=1"

# Pagination
curl -H "X-Redmine-API-Key: YOUR_API_KEY" \
  "https://redmine.example.com/activity.json?limit=10&offset=20"

# Include subproject activities
curl -H "X-Redmine-API-Key: YOUR_API_KEY" \
  "https://redmine.example.com/projects/myproject/activity.json?with_subprojects=1"
```

## Python Example

```python
import requests

api_key = "YOUR_API_KEY"
base_url = "https://redmine.example.com"

# Get recent activities
response = requests.get(
    f"{base_url}/activity.json",
    headers={"X-Redmine-API-Key": api_key},
    params={"limit": 10}
)

activities = response.json()
for activity in activities["activities"]:
    print(f"{activity['datetime']}: {activity['title']}")
    if activity.get('author'):
        print(f"  by {activity['author']['name']}")
```

## Node.js Example

```javascript
const axios = require('axios');

const apiKey = 'YOUR_API_KEY';
const baseUrl = 'https://redmine.example.com';

async function getActivities(options = {}) {
  const response = await axios.get(
    `${baseUrl}/activity.json`,
    {
      headers: { 'X-Redmine-API-Key': apiKey },
      params: options
    }
  );
  return response.data;
}

// Get recent issue activities
getActivities({ show_issues: 1, limit: 10 })
  .then(data => {
    data.activities.forEach(activity => {
      console.log(`${activity.type}: ${activity.title}`);
    });
  });
```

## Permissions

Activities are filtered based on the authenticated user's permissions. Users will only see activities for:
- Projects they have access to
- Resource types they have permission to view

Anonymous users can view activities for public projects.

## Notes

- The date range is based on the `from` parameter and the system's `activity_days_default` setting
- Without any `show_*` parameters, default activity types are shown based on user preferences
- The `total_count` reflects the total activities in the date range, not just those returned

## See Also

- [Issues API](REST-API-Issues) - Issue management
- [News API](REST-API-News) - News articles
- [Wiki API](REST-API-Wiki) - Wiki pages

# REST API

Complete reference for the Redmine REST API. This API allows you to interact with Redmine programmatically - create issues, manage projects, track time, and more.

## Quick Start

Get a list of issues using your API key:

**curl**
```bash
curl -H "X-Redmine-API-Key: YOUR_API_KEY" \
  https://redmine.example.com/issues.json
```

**Node.js**
```javascript
const axios = require('axios');

const response = await axios.get('https://redmine.example.com/issues.json', {
  headers: { 'X-Redmine-API-Key': process.env.REDMINE_API_KEY }
});

console.log(response.data.issues);
```

**Python**
```python
import requests
import os

response = requests.get(
    'https://redmine.example.com/issues.json',
    headers={'X-Redmine-API-Key': os.environ['REDMINE_API_KEY']}
)

print(response.json()['issues'])
```

## Authentication

All API requests require authentication via API key or HTTP Basic Auth. See [Authentication](REST-API-Authentication) for details.

## Response Format

All endpoints return JSON. Set `Accept: application/json` header or use `.json` extension.

```json
{
  "issues": [...],
  "total_count": 150,
  "offset": 0,
  "limit": 25
}
```

## Common Patterns

- [Authentication](REST-API-Authentication) - API keys and auth methods
- [Error Handling](REST-API-Errors) - HTTP status codes and error responses
- [Pagination](REST-API-Pagination) - Navigating large result sets

---

## Resources

### Core Resources

| Resource | Description | Documentation |
|----------|-------------|---------------|
| **Issues** | Create and manage issues (bugs, tasks, features) | [Issues API](REST-API-Issues) |
| **Projects** | Project management and settings | [Projects API](REST-API-Projects) |
| **Users** | User accounts and profiles | [Users API](REST-API-Users) |
| **Time Entries** | Time tracking and logging | [Time Entries API](REST-API-Time-Entries) |
| **Attachments** | File uploads and downloads | [Attachments API](REST-API-Attachments) |
| **News** | Project announcements | [News API](REST-API-News) |
| **Versions** | Release and milestone management | [Versions API](REST-API-Versions) |
| **Wiki** | Documentation pages | [Wiki API](REST-API-Wiki) |
| **Memberships** | Project membership | [Memberships API](REST-API-Memberships) |
| **Groups** | User groups | [Groups API](REST-API-Groups) |

### Reference Data (Read-Only)

| Resource | Description | Documentation |
|----------|-------------|---------------|
| **Trackers** | Issue types (Bug, Feature, etc.) | [Trackers API](REST-API-Trackers) |
| **Issue Statuses** | Workflow statuses | [Issue Statuses API](REST-API-Issue-Statuses) |
| **Roles** | Permission roles | [Roles API](REST-API-Roles) |
| **Enumerations** | Priorities, activities, etc. | [Enumerations API](REST-API-Enumerations) |
| **Custom Fields** | Custom field definitions | [Custom Fields API](REST-API-Custom-Fields) |

### Additional Resources

| Resource | Description | Documentation |
|----------|-------------|---------------|
| **Issue Categories** | Categorize issues within projects | [Issue Categories API](REST-API-Issue-Categories) |
| **Issue Relations** | Link related issues | [Issue Relations API](REST-API-Issue-Relations) |
| **Queries** | Saved issue filters | [Queries API](REST-API-Queries) |
| **Search** | Global search | [Search API](REST-API-Search) |
| **My Account** | Current user profile | [My Account API](REST-API-My-Account) |
| **Files** | Project file management | [Files API](REST-API-Files) |

### Fork-Specific Resources

These APIs are available in this Redmine fork:

| Resource | Description | Documentation |
|----------|-------------|---------------|
| **Webhooks** | Event notifications to external systems | [Webhooks API](Webhooks-REST-API) |
| **Journals** | Issue comments (direct access) | [Journals API](Journals-REST-API) |
| **Labels** | Issue tags/labels | [Labels API](Labels-REST-API) |
| **Attachment Fulltext** | External indexer for file content search | [Fulltext Indexing API](Attachment-Fulltext-Indexing-API) |

---

## API Endpoints Summary

### Issues
```
GET    /issues.json              List issues
GET    /issues/:id.json          Get issue
POST   /issues.json              Create issue
PUT    /issues/:id.json          Update issue
DELETE /issues/:id.json          Delete issue
```

### Projects
```
GET    /projects.json            List projects
GET    /projects/:id.json        Get project
POST   /projects.json            Create project
PUT    /projects/:id.json        Update project
DELETE /projects/:id.json        Delete project
```

### Users
```
GET    /users.json               List users
GET    /users/:id.json           Get user
GET    /users/current.json       Get current user
POST   /users.json               Create user
PUT    /users/:id.json           Update user
DELETE /users/:id.json           Delete user
```

### Time Entries
```
GET    /time_entries.json        List time entries
GET    /time_entries/:id.json    Get time entry
POST   /time_entries.json        Create time entry
PUT    /time_entries/:id.json    Update time entry
DELETE /time_entries/:id.json    Delete time entry
```

### Webhooks (Fork)
```
GET    /webhooks.json            List webhooks
GET    /webhooks/:id.json        Get webhook
POST   /webhooks.json            Create webhook
PUT    /webhooks/:id.json        Update webhook
DELETE /webhooks/:id.json        Delete webhook
```

### Labels (Fork)
```
GET    /projects/:id/labels.json List labels
GET    /labels/:id.json          Get label
POST   /projects/:id/labels.json Create label
PUT    /labels/:id.json          Update label
DELETE /labels/:id.json          Delete label
```

### Attachment Fulltext (Fork)
```
GET    /attachments/fulltext.json           List attachments for indexing
GET    /attachments/:id/fulltext.json       Get fulltext status
PATCH  /attachments/:id/fulltext.json       Update fulltext content
POST   /attachments/fulltext/batch.json     Batch update
```

---

## Rate Limiting

This Redmine instance does not enforce API rate limits. However, for optimal performance:
- Use pagination (limit=100 max)
- Cache responses when possible
- Batch operations where available

## Versioning

This API documentation covers the current fork version. Core APIs are compatible with standard Redmine 5.x/6.x.

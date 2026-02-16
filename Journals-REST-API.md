# Journals REST API

This document describes the REST API for managing issue journals (comments) in Redmine.

## Overview

| Property | Value |
|----------|-------|
| Base URL | `/issues/:issue_id/journals` (nested) or `/journals/:id` (direct) |
| Formats | JSON (`.json`) and XML (`.xml`) |
| Authentication | Required (API key or HTTP Basic) |
| Permission | Requires issue view/edit permissions |

## Authentication

All API requests require authentication. See [Webhooks REST API](Webhooks-REST-API#authentication) for authentication methods.

## Endpoints

### List Journals

```
GET /issues/:issue_id/journals.json
GET /issues/:issue_id/journals.xml
```

Returns all journals (comments and changes) for an issue.

**Parameters:**

| Parameter | Type    | Description                    |
|-----------|---------|--------------------------------|
| offset    | integer | Skip N journals                |
| limit     | integer | Maximum journals to return     |

**Example Request:**

```bash
curl -H "X-Redmine-API-Key: YOUR_API_KEY" \
  "https://redmine.example.com/issues/123/journals.json?limit=10"
```

**Example Response:**

```json
{
  "journals": [
    {
      "id": 1,
      "user": {
        "id": 1,
        "name": "John Doe"
      },
      "notes": "This is a comment",
      "created_on": "2026-02-15T10:30:00Z",
      "updated_on": "2026-02-15T10:30:00Z",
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
  ],
  "total_count": 1,
  "offset": 0,
  "limit": 25
}
```

### Get Single Journal

```
GET /journals/:id.json
GET /journals/:id.xml
```

Returns details of a specific journal.

**Example Request:**

```bash
curl -H "X-Redmine-API-Key: YOUR_API_KEY" \
  "https://redmine.example.com/journals/456.json"
```

**Example Response:**

```json
{
  "journal": {
    "id": 456,
    "user": {
      "id": 1,
      "name": "John Doe"
    },
    "notes": "Updated the status",
    "created_on": "2026-02-15T10:30:00Z",
    "updated_on": "2026-02-15T10:30:00Z",
    "private_notes": false,
    "issue": {
      "id": 123
    },
    "details": [
      {
        "property": "attr",
        "name": "status_id",
        "old_value": "1",
        "new_value": "2"
      }
    ]
  }
}
```

### Create Journal (Add Comment)

```
POST /issues/:issue_id/journals.json
POST /issues/:issue_id/journals.xml
```

Creates a new journal entry (comment) on an issue.

**Parameters:**

| Parameter     | Type    | Required | Description                       |
|---------------|---------|----------|-----------------------------------|
| notes         | string  | Yes      | Comment text (cannot be blank)    |
| private_notes | boolean | No       | Mark as private (default: false)  |
| notify        | boolean | No       | Send email notifications (default: true) |

**Example Request:**

```bash
curl -X POST \
  -H "X-Redmine-API-Key: YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "journal": {
      "notes": "This is my comment",
      "private_notes": false
    }
  }' \
  "https://redmine.example.com/issues/123/journals.json"
```

**Example Response (201 Created):**

```json
{
  "journal": {
    "id": 789,
    "user": {
      "id": 1,
      "name": "John Doe"
    },
    "notes": "This is my comment",
    "created_on": "2026-02-16T14:00:00Z",
    "updated_on": "2026-02-16T14:00:00Z",
    "private_notes": false,
    "issue": {
      "id": 123
    },
    "details": []
  }
}
```

### Update Journal

```
PUT /journals/:id.json
PUT /journals/:id.xml
```

Updates an existing journal (edit comment).

**Parameters:**

| Parameter     | Type    | Required | Description                       |
|---------------|---------|----------|-----------------------------------|
| notes         | string  | No       | Updated comment text              |
| private_notes | boolean | No       | Mark as private                   |

**Example Request:**

```bash
curl -X PUT \
  -H "X-Redmine-API-Key: YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "journal": {
      "notes": "Updated comment text"
    }
  }' \
  "https://redmine.example.com/journals/456.json"
```

**Example Response (200 OK):**

```json
{
  "journal": {
    "id": 456,
    "user": {
      "id": 1,
      "name": "John Doe"
    },
    "notes": "Updated comment text",
    "created_on": "2026-02-15T10:30:00Z",
    "updated_on": "2026-02-16T14:30:00Z",
    "updated_by": {
      "id": 2,
      "name": "Jane Smith"
    },
    "private_notes": false,
    "issue": {
      "id": 123
    },
    "details": []
  }
}
```

> **Note:** If notes are cleared on a journal with no change details, the journal will be destroyed.

## Journal Details

The `details` array contains information about field changes:

| Property   | Description                                    |
|------------|------------------------------------------------|
| property   | Type of change: `attr`, `cf`, `attachment`, `relation` |
| name       | Field name or custom field ID                  |
| old_value  | Previous value                                 |
| new_value  | New value                                      |

## Private Notes

Private notes are only visible to users with the `view_private_notes` permission. The journal author can always see their own private notes.

To create a private note, you need the `set_notes_private` permission.

## Permissions

| Operation | Required Permission |
|-----------|---------------------|
| List journals | `view_issues` |
| Get journal | `view_issues` |
| Create journal | `add_issue_notes` |
| Update journal | `edit_issue_notes` or `edit_own_issue_notes` |

## Error Responses

**401 Unauthorized:**
```json
{
  "errors": ["You must be logged in to access this resource"]
}
```

**403 Forbidden:**
```json
{
  "errors": ["Access denied"]
}
```

**404 Not Found:**
```json
{
  "errors": ["Journal not found"]
}
```

**422 Unprocessable Entity:**
```json
{
  "errors": ["Notes cannot be blank"]
}
```

## Comparison with Issue Update

Previously, adding comments required updating the entire issue:

```bash
# Old way (still works)
PUT /issues/123.json
{"issue": {"notes": "My comment"}}
```

The new endpoint is cleaner and returns the created journal:

```bash
# New way (recommended)
POST /issues/123/journals.json
{"journal": {"notes": "My comment"}}
```

## Unicode and Special Characters

The API fully supports Unicode and properly escapes special characters:

```bash
curl -X POST \
  -H "X-Redmine-API-Key: YOUR_API_KEY" \
  -H "Content-Type: application/json; charset=utf-8" \
  -d '{"journal": {"notes": "Unicode: 你好世界 cafe"}}' \
  "https://redmine.example.com/issues/123/journals.json"
```

HTML special characters are automatically escaped to prevent XSS attacks.

## See Also

- [Webhooks REST API](Webhooks-REST-API) - Webhook management API
- [Webhooks Use Cases](Webhooks-Use-Cases) - Integration examples

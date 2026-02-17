# Boards API

Boards are discussion forums within projects. This API allows you to manage boards programmatically.

## List Boards

Returns all boards for a project.

```
GET /projects/:project_id/boards.json
GET /projects/:project_id/boards.xml
```

### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| offset | integer | Skip this number of results (default: 0) |
| limit | integer | Number of results per page (default: 25, max: 100) |

### Response

```json
{
  "boards": [
    {
      "id": 1,
      "project": {"id": 1, "name": "eCookbook"},
      "name": "Help",
      "description": "Help board",
      "position": 1,
      "topics_count": 2,
      "messages_count": 6,
      "last_message": {
        "id": 6,
        "subject": "RE: post 2",
        "created_on": "2026-02-15T12:00:00Z",
        "author": {"id": 3, "name": "Dave Lopper"}
      }
    },
    {
      "id": 2,
      "project": {"id": 1, "name": "eCookbook"},
      "name": "Discussion",
      "description": "Discussion board",
      "position": 2,
      "topics_count": 0,
      "messages_count": 0
    }
  ],
  "total_count": 2,
  "offset": 0,
  "limit": 25
}
```

### Example

```bash
# List all boards in a project
curl -H "X-Redmine-API-Key: YOUR_API_KEY" \
  https://redmine.example.com/projects/myproject/boards.json
```

## Get Board

Returns details of a specific board.

```
GET /projects/:project_id/boards/:id.json
GET /projects/:project_id/boards/:id.xml
```

### Response

```json
{
  "board": {
    "id": 1,
    "project": {"id": 1, "name": "eCookbook"},
    "name": "Help",
    "description": "Help board",
    "position": 1,
    "topics_count": 2,
    "messages_count": 6,
    "last_message": {
      "id": 6,
      "subject": "RE: post 2",
      "created_on": "2026-02-15T12:00:00Z",
      "author": {"id": 3, "name": "Dave Lopper"}
    }
  }
}
```

### Example

```bash
# Get a specific board
curl -H "X-Redmine-API-Key: YOUR_API_KEY" \
  https://redmine.example.com/projects/myproject/boards/1.json
```

## Create Board

Creates a new board in a project.

```
POST /projects/:project_id/boards.json
POST /projects/:project_id/boards.xml
```

### Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| name | string | Yes | Board name (max 30 characters) |
| description | string | Yes | Board description (max 255 characters) |
| parent_id | integer | No | ID of parent board (for sub-boards) |
| position | integer | No | Position in the list |

### Request

```json
{
  "board": {
    "name": "General Discussion",
    "description": "General discussion about the project"
  }
}
```

### Example

```bash
# Create a new board
curl -X POST \
  -H "Content-Type: application/json" \
  -H "X-Redmine-API-Key: YOUR_API_KEY" \
  -d '{"board": {"name": "General Discussion", "description": "General discussion about the project"}}' \
  https://redmine.example.com/projects/myproject/boards.json
```

## Update Board

Updates an existing board.

```
PUT /projects/:project_id/boards/:id.json
PUT /projects/:project_id/boards/:id.xml
```

### Parameters

Same as create, all fields are optional.

### Request

```json
{
  "board": {
    "name": "Updated Board Name",
    "description": "Updated description"
  }
}
```

### Example

```bash
# Update a board
curl -X PUT \
  -H "Content-Type: application/json" \
  -H "X-Redmine-API-Key: YOUR_API_KEY" \
  -d '{"board": {"name": "Updated Board Name"}}' \
  https://redmine.example.com/projects/myproject/boards/1.json
```

## Delete Board

Deletes a board and all its messages.

```
DELETE /projects/:project_id/boards/:id.json
DELETE /projects/:project_id/boards/:id.xml
```

### Example

```bash
# Delete a board
curl -X DELETE \
  -H "X-Redmine-API-Key: YOUR_API_KEY" \
  https://redmine.example.com/projects/myproject/boards/1.json
```

**Warning**: Deleting a board will also delete all messages (topics and replies) within that board. This action cannot be undone.

## Permissions

| Action | Required Permission |
|--------|-------------------|
| List/Show | `view_messages` |
| Create/Update/Delete | `manage_boards` |

## See Also

- [Messages API](REST-API-Messages) - Manage messages (topics and replies) within boards

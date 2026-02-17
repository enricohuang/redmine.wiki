# Messages API

Messages are forum posts within boards. Topics are root messages, and replies are child messages. This API allows you to manage messages programmatically.

## List Messages (Topics)

Returns all topics in a board.

```
GET /boards/:board_id/messages.json
GET /boards/:board_id/messages.xml
```

### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| offset | integer | Skip this number of results (default: 0) |
| limit | integer | Number of results per page (default: 25, max: 100) |

### Response

```json
{
  "messages": [
    {
      "id": 1,
      "board": {"id": 1, "name": "Help"},
      "author": {"id": 1, "name": "Redmine Admin"},
      "subject": "First post",
      "content": "This is the very first post in the forum",
      "created_on": "2007-05-12T17:15:32Z",
      "updated_on": "2007-05-12T17:15:32Z",
      "sticky": false,
      "locked": false,
      "replies_count": 2,
      "last_reply": {
        "id": 3,
        "author": {"id": 2, "name": "John Smith"},
        "created_on": "2007-05-12T17:18:02Z"
      }
    }
  ],
  "total_count": 2,
  "offset": 0,
  "limit": 25
}
```

### Example

```bash
# List all topics in a board
curl -H "X-Redmine-API-Key: YOUR_API_KEY" \
  https://redmine.example.com/boards/1/messages.json
```

## Get Message

Returns details of a specific message (topic or reply).

```
GET /messages/:id.json
GET /messages/:id.xml
```

### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| include | string | Comma-separated list of associations to include: `replies` |

### Response

```json
{
  "message": {
    "id": 1,
    "board": {"id": 1, "name": "Help"},
    "author": {"id": 1, "name": "Redmine Admin"},
    "subject": "First post",
    "content": "This is the very first post in the forum",
    "created_on": "2007-05-12T17:15:32Z",
    "updated_on": "2007-05-12T17:15:32Z",
    "sticky": false,
    "locked": false,
    "replies_count": 2,
    "replies": [
      {
        "id": 2,
        "author": {"id": 1, "name": "Redmine Admin"},
        "subject": "First reply",
        "content": "Reply to the first post",
        "created_on": "2007-05-12T17:18:00Z",
        "updated_on": "2007-05-12T17:18:00Z"
      },
      {
        "id": 3,
        "author": {"id": 2, "name": "John Smith"},
        "subject": "RE: First post",
        "content": "An other reply",
        "created_on": "2007-05-12T17:18:02Z",
        "updated_on": "2007-05-12T17:18:02Z"
      }
    ]
  }
}
```

### Examples

```bash
# Get a message
curl -H "X-Redmine-API-Key: YOUR_API_KEY" \
  https://redmine.example.com/messages/1.json

# Get a message with replies
curl -H "X-Redmine-API-Key: YOUR_API_KEY" \
  "https://redmine.example.com/messages/1.json?include=replies"
```

## Create Topic

Creates a new topic in a board.

```
POST /boards/:board_id/messages.json
POST /boards/:board_id/messages.xml
```

### Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| subject | string | Yes | Message subject (max 255 characters) |
| content | string | Yes | Message content |
| sticky | boolean | No | Pin topic to top (requires edit permission) |
| locked | boolean | No | Lock topic (requires edit permission) |

### Request

```json
{
  "message": {
    "subject": "New Topic",
    "content": "This is the content of the new topic"
  }
}
```

### Example

```bash
# Create a new topic
curl -X POST \
  -H "Content-Type: application/json" \
  -H "X-Redmine-API-Key: YOUR_API_KEY" \
  -d '{"message": {"subject": "New Topic", "content": "This is the content"}}' \
  https://redmine.example.com/boards/1/messages.json
```

## Reply to Topic

Creates a reply to an existing topic.

```
POST /messages/:id/replies.json
POST /messages/:id/replies.xml
```

### Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| subject | string | Yes | Reply subject |
| content | string | Yes | Reply content |

### Request

```json
{
  "message": {
    "subject": "RE: Original Topic",
    "content": "This is my reply to the topic"
  }
}
```

### Example

```bash
# Reply to a topic
curl -X POST \
  -H "Content-Type: application/json" \
  -H "X-Redmine-API-Key: YOUR_API_KEY" \
  -d '{"message": {"subject": "RE: Original Topic", "content": "This is my reply"}}' \
  https://redmine.example.com/messages/1/replies.json
```

## Update Message

Updates an existing message (topic or reply).

```
PUT /messages/:id.json
PUT /messages/:id.xml
```

### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| subject | string | Message subject |
| content | string | Message content |
| sticky | boolean | Pin topic to top (requires edit permission) |
| locked | boolean | Lock topic (requires edit permission) |
| board_id | integer | Move to different board (requires edit permission) |

### Request

```json
{
  "message": {
    "subject": "Updated Subject",
    "content": "Updated content"
  }
}
```

### Example

```bash
# Update a message
curl -X PUT \
  -H "Content-Type: application/json" \
  -H "X-Redmine-API-Key: YOUR_API_KEY" \
  -d '{"message": {"subject": "Updated Subject"}}' \
  https://redmine.example.com/messages/1.json
```

## Delete Message

Deletes a message.

```
DELETE /messages/:id.json
DELETE /messages/:id.xml
```

### Example

```bash
# Delete a message
curl -X DELETE \
  -H "X-Redmine-API-Key: YOUR_API_KEY" \
  https://redmine.example.com/messages/1.json
```

**Note**: Deleting a topic will also delete all its replies.

## Attachments

Messages support file attachments. To attach files when creating or updating:

1. Upload the file using [Attachments API](REST-API-Attachments)
2. Include the upload token in the request

### Request with Attachment

```json
{
  "message": {
    "subject": "Topic with attachment",
    "content": "See attached file",
    "uploads": [
      {
        "token": "7167.a]d6c6ea7a8c2g7d4f862ca4323eac2da",
        "filename": "document.pdf",
        "content_type": "application/pdf"
      }
    ]
  }
}
```

## Permissions

| Action | Required Permission |
|--------|-------------------|
| List/Show | `view_messages` |
| Create Topic | `add_messages` |
| Reply | `add_messages` |
| Update | `edit_messages` or `edit_own_messages` |
| Delete | `delete_messages` or `delete_own_messages` |

## See Also

- [Boards API](REST-API-Boards) - Manage boards (forums)
- [Attachments API](REST-API-Attachments) - Upload files

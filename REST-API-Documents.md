# Documents API

Documents are project-level files organized by category. This API allows you to manage documents programmatically.

## List Documents

Returns all documents for a project.

```
GET /projects/:project_id/documents.json
GET /projects/:project_id/documents.xml
```

### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| offset | integer | Skip this number of results (default: 0) |
| limit | integer | Number of results per page (default: 25, max: 100) |

### Response

```json
{
  "documents": [
    {
      "id": 1,
      "project": {"id": 1, "name": "eCookbook"},
      "category": {"id": 1, "name": "User documentation"},
      "title": "Test document",
      "description": "Document description",
      "created_on": "2007-01-27T15:08:27Z",
      "attachments": [
        {
          "id": 1,
          "filename": "document.pdf",
          "filesize": 12345,
          "content_type": "application/pdf",
          "description": "Main document",
          "content_url": "https://redmine.example.com/attachments/download/1/document.pdf",
          "author": {"id": 1, "name": "Redmine Admin"},
          "created_on": "2007-01-27T15:08:27Z"
        }
      ]
    }
  ],
  "total_count": 3,
  "offset": 0,
  "limit": 25
}
```

### Example

```bash
# List all documents in a project
curl -H "X-Redmine-API-Key: YOUR_API_KEY" \
  https://redmine.example.com/projects/myproject/documents.json
```

## Get Document

Returns details of a specific document.

```
GET /documents/:id.json
GET /documents/:id.xml
```

### Response

```json
{
  "document": {
    "id": 1,
    "project": {"id": 1, "name": "eCookbook"},
    "category": {"id": 1, "name": "User documentation"},
    "title": "Test document",
    "description": "Document description",
    "created_on": "2007-01-27T15:08:27Z",
    "custom_fields": [
      {
        "id": 1,
        "name": "Custom Field",
        "value": "Custom value"
      }
    ],
    "attachments": [
      {
        "id": 1,
        "filename": "document.pdf",
        "filesize": 12345,
        "content_type": "application/pdf",
        "description": "Main document",
        "content_url": "https://redmine.example.com/attachments/download/1/document.pdf",
        "author": {"id": 1, "name": "Redmine Admin"},
        "created_on": "2007-01-27T15:08:27Z"
      }
    ]
  }
}
```

### Example

```bash
# Get a specific document
curl -H "X-Redmine-API-Key: YOUR_API_KEY" \
  https://redmine.example.com/documents/1.json
```

## Create Document

Creates a new document in a project.

```
POST /projects/:project_id/documents.json
POST /projects/:project_id/documents.xml
```

### Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| title | string | Yes | Document title (max 255 characters) |
| description | string | No | Document description |
| category_id | integer | Yes | Document category ID |
| custom_field_values | hash | No | Custom field values |

### Request

```json
{
  "document": {
    "title": "New Document",
    "description": "Description of the document",
    "category_id": 1
  }
}
```

### Example

```bash
# Create a new document
curl -X POST \
  -H "Content-Type: application/json" \
  -H "X-Redmine-API-Key: YOUR_API_KEY" \
  -d '{"document": {"title": "New Document", "description": "Description", "category_id": 1}}' \
  https://redmine.example.com/projects/myproject/documents.json
```

### Create with Attachment

To create a document with files attached:

1. Upload the file using [Attachments API](REST-API-Attachments)
2. Include the upload token in the request

```json
{
  "document": {
    "title": "Document with Attachment",
    "description": "See attached file",
    "category_id": 1,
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

## Update Document

Updates an existing document.

```
PUT /documents/:id.json
PUT /documents/:id.xml
```

### Parameters

Same as create, all fields are optional.

### Request

```json
{
  "document": {
    "title": "Updated Document Title",
    "description": "Updated description"
  }
}
```

### Example

```bash
# Update a document
curl -X PUT \
  -H "Content-Type: application/json" \
  -H "X-Redmine-API-Key: YOUR_API_KEY" \
  -d '{"document": {"title": "Updated Title"}}' \
  https://redmine.example.com/documents/1.json
```

## Delete Document

Deletes a document and all its attachments.

```
DELETE /documents/:id.json
DELETE /documents/:id.xml
```

### Example

```bash
# Delete a document
curl -X DELETE \
  -H "X-Redmine-API-Key: YOUR_API_KEY" \
  https://redmine.example.com/documents/1.json
```

**Warning**: Deleting a document will also delete all attached files. This action cannot be undone.

## Document Categories

Document categories can be retrieved from the [Enumerations API](REST-API-Enumerations):

```bash
curl -H "X-Redmine-API-Key: YOUR_API_KEY" \
  https://redmine.example.com/enumerations/document_categories.json
```

## Permissions

| Action | Required Permission |
|--------|-------------------|
| List/Show | `view_documents` |
| Create | `add_documents` |
| Update | `edit_documents` |
| Delete | `delete_documents` |

## See Also

- [Attachments API](REST-API-Attachments) - Upload and manage files
- [Enumerations API](REST-API-Enumerations) - List document categories

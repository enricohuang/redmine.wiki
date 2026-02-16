# Wiki REST API

This document describes the REST API for managing wiki pages in Redmine.

## Overview

| Property | Value |
|----------|-------|
| Base URL | `/projects/:project_id/wiki` |
| Formats | JSON (`.json`) and XML (`.xml`) |
| Authentication | Required (API key or HTTP Basic) |
| Permission | Requires wiki view/edit permissions |

## Authentication

All API requests require authentication. See [Webhooks REST API](Webhooks-REST-API#authentication) for authentication methods.

## Endpoints

### List Wiki Pages

```
GET /projects/:project_id/wiki/index.json
GET /projects/:project_id/wiki/index.xml
```

Returns all wiki pages for a project with pagination.

**Parameters:**

| Parameter | Type    | Description                    |
|-----------|---------|--------------------------------|
| offset    | integer | Skip N pages                   |
| limit     | integer | Maximum pages to return        |

**Example Request:**

```bash
curl -H "X-Redmine-API-Key: YOUR_API_KEY" \
  "https://redmine.example.com/projects/myproject/wiki/index.json?limit=10"
```

**Example Response:**

```json
{
  "wiki_pages": [
    {
      "title": "Wiki",
      "parent": null,
      "protected": false,
      "version": 1,
      "created_on": "2026-02-15T10:30:00Z",
      "updated_on": "2026-02-15T10:30:00Z"
    },
    {
      "title": "Getting_Started",
      "parent": {"title": "Wiki"},
      "protected": false,
      "version": 3,
      "created_on": "2026-02-15T11:00:00Z",
      "updated_on": "2026-02-16T14:00:00Z"
    }
  ],
  "total_count": 15,
  "offset": 0,
  "limit": 25
}
```

### Get Wiki Page

```
GET /projects/:project_id/wiki/:title.json
GET /projects/:project_id/wiki/:title.xml
```

Returns a single wiki page content.

**Parameters:**

| Parameter | Type   | Description                           |
|-----------|--------|---------------------------------------|
| include   | string | Include related data: `attachments`   |

**Example Request:**

```bash
curl -H "X-Redmine-API-Key: YOUR_API_KEY" \
  "https://redmine.example.com/projects/myproject/wiki/Getting_Started.json?include=attachments"
```

**Example Response:**

```json
{
  "wiki_page": {
    "title": "Getting_Started",
    "parent": {"title": "Wiki"},
    "text": "# Getting Started\n\nWelcome to our wiki...",
    "version": 3,
    "author": {"id": 1, "name": "Admin"},
    "comments": "Updated introduction",
    "protected": false,
    "project": {"id": 1, "name": "My Project"},
    "created_on": "2026-02-15T11:00:00Z",
    "updated_on": "2026-02-16T14:00:00Z",
    "attachments": [
      {
        "id": 5,
        "filename": "diagram.png",
        "filesize": 12345,
        "content_type": "image/png"
      }
    ]
  }
}
```

### Get Wiki Page Version

```
GET /projects/:project_id/wiki/:title/:version.json
GET /projects/:project_id/wiki/:title/:version.xml
```

Returns a specific version of a wiki page.

**Example Request:**

```bash
curl -H "X-Redmine-API-Key: YOUR_API_KEY" \
  "https://redmine.example.com/projects/myproject/wiki/Getting_Started/2.json"
```

**Permission:** Requires `view_wiki_edits` permission.

### Create or Update Wiki Page

```
PUT /projects/:project_id/wiki/:title.json
PUT /projects/:project_id/wiki/:title.xml
```

Creates a new wiki page or updates an existing one.

**Parameters:**

| Parameter     | Type    | Description                           |
|---------------|---------|---------------------------------------|
| text          | string  | Page content (required)               |
| comments      | string  | Update comment                        |
| version       | integer | Current version for optimistic locking |
| parent_title  | string  | Parent page title for hierarchy       |

**Example Request (Create):**

```bash
curl -X PUT \
  -H "X-Redmine-API-Key: YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "wiki_page": {
      "text": "# New Page\n\nThis is a new wiki page.",
      "comments": "Initial version",
      "parent_title": "Wiki"
    }
  }' \
  "https://redmine.example.com/projects/myproject/wiki/New_Page.json"
```

**Response:**
- `201 Created` for new pages
- `204 No Content` for updates
- `409 Conflict` if version is stale (optimistic locking)

### Delete Wiki Page

```
DELETE /projects/:project_id/wiki/:title.json
DELETE /projects/:project_id/wiki/:title.xml
```

Deletes a wiki page.

**Parameters:**

| Parameter      | Type    | Description                              |
|----------------|---------|------------------------------------------|
| todo           | string  | How to handle children: `nullify`, `destroy`, `reassign` |
| reassign_to_id | integer | Parent page ID for reassignment          |

**Example Request:**

```bash
curl -X DELETE \
  -H "X-Redmine-API-Key: YOUR_API_KEY" \
  "https://redmine.example.com/projects/myproject/wiki/Old_Page.json?todo=nullify"
```

**Response:** `204 No Content`

### Get Page History

```
GET /projects/:project_id/wiki/:title/history.json
GET /projects/:project_id/wiki/:title/history.xml
```

Returns the version history of a wiki page.

**Parameters:**

| Parameter | Type    | Description                    |
|-----------|---------|--------------------------------|
| offset    | integer | Skip N versions                |
| limit     | integer | Maximum versions to return     |

**Example Request:**

```bash
curl -H "X-Redmine-API-Key: YOUR_API_KEY" \
  "https://redmine.example.com/projects/myproject/wiki/Getting_Started/history.json"
```

**Example Response:**

```json
{
  "wiki_page": {
    "title": "Getting_Started",
    "versions": [
      {
        "version_number": 3,
        "author": {"id": 1, "name": "Admin"},
        "comments": "Updated introduction",
        "updated_on": "2026-02-16T14:00:00Z"
      },
      {
        "version_number": 2,
        "author": {"id": 2, "name": "User"},
        "comments": "Fixed typos",
        "updated_on": "2026-02-15T16:00:00Z"
      },
      {
        "version_number": 1,
        "author": {"id": 1, "name": "Admin"},
        "comments": "Initial version",
        "updated_on": "2026-02-15T11:00:00Z"
      }
    ],
    "total_count": 3,
    "offset": 0,
    "limit": 25
  }
}
```

**Permission:** Requires `view_wiki_edits` permission.

### Rename Wiki Page

```
POST /projects/:project_id/wiki/:title/rename.json
POST /projects/:project_id/wiki/:title/rename.xml
```

Renames a wiki page.

**Parameters:**

| Parameter               | Type    | Description                           |
|-------------------------|---------|---------------------------------------|
| title                   | string  | New page title                        |
| redirect_existing_links | boolean | Create redirects from old title       |

**Example Request:**

```bash
curl -X POST \
  -H "X-Redmine-API-Key: YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "wiki_page": {
      "title": "New_Page_Title",
      "redirect_existing_links": true
    }
  }' \
  "https://redmine.example.com/projects/myproject/wiki/Old_Page_Title/rename.json"
```

**Example Response (200 OK):**

```json
{
  "wiki_page": {
    "title": "New_Page_Title",
    "text": "...",
    "version": 5,
    "protected": false,
    "created_on": "2026-02-15T10:30:00Z",
    "updated_on": "2026-02-16T14:00:00Z"
  }
}
```

**Permission:** Requires `rename_wiki_pages` permission.

### Protect/Unprotect Wiki Page

```
POST /projects/:project_id/wiki/:title/protect.json
POST /projects/:project_id/wiki/:title/protect.xml
```

Toggles page protection status.

**Parameters:**

| Parameter | Type    | Description                    |
|-----------|---------|--------------------------------|
| protected | boolean | `1` to protect, `0` to unprotect |

**Example Request (Protect):**

```bash
curl -X POST \
  -H "X-Redmine-API-Key: YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"protected": "1"}' \
  "https://redmine.example.com/projects/myproject/wiki/Important_Page/protect.json"
```

**Example Response (200 OK):**

```json
{
  "wiki_page": {
    "title": "Important_Page",
    "protected": true,
    "version": 3,
    "created_on": "2026-02-15T10:30:00Z",
    "updated_on": "2026-02-16T14:00:00Z"
  }
}
```

**Permission:** Requires `protect_wiki_pages` permission.

## Permissions

| Operation | Required Permission |
|-----------|---------------------|
| List pages | `view_wiki_pages` |
| Get page | `view_wiki_pages` |
| Get version/history | `view_wiki_edits` |
| Create/Update page | `edit_wiki_pages` |
| Delete page | `delete_wiki_pages` |
| Rename page | `rename_wiki_pages` |
| Protect page | `protect_wiki_pages` |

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
  "errors": ["Wiki page not found"]
}
```

**409 Conflict (Stale version):**
Returned when the `version` parameter doesn't match the current version (optimistic locking).

**422 Unprocessable Entity:**
```json
{
  "errors": ["Title cannot be blank"]
}
```

## Optimistic Locking

To prevent concurrent edit conflicts, include the `version` parameter when updating:

```bash
curl -X PUT \
  -H "X-Redmine-API-Key: YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "wiki_page": {
      "text": "Updated content",
      "version": 3
    }
  }' \
  "https://redmine.example.com/projects/myproject/wiki/My_Page.json"
```

If another user has edited the page since you retrieved it (version mismatch), the API returns `409 Conflict`.

## Page Hierarchy

Wiki pages can be organized hierarchically using `parent_title`:

```bash
# Create a child page
curl -X PUT \
  -H "X-Redmine-API-Key: YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "wiki_page": {
      "text": "Child page content",
      "parent_title": "Parent_Page"
    }
  }' \
  "https://redmine.example.com/projects/myproject/wiki/Child_Page.json"
```

## Attachments

### Include attachments in response

```bash
curl -H "X-Redmine-API-Key: YOUR_API_KEY" \
  "https://redmine.example.com/projects/myproject/wiki/My_Page.json?include=attachments"
```

### Upload attachments with page

First upload the file, then reference the token:

```bash
# Step 1: Upload file
curl -X POST \
  -H "X-Redmine-API-Key: YOUR_API_KEY" \
  -H "Content-Type: application/octet-stream" \
  --data-binary @myfile.pdf \
  "https://redmine.example.com/uploads.json?filename=myfile.pdf"

# Response: {"upload": {"token": "abc123..."}}

# Step 2: Create/update page with attachment
curl -X PUT \
  -H "X-Redmine-API-Key: YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "wiki_page": {
      "text": "Page with attachment",
      "uploads": [
        {"token": "abc123...", "filename": "myfile.pdf"}
      ]
    }
  }' \
  "https://redmine.example.com/projects/myproject/wiki/My_Page.json"
```

## See Also

- [Journals REST API](Journals-REST-API) - Comment management API
- [Webhooks REST API](Webhooks-REST-API) - Webhook management API

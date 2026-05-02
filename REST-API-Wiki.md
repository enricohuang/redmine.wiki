# Wiki API

Wiki pages provide project documentation. This API allows you to create, read, update, and manage wiki pages including history, rename, and protection features.

## Endpoints Overview

| Method | Path | Description |
|--------|------|-------------|
| GET | /projects/:project_id/wiki/index.json | List all wiki pages |
| GET | /projects/:project_id/wiki/:title.json | Get wiki page |
| PUT | /projects/:project_id/wiki/:title.json | Create/Update page |
| DELETE | /projects/:project_id/wiki/:title.json | Delete page |

**Fork-specific endpoints:**
| Method | Path | Description |
|--------|------|-------------|
| GET | /projects/:project_id/wiki/:title/history.json | Page history |
| POST | /projects/:project_id/wiki/:title/rename.json | Rename page |
| POST | /projects/:project_id/wiki/:title/protect.json | Protect/unprotect |

---

## Wiki Page Object

### Fields

| Field | Type | Description | Writable |
|-------|------|-------------|----------|
| title | string | Page title | No (use rename) |
| text | string | Page content (Textile/Markdown) | Yes |
| version | integer | Current version number | No |
| author | object | `{id, name}` | No |
| comments | string | Edit comment | Yes |
| parent | object | `{title}` parent page | Yes (parent_title) |
| protected | boolean | Protection status | No (use protect) |
| created_on | datetime | Creation timestamp | No |
| updated_on | datetime | Last update timestamp | No |

### Include Options

| Include | Description |
|---------|-------------|
| attachments | Include file attachments |

---

## List Wiki Pages

Returns all wiki pages in a project.

### Request

`GET /projects/:project_id/wiki/index.json`

### Query Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| offset | integer | Pagination offset |
| limit | integer | Results per page |

### Examples

**curl**
```bash
curl -H "X-Redmine-API-Key: YOUR_API_KEY" \
  "https://redmine.example.com/projects/myproject/wiki/index.json"
```

**Node.js**
```javascript
const response = await client.get('/projects/myproject/wiki/index.json');
console.log(response.data.wiki_pages);
```

**Python**
```python
response = requests.get(
    f"{base_url}/projects/myproject/wiki/index.json",
    headers={'X-Redmine-API-Key': api_key}
)
print(response.json()['wiki_pages'])
```

### Response

```json
{
  "wiki_pages": [
    {
      "title": "Home",
      "parent": null,
      "protected": false,
      "version": 5,
      "created_on": "2026-02-01T00:00:00Z",
      "updated_on": "2026-02-15T00:00:00Z"
    },
    {
      "title": "Installation",
      "parent": {"title": "Home"},
      "protected": false,
      "version": 2,
      "created_on": "2026-02-05T00:00:00Z",
      "updated_on": "2026-02-10T00:00:00Z"
    }
  ],
  "total_count": 2,
  "offset": 0,
  "limit": 25
}
```

---

## Get Wiki Page

Returns a wiki page with its content.

### Request

`GET /projects/:project_id/wiki/:title.json`

### Query Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| include | string | Include: attachments |
| version | integer | Get specific version |

A specific version can also be requested via the path-style URL
`GET /projects/:project_id/wiki/:title/:version.json`. Both forms are
equivalent and require the `view_wiki_edits` permission.

### Examples

**curl**
```bash
# Current version
curl -H "X-Redmine-API-Key: YOUR_API_KEY" \
  "https://redmine.example.com/projects/myproject/wiki/Home.json"

# Specific version (query-param form)
curl -H "X-Redmine-API-Key: YOUR_API_KEY" \
  "https://redmine.example.com/projects/myproject/wiki/Home.json?version=3"

# Specific version (path form, equivalent)
curl -H "X-Redmine-API-Key: YOUR_API_KEY" \
  "https://redmine.example.com/projects/myproject/wiki/Home/3.json"

# With attachments
curl -H "X-Redmine-API-Key: YOUR_API_KEY" \
  "https://redmine.example.com/projects/myproject/wiki/Home.json?include=attachments"
```

**Node.js**
```javascript
const response = await client.get('/projects/myproject/wiki/Home.json');
const page = response.data.wiki_page;
console.log(page.text);
```

**Python**
```python
response = requests.get(
    f"{base_url}/projects/myproject/wiki/Home.json",
    headers={'X-Redmine-API-Key': api_key}
)
page = response.json()['wiki_page']
print(page['text'])
```

### Response

```json
{
  "wiki_page": {
    "title": "Home",
    "text": "h1. Welcome\n\nThis is the project wiki.",
    "version": 5,
    "author": {
      "id": 3,
      "name": "Admin User"
    },
    "comments": "Updated introduction",
    "parent": null,
    "protected": false,
    "created_on": "2026-02-01T00:00:00Z",
    "updated_on": "2026-02-15T00:00:00Z"
  }
}
```

---

## Create/Update Wiki Page

Creates a new page or updates an existing one.

### Request

`PUT /projects/:project_id/wiki/:title.json`

### Request Body

```json
{
  "wiki_page": {
    "text": "h1. Page Title\n\nPage content here...",
    "comments": "Initial version",
    "parent_title": "Home"
  }
}
```

### Fields

| Field | Type | Description |
|-------|------|-------------|
| text | string | Page content (required) |
| comments | string | Edit comment |
| parent_title | string | Parent page title (sets hierarchy — see below) |
| version | integer | Expected current version. Mismatch returns `409 Conflict` (optimistic locking) |
| uploads | array | Attachment tokens to attach in the same call (see Attachments below) |

### Examples

**curl**
```bash
curl -X PUT \
  -H "X-Redmine-API-Key: YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "wiki_page": {
      "text": "h1. Getting Started\n\nWelcome to our project!",
      "comments": "Created page"
    }
  }' \
  "https://redmine.example.com/projects/myproject/wiki/Getting_Started.json"
```

**Node.js**
```javascript
await client.put('/projects/myproject/wiki/Getting_Started.json', {
  wiki_page: {
    text: '# Getting Started\n\nWelcome to our project!',
    comments: 'Created page'
  }
});
```

**Python**
```python
requests.put(
    f"{base_url}/projects/myproject/wiki/Getting_Started.json",
    headers={
        'X-Redmine-API-Key': api_key,
        'Content-Type': 'application/json'
    },
    json={
        'wiki_page': {
            'text': '# Getting Started\n\nWelcome!',
            'comments': 'Created page'
        }
    }
)
```

### Response

| Status | When |
|---|---|
| 201 Created | New page |
| 204 No Content | Existing page updated |
| 409 Conflict | `version` mismatch (someone else saved a newer version) |
| 422 Unprocessable Entity | Validation error (e.g. blank text) |

---

## Delete Wiki Page

Deletes a wiki page.

### Request

`DELETE /projects/:project_id/wiki/:title.json`

### Query Parameters

| Parameter | Type | Description |
|---|---|---|
| todo | string | How to handle child pages: `nullify` (default — orphan them), `destroy` (recursive delete), `reassign` (move to `reassign_to_id`) |
| reassign_to_id | integer | Parent page ID; required when `todo=reassign` |

### Examples

**curl**
```bash
# Default — orphan any children
curl -X DELETE \
  -H "X-Redmine-API-Key: YOUR_API_KEY" \
  "https://redmine.example.com/projects/myproject/wiki/Old_Page.json"

# Recursive delete (children also removed)
curl -X DELETE \
  -H "X-Redmine-API-Key: YOUR_API_KEY" \
  "https://redmine.example.com/projects/myproject/wiki/Old_Page.json?todo=destroy"

# Reparent children to another page
curl -X DELETE \
  -H "X-Redmine-API-Key: YOUR_API_KEY" \
  "https://redmine.example.com/projects/myproject/wiki/Old_Page.json?todo=reassign&reassign_to_id=42"
```

### Response

**204 No Content**

---

## Page History (Fork Feature)

Returns the version history of a wiki page.

### Request

`GET /projects/:project_id/wiki/:title/history.json`

### Examples

**curl**
```bash
curl -H "X-Redmine-API-Key: YOUR_API_KEY" \
  "https://redmine.example.com/projects/myproject/wiki/Home/history.json"
```

### Response

The version array is nested under the `wiki_page` key, and each entry uses
`version_number` (not `version`).

```json
{
  "wiki_page": {
    "title": "Home",
    "versions": [
      {
        "version_number": 5,
        "author": {"id": 3, "name": "Admin User"},
        "comments": "Updated introduction",
        "updated_on": "2026-02-15T00:00:00Z"
      },
      {
        "version_number": 4,
        "author": {"id": 5, "name": "John Smith"},
        "comments": "Fixed typos",
        "updated_on": "2026-02-10T00:00:00Z"
      }
    ],
    "total_count": 5,
    "offset": 0,
    "limit": 25
  }
}
```

---

## Rename Page (Fork Feature)

Renames a wiki page.

### Request

`POST /projects/:project_id/wiki/:title/rename.json`

### Request Body

```json
{
  "wiki_page": {
    "title": "New_Title",
    "redirect_existing_links": true
  }
}
```

### Examples

**curl**
```bash
curl -X POST \
  -H "X-Redmine-API-Key: YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "wiki_page": {
      "title": "Getting_Started_Guide",
      "redirect_existing_links": true
    }
  }' \
  "https://redmine.example.com/projects/myproject/wiki/Getting_Started/rename.json"
```

### Response

**200 OK** with the renamed page (same shape as `GET .../wiki/:title.json`):

```json
{
  "wiki_page": {
    "title": "Getting_Started_Guide",
    "text": "...",
    "version": 5,
    "author": {"id": 3, "name": "Admin User"},
    "comments": null,
    "protected": false,
    "project": {"id": 1, "name": "My Project"},
    "created_on": "2026-02-01T00:00:00Z",
    "updated_on": "2026-02-15T00:00:00Z"
  }
}
```

---

## Protect Page (Fork Feature)

Protects or unprotects a wiki page.

### Request

`POST /projects/:project_id/wiki/:title/protect.json`

### Request Body

The `protected` flag is **top-level**, not nested under `wiki_page`. Send `"1"`
to protect, `"0"` to unprotect:

```json
{
  "protected": "1"
}
```

> **Important:** Sending `{"wiki_page": {"protected": ...}}` does **not** work —
> the controller reads `params[:protected]` directly. Nesting will produce an
> HTTP 500 because the column is non-nullable.

### Examples

**curl**
```bash
curl -X POST \
  -H "X-Redmine-API-Key: YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"protected": "1"}' \
  "https://redmine.example.com/projects/myproject/wiki/Home/protect.json"
```

### Response

**200 OK** with the page in its new state (same shape as `GET`):

```json
{
  "wiki_page": {
    "title": "Home",
    "text": "...",
    "version": 5,
    "protected": true,
    "project": {"id": 1, "name": "My Project"},
    "created_on": "2026-02-01T00:00:00Z",
    "updated_on": "2026-02-15T00:00:00Z"
  }
}
```

---

## Optimistic Locking

To prevent silent overwrites when several clients edit the same page, pass the
`version` you read in the update request. If the page has moved past that
version on the server, the API returns `409 Conflict` and your edit is
rejected.

```bash
# 1. read the page; capture its current version
VER=$(curl -sH "X-Redmine-API-Key: $KEY" \
  "https://redmine.example.com/projects/myproject/wiki/Home.json" \
  | jq -r '.wiki_page.version')

# 2. write back with that version
curl -X PUT \
  -H "X-Redmine-API-Key: $KEY" \
  -H "Content-Type: application/json" \
  -d "{\"wiki_page\":{\"text\":\"updated\",\"version\":$VER}}" \
  "https://redmine.example.com/projects/myproject/wiki/Home.json"
# → 204 No Content on success, 409 Conflict if someone else got there first
```

---

## Page Hierarchy

Wiki pages can form a tree. Set `parent_title` on create or update to slot a
page under another:

```bash
# Create Child_Page under Parent_Page
curl -X PUT \
  -H "X-Redmine-API-Key: $KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "wiki_page": {
      "text": "Child page content",
      "parent_title": "Parent_Page"
    }
  }' \
  "https://redmine.example.com/projects/myproject/wiki/Child_Page.json"
```

When deleting a parent page, choose how to handle its children with the
`todo` query param on `DELETE` (see Delete Wiki Page above).

---

## Attachments

### Include attachments in a fetch

```bash
curl -H "X-Redmine-API-Key: $KEY" \
  "https://redmine.example.com/projects/myproject/wiki/My_Page.json?include=attachments"
```

### Upload attachments with a page (two-step)

Redmine attachments are uploaded separately and then attached by token. To
attach a file to a wiki page in one round-trip-ish flow:

```bash
# Step 1 — upload the bytes; capture the returned token
TOKEN=$(curl -sX POST \
  -H "X-Redmine-API-Key: $KEY" \
  -H "Content-Type: application/octet-stream" \
  --data-binary @myfile.pdf \
  "https://redmine.example.com/uploads.json?filename=myfile.pdf" \
  | jq -r '.upload.token')

# Step 2 — create/update the page, referencing the token
curl -X PUT \
  -H "X-Redmine-API-Key: $KEY" \
  -H "Content-Type: application/json" \
  -d "{
    \"wiki_page\": {
      \"text\": \"Page with attachment\",
      \"uploads\": [{\"token\": \"$TOKEN\", \"filename\": \"myfile.pdf\"}]
    }
  }" \
  "https://redmine.example.com/projects/myproject/wiki/My_Page.json"
```

---

## Common Use Cases

### Export Wiki to Files

Export all wiki pages to local files:

```python
import os

def export_wiki(project_id, output_dir):
    # Get page list
    response = requests.get(
        f'{base_url}/projects/{project_id}/wiki/index.json',
        headers={'X-Redmine-API-Key': api_key}
    )
    pages = response.json()['wiki_pages']

    os.makedirs(output_dir, exist_ok=True)

    for page_info in pages:
        # Get page content
        page_response = requests.get(
            f'{base_url}/projects/{project_id}/wiki/{page_info["title"]}.json',
            headers={'X-Redmine-API-Key': api_key}
        )
        page = page_response.json()['wiki_page']

        # Save to file
        filename = f"{page['title'].replace('/', '_')}.md"
        with open(os.path.join(output_dir, filename), 'w') as f:
            f.write(page['text'])

        print(f"Exported: {page['title']}")

# Usage
export_wiki('myproject', './wiki_export')
```

### Create Documentation Structure

Create a documentation hierarchy:

```javascript
async function createDocStructure(projectId, pages) {
  for (const page of pages) {
    await client.put(
      `/projects/${projectId}/wiki/${page.title.replace(/ /g, '_')}.json`,
      {
        wiki_page: {
          text: page.content,
          parent_title: page.parent,
          comments: 'Initial creation'
        }
      }
    );
    console.log(`Created: ${page.title}`);
  }
}

// Usage
const docs = [
  { title: 'Home', content: '# Welcome\n\nProject documentation.', parent: null },
  { title: 'Installation', content: '# Installation\n\nHow to install.', parent: 'Home' },
  { title: 'Configuration', content: '# Configuration\n\nHow to configure.', parent: 'Home' }
];

await createDocStructure('myproject', docs);
```

---

## Permissions

| Permission | Description |
|------------|-------------|
| :view_wiki_pages | View wiki pages |
| :edit_wiki_pages | Edit wiki pages |
| :delete_wiki_pages | Delete wiki pages |
| :rename_wiki_pages | Rename wiki pages |
| :protect_wiki_pages | Protect/unprotect pages |

---

## Related Resources

- [Authentication](REST-API-Authentication) - API keys and auth methods
- [Projects API](REST-API-Projects) - Managing projects
- [Attachments API](REST-API-Attachments) - File attachments

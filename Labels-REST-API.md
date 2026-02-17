# Labels REST API

This API provides access to project labels. Labels are colored tags that can be assigned to issues.

## Listing labels

### GET /projects/:project_id/labels.:format

Returns a list of labels for the specified project.

**Parameters:**

* None

**Example:**

```
GET /projects/test-project/labels.json
```

**Response:**

```json
{
  "labels": [
    {
      "id": 1,
      "name": "Bug",
      "color": "#e74c3c",
      "text_color": "#FFFFFF",
      "project": {
        "id": 1,
        "name": "Test Project"
      },
      "created_on": "2026-02-17T00:00:00Z",
      "updated_on": "2026-02-17T00:00:00Z"
    },
    {
      "id": 2,
      "name": "Feature",
      "color": "#3498db",
      "text_color": "#FFFFFF",
      "project": {
        "id": 1,
        "name": "Test Project"
      },
      "created_on": "2026-02-17T00:00:00Z",
      "updated_on": "2026-02-17T00:00:00Z"
    }
  ]
}
```

## Showing a label

### GET /labels/:id.:format

Returns details for a specific label.

**Parameters:**

* None

**Example:**

```
GET /labels/1.json
```

**Response:**

```json
{
  "label": {
    "id": 1,
    "name": "Bug",
    "color": "#e74c3c",
    "text_color": "#FFFFFF",
    "project": {
      "id": 1,
      "name": "Test Project"
    },
    "created_on": "2026-02-17T00:00:00Z",
    "updated_on": "2026-02-17T00:00:00Z"
  }
}
```

## Creating a label

### POST /projects/:project_id/labels.:format

Creates a new label for the specified project.

**Parameters:**

* `label` (required): A hash containing:
  * `name` (required): Label name (max 64 characters)
  * `color` (optional): Hex color code (default: #0052CC)

**Example:**

```
POST /projects/test-project/labels.json
Content-Type: application/json

{
  "label": {
    "name": "Enhancement",
    "color": "#9b59b6"
  }
}
```

**Response:**

Returns HTTP 201 Created with the label details on success.

```json
{
  "label": {
    "id": 3,
    "name": "Enhancement",
    "color": "#9b59b6",
    "text_color": "#FFFFFF",
    "project": {
      "id": 1,
      "name": "Test Project"
    },
    "created_on": "2026-02-17T00:00:00Z",
    "updated_on": "2026-02-17T00:00:00Z"
  }
}
```

## Updating a label

### PUT /labels/:id.:format

Updates an existing label.

**Parameters:**

* `label` (required): A hash containing:
  * `name` (optional): Label name
  * `color` (optional): Hex color code

**Example:**

```
PUT /labels/1.json
Content-Type: application/json

{
  "label": {
    "name": "Critical Bug",
    "color": "#c0392b"
  }
}
```

**Response:**

Returns HTTP 204 No Content on success.

## Deleting a label

### DELETE /labels/:id.:format

Deletes a label. This also removes the label from all associated issues.

**Example:**

```
DELETE /labels/1.json
```

**Response:**

Returns HTTP 204 No Content on success.

## Assigning labels to issues

Labels can be assigned to issues using the Issues API. When creating or updating an issue, include `label_ids` in the request:

**Example:**

```
PUT /issues/1.json
Content-Type: application/json

{
  "issue": {
    "label_ids": [1, 2, 3]
  }
}
```

To remove all labels from an issue, pass an empty array:

```json
{
  "issue": {
    "label_ids": []
  }
}
```

## Issues with labels

When retrieving issues, labels are included in the response:

```json
{
  "issue": {
    "id": 1,
    "subject": "Test Issue",
    "labels": [
      {
        "id": 1,
        "name": "Bug",
        "color": "#e74c3c"
      },
      {
        "id": 2,
        "name": "Feature",
        "color": "#3498db"
      }
    ]
  }
}
```

## Permissions

* **View labels**: Requires "View issues" permission
* **Create/Update/Delete labels**: Requires "Manage labels" permission
* **Assign labels to issues**: Requires "Edit issues" permission

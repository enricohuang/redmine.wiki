# Issue Categories API

Issue categories allow you to organize issues within a project. Categories can have a default assignee for automatic issue assignment.

## Endpoints Overview

| Method | Path | Description |
|--------|------|-------------|
| GET | /projects/:project_id/issue_categories.json | List categories |
| GET | /issue_categories/:id.json | Get category |
| POST | /projects/:project_id/issue_categories.json | Create category |
| PUT | /issue_categories/:id.json | Update category |
| DELETE | /issue_categories/:id.json | Delete category |

---

## Issue Category Object

### Fields

| Field | Type | Description | Writable |
|-------|------|-------------|----------|
| id | integer | Unique identifier | No |
| project | object | `{id, name}` | No |
| name | string | Category name | Yes |
| assigned_to | object | `{id, name}` default assignee | Yes (assigned_to_id) |

---

## List Issue Categories

Returns all categories for a project.

### Request

`GET /projects/:project_id/issue_categories.json`

### Examples

**curl**
```bash
curl -H "X-Redmine-API-Key: YOUR_API_KEY" \
  "https://redmine.example.com/projects/myproject/issue_categories.json"
```

**Node.js**
```javascript
const response = await client.get('/projects/myproject/issue_categories.json');
const categories = response.data.issue_categories;

categories.forEach(cat => {
  console.log(`${cat.id}: ${cat.name}`);
});
```

**Python**
```python
response = requests.get(
    f"{base_url}/projects/myproject/issue_categories.json",
    headers={'X-Redmine-API-Key': api_key}
)

for cat in response.json()['issue_categories']:
    print(f"{cat['id']}: {cat['name']}")
```

### Response

```json
{
  "issue_categories": [
    {
      "id": 1,
      "project": {
        "id": 1,
        "name": "My Project"
      },
      "name": "Backend",
      "assigned_to": {
        "id": 5,
        "name": "John Smith"
      }
    },
    {
      "id": 2,
      "project": {
        "id": 1,
        "name": "My Project"
      },
      "name": "Frontend"
    },
    {
      "id": 3,
      "project": {
        "id": 1,
        "name": "My Project"
      },
      "name": "Documentation"
    }
  ],
  "total_count": 3
}
```

---

## Get Issue Category

Returns a single category.

### Request

`GET /issue_categories/:id.json`

### Examples

**curl**
```bash
curl -H "X-Redmine-API-Key: YOUR_API_KEY" \
  "https://redmine.example.com/issue_categories/1.json"
```

### Response

```json
{
  "issue_category": {
    "id": 1,
    "project": {
      "id": 1,
      "name": "My Project"
    },
    "name": "Backend",
    "assigned_to": {
      "id": 5,
      "name": "John Smith"
    }
  }
}
```

---

## Create Issue Category

Creates a new category in a project.

### Request

`POST /projects/:project_id/issue_categories.json`

### Request Body

```json
{
  "issue_category": {
    "name": "API Development",
    "assigned_to_id": 5
  }
}
```

### Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| name | string | Yes | Category name |
| assigned_to_id | integer | No | Default assignee user ID |

### Examples

**curl**
```bash
curl -X POST \
  -H "X-Redmine-API-Key: YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "issue_category": {
      "name": "API Development",
      "assigned_to_id": 5
    }
  }' \
  "https://redmine.example.com/projects/myproject/issue_categories.json"
```

**Node.js**
```javascript
const response = await client.post('/projects/myproject/issue_categories.json', {
  issue_category: {
    name: 'API Development',
    assigned_to_id: 5
  }
});

const category = response.data.issue_category;
console.log(`Created category: ${category.name}`);
```

**Python**
```python
response = requests.post(
    f"{base_url}/projects/myproject/issue_categories.json",
    headers={
        'X-Redmine-API-Key': api_key,
        'Content-Type': 'application/json'
    },
    json={
        'issue_category': {
            'name': 'API Development',
            'assigned_to_id': 5
        }
    }
)

category = response.json()['issue_category']
print(f"Created category: {category['name']}")
```

### Response

**201 Created**

```json
{
  "issue_category": {
    "id": 4,
    "project": {
      "id": 1,
      "name": "My Project"
    },
    "name": "API Development",
    "assigned_to": {
      "id": 5,
      "name": "John Smith"
    }
  }
}
```

---

## Update Issue Category

Updates an existing category.

### Request

`PUT /issue_categories/:id.json`

### Request Body

```json
{
  "issue_category": {
    "name": "Backend Services",
    "assigned_to_id": 6
  }
}
```

### Examples

**curl**
```bash
curl -X PUT \
  -H "X-Redmine-API-Key: YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"issue_category": {"name": "Backend Services"}}' \
  "https://redmine.example.com/issue_categories/1.json"
```

### Response

**204 No Content**

---

## Delete Issue Category

Deletes a category. Issues in this category can be reassigned.

### Request

`DELETE /issue_categories/:id.json`

### Query Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| reassign_to_id | integer | Reassign issues to this category ID |

### Examples

**curl**
```bash
# Delete and reassign issues to category 2
curl -X DELETE \
  -H "X-Redmine-API-Key: YOUR_API_KEY" \
  "https://redmine.example.com/issue_categories/1.json?reassign_to_id=2"

# Delete and leave issues without category
curl -X DELETE \
  -H "X-Redmine-API-Key: YOUR_API_KEY" \
  "https://redmine.example.com/issue_categories/1.json"
```

### Response

**204 No Content**

---

## Common Use Cases

### Setup Project Categories

Initialize categories for a new project:

```javascript
async function setupProjectCategories(projectId, categories) {
  const results = [];

  for (const cat of categories) {
    const response = await client.post(
      `/projects/${projectId}/issue_categories.json`,
      { issue_category: cat }
    );
    results.push(response.data.issue_category);
    console.log(`Created: ${cat.name}`);
  }

  return results;
}

// Usage
const categories = [
  { name: 'Backend', assigned_to_id: 5 },
  { name: 'Frontend', assigned_to_id: 6 },
  { name: 'DevOps', assigned_to_id: 7 },
  { name: 'Documentation' }
];

await setupProjectCategories('myproject', categories);
```

### Build Category Dropdown

Populate a category selector for issue forms:

```python
def get_category_options(project_id):
    response = requests.get(
        f'{base_url}/projects/{project_id}/issue_categories.json',
        headers={'X-Redmine-API-Key': api_key}
    )

    return [
        {'value': cat['id'], 'label': cat['name']}
        for cat in response.json()['issue_categories']
    ]

# Usage
options = get_category_options('myproject')
# [{'value': 1, 'label': 'Backend'}, ...]
```

### Find Category by Name

Look up a category ID for automation:

```javascript
async function findCategoryByName(projectId, name) {
  const response = await client.get(
    `/projects/${projectId}/issue_categories.json`
  );

  for (const cat of response.data.issue_categories) {
    if (cat.name.toLowerCase() === name.toLowerCase()) {
      return cat;
    }
  }

  return null;
}

// Usage
const backend = await findCategoryByName('myproject', 'Backend');
if (backend) {
  await client.post('/issues.json', {
    issue: {
      project_id: 'myproject',
      subject: 'API Bug',
      category_id: backend.id
    }
  });
}
```

---

## Permissions

Managing categories requires the **Manage categories** permission on the project.

---

## Related Resources

- [Authentication](REST-API-Authentication) - API keys and auth methods
- [Issues API](REST-API-Issues) - Using categories when creating issues
- [Projects API](REST-API-Projects) - Managing projects

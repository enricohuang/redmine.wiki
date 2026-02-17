# Memberships API

Memberships represent the relationship between users/groups and projects, including their assigned roles. This API allows you to manage project membership.

## Endpoints Overview

| Method | Path | Description |
|--------|------|-------------|
| GET | /projects/:project_id/memberships.json | List project members |
| GET | /memberships/:id.json | Get membership details |
| POST | /projects/:project_id/memberships.json | Add member to project |
| PUT | /memberships/:id.json | Update member roles |
| DELETE | /memberships/:id.json | Remove member |

---

## Membership Object

### Fields

| Field | Type | Description | Writable |
|-------|------|-------------|----------|
| id | integer | Unique identifier | No |
| project | object | `{id, name}` | No |
| user | object | `{id, name}` (if user member) | Yes (user_id) |
| group | object | `{id, name}` (if group member) | Yes (user_id) |
| roles | array | List of roles | Yes (role_ids) |

### Role Object

| Field | Type | Description |
|-------|------|-------------|
| id | integer | Role ID |
| name | string | Role name |
| inherited | boolean | True if inherited from group |

---

## List Memberships

Returns all members of a project.

### Request

`GET /projects/:project_id/memberships.json`

### Query Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| offset | integer | Pagination offset |
| limit | integer | Results per page |

### Examples

**curl**
```bash
curl -H "X-Redmine-API-Key: YOUR_API_KEY" \
  "https://redmine.example.com/projects/myproject/memberships.json"
```

**Node.js**
```javascript
const response = await client.get('/projects/myproject/memberships.json');
console.log(response.data.memberships);
```

**Python**
```python
response = requests.get(
    f"{base_url}/projects/myproject/memberships.json",
    headers={'X-Redmine-API-Key': api_key}
)
print(response.json()['memberships'])
```

### Response

```json
{
  "memberships": [
    {
      "id": 1,
      "project": {
        "id": 1,
        "name": "My Project"
      },
      "user": {
        "id": 3,
        "name": "Admin User"
      },
      "roles": [
        {"id": 1, "name": "Manager"}
      ]
    },
    {
      "id": 2,
      "project": {
        "id": 1,
        "name": "My Project"
      },
      "group": {
        "id": 5,
        "name": "Developers"
      },
      "roles": [
        {"id": 2, "name": "Developer"}
      ]
    },
    {
      "id": 3,
      "project": {
        "id": 1,
        "name": "My Project"
      },
      "user": {
        "id": 7,
        "name": "John Smith"
      },
      "roles": [
        {"id": 2, "name": "Developer", "inherited": true}
      ]
    }
  ],
  "total_count": 3,
  "offset": 0,
  "limit": 25
}
```

---

## Get Membership

Returns a single membership.

### Request

`GET /memberships/:id.json`

### Examples

**curl**
```bash
curl -H "X-Redmine-API-Key: YOUR_API_KEY" \
  "https://redmine.example.com/memberships/1.json"
```

### Response

```json
{
  "membership": {
    "id": 1,
    "project": {
      "id": 1,
      "name": "My Project"
    },
    "user": {
      "id": 3,
      "name": "Admin User"
    },
    "roles": [
      {"id": 1, "name": "Manager"}
    ]
  }
}
```

---

## Add Member

Adds a user or group to a project.

### Request

`POST /projects/:project_id/memberships.json`

### Request Body

```json
{
  "membership": {
    "user_id": 5,
    "role_ids": [2, 3]
  }
}
```

### Fields

| Field | Type | Description |
|-------|------|-------------|
| user_id | integer | User or group ID |
| role_ids | array | Array of role IDs |

### Examples

**curl**
```bash
curl -X POST \
  -H "X-Redmine-API-Key: YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "membership": {
      "user_id": 5,
      "role_ids": [2]
    }
  }' \
  "https://redmine.example.com/projects/myproject/memberships.json"
```

**Node.js**
```javascript
await client.post('/projects/myproject/memberships.json', {
  membership: {
    user_id: 5,
    role_ids: [2]
  }
});
console.log('Member added');
```

**Python**
```python
requests.post(
    f"{base_url}/projects/myproject/memberships.json",
    headers={
        'X-Redmine-API-Key': api_key,
        'Content-Type': 'application/json'
    },
    json={
        'membership': {
            'user_id': 5,
            'role_ids': [2]
        }
    }
)
```

### Response

**201 Created**

```json
{
  "membership": {
    "id": 5,
    "project": {
      "id": 1,
      "name": "My Project"
    },
    "user": {
      "id": 5,
      "name": "Jane Doe"
    },
    "roles": [
      {"id": 2, "name": "Developer"}
    ]
  }
}
```

---

## Update Membership

Updates the roles for a membership.

### Request

`PUT /memberships/:id.json`

### Request Body

```json
{
  "membership": {
    "role_ids": [1, 2]
  }
}
```

### Examples

**curl**
```bash
curl -X PUT \
  -H "X-Redmine-API-Key: YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"membership": {"role_ids": [1, 2]}}' \
  "https://redmine.example.com/memberships/5.json"
```

### Response

**204 No Content**

---

## Delete Membership

Removes a member from a project.

### Request

`DELETE /memberships/:id.json`

### Examples

**curl**
```bash
curl -X DELETE \
  -H "X-Redmine-API-Key: YOUR_API_KEY" \
  "https://redmine.example.com/memberships/5.json"
```

### Response

**204 No Content**

---

## Common Use Cases

### Add Team to Project

Add multiple users to a project:

```javascript
async function addTeamToProject(projectId, userIds, roleIds) {
  const results = [];

  for (const userId of userIds) {
    try {
      const response = await client.post(
        `/projects/${projectId}/memberships.json`,
        {
          membership: {
            user_id: userId,
            role_ids: roleIds
          }
        }
      );
      results.push({ userId, success: true, membershipId: response.data.membership.id });
    } catch (error) {
      results.push({ userId, success: false, error: error.message });
    }
  }

  return results;
}

// Usage
const results = await addTeamToProject('myproject', [5, 6, 7], [2]);
```

### Get All Project Members

Get complete member list with roles:

```python
def get_all_members(project_id):
    members = []
    offset = 0
    limit = 100

    while True:
        response = requests.get(
            f'{base_url}/projects/{project_id}/memberships.json',
            headers={'X-Redmine-API-Key': api_key},
            params={'offset': offset, 'limit': limit}
        )
        data = response.json()
        members.extend(data['memberships'])

        if len(members) >= data['total_count']:
            break
        offset += limit

    return members

# Usage
for member in get_all_members('myproject'):
    name = member.get('user', member.get('group', {})).get('name', 'Unknown')
    roles = ', '.join(r['name'] for r in member['roles'])
    print(f"{name}: {roles}")
```

---

## Permissions

Managing memberships requires the **Manage members** permission on the project.

---

## Related Resources

- [Authentication](REST-API-Authentication) - API keys and auth methods
- [Projects API](REST-API-Projects) - Managing projects
- [Users API](REST-API-Users) - Managing users
- [Groups API](REST-API-Groups) - Managing groups
- [Roles API](REST-API-Roles) - Available roles

# Groups API

Groups allow you to organize users and assign permissions collectively. This API allows administrators to manage user groups.

## Endpoints Overview

| Method | Path | Description |
|--------|------|-------------|
| GET | /groups.json | List groups |
| GET | /groups/:id.json | Get group details |
| POST | /groups.json | Create group |
| PUT | /groups/:id.json | Update group |
| DELETE | /groups/:id.json | Delete group |
| POST | /groups/:id/users.json | Add users to group |
| DELETE | /groups/:id/users/:user_id.json | Remove user from group |

---

## Group Object

### Fields

| Field | Type | Description | Writable |
|-------|------|-------------|----------|
| id | integer | Unique identifier | No |
| name | string | Group name | Yes |
| users | array | Group members (with include) | Yes (user_ids) |
| memberships | array | Project memberships (with include) | No |
| custom_fields | array | Custom field values | Yes |

### Include Options

| Include | Description |
|---------|-------------|
| users | Include group members |
| memberships | Include project memberships |

---

## List Groups

Returns all groups. Admin only.

### Request

`GET /groups.json`

### Examples

**curl**
```bash
curl -H "X-Redmine-API-Key: YOUR_API_KEY" \
  "https://redmine.example.com/groups.json"
```

**Node.js**
```javascript
const response = await client.get('/groups.json');
console.log(response.data.groups);
```

**Python**
```python
response = requests.get(
    f"{base_url}/groups.json",
    headers={'X-Redmine-API-Key': api_key}
)
print(response.json()['groups'])
```

### Response

```json
{
  "groups": [
    {
      "id": 5,
      "name": "Developers"
    },
    {
      "id": 6,
      "name": "QA Team"
    }
  ],
  "total_count": 2,
  "offset": 0,
  "limit": 25
}
```

---

## Get Group

Returns a group with optional members and memberships.

### Request

`GET /groups/:id.json`

### Query Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| include | string | Include: users, memberships |

### Examples

**curl**
```bash
# With members
curl -H "X-Redmine-API-Key: YOUR_API_KEY" \
  "https://redmine.example.com/groups/5.json?include=users"

# With project memberships
curl -H "X-Redmine-API-Key: YOUR_API_KEY" \
  "https://redmine.example.com/groups/5.json?include=memberships"

# Both
curl -H "X-Redmine-API-Key: YOUR_API_KEY" \
  "https://redmine.example.com/groups/5.json?include=users,memberships"
```

### Response

```json
{
  "group": {
    "id": 5,
    "name": "Developers",
    "users": [
      {"id": 5, "name": "John Smith"},
      {"id": 6, "name": "Jane Doe"}
    ],
    "memberships": [
      {
        "id": 10,
        "project": {"id": 1, "name": "My Project"},
        "roles": [{"id": 2, "name": "Developer"}]
      }
    ]
  }
}
```

---

## Create Group

Creates a new group. Admin only.

### Request

`POST /groups.json`

### Request Body

```json
{
  "group": {
    "name": "New Team",
    "user_ids": [5, 6, 7]
  }
}
```

### Fields

| Field | Type | Description |
|-------|------|-------------|
| name | string | Group name (required) |
| user_ids | array | Initial member user IDs |

### Examples

**curl**
```bash
curl -X POST \
  -H "X-Redmine-API-Key: YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "group": {
      "name": "Backend Team",
      "user_ids": [5, 6]
    }
  }' \
  "https://redmine.example.com/groups.json"
```

**Node.js**
```javascript
const response = await client.post('/groups.json', {
  group: {
    name: 'Backend Team',
    user_ids: [5, 6]
  }
});

const group = response.data.group;
console.log(`Created group #${group.id}: ${group.name}`);
```

**Python**
```python
response = requests.post(
    f"{base_url}/groups.json",
    headers={
        'X-Redmine-API-Key': api_key,
        'Content-Type': 'application/json'
    },
    json={
        'group': {
            'name': 'Backend Team',
            'user_ids': [5, 6]
        }
    }
)

group = response.json()['group']
print(f"Created group #{group['id']}: {group['name']}")
```

### Response

**201 Created**

```json
{
  "group": {
    "id": 10,
    "name": "Backend Team"
  }
}
```

---

## Update Group

Updates a group. Admin only.

### Request

`PUT /groups/:id.json`

### Request Body

```json
{
  "group": {
    "name": "Updated Name",
    "user_ids": [5, 6, 7, 8]
  }
}
```

### Examples

**curl**
```bash
curl -X PUT \
  -H "X-Redmine-API-Key: YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"group": {"name": "Senior Developers"}}' \
  "https://redmine.example.com/groups/5.json"
```

### Response

**204 No Content**

---

## Delete Group

Deletes a group. Admin only.

### Request

`DELETE /groups/:id.json`

### Examples

**curl**
```bash
curl -X DELETE \
  -H "X-Redmine-API-Key: YOUR_API_KEY" \
  "https://redmine.example.com/groups/5.json"
```

### Response

**204 No Content**

---

## Add Users to Group

Adds users to an existing group.

### Request

`POST /groups/:id/users.json`

### Request Body

```json
{
  "user_id": 5
}
```

Or multiple users:

```json
{
  "user_ids": [5, 6, 7]
}
```

### Examples

**curl**
```bash
# Single user
curl -X POST \
  -H "X-Redmine-API-Key: YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"user_id": 5}' \
  "https://redmine.example.com/groups/5/users.json"

# Multiple users
curl -X POST \
  -H "X-Redmine-API-Key: YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"user_ids": [5, 6, 7]}' \
  "https://redmine.example.com/groups/5/users.json"
```

### Response

**204 No Content**

---

## Remove User from Group

Removes a user from a group.

### Request

`DELETE /groups/:id/users/:user_id.json`

### Examples

**curl**
```bash
curl -X DELETE \
  -H "X-Redmine-API-Key: YOUR_API_KEY" \
  "https://redmine.example.com/groups/5/users/7.json"
```

### Response

**204 No Content**

---

## Common Use Cases

### Create Team with Members

Create a group and add to projects:

```javascript
async function createTeamWithProjects(teamName, userIds, projectIds, roleIds) {
  // Create group
  const groupResponse = await client.post('/groups.json', {
    group: {
      name: teamName,
      user_ids: userIds
    }
  });
  const group = groupResponse.data.group;
  console.log(`Created group: ${group.name}`);

  // Add to projects
  for (const projectId of projectIds) {
    await client.post(`/projects/${projectId}/memberships.json`, {
      membership: {
        user_id: group.id,  // Groups use the same user_id field
        role_ids: roleIds
      }
    });
    console.log(`Added to project: ${projectId}`);
  }

  return group;
}

// Usage
await createTeamWithProjects('DevOps', [5, 6], ['project-a', 'project-b'], [2]);
```

### Sync Group Members

Update group members to match a list:

```python
def sync_group_members(group_id, expected_user_ids):
    # Get current members
    response = requests.get(
        f'{base_url}/groups/{group_id}.json?include=users',
        headers={'X-Redmine-API-Key': api_key}
    )
    group = response.json()['group']
    current_ids = {u['id'] for u in group.get('users', [])}
    expected_ids = set(expected_user_ids)

    # Remove extra members
    for user_id in current_ids - expected_ids:
        requests.delete(
            f'{base_url}/groups/{group_id}/users/{user_id}.json',
            headers={'X-Redmine-API-Key': api_key}
        )
        print(f"Removed user {user_id}")

    # Add missing members
    to_add = list(expected_ids - current_ids)
    if to_add:
        requests.post(
            f'{base_url}/groups/{group_id}/users.json',
            headers={
                'X-Redmine-API-Key': api_key,
                'Content-Type': 'application/json'
            },
            json={'user_ids': to_add}
        )
        print(f"Added users: {to_add}")

# Usage
sync_group_members(5, [5, 6, 7, 8])
```

---

## Permissions

All group management endpoints require **Administrator** privileges.

---

## Related Resources

- [Authentication](REST-API-Authentication) - API keys and auth methods
- [Users API](REST-API-Users) - Managing users
- [Memberships API](REST-API-Memberships) - Project membership
- [Roles API](REST-API-Roles) - Available roles

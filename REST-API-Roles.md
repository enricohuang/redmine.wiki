# Roles API

Roles define permissions for project members. This read-only API returns available roles and their permissions.

## Endpoints Overview

| Method | Path | Description |
|--------|------|-------------|
| GET | /roles.json | List all roles |
| GET | /roles/:id.json | Get role with permissions |

---

## Role Object

### Basic Fields (List)

| Field | Type | Description |
|-------|------|-------------|
| id | integer | Unique identifier |
| name | string | Role name |

### Detailed Fields (Single Role)

| Field | Type | Description |
|-------|------|-------------|
| id | integer | Unique identifier |
| name | string | Role name |
| assignable | boolean | Can be assigned to project members |
| issues_visibility | string | Issue visibility level |
| time_entries_visibility | string | Time entry visibility level |
| users_visibility | string | User visibility level |
| permissions | array | List of permission names |

### Visibility Options

| Value | Description |
|-------|-------------|
| all | See all items |
| default | See items based on default rules |
| own | See only own items |

---

## List Roles

Returns all roles (names and IDs only).

### Request

`GET /roles.json`

### Examples

**curl**
```bash
curl -H "X-Redmine-API-Key: YOUR_API_KEY" \
  "https://redmine.example.com/roles.json"
```

**Node.js**
```javascript
const response = await client.get('/roles.json');
const roles = response.data.roles;

roles.forEach(role => {
  console.log(`${role.id}: ${role.name}`);
});
```

**Python**
```python
response = requests.get(
    f"{base_url}/roles.json",
    headers={'X-Redmine-API-Key': api_key}
)

for role in response.json()['roles']:
    print(f"{role['id']}: {role['name']}")
```

### Response

```json
{
  "roles": [
    {
      "id": 1,
      "name": "Manager"
    },
    {
      "id": 2,
      "name": "Developer"
    },
    {
      "id": 3,
      "name": "Reporter"
    }
  ]
}
```

---

## Get Role

Returns a single role with full details including permissions.

### Request

`GET /roles/:id.json`

### Examples

**curl**
```bash
curl -H "X-Redmine-API-Key: YOUR_API_KEY" \
  "https://redmine.example.com/roles/1.json"
```

**Node.js**
```javascript
const response = await client.get('/roles/1.json');
const role = response.data.role;

console.log(`Role: ${role.name}`);
console.log(`Assignable: ${role.assignable}`);
console.log(`Permissions: ${role.permissions.length}`);
```

**Python**
```python
response = requests.get(
    f"{base_url}/roles/1.json",
    headers={'X-Redmine-API-Key': api_key}
)

role = response.json()['role']
print(f"Role: {role['name']}")
print(f"Permissions: {len(role['permissions'])}")
```

### Response

```json
{
  "role": {
    "id": 1,
    "name": "Manager",
    "assignable": true,
    "issues_visibility": "all",
    "time_entries_visibility": "all",
    "users_visibility": "all",
    "permissions": [
      "add_project",
      "edit_project",
      "close_project",
      "delete_project",
      "manage_members",
      "manage_versions",
      "view_issues",
      "add_issues",
      "edit_issues",
      "delete_issues",
      "manage_issue_relations",
      "add_issue_notes",
      "view_time_entries",
      "log_time",
      "edit_time_entries",
      "view_wiki_pages",
      "edit_wiki_pages",
      "delete_wiki_pages"
    ]
  }
}
```

---

## Common Permissions

### Issue Permissions

| Permission | Description |
|------------|-------------|
| view_issues | View issues |
| add_issues | Create issues |
| edit_issues | Edit issues |
| copy_issues | Copy issues |
| delete_issues | Delete issues |
| manage_issue_relations | Manage related issues |
| manage_subtasks | Manage subtasks |
| add_issue_notes | Add notes/comments |
| set_issues_private | Set issue visibility |
| set_notes_private | Set note visibility |
| view_private_notes | View private notes |

### Time Tracking Permissions

| Permission | Description |
|------------|-------------|
| view_time_entries | View time logs |
| log_time | Log time |
| edit_time_entries | Edit time entries |
| delete_time_entries | Delete time entries |
| import_time_entries | Import time entries |

### Wiki Permissions

| Permission | Description |
|------------|-------------|
| view_wiki_pages | View wiki |
| edit_wiki_pages | Edit wiki pages |
| delete_wiki_pages | Delete wiki pages |
| rename_wiki_pages | Rename wiki pages |
| protect_wiki_pages | Protect/unprotect pages |
| manage_wiki | Manage wiki settings |

### Project Permissions

| Permission | Description |
|------------|-------------|
| add_project | Create subprojects |
| edit_project | Edit project settings |
| close_project | Close/reopen project |
| delete_project | Delete project |
| manage_members | Manage project members |
| manage_versions | Manage versions |
| manage_categories | Manage issue categories |

---

## Common Use Cases

### Build Role Selector for Membership

Create a role dropdown when adding project members:

```javascript
async function getRoleOptions() {
  const response = await client.get('/roles.json');
  return response.data.roles.map(r => ({
    value: r.id,
    label: r.name
  }));
}

// Usage when adding member
const roles = await getRoleOptions();
// [{ value: 1, label: 'Manager' }, { value: 2, label: 'Developer' }, ...]
```

### Check Role Permissions

Verify if a role has specific permissions:

```python
def role_has_permission(role_id, permission):
    response = requests.get(
        f'{base_url}/roles/{role_id}.json',
        headers={'X-Redmine-API-Key': api_key}
    )

    role = response.json()['role']
    return permission in role.get('permissions', [])

# Usage
if role_has_permission(2, 'edit_issues'):
    print("Developers can edit issues")
else:
    print("Developers cannot edit issues")
```

### Compare Role Permissions

Find permissions unique to a role:

```javascript
async function compareRoles(roleId1, roleId2) {
  const [resp1, resp2] = await Promise.all([
    client.get(`/roles/${roleId1}.json`),
    client.get(`/roles/${roleId2}.json`)
  ]);

  const perms1 = new Set(resp1.data.role.permissions);
  const perms2 = new Set(resp2.data.role.permissions);

  return {
    onlyIn1: [...perms1].filter(p => !perms2.has(p)),
    onlyIn2: [...perms2].filter(p => !perms1.has(p)),
    inBoth: [...perms1].filter(p => perms2.has(p))
  };
}

// Usage
const diff = await compareRoles(1, 2); // Manager vs Developer
console.log('Manager only:', diff.onlyIn1);
console.log('Developer only:', diff.onlyIn2);
```

### Get Assignable Roles

Filter roles that can be assigned to members:

```python
def get_assignable_roles():
    response = requests.get(
        f'{base_url}/roles.json',
        headers={'X-Redmine-API-Key': api_key}
    )

    assignable = []
    for role in response.json()['roles']:
        # Get full role details
        detail_response = requests.get(
            f'{base_url}/roles/{role["id"]}.json',
            headers={'X-Redmine-API-Key': api_key}
        )
        detail = detail_response.json()['role']

        if detail.get('assignable', True):
            assignable.append(detail)

    return assignable
```

---

## Notes

- Roles are **read-only** via the API; configuration is done in Redmine admin
- Use role IDs when creating/updating project memberships
- The list endpoint returns only id and name; use single role endpoint for permissions
- Built-in roles (Non member, Anonymous) may not appear in the list
- Permissions are symbols like `:view_issues` stored as strings without the colon

---

## Related Resources

- [Authentication](REST-API-Authentication) - API keys and auth methods
- [Memberships API](REST-API-Memberships) - Assigning roles to members
- [Groups API](REST-API-Groups) - Group membership management

# Users API

Users represent individual accounts in Redmine. This API allows administrators to manage user accounts and all users to view profile information.

## Endpoints Overview

| Method | Path | Description | Permission |
|--------|------|-------------|------------|
| GET | /users.json | List users | Admin |
| GET | /users/:id.json | Get a specific user | Varies |
| GET | /users/current.json | Get current user | Logged in |
| POST | /users.json | Create a new user | Admin |
| PUT | /users/:id.json | Update a user | Admin |
| DELETE | /users/:id.json | Delete a user | Admin |

---

## User Object

### Core Fields

| Field | Type | Description | Visibility |
|-------|------|-------------|------------|
| id | integer | Unique identifier | All |
| login | string | Username (unique) | All |
| firstname | string | First name | All |
| lastname | string | Last name | All |
| mail | string | Email address | Admin/Self |
| admin | boolean | Administrator flag | Admin/Self |
| status | integer | Account status | Admin |
| created_on | datetime | Creation timestamp | All |
| updated_on | datetime | Last update timestamp | All |
| last_login_on | datetime | Last login timestamp | All |
| passwd_changed_on | datetime | Password change timestamp | All |
| twofa_scheme | string | 2FA scheme (totp or null) | Admin/Self |
| api_key | string | User's API key | Admin/Self |
| avatar_url | string | Gravatar URL (if enabled) | All |

### Status Codes

| Code | Name | Description |
|------|------|-------------|
| 1 | Active | Normal active account |
| 2 | Registered | Awaiting activation |
| 3 | Locked | Account locked/disabled |

### Include Options

| Include | Type | Description | Permission |
|---------|------|-------------|------------|
| groups | array | User's group memberships | Admin |
| memberships | array | Project memberships with roles | Admin |
| auth_source | object | Authentication source (LDAP) | Admin |

---

## List Users

Returns a paginated list of users. Admin only.

### Request

`GET /users.json`

### Query Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| offset | integer | 0 | Pagination offset |
| limit | integer | 25 | Results per page (max: 100) |
| status | integer | - | Filter: 1=active, 2=registered, 3=locked |
| name | string | - | Filter by name/login (contains) |
| group_id | integer | - | Filter by group membership |
| include | string | - | Comma-separated: groups, memberships |

### Examples

#### Basic List

**curl**
```bash
curl -H "X-Redmine-API-Key: YOUR_API_KEY" \
  "https://redmine.example.com/users.json"
```

**Node.js**
```javascript
const axios = require('axios');

const client = axios.create({
  baseURL: process.env.REDMINE_URL,
  headers: { 'X-Redmine-API-Key': process.env.REDMINE_API_KEY }
});

const response = await client.get('/users.json');
console.log(response.data.users);
```

**Python**
```python
import requests
import os

response = requests.get(
    f"{os.environ['REDMINE_URL']}/users.json",
    headers={'X-Redmine-API-Key': os.environ['REDMINE_API_KEY']}
)
print(response.json()['users'])
```

#### Filter by Status

```bash
# Active users only
curl -H "X-Redmine-API-Key: YOUR_API_KEY" \
  "https://redmine.example.com/users.json?status=1"

# Locked users
curl -H "X-Redmine-API-Key: YOUR_API_KEY" \
  "https://redmine.example.com/users.json?status=3"
```

#### Filter by Name

```bash
curl -H "X-Redmine-API-Key: YOUR_API_KEY" \
  "https://redmine.example.com/users.json?name=john"
```

#### Filter by Group

```bash
curl -H "X-Redmine-API-Key: YOUR_API_KEY" \
  "https://redmine.example.com/users.json?group_id=5"
```

### Response

```json
{
  "users": [
    {
      "id": 3,
      "login": "admin",
      "admin": true,
      "firstname": "Admin",
      "lastname": "User",
      "mail": "admin@example.com",
      "created_on": "2026-02-16T05:14:27Z",
      "updated_on": "2026-02-16T05:14:27Z",
      "last_login_on": "2026-02-17T04:35:11Z",
      "passwd_changed_on": "2026-02-16T05:14:27Z",
      "twofa_scheme": null,
      "status": 1
    }
  ],
  "total_count": 1,
  "offset": 0,
  "limit": 25
}
```

---

## Get User

Returns a single user by ID.

### Request

`GET /users/:id.json`

### Field Visibility

Different fields are visible depending on who is viewing:

| Viewer | Visible Fields |
|--------|----------------|
| Admin | All fields including status, api_key, groups |
| Self | Most fields including api_key, admin, twofa_scheme |
| Others | Basic fields (mail hidden if user preference set) |

### Query Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| include | string | Comma-separated: groups, memberships |

### Examples

#### Basic Get

**curl**
```bash
curl -H "X-Redmine-API-Key: YOUR_API_KEY" \
  "https://redmine.example.com/users/3.json"
```

**Node.js**
```javascript
const response = await client.get('/users/3.json');
const user = response.data.user;
console.log(`${user.firstname} ${user.lastname} (${user.login})`);
```

**Python**
```python
response = requests.get(
    f"{base_url}/users/3.json",
    headers={'X-Redmine-API-Key': api_key}
)
user = response.json()['user']
print(f"{user['firstname']} {user['lastname']} ({user['login']})")
```

#### With Groups and Memberships

```bash
curl -H "X-Redmine-API-Key: YOUR_API_KEY" \
  "https://redmine.example.com/users/3.json?include=groups,memberships"
```

### Response

```json
{
  "user": {
    "id": 3,
    "login": "admin",
    "admin": true,
    "firstname": "Admin",
    "lastname": "User",
    "mail": "admin@example.com",
    "created_on": "2026-02-16T05:14:27Z",
    "updated_on": "2026-02-16T05:14:27Z",
    "last_login_on": "2026-02-17T04:35:11Z",
    "passwd_changed_on": "2026-02-16T05:14:27Z",
    "twofa_scheme": null,
    "api_key": "ae2fbbe9e84a8c2b6a197a3141857ac5c0cf0a93",
    "status": 1,
    "groups": [
      {"id": 5, "name": "Developers"}
    ],
    "memberships": [
      {
        "id": 1,
        "project": {"id": 1, "name": "Test Project"},
        "roles": [
          {"id": 1, "name": "Manager"},
          {"id": 2, "name": "Developer", "inherited": true}
        ]
      }
    ]
  }
}
```

---

## Get Current User

Returns the currently authenticated user. Useful for verifying authentication and retrieving your own API key.

### Request

`GET /users/current.json`

### Examples

**curl**
```bash
curl -H "X-Redmine-API-Key: YOUR_API_KEY" \
  "https://redmine.example.com/users/current.json"
```

**Node.js**
```javascript
const response = await client.get('/users/current.json');
const me = response.data.user;
console.log(`Logged in as: ${me.login}`);
console.log(`API Key: ${me.api_key}`);
```

**Python**
```python
response = requests.get(
    f"{base_url}/users/current.json",
    headers={'X-Redmine-API-Key': api_key}
)
me = response.json()['user']
print(f"Logged in as: {me['login']}")
```

### Response

```json
{
  "user": {
    "id": 3,
    "login": "admin",
    "admin": true,
    "firstname": "Admin",
    "lastname": "User",
    "mail": "admin@example.com",
    "created_on": "2026-02-16T05:14:27Z",
    "updated_on": "2026-02-16T05:14:27Z",
    "last_login_on": "2026-02-17T04:35:11Z",
    "passwd_changed_on": "2026-02-16T05:14:27Z",
    "twofa_scheme": null,
    "api_key": "ae2fbbe9e84a8c2b6a197a3141857ac5c0cf0a93",
    "status": 1
  }
}
```

---

## Create User

Creates a new user account. Admin only.

### Request

`POST /users.json`

### Request Body

```json
{
  "user": {
    "login": "jsmith",
    "firstname": "John",
    "lastname": "Smith",
    "mail": "jsmith@example.com",
    "password": "SecurePass123!",
    "password_confirmation": "SecurePass123!",
    "admin": false,
    "must_change_passwd": false,
    "mail_notification": "only_my_events",
    "language": "en",
    "custom_field_values": {
      "1": "value"
    }
  },
  "send_information": true
}
```

### Required Fields

| Field | Type | Description |
|-------|------|-------------|
| login | string | Username (unique, alphanumeric) |
| firstname | string | First name |
| lastname | string | Last name |
| mail | string | Valid email address |
| password | string | Password (unless generate_password or auth_source_id) |

### Optional Fields

| Field | Type | Description |
|-------|------|-------------|
| password_confirmation | string | Must match password |
| generate_password | boolean | Auto-generate password |
| auth_source_id | integer | LDAP auth source ID (no password needed) |
| admin | boolean | Administrator flag (default: false) |
| status | integer | Account status (default: 1 active) |
| must_change_passwd | boolean | Force password change on login |
| mail_notification | string | Notification setting |
| language | string | UI language code |
| custom_field_values | object | Custom field values by ID |

### send_information Parameter

When `true`, sends an email to the user with their login credentials.

### Examples

#### Create with Password

**curl**
```bash
curl -X POST \
  -H "X-Redmine-API-Key: YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "user": {
      "login": "jsmith",
      "firstname": "John",
      "lastname": "Smith",
      "mail": "jsmith@example.com",
      "password": "SecurePass123!",
      "password_confirmation": "SecurePass123!"
    }
  }' \
  "https://redmine.example.com/users.json"
```

**Node.js**
```javascript
const response = await client.post('/users.json', {
  user: {
    login: 'jsmith',
    firstname: 'John',
    lastname: 'Smith',
    mail: 'jsmith@example.com',
    password: 'SecurePass123!',
    password_confirmation: 'SecurePass123!'
  }
});

const user = response.data.user;
console.log(`Created user #${user.id}: ${user.login}`);
```

**Python**
```python
response = requests.post(
    f"{base_url}/users.json",
    headers={
        'X-Redmine-API-Key': api_key,
        'Content-Type': 'application/json'
    },
    json={
        'user': {
            'login': 'jsmith',
            'firstname': 'John',
            'lastname': 'Smith',
            'mail': 'jsmith@example.com',
            'password': 'SecurePass123!',
            'password_confirmation': 'SecurePass123!'
        }
    }
)

user = response.json()['user']
print(f"Created user #{user['id']}: {user['login']}")
```

#### Create with Generated Password

```bash
curl -X POST \
  -H "X-Redmine-API-Key: YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "user": {
      "login": "jsmith",
      "firstname": "John",
      "lastname": "Smith",
      "mail": "jsmith@example.com",
      "generate_password": true
    },
    "send_information": true
  }' \
  "https://redmine.example.com/users.json"
```

#### Create LDAP User

```bash
curl -X POST \
  -H "X-Redmine-API-Key: YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "user": {
      "login": "jsmith",
      "firstname": "John",
      "lastname": "Smith",
      "mail": "jsmith@example.com",
      "auth_source_id": 1
    }
  }' \
  "https://redmine.example.com/users.json"
```

### Response

**201 Created**

```json
{
  "user": {
    "id": 4,
    "login": "jsmith",
    "admin": false,
    "firstname": "John",
    "lastname": "Smith",
    "mail": "jsmith@example.com",
    "created_on": "2026-02-17T10:00:00Z",
    "updated_on": "2026-02-17T10:00:00Z",
    "last_login_on": null,
    "passwd_changed_on": "2026-02-17T10:00:00Z",
    "twofa_scheme": null,
    "status": 1
  }
}
```

### Error Response

**422 Unprocessable Entity**

```json
{
  "errors": [
    "Login has already been taken",
    "Email is invalid",
    "Password is too short (minimum is 8 characters)"
  ]
}
```

---

## Update User

Updates an existing user. Admin only.

### Request

`PUT /users/:id.json`

### Request Body

Only include fields you want to change:

```json
{
  "user": {
    "firstname": "Jonathan",
    "lastname": "Smith",
    "mail": "jonathan.smith@example.com",
    "status": 1,
    "admin": false,
    "group_ids": [1, 2]
  }
}
```

### Updatable Fields

| Field | Type | Description |
|-------|------|-------------|
| login | string | Can change username (admin) |
| firstname | string | First name |
| lastname | string | Last name |
| mail | string | Email address |
| password | string | New password |
| password_confirmation | string | Confirm new password |
| admin | boolean | Administrator flag |
| status | integer | Account status (1, 2, 3) |
| must_change_passwd | boolean | Force password change |
| mail_notification | string | Notification setting |
| language | string | UI language |
| group_ids | array | Set group memberships |
| custom_field_values | object | Custom field values |

### Examples

#### Update Profile

**curl**
```bash
curl -X PUT \
  -H "X-Redmine-API-Key: YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "user": {
      "firstname": "Jonathan",
      "mail": "jonathan.smith@example.com"
    }
  }' \
  "https://redmine.example.com/users/4.json"
```

**Node.js**
```javascript
await client.put('/users/4.json', {
  user: {
    firstname: 'Jonathan',
    mail: 'jonathan.smith@example.com'
  }
});
console.log('User updated');
```

**Python**
```python
response = requests.put(
    f"{base_url}/users/4.json",
    headers={
        'X-Redmine-API-Key': api_key,
        'Content-Type': 'application/json'
    },
    json={
        'user': {
            'firstname': 'Jonathan',
            'mail': 'jonathan.smith@example.com'
        }
    }
)
if response.status_code == 204:
    print('User updated')
```

#### Change Password

```bash
curl -X PUT \
  -H "X-Redmine-API-Key: YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "user": {
      "password": "NewSecurePass456!",
      "password_confirmation": "NewSecurePass456!",
      "must_change_passwd": false
    }
  }' \
  "https://redmine.example.com/users/4.json"
```

#### Lock User

```bash
curl -X PUT \
  -H "X-Redmine-API-Key: YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"user": {"status": 3}}' \
  "https://redmine.example.com/users/4.json"
```

#### Unlock User

```bash
curl -X PUT \
  -H "X-Redmine-API-Key: YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"user": {"status": 1}}' \
  "https://redmine.example.com/users/4.json"
```

#### Update Group Memberships

```bash
curl -X PUT \
  -H "X-Redmine-API-Key: YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"user": {"group_ids": [1, 2, 3]}}' \
  "https://redmine.example.com/users/4.json"
```

### Response

**204 No Content** - Success (no body)

---

## Delete User

Deletes a user account. Admin only.

### Request

`DELETE /users/:id.json`

### Examples

**curl**
```bash
curl -X DELETE \
  -H "X-Redmine-API-Key: YOUR_API_KEY" \
  "https://redmine.example.com/users/4.json"
```

**Node.js**
```javascript
await client.delete('/users/4.json');
console.log('User deleted');
```

**Python**
```python
response = requests.delete(
    f"{base_url}/users/4.json",
    headers={'X-Redmine-API-Key': api_key}
)
if response.status_code == 204:
    print('User deleted')
```

### Response

**204 No Content** - Success

### Considerations

- Cannot delete the last admin user
- Consider **locking** instead of deleting to preserve issue history
- Deleted users' issues and comments remain but show "Anonymous"

---

## Mail Notification Options

For the `mail_notification` field:

| Value | Description |
|-------|-------------|
| all | All events on all my projects |
| selected | Only events on selected projects |
| only_my_events | Only events I participate in |
| only_assigned | Only when I'm assigned to an issue |
| only_owner | Only when I'm the author |
| none | No email notifications |

---

## Common Use Cases

### Verify API Key

Check if an API key is valid and get user info:

```javascript
async function verifyApiKey(apiKey) {
  try {
    const response = await axios.get(
      `${process.env.REDMINE_URL}/users/current.json`,
      { headers: { 'X-Redmine-API-Key': apiKey } }
    );

    const user = response.data.user;
    return {
      valid: true,
      userId: user.id,
      login: user.login,
      admin: user.admin || false
    };
  } catch (error) {
    return { valid: false };
  }
}

// Usage
const result = await verifyApiKey('some-api-key');
if (result.valid) {
  console.log(`Valid key for user: ${result.login}`);
}
```

### Bulk User Creation

Create multiple users from a list:

```python
def create_users_bulk(users_data):
    """Create multiple users from a list of dicts."""
    results = []

    for data in users_data:
        response = requests.post(
            f'{base_url}/users.json',
            headers={
                'X-Redmine-API-Key': api_key,
                'Content-Type': 'application/json'
            },
            json={
                'user': {
                    'login': data['username'],
                    'firstname': data['first_name'],
                    'lastname': data['last_name'],
                    'mail': data['email'],
                    'generate_password': True
                },
                'send_information': True
            }
        )

        if response.status_code == 201:
            user = response.json()['user']
            results.append({
                'login': data['username'],
                'success': True,
                'id': user['id']
            })
        else:
            results.append({
                'login': data['username'],
                'success': False,
                'errors': response.json().get('errors', [])
            })

    return results

# Usage
users = [
    {'username': 'alice', 'first_name': 'Alice', 'last_name': 'Smith', 'email': 'alice@example.com'},
    {'username': 'bob', 'first_name': 'Bob', 'last_name': 'Jones', 'email': 'bob@example.com'}
]
results = create_users_bulk(users)
```

### Lock Inactive Users

Automatically lock users who haven't logged in recently:

```javascript
async function lockInactiveUsers(daysThreshold) {
  const cutoffDate = new Date();
  cutoffDate.setDate(cutoffDate.getDate() - daysThreshold);

  // Get all active users
  const response = await client.get('/users.json', {
    params: { status: 1, limit: 100 }
  });

  const usersToLock = response.data.users.filter(user => {
    // Lock if never logged in or last login before cutoff
    if (!user.last_login_on) return true;
    return new Date(user.last_login_on) < cutoffDate;
  });

  const locked = [];
  for (const user of usersToLock) {
    // Don't lock admins
    if (user.admin) continue;

    await client.put(`/users/${user.id}.json`, {
      user: { status: 3 }
    });
    locked.push(user.login);
    console.log(`Locked: ${user.login}`);
  }

  return locked;
}

// Lock users inactive for 90 days
const lockedUsers = await lockInactiveUsers(90);
console.log(`Locked ${lockedUsers.length} users`);
```

### Sync Users from External System

Import or sync users from an external directory:

```python
def sync_external_users(external_users):
    """Sync users from external system (e.g., HR database)."""
    results = {'created': [], 'updated': [], 'errors': []}

    for ext_user in external_users:
        # Check if user exists
        response = requests.get(
            f'{base_url}/users.json',
            headers={'X-Redmine-API-Key': api_key},
            params={'name': ext_user['employee_id']}
        )

        existing = [u for u in response.json()['users']
                   if u['login'] == ext_user['employee_id']]

        user_data = {
            'login': ext_user['employee_id'],
            'firstname': ext_user['first_name'],
            'lastname': ext_user['last_name'],
            'mail': ext_user['email']
        }

        if existing:
            # Update existing user
            user_id = existing[0]['id']
            resp = requests.put(
                f'{base_url}/users/{user_id}.json',
                headers={
                    'X-Redmine-API-Key': api_key,
                    'Content-Type': 'application/json'
                },
                json={'user': user_data}
            )
            if resp.status_code == 204:
                results['updated'].append(ext_user['employee_id'])
        else:
            # Create new user
            user_data['generate_password'] = True
            resp = requests.post(
                f'{base_url}/users.json',
                headers={
                    'X-Redmine-API-Key': api_key,
                    'Content-Type': 'application/json'
                },
                json={'user': user_data, 'send_information': True}
            )
            if resp.status_code == 201:
                results['created'].append(ext_user['employee_id'])
            else:
                results['errors'].append({
                    'login': ext_user['employee_id'],
                    'errors': resp.json().get('errors', [])
                })

    return results
```

### Get All Users with Memberships

Fetch all users with their project memberships:

```javascript
async function getAllUsersWithMemberships() {
  const allUsers = [];
  let offset = 0;
  const limit = 100;

  while (true) {
    const response = await client.get('/users.json', {
      params: { offset, limit, include: 'memberships' }
    });

    allUsers.push(...response.data.users);

    if (allUsers.length >= response.data.total_count) {
      break;
    }
    offset += limit;
  }

  return allUsers;
}

// Usage
const users = await getAllUsersWithMemberships();
users.forEach(user => {
  const projects = user.memberships?.map(m => m.project.name) || [];
  console.log(`${user.login}: ${projects.join(', ') || 'No projects'}`);
});
```

---

## Related Resources

- [Authentication](REST-API-Authentication) - API keys and auth methods
- [Pagination](REST-API-Pagination) - Navigating large result sets
- [Error Handling](REST-API-Errors) - HTTP status codes and errors
- [Groups API](REST-API-Groups) - Managing user groups
- [Memberships API](REST-API-Memberships) - Project membership management

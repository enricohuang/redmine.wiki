# My Account API

The My Account API provides access to the current user's profile information, including their API key.

## Endpoints Overview

| Method | Path | Description |
|--------|------|-------------|
| GET | /my/account.json | Get current user profile |
| GET | /users/current.json | Get current user (alternative) |

---

## Account Object

### Fields

| Field | Type | Description |
|-------|------|-------------|
| id | integer | User ID |
| login | string | Username |
| admin | boolean | Is administrator |
| firstname | string | First name |
| lastname | string | Last name |
| mail | string | Email address |
| created_on | datetime | Account creation date |
| last_login_on | datetime | Last login timestamp |
| api_key | string | User's API key |
| custom_fields | array | Custom field values |

---

## Get Current User

Returns the current user's profile information.

### Request

`GET /my/account.json`

### Examples

**curl**
```bash
curl -H "X-Redmine-API-Key: YOUR_API_KEY" \
  "https://redmine.example.com/my/account.json"

# Or using Basic Auth
curl -u username:password \
  "https://redmine.example.com/my/account.json"
```

**Node.js**
```javascript
const response = await client.get('/my/account.json');
const user = response.data.user;

console.log(`Logged in as: ${user.firstname} ${user.lastname}`);
console.log(`Email: ${user.mail}`);
console.log(`Admin: ${user.admin ? 'Yes' : 'No'}`);
```

**Python**
```python
response = requests.get(
    f"{base_url}/my/account.json",
    headers={'X-Redmine-API-Key': api_key}
)

user = response.json()['user']
print(f"Logged in as: {user['firstname']} {user['lastname']}")
print(f"Email: {user['mail']}")
print(f"API Key: {user['api_key']}")
```

### Response

```json
{
  "user": {
    "id": 5,
    "login": "jsmith",
    "admin": false,
    "firstname": "John",
    "lastname": "Smith",
    "mail": "john.smith@example.com",
    "created_on": "2025-01-15T10:00:00Z",
    "last_login_on": "2026-02-17T08:30:00Z",
    "api_key": "abc123def456...",
    "custom_fields": [
      {
        "id": 3,
        "name": "Department",
        "value": "Engineering"
      }
    ]
  }
}
```

---

## Alternative: Users Current

The `/users/current.json` endpoint returns similar information:

### Request

`GET /users/current.json`

### Examples

**curl**
```bash
curl -H "X-Redmine-API-Key: YOUR_API_KEY" \
  "https://redmine.example.com/users/current.json"
```

This endpoint behaves the same as `/my/account.json` and returns the current user's profile.

---

## Common Use Cases

### Verify API Key

Check if an API key is valid:

```javascript
async function verifyApiKey(apiKey) {
  try {
    const response = await axios.get(`${baseUrl}/my/account.json`, {
      headers: { 'X-Redmine-API-Key': apiKey }
    });

    return {
      valid: true,
      user: response.data.user
    };
  } catch (error) {
    return {
      valid: false,
      error: error.response?.status === 401 ? 'Invalid API key' : error.message
    };
  }
}

// Usage
const result = await verifyApiKey('abc123...');
if (result.valid) {
  console.log(`API key belongs to: ${result.user.login}`);
} else {
  console.log(`Error: ${result.error}`);
}
```

### Get Current User Info

Retrieve information about the authenticated user:

```python
def get_current_user():
    """Get the current user's information."""
    response = requests.get(
        f'{base_url}/my/account.json',
        headers={'X-Redmine-API-Key': api_key}
    )

    if response.status_code == 200:
        return response.json()['user']
    else:
        raise Exception(f"Failed to get user: {response.status_code}")

# Usage
user = get_current_user()
print(f"User ID: {user['id']}")
print(f"Name: {user['firstname']} {user['lastname']}")
print(f"Is Admin: {user['admin']}")
```

### Check Admin Status

Verify if the current user has admin privileges:

```javascript
async function isCurrentUserAdmin() {
  const response = await client.get('/my/account.json');
  return response.data.user.admin === true;
}

// Usage
if (await isCurrentUserAdmin()) {
  console.log('User has admin privileges');
  // Show admin features
} else {
  console.log('User is not an admin');
  // Show regular features
}
```

### Get API Key from Session

Retrieve the API key using session authentication:

```python
def get_api_key_from_session(username, password):
    """
    Get API key using Basic Auth credentials.
    Useful for initial setup or key retrieval.
    """
    response = requests.get(
        f'{base_url}/my/account.json',
        auth=(username, password)
    )

    if response.status_code == 200:
        return response.json()['user']['api_key']
    else:
        raise Exception("Invalid credentials")

# Usage
api_key = get_api_key_from_session('jsmith', 'password123')
print(f"Your API key: {api_key}")
```

### Build User Profile Display

Show user information in your application:

```javascript
async function getUserProfile() {
  const response = await client.get('/my/account.json');
  const user = response.data.user;

  return {
    id: user.id,
    name: `${user.firstname} ${user.lastname}`,
    email: user.mail,
    username: user.login,
    isAdmin: user.admin,
    memberSince: new Date(user.created_on),
    lastLogin: user.last_login_on ? new Date(user.last_login_on) : null,
    customFields: user.custom_fields?.reduce((acc, cf) => {
      acc[cf.name] = cf.value;
      return acc;
    }, {}) || {}
  };
}

// Usage
const profile = await getUserProfile();
console.log(`Welcome, ${profile.name}!`);
console.log(`Member since: ${profile.memberSince.toLocaleDateString()}`);
if (profile.customFields.Department) {
  console.log(`Department: ${profile.customFields.Department}`);
}
```

---

## Notes

- This endpoint returns the user associated with the API key or Basic Auth credentials
- The `api_key` field is included in the response (useful for key retrieval)
- Custom fields are included if they are visible to the user
- For user management (create, update, delete), use the [Users API](REST-API-Users)

---

## Related Resources

- [Authentication](REST-API-Authentication) - API keys and auth methods
- [Users API](REST-API-Users) - User management (admin)

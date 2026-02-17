# Authentication

All API requests require authentication. This page covers the available methods and best practices.

## Methods

### API Key (Recommended)

The API key is the recommended authentication method. It's a 40-character token unique to each user.

#### Via HTTP Header

```bash
curl -H "X-Redmine-API-Key: YOUR_API_KEY" \
  https://redmine.example.com/issues.json
```

**Node.js**
```javascript
const axios = require('axios');

const client = axios.create({
  baseURL: 'https://redmine.example.com',
  headers: {
    'X-Redmine-API-Key': process.env.REDMINE_API_KEY
  }
});

const response = await client.get('/issues.json');
```

**Python**
```python
import requests
import os

session = requests.Session()
session.headers.update({
    'X-Redmine-API-Key': os.environ['REDMINE_API_KEY']
})

response = session.get('https://redmine.example.com/issues.json')
```

#### Via Query Parameter

```bash
curl "https://redmine.example.com/issues.json?key=YOUR_API_KEY"
```

> **Note:** Using the header method is preferred as it keeps the API key out of server logs and browser history.

---

### HTTP Basic Authentication

Use your Redmine username and password:

**curl**
```bash
curl -u username:password https://redmine.example.com/issues.json
```

**Node.js**
```javascript
const axios = require('axios');

const response = await axios.get('https://redmine.example.com/issues.json', {
  auth: {
    username: 'your_username',
    password: 'your_password'
  }
});
```

**Python**
```python
import requests

response = requests.get(
    'https://redmine.example.com/issues.json',
    auth=('your_username', 'your_password')
)
```

---

## Getting Your API Key

1. Log into Redmine
2. Click **My account** (top right corner)
3. In the right sidebar, find **API access key**
4. Click **Show** to reveal your key
5. Copy the 40-character key

If no key exists, click **Reset** to generate one.

![API Key Location](https://raw.githubusercontent.com/wiki/enricohuang/redmine/images/api-key-location.png)

---

## User Impersonation (Admin Only)

Administrators can make API requests on behalf of other users using the `X-Redmine-Switch-User` header:

```bash
curl -H "X-Redmine-API-Key: ADMIN_API_KEY" \
     -H "X-Redmine-Switch-User: john.doe" \
     https://redmine.example.com/issues.json
```

**Use cases:**
- Creating issues as another user
- Automated scripts that act on behalf of users
- Testing permissions

**Node.js**
```javascript
const response = await axios.post(
  'https://redmine.example.com/issues.json',
  {
    issue: {
      project_id: 1,
      subject: 'Issue created on behalf of user'
    }
  },
  {
    headers: {
      'X-Redmine-API-Key': process.env.ADMIN_API_KEY,
      'X-Redmine-Switch-User': 'john.doe',
      'Content-Type': 'application/json'
    }
  }
);
```

---

## Authentication Errors

### 401 Unauthorized

Returned when authentication is missing or invalid.

**Response:**
```json
{
  "errors": ["You must be logged in to access this page."]
}
```

**Common causes:**
- Missing API key header
- Invalid or expired API key
- Wrong username/password
- API access disabled in admin settings

### 403 Forbidden

Returned when authentication succeeds but the user lacks permission.

```json
{
  "errors": ["You are not authorized to access this page."]
}
```

**Common causes:**
- User doesn't have required role/permission
- Resource belongs to a project user can't access
- Admin-only endpoint accessed by non-admin

---

## Checking Authentication

To verify your authentication is working, fetch the current user:

**curl**
```bash
curl -H "X-Redmine-API-Key: YOUR_API_KEY" \
  https://redmine.example.com/users/current.json
```

**Response:**
```json
{
  "user": {
    "id": 1,
    "login": "admin",
    "admin": true,
    "firstname": "Admin",
    "lastname": "User",
    "mail": "admin@example.com",
    "created_on": "2026-01-01T00:00:00Z",
    "updated_on": "2026-02-17T00:00:00Z",
    "last_login_on": "2026-02-17T10:00:00Z",
    "api_key": "ae2fbbe9e84a8c2b6a197a3141857ac5c0cf0a93"
  }
}
```

---

## Security Best Practices

### Do

- **Use environment variables** for API keys
  ```bash
  export REDMINE_API_KEY="your_key_here"
  ```

- **Use HTTPS** for all API requests

- **Use header authentication** instead of query parameter

- **Rotate keys periodically** - Reset your API key in My Account

- **Use minimal permissions** - Create dedicated API users with only required permissions

### Don't

- **Never commit API keys** to version control
  ```bash
  # .gitignore
  .env
  config/secrets.yml
  ```

- **Never log API keys** - Mask them in logs
  ```javascript
  console.log(`Using key: ${apiKey.slice(0, 8)}...`);
  ```

- **Never share API keys** - Each user/service should have their own

---

## Environment Variable Setup

### Shell (bash/zsh)

```bash
# ~/.bashrc or ~/.zshrc
export REDMINE_URL="https://redmine.example.com"
export REDMINE_API_KEY="your_api_key_here"
```

### Node.js (.env file)

```bash
# .env
REDMINE_URL=https://redmine.example.com
REDMINE_API_KEY=your_api_key_here
```

```javascript
require('dotenv').config();
const apiKey = process.env.REDMINE_API_KEY;
```

### Python

```bash
# .env
REDMINE_URL=https://redmine.example.com
REDMINE_API_KEY=your_api_key_here
```

```python
from dotenv import load_dotenv
import os

load_dotenv()
api_key = os.environ['REDMINE_API_KEY']
```

---

## Complete Client Example

### Node.js

```javascript
// redmine-client.js
const axios = require('axios');

class RedmineClient {
  constructor(baseUrl, apiKey) {
    this.client = axios.create({
      baseURL: baseUrl,
      headers: {
        'Content-Type': 'application/json',
        'X-Redmine-API-Key': apiKey
      }
    });
  }

  async getCurrentUser() {
    const response = await this.client.get('/users/current.json');
    return response.data.user;
  }

  async getIssues(params = {}) {
    const response = await this.client.get('/issues.json', { params });
    return response.data;
  }

  // Add more methods as needed
}

// Usage
const client = new RedmineClient(
  process.env.REDMINE_URL,
  process.env.REDMINE_API_KEY
);

const user = await client.getCurrentUser();
console.log(`Authenticated as: ${user.login}`);
```

### Python

```python
# redmine_client.py
import requests
import os

class RedmineClient:
    def __init__(self, base_url=None, api_key=None):
        self.base_url = (base_url or os.environ['REDMINE_URL']).rstrip('/')
        self.session = requests.Session()
        self.session.headers.update({
            'Content-Type': 'application/json',
            'X-Redmine-API-Key': api_key or os.environ['REDMINE_API_KEY']
        })

    def get_current_user(self):
        response = self.session.get(f'{self.base_url}/users/current.json')
        response.raise_for_status()
        return response.json()['user']

    def get_issues(self, **params):
        response = self.session.get(f'{self.base_url}/issues.json', params=params)
        response.raise_for_status()
        return response.json()

# Usage
client = RedmineClient()
user = client.get_current_user()
print(f"Authenticated as: {user['login']}")
```

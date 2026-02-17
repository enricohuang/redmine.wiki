# Error Handling

This page covers HTTP status codes, error response formats, and best practices for handling API errors.

## HTTP Status Codes

| Code | Status | When It Occurs |
|------|--------|----------------|
| 200 | OK | Successful GET or PUT request |
| 201 | Created | Successful POST request (resource created) |
| 204 | No Content | Successful DELETE request |
| 400 | Bad Request | Malformed request syntax |
| 401 | Unauthorized | Missing or invalid authentication |
| 403 | Forbidden | Valid auth but insufficient permissions |
| 404 | Not Found | Resource doesn't exist |
| 422 | Unprocessable Entity | Validation failed |
| 500 | Internal Server Error | Server-side error |

---

## Error Response Format

All errors return a JSON object with an `errors` array:

```json
{
  "errors": [
    "Subject cannot be blank",
    "Project is invalid"
  ]
}
```

---

## Common Errors

### 401 Unauthorized

Authentication is missing or invalid.

**Response:**
```json
{
  "errors": ["You must be logged in to access this page."]
}
```

**Common Causes:**
- Missing `X-Redmine-API-Key` header
- Invalid or expired API key
- Wrong username/password for Basic Auth
- API access disabled in admin settings

**Solutions:**

1. Verify your API key is correct:
```bash
# Test authentication
curl -H "X-Redmine-API-Key: YOUR_API_KEY" \
  https://redmine.example.com/users/current.json
```

2. Check API access is enabled:
   - Go to Administration > Settings > API
   - Ensure "Enable REST web service" is checked

---

### 403 Forbidden

Authentication succeeded but user lacks permission.

**Response:**
```json
{
  "errors": ["You are not authorized to access this page."]
}
```

**Common Causes:**
- User doesn't have required role/permission
- Resource belongs to a project user can't access
- Admin-only endpoint accessed by non-admin
- Project is archived or closed

**Solutions:**

1. Check user's project membership:
```bash
curl -H "X-Redmine-API-Key: YOUR_API_KEY" \
  "https://redmine.example.com/projects/PROJECT_ID/memberships.json"
```

2. Verify role permissions in Administration > Roles and permissions

---

### 404 Not Found

The requested resource doesn't exist.

**Response:**
```json
{
  "errors": ["Resource not found"]
}
```

**Common Causes:**
- Invalid resource ID
- Resource was deleted
- Wrong endpoint URL
- Project identifier doesn't exist

**Solutions:**

1. Verify the resource exists:
```bash
# Check if issue exists
curl -H "X-Redmine-API-Key: YOUR_API_KEY" \
  "https://redmine.example.com/issues/123.json"
```

2. List available resources to find correct IDs:
```bash
curl -H "X-Redmine-API-Key: YOUR_API_KEY" \
  "https://redmine.example.com/projects.json"
```

---

### 422 Unprocessable Entity

Request was understood but contained invalid data.

**Response:**
```json
{
  "errors": [
    "Subject cannot be blank",
    "Tracker is invalid",
    "Status is invalid"
  ]
}
```

**Common Causes:**
- Required fields are missing
- Invalid field values (wrong type, out of range)
- Invalid references (non-existent tracker_id, status_id, etc.)
- Custom field validation failed
- Workflow restrictions (invalid status transition)

**Solutions:**

1. Check required fields for the resource
2. Verify reference IDs exist:
```bash
# List valid trackers
curl -H "X-Redmine-API-Key: YOUR_API_KEY" \
  "https://redmine.example.com/trackers.json"

# List valid statuses
curl -H "X-Redmine-API-Key: YOUR_API_KEY" \
  "https://redmine.example.com/issue_statuses.json"

# List valid priorities
curl -H "X-Redmine-API-Key: YOUR_API_KEY" \
  "https://redmine.example.com/enumerations/issue_priorities.json"
```

---

### 500 Internal Server Error

Server encountered an unexpected error.

**Response:**
```json
{
  "errors": ["Internal server error"]
}
```

**Solutions:**
- Check server logs for details
- Verify request payload is valid JSON
- Report persistent issues to administrator

---

## Error Handling in Code

### Node.js (axios)

```javascript
const axios = require('axios');

const client = axios.create({
  baseURL: process.env.REDMINE_URL,
  headers: { 'X-Redmine-API-Key': process.env.REDMINE_API_KEY }
});

async function createIssue(issueData) {
  try {
    const response = await client.post('/issues.json', { issue: issueData });
    return response.data.issue;
  } catch (error) {
    if (error.response) {
      // Server responded with error status
      const { status, data } = error.response;

      switch (status) {
        case 401:
          throw new Error('Authentication failed. Check your API key.');
        case 403:
          throw new Error('Permission denied. Check user permissions.');
        case 404:
          throw new Error('Resource not found.');
        case 422:
          // Validation errors
          const messages = data.errors?.join(', ') || 'Validation failed';
          throw new Error(`Validation error: ${messages}`);
        default:
          throw new Error(`API error ${status}: ${JSON.stringify(data)}`);
      }
    } else if (error.request) {
      // Request made but no response
      throw new Error('No response from server. Check network connection.');
    } else {
      throw error;
    }
  }
}

// Usage
try {
  const issue = await createIssue({
    project_id: 'my-project',
    subject: 'New feature request',
    tracker_id: 1
  });
  console.log(`Created issue #${issue.id}`);
} catch (error) {
  console.error(error.message);
}
```

### Python (requests)

```python
import requests
import os

class RedmineAPIError(Exception):
    def __init__(self, status_code, errors):
        self.status_code = status_code
        self.errors = errors
        super().__init__(f"API error {status_code}: {', '.join(errors)}")

class RedmineClient:
    def __init__(self):
        self.base_url = os.environ['REDMINE_URL'].rstrip('/')
        self.session = requests.Session()
        self.session.headers.update({
            'X-Redmine-API-Key': os.environ['REDMINE_API_KEY'],
            'Content-Type': 'application/json'
        })

    def _handle_response(self, response):
        if response.ok:
            if response.status_code == 204:
                return None
            return response.json()

        # Handle errors
        try:
            errors = response.json().get('errors', ['Unknown error'])
        except ValueError:
            errors = [response.text or 'Unknown error']

        if response.status_code == 401:
            raise RedmineAPIError(401, ['Authentication failed. Check your API key.'])
        elif response.status_code == 403:
            raise RedmineAPIError(403, ['Permission denied. Check user permissions.'])
        elif response.status_code == 404:
            raise RedmineAPIError(404, ['Resource not found.'])
        elif response.status_code == 422:
            raise RedmineAPIError(422, errors)
        else:
            raise RedmineAPIError(response.status_code, errors)

    def create_issue(self, issue_data):
        response = self.session.post(
            f'{self.base_url}/issues.json',
            json={'issue': issue_data}
        )
        return self._handle_response(response)['issue']

# Usage
client = RedmineClient()

try:
    issue = client.create_issue({
        'project_id': 'my-project',
        'subject': 'New feature request',
        'tracker_id': 1
    })
    print(f"Created issue #{issue['id']}")
except RedmineAPIError as e:
    print(f"Error: {e}")
```

### curl with Error Checking

```bash
#!/bin/bash

REDMINE_URL="https://redmine.example.com"
API_KEY="your_api_key"

# Function to make API call with error handling
redmine_api() {
    local method="$1"
    local endpoint="$2"
    local data="$3"

    response=$(curl -s -w "\n%{http_code}" \
        -X "$method" \
        -H "X-Redmine-API-Key: $API_KEY" \
        -H "Content-Type: application/json" \
        ${data:+-d "$data"} \
        "$REDMINE_URL$endpoint")

    http_code=$(echo "$response" | tail -n1)
    body=$(echo "$response" | sed '$d')

    case $http_code in
        200|201|204)
            echo "$body"
            return 0
            ;;
        401)
            echo "Error: Authentication failed" >&2
            return 1
            ;;
        403)
            echo "Error: Permission denied" >&2
            return 1
            ;;
        404)
            echo "Error: Not found" >&2
            return 1
            ;;
        422)
            echo "Error: Validation failed" >&2
            echo "$body" | jq -r '.errors[]' >&2
            return 1
            ;;
        *)
            echo "Error: HTTP $http_code" >&2
            echo "$body" >&2
            return 1
            ;;
    esac
}

# Usage
if result=$(redmine_api GET "/issues/1.json"); then
    echo "$result" | jq '.issue.subject'
else
    echo "Failed to fetch issue"
fi
```

---

## Debugging Tips

### 1. Enable Verbose Output

**curl:**
```bash
curl -v -H "X-Redmine-API-Key: YOUR_API_KEY" \
  https://redmine.example.com/issues.json
```

**Node.js:**
```javascript
// Log request and response details
client.interceptors.request.use(config => {
  console.log(`${config.method?.toUpperCase()} ${config.url}`);
  return config;
});

client.interceptors.response.use(
  response => {
    console.log(`Response: ${response.status}`);
    return response;
  },
  error => {
    console.error(`Error: ${error.response?.status}`, error.response?.data);
    return Promise.reject(error);
  }
);
```

### 2. Validate JSON Payload

Before sending, ensure your JSON is valid:
```bash
echo '{"issue": {"subject": "Test"}}' | jq .
```

### 3. Check Request Headers

Ensure `Content-Type: application/json` is set for POST/PUT requests:
```bash
curl -X POST \
  -H "X-Redmine-API-Key: YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"issue": {"project_id": 1, "subject": "Test"}}' \
  https://redmine.example.com/issues.json
```

---

## Retry Strategies

For transient errors (network issues, 5xx errors), implement retry with exponential backoff:

**Node.js:**
```javascript
async function withRetry(fn, maxRetries = 3) {
  for (let attempt = 1; attempt <= maxRetries; attempt++) {
    try {
      return await fn();
    } catch (error) {
      const status = error.response?.status;

      // Don't retry client errors (4xx)
      if (status >= 400 && status < 500) {
        throw error;
      }

      if (attempt === maxRetries) {
        throw error;
      }

      // Exponential backoff: 1s, 2s, 4s
      const delay = Math.pow(2, attempt - 1) * 1000;
      console.log(`Retry ${attempt}/${maxRetries} in ${delay}ms`);
      await new Promise(resolve => setTimeout(resolve, delay));
    }
  }
}

// Usage
const issue = await withRetry(() => client.get('/issues/1.json'));
```

**Python:**
```python
import time

def with_retry(fn, max_retries=3):
    for attempt in range(1, max_retries + 1):
        try:
            return fn()
        except RedmineAPIError as e:
            # Don't retry client errors (4xx)
            if 400 <= e.status_code < 500:
                raise

            if attempt == max_retries:
                raise

            # Exponential backoff
            delay = (2 ** (attempt - 1))
            print(f"Retry {attempt}/{max_retries} in {delay}s")
            time.sleep(delay)

# Usage
issue = with_retry(lambda: client.get_issue(1))
```

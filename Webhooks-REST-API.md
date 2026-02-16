# Webhooks REST API

This document describes the REST API for managing webhooks in Redmine. Webhooks allow external systems to receive notifications when events occur in Redmine projects.

## Overview

| Property | Value |
|----------|-------|
| Base URL | `/webhooks` |
| Formats | JSON (`.json`) and XML (`.xml`) |
| Authentication | Required (API key or HTTP Basic) |
| Permission | Requires `use_webhooks` permission |
| Feature flag | Webhooks must be enabled in Redmine settings |

## Authentication

All API requests require authentication. Redmine supports two authentication methods:

### API Key Authentication

Include the API key in the `X-Redmine-API-Key` header:

```bash
curl -H "X-Redmine-API-Key: YOUR_API_KEY" \
  "https://redmine.example.com/webhooks.json"
```

### HTTP Basic Authentication

```bash
curl -u "username:password" \
  "https://redmine.example.com/webhooks.json"
```

## Endpoints

### List Webhooks

```
GET /webhooks.json
GET /webhooks.xml
```

Returns all webhooks owned by the authenticated user.

**Parameters:**

| Parameter | Type    | Description                    |
|-----------|---------|--------------------------------|
| offset    | integer | Skip N webhooks                |
| limit     | integer | Maximum webhooks to return     |
| include   | string  | Comma-separated: `projects`    |

**Example Request:**

```bash
curl -H "X-Redmine-API-Key: YOUR_API_KEY" \
  "https://redmine.example.com/webhooks.json?include=projects"
```

**Example Response:**

```json
{
  "webhooks": [
    {
      "id": 1,
      "url": "https://example.com/hook",
      "active": true,
      "events": ["issue.created", "issue.updated"],
      "created_at": "2026-01-15T10:30:00Z",
      "updated_at": "2026-01-15T10:30:00Z",
      "projects": [
        {
          "id": 1,
          "name": "My Project",
          "identifier": "my-project"
        }
      ]
    }
  ],
  "total_count": 1,
  "offset": 0,
  "limit": 25
}
```

### Get Single Webhook

```
GET /webhooks/:id.json
GET /webhooks/:id.xml
```

Returns details of a specific webhook.

**Parameters:**

| Parameter | Type   | Description                                           |
|-----------|--------|-------------------------------------------------------|
| include   | string | Comma-separated: `projects`, `setable_events`, `setable_projects` |

**Example Request:**

```bash
curl -H "X-Redmine-API-Key: YOUR_API_KEY" \
  "https://redmine.example.com/webhooks/1.json?include=projects,setable_events"
```

**Example Response:**

```json
{
  "webhook": {
    "id": 1,
    "url": "https://example.com/hook",
    "active": true,
    "events": ["issue.created", "issue.updated"],
    "created_at": "2026-01-15T10:30:00Z",
    "updated_at": "2026-01-15T10:30:00Z",
    "projects": [
      {
        "id": 1,
        "name": "My Project",
        "identifier": "my-project"
      }
    ],
    "setable_events": [
      "issue.created",
      "issue.updated",
      "issue.deleted",
      "wiki_page.created",
      "wiki_page.updated",
      "wiki_page.deleted",
      "time_entry.created",
      "time_entry.updated",
      "time_entry.deleted",
      "news.created",
      "news.updated",
      "news.deleted",
      "version.created",
      "version.updated",
      "version.deleted"
    ]
  }
}
```

### Create Webhook

```
POST /webhooks.json
POST /webhooks.xml
```

Creates a new webhook.

**Parameters:**

| Parameter   | Type     | Required | Description                       |
|-------------|----------|----------|-----------------------------------|
| url         | string   | Yes      | Webhook endpoint URL (HTTPS recommended) |
| secret      | string   | No       | Secret for HMAC signature         |
| events      | array    | Yes      | List of event types to trigger    |
| project_ids | array    | Yes      | Project IDs to monitor            |
| active      | boolean  | No       | Enable/disable (default: false)   |

**Example Request:**

```bash
curl -X POST \
  -H "X-Redmine-API-Key: YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "webhook": {
      "url": "https://example.com/hook",
      "secret": "your_secret_key",
      "events": ["issue.created", "issue.updated"],
      "project_ids": [1, 2],
      "active": true
    }
  }' \
  "https://redmine.example.com/webhooks.json"
```

**Example Response (201 Created):**

```json
{
  "webhook": {
    "id": 2,
    "url": "https://example.com/hook",
    "active": true,
    "events": ["issue.created", "issue.updated"],
    "created_at": "2026-02-15T14:00:00Z",
    "updated_at": "2026-02-15T14:00:00Z"
  }
}
```

> **Note:** The `secret` is never returned in API responses for security.

### Update Webhook

```
PUT /webhooks/:id.json
PUT /webhooks/:id.xml
```

Updates an existing webhook.

**Parameters:** Same as Create (all optional)

**Example Request:**

```bash
curl -X PUT \
  -H "X-Redmine-API-Key: YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "webhook": {
      "url": "https://new-endpoint.example.com/hook",
      "active": false
    }
  }' \
  "https://redmine.example.com/webhooks/1.json"
```

**Response:** 204 No Content

### Delete Webhook

```
DELETE /webhooks/:id.json
DELETE /webhooks/:id.xml
```

Deletes a webhook.

**Example Request:**

```bash
curl -X DELETE \
  -H "X-Redmine-API-Key: YOUR_API_KEY" \
  "https://redmine.example.com/webhooks/1.json"
```

**Response:** 204 No Content

## Available Events

| Event               | Description                    |
|---------------------|--------------------------------|
| issue.created       | New issue created              |
| issue.updated       | Issue modified                 |
| issue.deleted       | Issue deleted                  |
| wiki_page.created   | New wiki page created          |
| wiki_page.updated   | Wiki page modified             |
| wiki_page.deleted   | Wiki page deleted              |
| time_entry.created  | New time entry logged          |
| time_entry.updated  | Time entry modified            |
| time_entry.deleted  | Time entry deleted             |
| news.created        | News item created              |
| news.updated        | News item modified             |
| news.deleted        | News item deleted              |
| version.created     | New version created            |
| version.updated     | Version modified               |
| version.deleted     | Version deleted                |

## Webhook Payloads

When an event occurs, Redmine sends a POST request to your webhook URL with a JSON payload:

```json
{
  "type": "issue.created",
  "timestamp": "2026-02-15T14:30:00Z",
  "data": {
    "issue": {
      "id": 123,
      "project": { "id": 1, "name": "My Project" },
      "tracker": { "id": 1, "name": "Bug" },
      "status": { "id": 1, "name": "New" },
      "priority": { "id": 2, "name": "Normal" },
      "author": { "id": 1, "name": "John Doe" },
      "subject": "Issue subject",
      "description": "Issue description...",
      "created_on": "2026-02-15T14:30:00Z",
      "updated_on": "2026-02-15T14:30:00Z"
    }
  }
}
```

For `issue.updated` events, a `journal` object is included with the changes:

```json
{
  "type": "issue.updated",
  "timestamp": "2026-02-15T15:00:00Z",
  "data": {
    "issue": { "..." },
    "journal": {
      "id": 456,
      "created_on": "2026-02-15T15:00:00Z",
      "notes": "Added a comment",
      "user": { "id": 1, "name": "John Doe" },
      "details": [
        {
          "property": "attr",
          "prop_key": "status_id",
          "old_value": "1",
          "value": "2"
        }
      ]
    }
  }
}
```

## Signature Verification

If a `secret` is configured, Redmine signs payloads using HMAC-SHA256. The signature is included in the `X-Redmine-Signature-256` header.

### Verifying the Signature

**Node.js:**

```javascript
const crypto = require('crypto');

function verifySignature(payload, secret, signature) {
  const expected = 'sha256=' + crypto
    .createHmac('sha256', secret)
    .update(payload)
    .digest('hex');

  return crypto.timingSafeEqual(
    Buffer.from(signature),
    Buffer.from(expected)
  );
}

// In your webhook handler:
app.post('/webhook', (req, res) => {
  const signature = req.headers['x-redmine-signature-256'];
  const payload = JSON.stringify(req.body);

  if (!verifySignature(payload, SECRET, signature)) {
    return res.status(401).send('Invalid signature');
  }

  // Process the webhook...
  res.status(200).send('OK');
});
```

**Python:**

```python
import hmac
import hashlib

def verify_signature(payload, secret, signature):
    expected = 'sha256=' + hmac.new(
        secret.encode(),
        payload.encode(),
        hashlib.sha256
    ).hexdigest()
    return hmac.compare_digest(signature, expected)

# In your webhook handler:
@app.route('/webhook', methods=['POST'])
def webhook():
    signature = request.headers.get('X-Redmine-Signature-256')
    payload = request.get_data(as_text=True)

    if not verify_signature(payload, SECRET, signature):
        return 'Invalid signature', 401

    # Process the webhook...
    return 'OK', 200
```

**Ruby:**

```ruby
require 'openssl'

def verify_signature(payload, secret, signature)
  expected = 'sha256=' + OpenSSL::HMAC.hexdigest(
    OpenSSL::Digest.new('sha256'),
    secret,
    payload
  )
  Rack::Utils.secure_compare(signature, expected)
end
```

## Error Responses

**401 Unauthorized:**
```json
{
  "errors": ["You must be logged in to access this resource"]
}
```

**403 Forbidden:**
```json
{
  "errors": ["Access denied"]
}
```

**404 Not Found:**
```json
{
  "errors": ["Webhook not found"]
}
```

**422 Unprocessable Entity:**
```json
{
  "errors": [
    "URL cannot be blank",
    "Events is invalid"
  ]
}
```

## Security Considerations

1. **Always use HTTPS** for webhook URLs to protect payload data.
2. **Use a secret** and verify signatures to ensure requests are from Redmine.
3. **Validate the payload** before processing to prevent injection attacks.
4. **Respond quickly** (within 10 seconds) to avoid timeouts.
5. **Idempotent handlers**: Be prepared to receive duplicate events.

## Troubleshooting

### Webhook not triggering

1. Verify the webhook is `active: true`
2. Confirm the event type is in the webhook's `events` list
3. Check the project is in the webhook's `project_ids`
4. Ensure the user who created the webhook has permission to view the object

### Authentication errors

1. Verify your API key is valid
2. Ensure REST API is enabled in Redmine settings
3. Check that webhooks feature is enabled

### Signature verification failures

1. Use the raw request body (before JSON parsing) for verification
2. Ensure you're comparing against the `X-Redmine-Signature-256` header
3. Use timing-safe comparison to prevent timing attacks

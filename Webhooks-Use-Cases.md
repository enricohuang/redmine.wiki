# Webhooks Use Cases

This document describes common use cases for the Webhooks REST API and the design rationale behind the implementation.

## Problem Statement

Redmine's webhook system allows notifications to external systems when events occur (issues created, wiki pages updated, etc.). However, webhook management was only available through the web UI, creating a gap for automation workflows.

**The core problem:** CI/CD tools and automation scripts cannot programmatically create or manage webhooks.

## Primary Use Cases

### 1. Infrastructure as Code (IaC)

Organizations managing Redmine projects through automation need to configure webhooks as part of project provisioning.

```bash
# Terraform-style workflow
# 1. Create project via API
# 2. Create webhook to notify CI system
# 3. Create webhook to notify Slack channel

curl -X POST "$REDMINE_URL/webhooks.json" \
  -H "X-Redmine-API-Key: $API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "webhook": {
      "url": "https://ci.company.com/redmine-events",
      "events": ["issue.created", "issue.updated"],
      "project_ids": ['"$NEW_PROJECT_ID"'],
      "secret": "'"$WEBHOOK_SECRET"'",
      "active": true
    }
  }'
```

### 2. Self-Service Integrations

External tools can register their own webhooks without requiring manual admin configuration.

**Example:** A Slack bot that users can invite to channels:
1. User runs `/redmine-connect project-name`
2. Bot uses API to create webhook for that project
3. Bot receives issue notifications and posts to channel

### 3. Multi-Environment Configuration Sync

When running multiple Redmine instances (dev/staging/prod), webhook configurations need to stay synchronized.

```bash
# Export webhooks from production
curl "$PROD_REDMINE/webhooks.json" \
  -H "X-Redmine-API-Key: $KEY" > webhooks.json

# Import to staging (with URL adjustments)
for webhook in $(jq -c '.webhooks[]' webhooks.json); do
  # Transform and POST to staging
done
```

### 4. Dynamic/Temporary Webhooks

Some workflows need webhooks that exist only for specific operations:

- **Deployment pipelines:** Create webhook before deployment, delete after verification
- **Testing:** Automated tests that verify webhook delivery
- **Auditing:** Temporary webhook to capture all events for compliance review

### 5. Secret Rotation

Security policies may require periodic rotation of webhook secrets:

```bash
# Rotate all webhook secrets monthly
for id in $(curl "$REDMINE/webhooks.json" -H "X-Redmine-API-Key: $KEY" | jq '.webhooks[].id'); do
  NEW_SECRET=$(openssl rand -hex 32)
  curl -X PUT "$REDMINE/webhooks/$id.json" \
    -H "X-Redmine-API-Key: $KEY" \
    -H "Content-Type: application/json" \
    -d '{"webhook": {"secret": "'"$NEW_SECRET"'"}}'
  # Update secret in receiving system...
done
```

## Integration Examples

### GitHub Actions Workflow

```yaml
name: Setup Redmine Webhook
on:
  workflow_dispatch:
    inputs:
      project_id:
        description: 'Redmine Project ID'
        required: true

jobs:
  setup:
    runs-on: ubuntu-latest
    steps:
      - name: Create Webhook
        run: |
          curl -X POST "${{ secrets.REDMINE_URL }}/webhooks.json" \
            -H "X-Redmine-API-Key: ${{ secrets.REDMINE_API_KEY }}" \
            -H "Content-Type: application/json" \
            -d '{
              "webhook": {
                "url": "${{ secrets.WEBHOOK_RECEIVER_URL }}",
                "secret": "${{ secrets.WEBHOOK_SECRET }}",
                "events": ["issue.created", "issue.updated"],
                "project_ids": [${{ inputs.project_id }}],
                "active": true
              }
            }'
```

### Jenkins Pipeline

```groovy
pipeline {
    stages {
        stage('Configure Redmine') {
            steps {
                script {
                    def response = httpRequest(
                        url: "${REDMINE_URL}/webhooks.json",
                        httpMode: 'POST',
                        customHeaders: [[name: 'X-Redmine-API-Key', value: REDMINE_API_KEY]],
                        contentType: 'APPLICATION_JSON',
                        requestBody: """{
                            "webhook": {
                                "url": "${JENKINS_URL}/redmine-webhook/",
                                "events": ["issue.updated"],
                                "project_ids": [${PROJECT_ID}],
                                "active": true
                            }
                        }"""
                    )
                    def webhookId = readJSON(text: response.content).webhook.id
                    echo "Created webhook: ${webhookId}"
                }
            }
        }
    }
}
```

### Python Script

```python
import requests
import os

REDMINE_URL = os.environ['REDMINE_URL']
API_KEY = os.environ['REDMINE_API_KEY']

def create_webhook(url, events, project_ids, secret=None):
    """Create a webhook via the Redmine API."""
    payload = {
        'webhook': {
            'url': url,
            'events': events,
            'project_ids': project_ids,
            'active': True
        }
    }
    if secret:
        payload['webhook']['secret'] = secret

    response = requests.post(
        f'{REDMINE_URL}/webhooks.json',
        headers={'X-Redmine-API-Key': API_KEY},
        json=payload
    )
    response.raise_for_status()
    return response.json()['webhook']

# Create a webhook for issue events
webhook = create_webhook(
    url='https://my-service.example.com/webhooks/redmine',
    events=['issue.created', 'issue.updated', 'issue.deleted'],
    project_ids=[1, 2, 3],
    secret='my-secure-secret'
)
print(f"Created webhook ID: {webhook['id']}")
```

## Design Decisions

### 1. User-Scoped Webhooks

Webhooks are scoped to the creating user:
- Users only see/manage their own webhooks
- Prevents information leakage about other integrations
- Aligns with existing permission model

### 2. Secret Not Exposed in API

The `secret` field is write-only:
- Can be set on create/update
- Never returned in GET responses
- Prevents accidental exposure in logs/debugging

### 3. Include Parameters for Metadata

The `?include=` parameter provides optional metadata:
- `projects` - Shows which projects trigger the webhook
- `setable_events` - Lists all available event types
- `setable_projects` - Lists projects user can add

This keeps responses lean by default while allowing rich data when needed.

### 4. Standard REST Patterns

Follows Redmine's existing API conventions:
- Same authentication methods (API key, HTTP Basic)
- Same response formats (JSON, XML)
- Same pagination (offset/limit)
- Same error format

## Security Considerations

1. **Always use HTTPS** for webhook URLs to protect payload data
2. **Use secrets** and verify HMAC signatures on receiving end
3. **Rotate secrets** periodically using the update API
4. **Limit permissions** - only grant `use_webhooks` to users who need it
5. **Monitor webhook activity** for unusual patterns

## See Also

- [Webhooks REST API Reference](Webhooks-REST-API) - Complete API documentation with all endpoints

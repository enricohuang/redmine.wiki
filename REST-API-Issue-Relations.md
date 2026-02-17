# Issue Relations API

Issue relations allow you to link related issues together. This API enables creating and managing relationships between issues such as blocks, duplicates, and precedes.

## Endpoints Overview

| Method | Path | Description |
|--------|------|-------------|
| GET | /issues/:issue_id/relations.json | List issue relations |
| GET | /relations/:id.json | Get relation |
| POST | /issues/:issue_id/relations.json | Create relation |
| DELETE | /relations/:id.json | Delete relation |

---

## Relation Object

### Fields

| Field | Type | Description | Writable |
|-------|------|-------------|----------|
| id | integer | Unique identifier | No |
| issue_id | integer | Source issue ID | No |
| issue_to_id | integer | Target issue ID | Yes |
| relation_type | string | Type of relation | Yes |
| delay | integer | Delay in days (for precedes/follows) | Yes |

### Relation Types

| Type | Description | Reverse |
|------|-------------|---------|
| relates | Related to | relates |
| duplicates | Duplicates | duplicated |
| duplicated | Duplicated by | duplicates |
| blocks | Blocks | blocked |
| blocked | Blocked by | blocks |
| precedes | Precedes | follows |
| follows | Follows | precedes |
| copied_to | Copied to | copied_from |
| copied_from | Copied from | copied_to |

---

## List Issue Relations

Returns all relations for an issue.

### Request

`GET /issues/:issue_id/relations.json`

### Examples

**curl**
```bash
curl -H "X-Redmine-API-Key: YOUR_API_KEY" \
  "https://redmine.example.com/issues/42/relations.json"
```

**Node.js**
```javascript
const response = await client.get('/issues/42/relations.json');
const relations = response.data.relations;

relations.forEach(rel => {
  console.log(`#${rel.issue_id} ${rel.relation_type} #${rel.issue_to_id}`);
});
```

**Python**
```python
response = requests.get(
    f"{base_url}/issues/42/relations.json",
    headers={'X-Redmine-API-Key': api_key}
)

for rel in response.json()['relations']:
    print(f"#{rel['issue_id']} {rel['relation_type']} #{rel['issue_to_id']}")
```

### Response

```json
{
  "relations": [
    {
      "id": 1,
      "issue_id": 42,
      "issue_to_id": 43,
      "relation_type": "relates"
    },
    {
      "id": 2,
      "issue_id": 42,
      "issue_to_id": 44,
      "relation_type": "blocks"
    },
    {
      "id": 3,
      "issue_id": 45,
      "issue_to_id": 42,
      "relation_type": "precedes",
      "delay": 2
    }
  ]
}
```

---

## Get Relation

Returns a single relation.

### Request

`GET /relations/:id.json`

### Examples

**curl**
```bash
curl -H "X-Redmine-API-Key: YOUR_API_KEY" \
  "https://redmine.example.com/relations/1.json"
```

### Response

```json
{
  "relation": {
    "id": 1,
    "issue_id": 42,
    "issue_to_id": 43,
    "relation_type": "relates"
  }
}
```

---

## Create Relation

Creates a relation between two issues.

### Request

`POST /issues/:issue_id/relations.json`

### Request Body

```json
{
  "relation": {
    "issue_to_id": 43,
    "relation_type": "blocks"
  }
}
```

### Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| issue_to_id | integer | Yes | Target issue ID |
| relation_type | string | Yes | Relation type (see above) |
| delay | integer | No | Days delay (precedes/follows only) |

### Examples

**curl**
```bash
# Create a "blocks" relation
curl -X POST \
  -H "X-Redmine-API-Key: YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "relation": {
      "issue_to_id": 43,
      "relation_type": "blocks"
    }
  }' \
  "https://redmine.example.com/issues/42/relations.json"

# Create a "precedes" relation with delay
curl -X POST \
  -H "X-Redmine-API-Key: YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "relation": {
      "issue_to_id": 44,
      "relation_type": "precedes",
      "delay": 3
    }
  }' \
  "https://redmine.example.com/issues/42/relations.json"
```

**Node.js**
```javascript
// Issue 42 blocks issue 43
const response = await client.post('/issues/42/relations.json', {
  relation: {
    issue_to_id: 43,
    relation_type: 'blocks'
  }
});

const relation = response.data.relation;
console.log(`Created relation: #${relation.issue_id} blocks #${relation.issue_to_id}`);
```

**Python**
```python
# Issue 42 duplicates issue 43
response = requests.post(
    f"{base_url}/issues/42/relations.json",
    headers={
        'X-Redmine-API-Key': api_key,
        'Content-Type': 'application/json'
    },
    json={
        'relation': {
            'issue_to_id': 43,
            'relation_type': 'duplicates'
        }
    }
)

relation = response.json()['relation']
print(f"Created: #{relation['issue_id']} duplicates #{relation['issue_to_id']}")
```

### Response

**201 Created**

```json
{
  "relation": {
    "id": 10,
    "issue_id": 42,
    "issue_to_id": 43,
    "relation_type": "blocks"
  }
}
```

---

## Delete Relation

Deletes a relation.

### Request

`DELETE /relations/:id.json`

### Examples

**curl**
```bash
curl -X DELETE \
  -H "X-Redmine-API-Key: YOUR_API_KEY" \
  "https://redmine.example.com/relations/1.json"
```

### Response

**204 No Content**

---

## Common Use Cases

### Link Duplicate Issues

Mark an issue as duplicate and close it:

```javascript
async function markAsDuplicate(duplicateId, originalId) {
  // Create duplicate relation
  await client.post(`/issues/${duplicateId}/relations.json`, {
    relation: {
      issue_to_id: originalId,
      relation_type: 'duplicates'
    }
  });

  // Close the duplicate
  await client.put(`/issues/${duplicateId}.json`, {
    issue: {
      status_id: 5, // Closed
      notes: `Duplicate of #${originalId}`
    }
  });

  console.log(`Marked #${duplicateId} as duplicate of #${originalId}`);
}
```

### Create Issue Chain

Create a sequence of dependent issues:

```python
def create_issue_chain(project_id, issues):
    """
    Create issues that must be done in sequence.
    Each issue follows the previous one.
    """
    created = []

    for i, issue_data in enumerate(issues):
        # Create issue
        response = requests.post(
            f'{base_url}/issues.json',
            headers={
                'X-Redmine-API-Key': api_key,
                'Content-Type': 'application/json'
            },
            json={
                'issue': {
                    'project_id': project_id,
                    **issue_data
                }
            }
        )
        issue = response.json()['issue']
        created.append(issue)

        # Link to previous issue
        if i > 0:
            requests.post(
                f'{base_url}/issues/{created[i-1]["id"]}/relations.json',
                headers={
                    'X-Redmine-API-Key': api_key,
                    'Content-Type': 'application/json'
                },
                json={
                    'relation': {
                        'issue_to_id': issue['id'],
                        'relation_type': 'precedes',
                        'delay': 0
                    }
                }
            )

    return created

# Usage
chain = create_issue_chain('myproject', [
    {'subject': 'Design API', 'tracker_id': 2},
    {'subject': 'Implement API', 'tracker_id': 2},
    {'subject': 'Write Tests', 'tracker_id': 2},
    {'subject': 'Deploy', 'tracker_id': 2}
])
```

### Find Blocking Issues

Get all issues that block a given issue:

```javascript
async function getBlockingIssues(issueId) {
  const response = await client.get(`/issues/${issueId}/relations.json`);

  const blocking = response.data.relations.filter(rel => {
    // Issue is blocked by another
    return rel.relation_type === 'blocked' ||
      (rel.relation_type === 'blocks' && rel.issue_to_id === issueId);
  });

  // Get details of blocking issues
  const blockers = [];
  for (const rel of blocking) {
    const blockerId = rel.issue_id === issueId ? rel.issue_to_id : rel.issue_id;
    const issueResp = await client.get(`/issues/${blockerId}.json`);
    blockers.push(issueResp.data.issue);
  }

  return blockers;
}

// Usage
const blockers = await getBlockingIssues(42);
console.log('Blocked by:', blockers.map(i => `#${i.id}: ${i.subject}`));
```

### Remove All Relations

Clear all relations from an issue:

```python
def remove_all_relations(issue_id):
    # Get all relations
    response = requests.get(
        f'{base_url}/issues/{issue_id}/relations.json',
        headers={'X-Redmine-API-Key': api_key}
    )

    relations = response.json()['relations']

    # Delete each relation
    for rel in relations:
        requests.delete(
            f'{base_url}/relations/{rel["id"]}.json',
            headers={'X-Redmine-API-Key': api_key}
        )
        print(f"Deleted relation {rel['id']}")

    print(f"Removed {len(relations)} relations from issue #{issue_id}")

# Usage
remove_all_relations(42)
```

---

## Permissions

Managing issue relations requires the **Manage issue relations** permission on the project.

---

## Related Resources

- [Authentication](REST-API-Authentication) - API keys and auth methods
- [Issues API](REST-API-Issues) - Managing issues

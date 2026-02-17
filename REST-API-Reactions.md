# Reactions API

The Reactions API allows you to add and remove reactions (likes) on various Redmine objects. Reactions provide a lightweight way for users to express agreement or acknowledgment.

**Note:** Reactions must be enabled in Redmine settings (`Administration > Settings > General > Enable reactions`).

## Supported Object Types

| Type | Description |
|------|-------------|
| Issue | Issues/tickets |
| Journal | Issue comments/changes |
| Message | Forum messages |
| News | News articles |
| Comment | News comments |

## List Reactions

Returns all reactions for a specific object.

```
GET /reactions.json?object_type=:type&object_id=:id
GET /reactions.xml?object_type=:type&object_id=:id
```

### Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| object_type | string | Yes | Type of object (Issue, Journal, Message, News, Comment) |
| object_id | integer | Yes | ID of the object |

### Response

```json
{
  "reactions": [
    {
      "id": 1,
      "user": {"id": 1, "name": "Redmine Admin"},
      "created_on": "2026-02-17T12:00:00Z"
    },
    {
      "id": 2,
      "user": {"id": 2, "name": "John Smith"},
      "created_on": "2026-02-17T13:00:00Z"
    }
  ],
  "total_count": 2,
  "object_type": "Issue",
  "object_id": 1
}
```

### Example

```bash
# Get reactions for Issue #1
curl -H "X-Redmine-API-Key: YOUR_API_KEY" \
  "https://redmine.example.com/reactions.json?object_type=Issue&object_id=1"

# Get reactions for a journal (issue comment)
curl -H "X-Redmine-API-Key: YOUR_API_KEY" \
  "https://redmine.example.com/reactions.json?object_type=Journal&object_id=5"
```

## Add Reaction

Adds a reaction from the current user to an object.

```
POST /reactions.json?object_type=:type&object_id=:id
POST /reactions.xml?object_type=:type&object_id=:id
```

### Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| object_type | string | Yes | Type of object |
| object_id | integer | Yes | ID of the object |

### Response

Returns the created reaction.

```json
{
  "reaction": {
    "id": 3,
    "user": {"id": 1, "name": "Redmine Admin"},
    "object_type": "Issue",
    "object_id": 1,
    "created_on": "2026-02-17T14:00:00Z"
  }
}
```

**Note:** If the user has already reacted to the object, the existing reaction is returned without creating a duplicate.

### Example

```bash
# React to Issue #1
curl -X POST \
  -H "X-Redmine-API-Key: YOUR_API_KEY" \
  "https://redmine.example.com/reactions.json?object_type=Issue&object_id=1"

# React to a forum message
curl -X POST \
  -H "X-Redmine-API-Key: YOUR_API_KEY" \
  "https://redmine.example.com/reactions.json?object_type=Message&object_id=10"
```

## Remove Reaction

Removes the current user's reaction from an object.

```
DELETE /reactions/:id.json?object_type=:type&object_id=:id
DELETE /reactions/:id.xml?object_type=:type&object_id=:id
```

### Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| id | integer | Yes | Reaction ID |
| object_type | string | Yes | Type of object |
| object_id | integer | Yes | ID of the object |

### Response

- Status: `204 No Content` on success

### Example

```bash
# Remove reaction (ID 3) from Issue #1
curl -X DELETE \
  -H "X-Redmine-API-Key: YOUR_API_KEY" \
  "https://redmine.example.com/reactions/3.json?object_type=Issue&object_id=1"
```

**Note:** Users can only remove their own reactions.

## Python Example

```python
import requests

api_key = "YOUR_API_KEY"
base_url = "https://redmine.example.com"
headers = {"X-Redmine-API-Key": api_key}

# Get reactions for an issue
def get_reactions(object_type, object_id):
    response = requests.get(
        f"{base_url}/reactions.json",
        headers=headers,
        params={"object_type": object_type, "object_id": object_id}
    )
    return response.json()

# Add reaction
def add_reaction(object_type, object_id):
    response = requests.post(
        f"{base_url}/reactions.json",
        headers=headers,
        params={"object_type": object_type, "object_id": object_id}
    )
    return response.json()

# Remove reaction
def remove_reaction(reaction_id, object_type, object_id):
    response = requests.delete(
        f"{base_url}/reactions/{reaction_id}.json",
        headers=headers,
        params={"object_type": object_type, "object_id": object_id}
    )
    return response.status_code == 204

# Example usage
reactions = get_reactions("Issue", 1)
print(f"Issue #1 has {reactions['total_count']} reactions")

# Add reaction
result = add_reaction("Issue", 1)
print(f"Added reaction ID: {result['reaction']['id']}")
```

## Node.js Example

```javascript
const axios = require('axios');

const apiKey = 'YOUR_API_KEY';
const baseUrl = 'https://redmine.example.com';

const headers = { 'X-Redmine-API-Key': apiKey };

async function getReactions(objectType, objectId) {
  const response = await axios.get(
    `${baseUrl}/reactions.json`,
    {
      headers,
      params: { object_type: objectType, object_id: objectId }
    }
  );
  return response.data;
}

async function addReaction(objectType, objectId) {
  const response = await axios.post(
    `${baseUrl}/reactions.json`,
    null,
    {
      headers,
      params: { object_type: objectType, object_id: objectId }
    }
  );
  return response.data;
}

async function removeReaction(reactionId, objectType, objectId) {
  await axios.delete(
    `${baseUrl}/reactions/${reactionId}.json`,
    {
      headers,
      params: { object_type: objectType, object_id: objectId }
    }
  );
}

// Example: Toggle reaction on an issue
async function toggleReaction(issueId) {
  const reactions = await getReactions('Issue', issueId);

  // Find current user's reaction
  const myReaction = reactions.reactions.find(r => r.user.id === currentUserId);

  if (myReaction) {
    await removeReaction(myReaction.id, 'Issue', issueId);
    console.log('Reaction removed');
  } else {
    const result = await addReaction('Issue', issueId);
    console.log('Reaction added:', result.reaction.id);
  }
}
```

## Permissions

| Action | Required |
|--------|----------|
| List | View permission for the object |
| Add | Logged in + View permission for the object + Active project |
| Remove | Can only remove own reactions |

## Error Responses

| Status | Description |
|--------|-------------|
| 401 | Unauthorized - Authentication required |
| 403 | Forbidden - Reactions disabled or no permission |
| 404 | Object not found |
| 422 | Invalid object type |

## Notes

- Each user can only have one reaction per object
- Reactions are a "like" system - there are no different reaction types (emoji, etc.)
- Reactions are shown in reverse chronological order (newest first)
- When an object is deleted, all its reactions are automatically deleted

## See Also

- [Issues API](REST-API-Issues) - Issue management
- [Journals API](Journals-REST-API) - Issue comments/changes
- [Messages API](REST-API-Messages) - Forum messages

# Attachments API

Attachments are files uploaded to issues, wiki pages, and other resources. This API allows you to upload, download, and manage file attachments.

## Endpoints Overview

| Method | Path | Description |
|--------|------|-------------|
| GET | /attachments/:id.json | Get attachment metadata |
| GET | /attachments/download/:id/:filename | Download file |
| POST | /uploads.json | Upload a file |
| PATCH | /attachments/:id.json | Update metadata |
| DELETE | /attachments/:id.json | Delete attachment |

---

## Attachment Object

### Fields

| Field | Type | Description | Writable |
|-------|------|-------------|----------|
| id | integer | Unique identifier | No |
| filename | string | File name | Yes |
| filesize | integer | Size in bytes | No |
| content_type | string | MIME type | Yes |
| description | string | Description | Yes |
| content_url | string | Download URL | No |
| author | object | `{id, name}` | No |
| created_on | datetime | Upload timestamp | No |

---

## Get Attachment

Returns attachment metadata.

### Request

`GET /attachments/:id.json`

### Examples

**curl**
```bash
curl -H "X-Redmine-API-Key: YOUR_API_KEY" \
  "https://redmine.example.com/attachments/1.json"
```

**Node.js**
```javascript
const response = await client.get('/attachments/1.json');
const attachment = response.data.attachment;
console.log(`${attachment.filename} (${attachment.filesize} bytes)`);
```

**Python**
```python
response = requests.get(
    f"{base_url}/attachments/1.json",
    headers={'X-Redmine-API-Key': api_key}
)
attachment = response.json()['attachment']
print(f"{attachment['filename']} ({attachment['filesize']} bytes)")
```

### Response

```json
{
  "attachment": {
    "id": 1,
    "filename": "document.pdf",
    "filesize": 245890,
    "content_type": "application/pdf",
    "description": "Project documentation",
    "content_url": "https://redmine.example.com/attachments/download/1/document.pdf",
    "author": {
      "id": 3,
      "name": "Admin User"
    },
    "created_on": "2026-02-17T10:00:00Z"
  }
}
```

---

## Download Attachment

Downloads the actual file content.

### Request

`GET /attachments/download/:id/:filename`

### Examples

**curl**
```bash
# Download and save to file
curl -H "X-Redmine-API-Key: YOUR_API_KEY" \
  -o document.pdf \
  "https://redmine.example.com/attachments/download/1/document.pdf"
```

**Node.js**
```javascript
const fs = require('fs');

const response = await client.get('/attachments/download/1/document.pdf', {
  responseType: 'arraybuffer'
});

fs.writeFileSync('document.pdf', response.data);
```

**Python**
```python
response = requests.get(
    f"{base_url}/attachments/download/1/document.pdf",
    headers={'X-Redmine-API-Key': api_key}
)

with open('document.pdf', 'wb') as f:
    f.write(response.content)
```

---

## Upload File

Uploads a file and returns a token for attaching to issues, wiki pages, etc.

### Request

`POST /uploads.json`

**Important:** The Content-Type must be `application/octet-stream`.

### Query Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| filename | string | Desired filename |

### Examples

**curl**
```bash
# Upload a file
curl -X POST \
  -H "X-Redmine-API-Key: YOUR_API_KEY" \
  -H "Content-Type: application/octet-stream" \
  --data-binary @myfile.pdf \
  "https://redmine.example.com/uploads.json?filename=myfile.pdf"
```

**Node.js**
```javascript
const fs = require('fs');

const fileContent = fs.readFileSync('myfile.pdf');

const response = await axios.post(
  `${process.env.REDMINE_URL}/uploads.json?filename=myfile.pdf`,
  fileContent,
  {
    headers: {
      'X-Redmine-API-Key': process.env.REDMINE_API_KEY,
      'Content-Type': 'application/octet-stream'
    }
  }
);

const token = response.data.upload.token;
console.log(`Upload token: ${token}`);
```

**Python**
```python
with open('myfile.pdf', 'rb') as f:
    response = requests.post(
        f"{base_url}/uploads.json?filename=myfile.pdf",
        headers={
            'X-Redmine-API-Key': api_key,
            'Content-Type': 'application/octet-stream'
        },
        data=f.read()
    )

token = response.json()['upload']['token']
print(f"Upload token: {token}")
```

### Response

**201 Created**

```json
{
  "upload": {
    "id": 28,
    "token": "28.abc123def456..."
  }
}
```

---

## Attach to Issue

Use the upload token when creating or updating an issue:

```bash
curl -X POST \
  -H "X-Redmine-API-Key: YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "issue": {
      "project_id": 1,
      "subject": "Issue with attachment",
      "uploads": [
        {
          "token": "28.abc123def456...",
          "filename": "myfile.pdf",
          "content_type": "application/pdf",
          "description": "Attached document"
        }
      ]
    }
  }' \
  "https://redmine.example.com/issues.json"
```

---

## Update Attachment

Updates attachment metadata (filename, description).

### Request

`PATCH /attachments/:id.json`

### Examples

**curl**
```bash
curl -X PATCH \
  -H "X-Redmine-API-Key: YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "attachment": {
      "filename": "renamed.pdf",
      "description": "Updated description"
    }
  }' \
  "https://redmine.example.com/attachments/1.json"
```

### Response

**204 No Content**

---

## Delete Attachment

Deletes an attachment.

### Request

`DELETE /attachments/:id.json`

### Examples

**curl**
```bash
curl -X DELETE \
  -H "X-Redmine-API-Key: YOUR_API_KEY" \
  "https://redmine.example.com/attachments/1.json"
```

### Response

**204 No Content**

---

## Common Use Cases

### Upload and Attach to Issue

Complete workflow for attaching a file to an issue:

```javascript
async function attachFileToIssue(issueId, filePath, description) {
  const fs = require('fs');
  const path = require('path');

  // 1. Upload the file
  const fileContent = fs.readFileSync(filePath);
  const filename = path.basename(filePath);

  const uploadResponse = await axios.post(
    `${baseUrl}/uploads.json?filename=${filename}`,
    fileContent,
    {
      headers: {
        'X-Redmine-API-Key': apiKey,
        'Content-Type': 'application/octet-stream'
      }
    }
  );

  const token = uploadResponse.data.upload.token;

  // 2. Attach to issue
  await client.put(`/issues/${issueId}.json`, {
    issue: {
      uploads: [
        {
          token: token,
          filename: filename,
          description: description
        }
      ]
    }
  });

  console.log(`Attached ${filename} to issue #${issueId}`);
}
```

### Download All Issue Attachments

Download all attachments from an issue:

```python
import os

def download_issue_attachments(issue_id, output_dir):
    # Get issue with attachments
    response = requests.get(
        f'{base_url}/issues/{issue_id}.json?include=attachments',
        headers={'X-Redmine-API-Key': api_key}
    )
    issue = response.json()['issue']

    os.makedirs(output_dir, exist_ok=True)

    for attachment in issue.get('attachments', []):
        # Download file
        file_response = requests.get(
            attachment['content_url'],
            headers={'X-Redmine-API-Key': api_key}
        )

        filepath = os.path.join(output_dir, attachment['filename'])
        with open(filepath, 'wb') as f:
            f.write(file_response.content)

        print(f"Downloaded: {attachment['filename']}")

# Usage
download_issue_attachments(42, './attachments')
```

---

## Permissions

| Permission | Description |
|------------|-------------|
| :view_files | View attachments |
| :manage_files | Upload, edit, delete attachments |

---

## Related Resources

- [Authentication](REST-API-Authentication) - API keys and auth methods
- [Issues API](REST-API-Issues) - Attaching files to issues
- [Wiki API](REST-API-Wiki) - Attaching files to wiki pages

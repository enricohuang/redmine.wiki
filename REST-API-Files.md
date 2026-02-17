# Files API

The Files API allows you to list and upload files associated with projects and versions.

## Endpoints Overview

| Method | Path | Description |
|--------|------|-------------|
| GET | /projects/:project_id/files.json | List project files |
| POST | /projects/:project_id/files.json | Upload file to project |

---

## File Object

### Fields

| Field | Type | Description |
|-------|------|-------------|
| id | integer | Attachment ID |
| filename | string | File name |
| filesize | integer | Size in bytes |
| content_type | string | MIME type |
| description | string | File description |
| content_url | string | Download URL |
| author | object | `{id, name}` uploader |
| created_on | datetime | Upload timestamp |
| version | object | `{id, name}` associated version |
| digest | string | File checksum |
| downloads | integer | Download count |

---

## List Files

Returns all files for a project.

### Request

`GET /projects/:project_id/files.json`

### Examples

**curl**
```bash
curl -H "X-Redmine-API-Key: YOUR_API_KEY" \
  "https://redmine.example.com/projects/myproject/files.json"
```

**Node.js**
```javascript
const response = await client.get('/projects/myproject/files.json');
const files = response.data.files;

files.forEach(file => {
  console.log(`${file.filename} (${file.filesize} bytes)`);
});
```

**Python**
```python
response = requests.get(
    f"{base_url}/projects/myproject/files.json",
    headers={'X-Redmine-API-Key': api_key}
)

for file in response.json()['files']:
    size_kb = file['filesize'] / 1024
    print(f"{file['filename']} ({size_kb:.1f} KB)")
```

### Response

```json
{
  "files": [
    {
      "id": 8,
      "filename": "project_file.zip",
      "filesize": 320000,
      "content_type": "application/zip",
      "description": "Project archive",
      "content_url": "https://redmine.example.com/attachments/download/8/project_file.zip",
      "author": {
        "id": 2,
        "name": "John Smith"
      },
      "created_on": "2026-02-15T10:00:00Z",
      "digest": "b91e08d0cf966d5c6ff411bd8c4cc3a2",
      "downloads": 25
    },
    {
      "id": 9,
      "filename": "release_v1.0.zip",
      "filesize": 452000,
      "content_type": "application/zip",
      "description": "Version 1.0 release package",
      "content_url": "https://redmine.example.com/attachments/download/9/release_v1.0.zip",
      "author": {
        "id": 2,
        "name": "John Smith"
      },
      "created_on": "2026-02-10T14:00:00Z",
      "version": {
        "id": 1,
        "name": "1.0"
      },
      "digest": "b91e08d0cf966d5c6ff411bd8c4cc3a2",
      "downloads": 150
    }
  ]
}
```

---

## Upload File

Uploads a file to a project. This is a two-step process:

1. Upload the file content to get a token
2. Create the file entry with the token

### Step 1: Upload File Content

`POST /uploads.json`

```bash
curl -X POST \
  -H "X-Redmine-API-Key: YOUR_API_KEY" \
  -H "Content-Type: application/octet-stream" \
  --data-binary @myfile.zip \
  "https://redmine.example.com/uploads.json?filename=myfile.zip"
```

**Response:**
```json
{
  "upload": {
    "id": 28,
    "token": "28.abc123def456..."
  }
}
```

### Step 2: Create File Entry

`POST /projects/:project_id/files.json`

### Request Body

```json
{
  "file": {
    "token": "28.abc123def456...",
    "filename": "myfile.zip",
    "description": "Important project file",
    "version_id": 1
  }
}
```

### Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| token | string | Yes | Upload token from step 1 |
| filename | string | No | Override filename |
| description | string | No | File description |
| version_id | integer | No | Associate with version |

### Complete Examples

**curl**
```bash
# Step 1: Upload file content
TOKEN=$(curl -s -X POST \
  -H "X-Redmine-API-Key: YOUR_API_KEY" \
  -H "Content-Type: application/octet-stream" \
  --data-binary @release.zip \
  "https://redmine.example.com/uploads.json?filename=release.zip" \
  | jq -r '.upload.token')

# Step 2: Create file entry
curl -X POST \
  -H "X-Redmine-API-Key: YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d "{
    \"file\": {
      \"token\": \"$TOKEN\",
      \"description\": \"Release package\",
      \"version_id\": 1
    }
  }" \
  "https://redmine.example.com/projects/myproject/files.json"
```

**Node.js**
```javascript
const fs = require('fs');
const path = require('path');

async function uploadProjectFile(projectId, filePath, options = {}) {
  const filename = path.basename(filePath);
  const fileContent = fs.readFileSync(filePath);

  // Step 1: Upload file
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

  // Step 2: Create file entry
  const fileResponse = await client.post(
    `/projects/${projectId}/files.json`,
    {
      file: {
        token: token,
        filename: options.filename || filename,
        description: options.description,
        version_id: options.versionId
      }
    }
  );

  console.log(`Uploaded: ${filename}`);
  return fileResponse.data;
}

// Usage
await uploadProjectFile('myproject', './release.zip', {
  description: 'Release package v1.0',
  versionId: 1
});
```

**Python**
```python
import os

def upload_project_file(project_id, file_path, description=None, version_id=None):
    filename = os.path.basename(file_path)

    # Step 1: Upload file content
    with open(file_path, 'rb') as f:
        upload_response = requests.post(
            f'{base_url}/uploads.json?filename={filename}',
            headers={
                'X-Redmine-API-Key': api_key,
                'Content-Type': 'application/octet-stream'
            },
            data=f.read()
        )

    token = upload_response.json()['upload']['token']

    # Step 2: Create file entry
    file_data = {'token': token}
    if description:
        file_data['description'] = description
    if version_id:
        file_data['version_id'] = version_id

    response = requests.post(
        f'{base_url}/projects/{project_id}/files.json',
        headers={
            'X-Redmine-API-Key': api_key,
            'Content-Type': 'application/json'
        },
        json={'file': file_data}
    )

    print(f"Uploaded: {filename}")
    return response.json()

# Usage
upload_project_file('myproject', './release.zip',
    description='Release package v1.0',
    version_id=1
)
```

### Response

**201 Created**

---

## Common Use Cases

### Download All Project Files

Download all files from a project:

```python
import os

def download_project_files(project_id, output_dir):
    """Download all files from a project."""
    os.makedirs(output_dir, exist_ok=True)

    response = requests.get(
        f'{base_url}/projects/{project_id}/files.json',
        headers={'X-Redmine-API-Key': api_key}
    )

    files = response.json()['files']

    for file_info in files:
        # Download file
        file_response = requests.get(
            file_info['content_url'],
            headers={'X-Redmine-API-Key': api_key}
        )

        # Save to disk
        filepath = os.path.join(output_dir, file_info['filename'])
        with open(filepath, 'wb') as f:
            f.write(file_response.content)

        print(f"Downloaded: {file_info['filename']}")

    print(f"\nDownloaded {len(files)} files to {output_dir}")

# Usage
download_project_files('myproject', './downloads')
```

### List Files by Version

Get files associated with a specific version:

```javascript
async function getVersionFiles(projectId, versionId) {
  const response = await client.get(`/projects/${projectId}/files.json`);

  return response.data.files.filter(
    file => file.version?.id === versionId
  );
}

// Usage
const releaseFiles = await getVersionFiles('myproject', 1);
console.log(`Version 1.0 has ${releaseFiles.length} files`);
```

### Upload Release Files

Upload multiple files for a release:

```javascript
async function uploadReleaseFiles(projectId, versionId, filePaths) {
  const results = [];

  for (const filePath of filePaths) {
    try {
      const result = await uploadProjectFile(projectId, filePath, {
        versionId: versionId
      });
      results.push({ path: filePath, success: true });
    } catch (error) {
      results.push({ path: filePath, success: false, error: error.message });
    }
  }

  return results;
}

// Usage
const results = await uploadReleaseFiles('myproject', 1, [
  './build/app.zip',
  './docs/manual.pdf',
  './CHANGELOG.md'
]);
```

### Get File Statistics

Show file download statistics:

```python
def file_statistics(project_id):
    """Get download statistics for project files."""
    response = requests.get(
        f'{base_url}/projects/{project_id}/files.json',
        headers={'X-Redmine-API-Key': api_key}
    )

    files = response.json()['files']

    total_size = sum(f['filesize'] for f in files)
    total_downloads = sum(f['downloads'] for f in files)

    print(f"\nProject Files Statistics")
    print(f"{'='*40}")
    print(f"Total files: {len(files)}")
    print(f"Total size: {total_size / 1024 / 1024:.2f} MB")
    print(f"Total downloads: {total_downloads}")

    print(f"\nTop downloaded files:")
    for f in sorted(files, key=lambda x: x['downloads'], reverse=True)[:5]:
        print(f"  {f['filename']}: {f['downloads']} downloads")

# Usage
file_statistics('myproject')
```

---

## Permissions

| Permission | Description |
|------------|-------------|
| :view_files | View project files |
| :manage_files | Upload and delete files |

---

## Related Resources

- [Authentication](REST-API-Authentication) - API keys and auth methods
- [Attachments API](REST-API-Attachments) - File attachments on issues
- [Versions API](REST-API-Versions) - Version management
- [Projects API](REST-API-Projects) - Project management

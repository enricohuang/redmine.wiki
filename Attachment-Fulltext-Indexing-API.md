# Attachment Fulltext Indexing API

This API enables external indexer programs to extract and store fulltext content from attachments (PDFs, Word documents, etc.), making file contents searchable through Redmine's search functionality.

## Overview

The fulltext indexing API is designed for automated indexer services that:
1. Query Redmine for attachments that need indexing
2. Download the attachment files
3. Extract text content (using tools like Apache Tika, pdftotext, etc.)
4. Store the extracted text back in Redmine

Once indexed, the fulltext content is searchable through Redmine's standard search and Elasticsearch (if enabled).

## Authentication

This API uses a **dedicated indexer API key**, separate from user API keys, for security. The key is configured in Administration > Settings > API.

### Configuration

1. Go to **Administration > Settings > API**
2. Enable **"Enable attachment fulltext indexer API"**
3. Set **"Attachment fulltext indexer API key"** to a secure random string

### Passing the Key

Include the key in requests using either:

**Header (recommended)**
```
X-Redmine-Indexer-Key: YOUR_INDEXER_KEY
```

**Query parameter**
```
?indexer_key=YOUR_INDEXER_KEY
```

---

## Endpoints Overview

| Method | Path | Description |
|--------|------|-------------|
| GET | /attachments/fulltext.json | List attachments for indexing |
| GET | /attachments/:id/fulltext.json | Get fulltext status |
| PATCH | /attachments/:id/fulltext.json | Update fulltext content |
| POST | /attachments/fulltext/batch.json | Batch update multiple attachments |

---

## Fulltext Object

### Fields

| Field | Type | Description |
|-------|------|-------------|
| status | string | `pending`, `indexed`, `failed`, `skipped` |
| content | text | Extracted fulltext (only for indexed status) |
| error_message | string | Error description (for failed/skipped) |
| extractor_version | string | Version of the extractor that processed this |
| indexed_at | datetime | When the content was last indexed |

### Statuses

| Status | Description |
|--------|-------------|
| pending | Needs to be indexed |
| indexed | Successfully indexed with content |
| failed | Extraction failed (e.g., password protected, corrupted) |
| skipped | Intentionally skipped (e.g., unsupported format, too large) |

---

## List Attachments for Indexing

Returns a paginated list of attachments with their fulltext status.

### Request

`GET /attachments/fulltext.json`

### Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| status | string | `pending` | Filter by status: `pending`, `indexed`, `failed`, `skipped`, `all` |
| content_type | string | - | Filter by MIME type (e.g., `application/pdf`) |
| since | datetime | - | Only attachments created after this ISO8601 datetime |
| extractor_version | string | - | Exclude attachments indexed with this version (for re-indexing) |
| limit | integer | 100 | Results per page (max: 1000) |
| offset | integer | 0 | Pagination offset |

### Examples

**Get pending attachments**
```bash
curl -H "X-Redmine-Indexer-Key: YOUR_KEY" \
  "https://redmine.example.com/attachments/fulltext.json?status=pending&limit=100"
```

**Get PDFs that need re-indexing with new extractor**
```bash
curl -H "X-Redmine-Indexer-Key: YOUR_KEY" \
  "https://redmine.example.com/attachments/fulltext.json?content_type=application/pdf&extractor_version=2.0.0"
```

**Python indexer example**
```python
import requests

def get_pending_attachments(base_url, api_key, limit=100):
    """Fetch attachments that need indexing."""
    response = requests.get(
        f"{base_url}/attachments/fulltext.json",
        params={'status': 'pending', 'limit': limit},
        headers={'X-Redmine-Indexer-Key': api_key}
    )
    response.raise_for_status()
    data = response.json()
    return data['attachments'], data['total_count']
```

### Response

```json
{
  "total_count": 42,
  "offset": 0,
  "limit": 100,
  "attachments": [
    {
      "id": 123,
      "filename": "report.pdf",
      "content_type": "application/pdf",
      "filesize": 245890,
      "created_on": "2026-02-17T10:00:00Z",
      "content_url": "https://redmine.example.com/attachments/download/123/report.pdf",
      "fulltext": {
        "status": "pending",
        "indexed_at": null,
        "extractor_version": null,
        "error_message": null
      }
    }
  ]
}
```

---

## Get Fulltext Status

Returns the fulltext status and content for a single attachment.

### Request

`GET /attachments/:id/fulltext.json`

### Examples

```bash
curl -H "X-Redmine-Indexer-Key: YOUR_KEY" \
  "https://redmine.example.com/attachments/123/fulltext.json"
```

### Response

```json
{
  "attachment": {
    "id": 123,
    "filename": "report.pdf",
    "content_type": "application/pdf",
    "filesize": 245890,
    "created_on": "2026-02-17T10:00:00Z",
    "content_url": "https://redmine.example.com/attachments/download/123/report.pdf",
    "fulltext": {
      "status": "indexed",
      "content": "This is the extracted text from the PDF document...",
      "indexed_at": "2026-02-17T12:30:00Z",
      "extractor_version": "1.0.0",
      "error_message": null
    }
  }
}
```

---

## Update Fulltext Content

Updates the fulltext content for a single attachment.

### Request

`PATCH /attachments/:id/fulltext.json`

### Parameters

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| status | string | Yes | `indexed`, `failed`, `skipped`, `pending` |
| content | text | For indexed | Extracted text content |
| error_message | string | For failed/skipped | Error description |
| extractor_version | string | No | Version identifier for the extractor |

### Examples

**Mark as indexed with content**
```bash
curl -X PATCH \
  -H "X-Redmine-Indexer-Key: YOUR_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "fulltext": {
      "content": "Extracted text from the document...",
      "status": "indexed",
      "extractor_version": "1.0.0"
    }
  }' \
  "https://redmine.example.com/attachments/123/fulltext.json"
```

**Mark as failed**
```bash
curl -X PATCH \
  -H "X-Redmine-Indexer-Key: YOUR_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "fulltext": {
      "status": "failed",
      "error_message": "Password protected PDF",
      "extractor_version": "1.0.0"
    }
  }' \
  "https://redmine.example.com/attachments/123/fulltext.json"
```

**Python indexer example**
```python
import requests
import subprocess

def index_attachment(base_url, api_key, attachment):
    """Download, extract, and index an attachment."""
    # Download the file
    file_response = requests.get(
        attachment['content_url'],
        headers={'X-Redmine-Indexer-Key': api_key}
    )

    # Extract text (example using pdftotext)
    try:
        result = subprocess.run(
            ['pdftotext', '-', '-'],
            input=file_response.content,
            capture_output=True,
            timeout=30
        )
        content = result.stdout.decode('utf-8')

        # Update Redmine with extracted content
        requests.patch(
            f"{base_url}/attachments/{attachment['id']}/fulltext.json",
            headers={'X-Redmine-Indexer-Key': api_key},
            json={
                'fulltext': {
                    'content': content,
                    'status': 'indexed',
                    'extractor_version': '1.0.0'
                }
            }
        )
    except Exception as e:
        # Mark as failed
        requests.patch(
            f"{base_url}/attachments/{attachment['id']}/fulltext.json",
            headers={'X-Redmine-Indexer-Key': api_key},
            json={
                'fulltext': {
                    'status': 'failed',
                    'error_message': str(e),
                    'extractor_version': '1.0.0'
                }
            }
        )
```

### Response

Returns the updated attachment object (same format as Get Fulltext Status).

---

## Batch Update

Updates fulltext content for multiple attachments in a single request.

### Request

`POST /attachments/fulltext/batch.json`

### Parameters

```json
{
  "attachments": [
    {
      "id": 123,
      "content": "Extracted text...",
      "status": "indexed",
      "extractor_version": "1.0.0"
    },
    {
      "id": 124,
      "status": "failed",
      "error_message": "Password protected"
    }
  ]
}
```

### Examples

```bash
curl -X POST \
  -H "X-Redmine-Indexer-Key: YOUR_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "attachments": [
      {"id": 123, "content": "Text from doc 1...", "status": "indexed", "extractor_version": "1.0"},
      {"id": 124, "content": "Text from doc 2...", "status": "indexed", "extractor_version": "1.0"},
      {"id": 125, "status": "failed", "error_message": "Corrupted file"}
    ]
  }' \
  "https://redmine.example.com/attachments/fulltext/batch.json"
```

### Response

```json
{
  "success": [
    {"id": 123, "status": "indexed"},
    {"id": 124, "status": "indexed"},
    {"id": 125, "status": "failed"}
  ],
  "errors": []
}
```

If some attachments fail:

```json
{
  "success": [
    {"id": 123, "status": "indexed"}
  ],
  "errors": [
    {"id": 999, "error": "Attachment not found"},
    {"id": 124, "error": "Invalid status: invalid_status"}
  ]
}
```

---

## Supported Content Types

The following file types are considered indexable by default:

### Documents
- PDF (application/pdf)
- Microsoft Word (.doc, .docx)
- Microsoft Excel (.xls, .xlsx)
- Microsoft PowerPoint (.ppt, .pptx)
- OpenDocument formats (.odt, .ods, .odp)
- Rich Text Format (.rtf)

### Text Files
- Plain text (.txt)
- Markdown (.md)
- HTML (.html, .htm)
- CSV (.csv)
- XML (.xml)
- JSON (.json)

---

## Indexer Implementation Tips

### Basic Workflow

```
1. GET /attachments/fulltext.json?status=pending&limit=100
2. For each attachment:
   a. Download file from content_url
   b. Extract text using appropriate tool
   c. PATCH /attachments/:id/fulltext.json with result
3. Repeat until no more pending attachments
```

### Recommended Tools

| File Type | Tool |
|-----------|------|
| PDF | pdftotext, Apache Tika |
| Office docs | Apache Tika, LibreOffice |
| Text files | Direct read |
| HTML | html2text, BeautifulSoup |

### Performance Tips

1. **Use batch updates** - Process multiple files, then batch update
2. **Track extractor versions** - Use `extractor_version` to enable re-indexing when your extractor improves
3. **Handle failures gracefully** - Mark files as `failed` or `skipped` rather than leaving them pending forever
4. **Use pagination** - Process in batches of 100-500 attachments

### Example: Simple Python Indexer

```python
#!/usr/bin/env python3
"""Simple Redmine attachment fulltext indexer using Apache Tika."""

import requests
import sys
from tika import parser

REDMINE_URL = "https://redmine.example.com"
INDEXER_KEY = "your_indexer_api_key"
EXTRACTOR_VERSION = "tika-2.9.0"

def main():
    headers = {'X-Redmine-Indexer-Key': INDEXER_KEY}

    while True:
        # Get pending attachments
        response = requests.get(
            f"{REDMINE_URL}/attachments/fulltext.json",
            params={'status': 'pending', 'limit': 50},
            headers=headers
        )
        data = response.json()

        if not data['attachments']:
            print("No more pending attachments")
            break

        results = []
        for att in data['attachments']:
            try:
                # Download file
                file_resp = requests.get(att['content_url'], headers=headers)

                # Extract text with Tika
                parsed = parser.from_buffer(file_resp.content)
                content = parsed.get('content', '').strip()

                results.append({
                    'id': att['id'],
                    'content': content[:1000000],  # Limit to 1MB
                    'status': 'indexed',
                    'extractor_version': EXTRACTOR_VERSION
                })
                print(f"Indexed: {att['filename']}")

            except Exception as e:
                results.append({
                    'id': att['id'],
                    'status': 'failed',
                    'error_message': str(e)[:255],
                    'extractor_version': EXTRACTOR_VERSION
                })
                print(f"Failed: {att['filename']} - {e}")

        # Batch update
        requests.post(
            f"{REDMINE_URL}/attachments/fulltext/batch.json",
            headers=headers,
            json={'attachments': results}
        )

if __name__ == '__main__':
    main()
```

---

## Error Responses

### 401 Unauthorized
Invalid or missing API key.

```json
{"error": "Invalid indexer API key"}
```

### 503 Service Unavailable
API is disabled or not configured.

```json
{"error": "Attachment fulltext indexer API is disabled. Enable it in Administration > Settings > API."}
```

### 404 Not Found
Attachment does not exist.

```json
{"error": "Attachment not found"}
```

### 400 Bad Request
Invalid parameters.

```json
{"error": "Invalid status: invalid_status"}
```

---

## Search Integration

Once attachments are indexed, the fulltext content becomes searchable through Redmine's search functionality.

### Search API

To search attachment content via the API, use the `attachments` parameter:

```bash
# Search including attachment content
curl -H "X-Redmine-API-Key: YOUR_KEY" \
  "https://redmine.example.com/search.json?q=search+term&attachments=1"
```

| Parameter | Value | Description |
|-----------|-------|-------------|
| attachments | `0` | Don't search attachment content (default) |
| attachments | `1` | Search attachment filenames, descriptions, AND fulltext content |
| attachments | `only` | Only search attachments (use with `titles_only=1`) |

### Example: Find issues by PDF content

```bash
# Find issues with attachments containing "quarterly report"
curl -H "X-Redmine-API-Key: YOUR_KEY" \
  "https://redmine.example.com/search.json?q=quarterly+report&attachments=1&issues=1"
```

### Search Backends

| Backend | Behavior |
|---------|----------|
| **Database** | Respects the `attachments` parameter. Set `attachments=1` to include fulltext content in search. |
| **Elasticsearch** | Always includes fulltext content in search results for better relevance. |

### Web UI

In the Redmine web interface, users can check the "Attachments" checkbox in the search form to include attachment content (filenames, descriptions, and fulltext) in their search.

# Elasticsearch Search

This Redmine fork includes optional Elasticsearch integration for faster, more powerful full-text search.

---

## Overview

When enabled, Elasticsearch provides:

- **Faster searches** - Especially beneficial for large databases
- **Better relevance** - Results ranked by relevance score
- **Highlighted matches** - Search terms highlighted in results
- **Transparent integration** - Uses existing search UI, no learning curve

### Search Results

![Elasticsearch Search Results](images/elasticsearch-search-results.png)

---

## Requirements

| Requirement | Details |
|-------------|---------|
| **Elasticsearch** | Version 8.x (8.12+ recommended) |
| **Ruby gem** | `elasticsearch` (~> 8.0) - included in Gemfile |
| **Memory** | ES requires at least 2GB RAM |
| **Disk space** | Index size varies, typically 10-20% of database size |

---

## Quick Start

### 1. Install Elasticsearch

Download from [elastic.co](https://www.elastic.co/downloads/elasticsearch) or use Docker:

```bash
# Docker (easiest)
docker run -d --name elasticsearch \
  -p 9200:9200 \
  -e "discovery.type=single-node" \
  -e "xpack.security.enabled=false" \
  elasticsearch:8.12.0
```

### 2. Configure Redmine

Edit `config/elasticsearch.yml`:

```yaml
production:
  hosts: localhost:9200
  index_prefix: redmine_production
```

### 3. Create Index & Import Data

```bash
bundle exec rake redmine:elasticsearch:create_index
bundle exec rake redmine:elasticsearch:reindex_all
```

### 4. Verify

```bash
bundle exec rake redmine:elasticsearch:check
```

---

## What Gets Indexed

| Content Type | Fields Indexed |
|--------------|----------------|
| **Issues** | Subject, description, journal notes, custom fields |
| **Wiki pages** | Title, content |
| **News** | Title, summary, description |
| **Forum messages** | Subject, content |
| **Documents** | Title, description |
| **Changesets** | Revision, commit message |
| **Projects** | Name, identifier, description |

### Attachments

Currently, only attachment **filenames and descriptions** are indexed, not file contents. Full-text search inside PDFs, Word documents, etc. is not supported.

---

## REST API

The fork exposes the Elasticsearch backend as a JSON endpoint at
`/elasticsearch_search.json`. This lets external tools (CI, scripts, AI
agents) issue ES-flavored searches without scraping the HTML page.

### Request

`GET /elasticsearch_search.json`

| Parameter | Type | Description |
|---|---|---|
| `q` | string | Search query (required) |
| `project_id` | int / identifier | Restrict to one project |
| `types[]` | string (repeatable) | Restrict to types: `issue`, `wiki_page`, `news`, `message`, `changeset`, `document`, `project`. Omit to search all. |
| `search_in` | string | `all` (default), `title`, or `content` |
| `from_date` / `to_date` | YYYY-MM-DD | Date range filter |
| `sort_by` | string | `relevance` (default), `date`, `updated_on` |
| `include_closed` | `1` / `0` | Include closed issues (default `0`) |
| `limit` | int | Page size (default 25) |
| `page` | int | 1-indexed page |

### Response

```json
{
  "query": "login crash",
  "total_count": 42,
  "results": [
    {
      "type": "issue",
      "id": 1234,
      "title": "Login crash on iOS",
      "highlight": "...login <mark>crash</mark> after upgrade...",
      "score": 4.21,
      "project": {"id": 1, "name": "Mobile"},
      "url": "https://redmine.example.com/issues/1234",
      "created_on": "2026-02-01T00:00:00Z",
      "updated_on": "2026-02-15T00:00:00Z"
    }
  ],
  "aggregations": {
    "by_type": [{"key": "issue", "doc_count": 30}, ...],
    "by_project": [{"key": "Mobile", "doc_count": 25}, ...],
    "by_date": [{"key": "2026-02", "doc_count": 12}, ...]
  }
}
```

`<mark>...</mark>` tags wrap the matched substrings in `highlight`.

### Errors

| Status | Cause |
|---|---|
| 401 / 403 | API key missing or insufficient permission |
| 503 | Elasticsearch is configured but unreachable; falls back to DB search in the HTML view, but the JSON endpoint surfaces the failure |

### Example

```bash
curl -H "X-Redmine-API-Key: $KEY" \
  "https://redmine.example.com/elasticsearch_search.json?q=login+crash&project_id=mobile&types[]=issue"
```

The [redmine-cli](https://github.com/enricohuang/redmine/tree/master/clients/redmine-cli) wraps this as `redmine elasticsearch search` and `redmine elasticsearch stats`.

---

## Search Features

### Advanced Search Link

When Elasticsearch is enabled, an "Advanced Search" link appears on the standard search page:

![Advanced Search Link](images/search-with-advanced-link.png)

### Advanced Search Page

The Advanced Search page provides more powerful search options:

![Advanced Search Results](images/advanced-search-results.png)

Features include:

- **Search field selection** - Search all fields, titles only, or content only
- **Content type filtering** - Filter by issues, wiki pages, news, messages, documents, changesets, projects
- **Date range filtering** - Search within a specific date range
- **Sort options** - Sort by relevance, date (newest/oldest), or last updated
- **Project filtering** - Search within specific projects
- **Faceted results** - Sidebar shows result counts by type and project

### Search Options Panel

Expand "Search Options" to access all filtering capabilities:

![Advanced Search Options](images/advanced-search-options.png)

### Filtered Search

Filter results by content type using checkboxes:

![Filtered Search](images/elasticsearch-filtered-search.png)

### Project-Scoped Search

Search within a specific project:

![Project Search](images/elasticsearch-project-search.png)

---

## Data Synchronization

### Automatic Sync

When Elasticsearch is enabled, content is automatically indexed when:

- Issues are created, updated, or deleted
- Wiki pages are edited
- News is posted or modified
- Forum messages are created
- Documents are added or modified
- Projects are created or updated

Indexing happens **asynchronously** via background jobs to avoid slowing down the UI.

### Manual Sync

If the index gets out of sync, use rake tasks:

```bash
# Reindex everything
bundle exec rake redmine:elasticsearch:reindex_all

# Reindex specific content type
bundle exec rake redmine:elasticsearch:reindex_issues
bundle exec rake redmine:elasticsearch:reindex_wiki_pages

# Check consistency
bundle exec rake redmine:elasticsearch:check_consistency
```

### Sync Limitations

| Scenario | Behavior |
|----------|----------|
| **Bulk imports** | Not automatically indexed. Run `reindex_all` after bulk operations |
| **Direct database changes** | Not detected. Always use Redmine's UI or API |
| **ES downtime** | Changes made while ES is down need manual reindex |
| **Permission changes** | Role/membership changes take effect immediately (computed at search time) |

---

## Permission Handling

Elasticsearch search **respects all Redmine permissions**. Users only see content they're authorized to access.

### How It Works

```mermaid
flowchart TD
    A[User Search Query] --> B[SearchController]
    B --> C{ES Available?}
    C -->|Yes| D[Elasticsearch Query]
    C -->|No| E[Database Search]
    D --> F[ES Permission Filter]
    F --> G[Coarse Filtering in ES]
    G --> H[Return Candidates]
    H --> I[Fine-grained Ruby Filter]
    I --> J[Authorized Results Only]
    E --> J
    J --> K[Display to User]
```

### Permission Rules

| Content | Who Can See |
|---------|-------------|
| **Public project content** | Everyone |
| **Private project content** | Project members only |
| **Private issues** | Author, assignee, or users with `view_private_issues` permission |
| **Private notes** | Users with `view_private_notes` permission |
| **Role-based visibility** | Respects role's "Issues visibility" setting (all/default/own) |

### Important Notes

- Permission filtering is computed **at search time**, not at index time
- When roles or memberships change, search results update **immediately**
- Anonymous users only see content from **public projects**
- Admin users can see **all content**

---

## Limitations

### What's NOT Supported

| Limitation | Details |
|------------|---------|
| **Attachment content** | File contents (PDF, Word) not searchable |
| **Custom field filtering** | Can search custom field values, but not filter by them |
| **Saved queries** | ES search doesn't integrate with saved issue queries |

### Performance Considerations

| Scenario | Recommendation |
|----------|----------------|
| **Large result sets** | Use type filters to narrow results |
| **Many private issues** | May require over-fetching for accurate pagination |
| **Frequent permission changes** | Consider periodic full reindex for consistency |

### Fallback Behavior

If Elasticsearch is unavailable:
- Search **automatically falls back** to database search
- No user action required
- Slightly slower but fully functional

---

## Configuration Reference

### config/elasticsearch.yml

```yaml
# Elasticsearch Configuration for Redmine
#
# This file configures the connection to Elasticsearch for full-text search.
# Elasticsearch search is optional - if disabled or unavailable, Redmine will
# fall back to the standard database search.

default: &default
  hosts: localhost:9200
  request_timeout: 30
  retry_on_failure: 3
  log: false
  highlight:
    enabled: true
    fragment_size: 150
    number_of_fragments: 3

development:
  <<: *default
  index_prefix: redmine_development
  log: false

test:
  <<: *default
  index_prefix: redmine_test
  # Disable ES in test environment by default
  # Tests will use database search unless explicitly testing ES
  hosts: null

production:
  <<: *default
  index_prefix: redmine_production
  hosts: <%= ENV.fetch('ELASTICSEARCH_URL', 'localhost:9200') %>
  log: false
```

### Configuration Options

| Option | Default | Description |
|--------|---------|-------------|
| `hosts` | `localhost:9200` | ES server address |
| `index_prefix` | `redmine` | Index name prefix |
| `request_timeout` | `30` | Request timeout in seconds |
| `retry_on_failure` | `3` | Number of retries for failed requests |
| `log` | `false` | Enable request logging |
| `highlight.enabled` | `true` | Enable result highlighting |
| `highlight.fragment_size` | `150` | Highlight snippet size in characters |
| `highlight.number_of_fragments` | `3` | Max highlight snippets per result |

### Environment Variables

| Variable | Description |
|----------|-------------|
| `ELASTICSEARCH_URL` | Override ES host in production |
| `ELASTICSEARCH_DISABLED` | Set to `true` to force database search |

---

## Rake Tasks Reference

| Task | Description |
|------|-------------|
| `redmine:elasticsearch:check` | Verify ES connectivity and index status |
| `redmine:elasticsearch:create_index` | Create index with mappings |
| `redmine:elasticsearch:delete_index` | Delete the index (with confirmation) |
| `redmine:elasticsearch:reindex_all` | Reindex all content types |
| `redmine:elasticsearch:reindex_issues` | Reindex only issues |
| `redmine:elasticsearch:reindex_wiki_pages` | Reindex only wiki pages |
| `redmine:elasticsearch:reindex_news` | Reindex only news |
| `redmine:elasticsearch:reindex_messages` | Reindex only forum messages |
| `redmine:elasticsearch:reindex_changesets` | Reindex only changesets |
| `redmine:elasticsearch:reindex_documents` | Reindex only documents |
| `redmine:elasticsearch:reindex_projects` | Reindex only projects |
| `redmine:elasticsearch:stats` | Show index statistics |
| `redmine:elasticsearch:check_consistency` | Find missing/orphaned documents |

### Batch Size

Control indexing batch size with environment variable:

```bash
BATCH_SIZE=1000 bundle exec rake redmine:elasticsearch:reindex_all
```

---

## Troubleshooting

### Search returns no results

1. Check ES is running: `curl http://localhost:9200`
2. Check index exists: `bundle exec rake redmine:elasticsearch:check`
3. Reindex if needed: `bundle exec rake redmine:elasticsearch:reindex_all`

### Results are stale/missing

```bash
# Check consistency
bundle exec rake redmine:elasticsearch:check_consistency

# Reindex affected content
bundle exec rake redmine:elasticsearch:reindex_issues
```

### Permission errors in results

- Verify user's project memberships
- Check role permissions for `view_issues`, `view_wiki_pages`, etc.
- Admin users should see all content

### ES connection refused

1. Check ES is running on configured host/port
2. Check firewall rules
3. Verify `config/elasticsearch.yml` settings

---

## Architecture

```mermaid
flowchart TB
    subgraph Redmine
        subgraph Models
            Issue
            WikiPage
            News
            Message
        end

        subgraph "Indexing Layer"
            Callbacks[after_commit callbacks]
            Job[ElasticsearchIndexJob]
            Indexer[Elasticsearch::Indexer]
        end

        subgraph "Search Layer"
            Controller[SearchController]
            Adapter[SearchAdapter]
            Searcher[Elasticsearch::Searcher]
            PermFilter[PermissionFilter]
        end
    end

    subgraph "Elasticsearch Server"
        ES[(Index)]
    end

    Models --> Callbacks
    Callbacks --> Job
    Job --> Indexer
    Indexer --> ES

    Controller --> Adapter
    Adapter --> Searcher
    Searcher --> PermFilter
    PermFilter --> ES
    ES --> Searcher
    Searcher --> Controller
```

### Component Description

| Component | Description |
|-----------|-------------|
| **Model Callbacks** | Trigger indexing on create/update/delete |
| **ElasticsearchIndexJob** | Background job for async indexing |
| **Elasticsearch::Indexer** | Handles index operations and document building |
| **SearchController** | Entry point for search requests |
| **SearchAdapter** | Adapts ES results to Redmine's search interface |
| **Elasticsearch::Searcher** | Builds and executes ES queries |
| **PermissionFilter** | Builds permission-aware ES filters |

---

## See Also

- [User Guide - Search](User-Guide-Search) - How to use search
- [REST API](REST-API) - Search API endpoint (`GET /search.json?q=keyword`)

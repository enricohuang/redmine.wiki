# Elasticsearch Search

This Redmine fork includes optional Elasticsearch integration for faster, more powerful full-text search.

---

## Overview

When enabled, Elasticsearch provides:

- **Faster searches** - Especially beneficial for large databases
- **Better relevance** - Results ranked by relevance score
- **Highlighted matches** - Search terms highlighted in results
- **Transparent integration** - Uses existing search UI, no learning curve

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

1. **Search query** sent to Elasticsearch with permission filters
2. **Coarse filtering** in ES (project membership, public/private)
3. **Fine-grained filtering** in Ruby (private issues, role-based visibility)
4. **Only authorized results** returned to user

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
| **Advanced syntax** | No support for field-specific search like `subject:bug` |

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
default: &default
  hosts: localhost:9200        # ES server address
  request_timeout: 30          # Request timeout in seconds
  retry_on_failure: 3          # Retry failed requests
  log: false                   # Enable request logging
  highlight:
    enabled: true              # Enable result highlighting
    fragment_size: 150         # Highlight snippet size
    number_of_fragments: 3     # Max snippets per result

development:
  <<: *default
  index_prefix: redmine_dev
  log: true

production:
  <<: *default
  index_prefix: redmine_prod
  hosts: <%= ENV['ELASTICSEARCH_URL'] || 'localhost:9200' %>
```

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

```
┌─────────────────────────────────────────────────────────────────┐
│                         Redmine                                  │
│                                                                  │
│  ┌──────────────┐    ┌──────────────┐    ┌──────────────┐      │
│  │    Model     │───▶│   Indexer    │───▶│ Elasticsearch │      │
│  │   (Issue,    │    │   Service    │    │    Server     │      │
│  │   Wiki, etc) │    │              │    │               │      │
│  └──────────────┘    └──────────────┘    └───────────────┘      │
│         │                                        │               │
│         │ after_commit                           │               │
│         ▼                                        │               │
│  ┌──────────────┐                               │               │
│  │  Background  │◀──────────────────────────────┘               │
│  │    Jobs      │   async indexing                              │
│  └──────────────┘                                               │
│                                                                  │
│  ┌──────────────┐    ┌──────────────┐    ┌──────────────┐      │
│  │   Search     │───▶│   Search     │───▶│ Elasticsearch │      │
│  │  Controller  │    │   Service    │    │    Query      │      │
│  │              │◀───│ + Permission │◀───│               │      │
│  │              │    │   Filtering  │    │               │      │
│  └──────────────┘    └──────────────┘    └───────────────┘      │
└─────────────────────────────────────────────────────────────────┘
```

---

## See Also

- [User Guide - Search](User-Guide-Search) - How to use search
- [REST API](REST-API) - Search API endpoint

# Redmine Fork Documentation

This is a fork of [Redmine](https://github.com/redmine/redmine) with additional features and improvements.

---

## Fork Information

This repository is forked from the official Redmine project at commit `856a80eca` ("Add test for #43801.").

### Changes from Upstream

1. **Webhooks REST API** - Added full REST API for webhook management (GET/POST/PUT/DELETE)
2. **Journals REST API** - Added dedicated endpoints for comment management (GET/POST/PUT)
3. **Wiki REST API** - Added history, rename, and protect endpoints with pagination support
4. **Labels (Issue Tags)** - Built-in colored label system for issues with tag-input widget, filters, and REST API
5. **Mermaid Diagrams** - Built-in support for rendering Mermaid.js diagrams in Markdown content
6. **Boards & Messages REST API** - Full CRUD API for discussion forums (boards, topics, replies)
7. **Documents REST API** - Full CRUD API for project documents with attachments
8. **Bulk Operations API** - Bulk update/delete issues via API
9. **Activities REST API** - Activity timeline feed with filters
10. **Reactions REST API** - Add/remove reactions on issues, journals, messages, news, comments
11. **Elasticsearch Search** - Optional full-text search with permission-aware filtering
12. **Attachment Fulltext Indexing API** - External indexer integration for searching file contents
13. **Rails 8.1+ Compatibility** - Fixed deprecated timezone configuration for Rails compatibility

### Quick Links

- [Original Redmine Repository](https://github.com/redmine/redmine)
- [Redmine Official Website](https://www.redmine.org/)

---

## User Guide

Step-by-step guides for using Redmine effectively.

- **[User Guide](User-Guide)** - Complete user documentation
- [Core Concepts](User-Guide-Concepts) - Projects, issues, trackers, statuses
- [Issues](User-Guide-Issues) - Creating and managing issues
- [Wiki](User-Guide-Wiki) - Project documentation
- [Time Tracking](User-Guide-Time-Tracking) - Logging hours

---

## Features

Documentation for features added in this fork.

- **[Elasticsearch Search](Elasticsearch-Search)** - Optional full-text search with Elasticsearch
- **[Attachment Fulltext Indexing](Attachment-Fulltext-Indexing-API)** - Search within file contents
- **[Labels](Labels)** - Colored tags for issues ([REST API](Labels-REST-API))
- **[Mermaid Diagrams](Mermaid-Diagrams)** - Flowcharts and diagrams in wiki/issues
- **[Webhooks](Webhooks-REST-API)** - Webhook management ([Use Cases](Webhooks-Use-Cases))
- **[Journals API](Journals-REST-API)** - Direct comment management
- **[Wiki API](REST-API-Wiki)** - Wiki endpoints (incl. fork-only history/rename/protect)

---

## REST API

Complete REST API reference with examples.

- **[REST API](REST-API)** - Main documentation and quick start
- [Authentication](REST-API-Authentication) - API keys and Basic Auth
- [Issues API](REST-API-Issues) - Most commonly used endpoints
- [Projects API](REST-API-Projects) - Project management
- [Time Entries API](REST-API-Time-Entries) - Time tracking

**All API Resources:** [Issues](REST-API-Issues) | [Projects](REST-API-Projects) | [Users](REST-API-Users) | [Time Entries](REST-API-Time-Entries) | [Versions](REST-API-Versions) | [Wiki](REST-API-Wiki) | [Groups](REST-API-Groups) | [Memberships](REST-API-Memberships) | [Attachments](REST-API-Attachments) | [More...](REST-API)

---

## Developer Guide

Resources for extending Redmine.

- **[Plugin Development](Plugin-Tutorial)** - Step-by-step tutorial with working example

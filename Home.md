# Redmine Fork Documentation

This is a fork of [Redmine](https://github.com/redmine/redmine) with additional features and improvements.

## REST API Documentation

Complete REST API reference with examples in curl, Node.js, and Python.

- **[REST API](REST-API)** - Main documentation with quick start and resource overview
- [Authentication](REST-API-Authentication) - API keys, Basic Auth, user impersonation
- [Error Handling](REST-API-Errors) - HTTP status codes and troubleshooting
- [Pagination](REST-API-Pagination) - Navigating large result sets
- [Issues API](REST-API-Issues) - Create, read, update, delete issues (most used API)
- [Projects API](REST-API-Projects) - Project management and lifecycle
- [Users API](REST-API-Users) - User account management (admin)

## Features

### Webhooks REST API

Full CRUD REST API for managing webhooks programmatically, enabling CI/CD integration and automation workflows.

- [Webhooks REST API Reference](Webhooks-REST-API) - Complete API documentation
- [Webhooks Use Cases](Webhooks-Use-Cases) - Integration examples and design rationale

### Journals REST API

Dedicated API endpoints for managing issue comments/journals directly, without requiring issue updates.

- [Journals REST API Reference](Journals-REST-API) - Complete API documentation

### Wiki REST API

Enhanced Wiki API with new endpoints for page history, rename, and protection management.

- [Wiki REST API Reference](Wiki-REST-API) - Complete API documentation

### Labels (Issue Tags)

Built-in label/tag system for issues with colored badges. Labels are project-scoped, support multiple assignments per issue, and integrate into issue forms, detail views, list columns, and filters.

- [Labels Feature Overview](Labels) - Feature documentation and usage guide
- [Labels REST API Reference](Labels-REST-API) - Complete API documentation

## Fork Information

This repository is forked from the official Redmine project at commit `856a80eca` ("Add test for #43801.").

### Changes from Upstream

1. **Webhooks REST API** - Added full REST API for webhook management (GET/POST/PUT/DELETE)
2. **Journals REST API** - Added dedicated endpoints for comment management (GET/POST/PUT)
3. **Wiki REST API** - Added history, rename, and protect endpoints with pagination support
4. **Labels (Issue Tags)** - Built-in colored label system for issues with tag-input widget, filters, and REST API
5. **Rails 8.1+ Compatibility** - Fixed deprecated timezone configuration for Rails compatibility

## Quick Links

- [Original Redmine Repository](https://github.com/redmine/redmine)
- [Redmine Official Website](https://www.redmine.org/)

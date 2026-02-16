# Redmine Fork Documentation

This is a fork of [Redmine](https://github.com/redmine/redmine) with additional features and improvements.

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

## Fork Information

This repository is forked from the official Redmine project at commit `856a80eca` ("Add test for #43801.").

### Changes from Upstream

1. **Webhooks REST API** - Added full REST API for webhook management (GET/POST/PUT/DELETE)
2. **Journals REST API** - Added dedicated endpoints for comment management (GET/POST/PUT)
3. **Wiki REST API** - Added history, rename, and protect endpoints with pagination support
4. **Rails 8.1+ Compatibility** - Fixed deprecated timezone configuration for Rails compatibility

## Quick Links

- [Original Redmine Repository](https://github.com/redmine/redmine)
- [Redmine Official Website](https://www.redmine.org/)

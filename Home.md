# Redmine Fork Documentation

This is a fork of [Redmine](https://github.com/redmine/redmine) with additional features and improvements.

## REST API Documentation

Complete REST API reference with examples in curl, Node.js, and Python.

### Getting Started
- **[REST API](REST-API)** - Main documentation with quick start and resource overview
- [Authentication](REST-API-Authentication) - API keys, Basic Auth, user impersonation
- [Error Handling](REST-API-Errors) - HTTP status codes and troubleshooting
- [Pagination](REST-API-Pagination) - Navigating large result sets

### Core Resources
- [Issues API](REST-API-Issues) - Create, read, update, delete issues (most used API)
- [Projects API](REST-API-Projects) - Project management and lifecycle
- [Users API](REST-API-Users) - User account management (admin)
- [Time Entries API](REST-API-Time-Entries) - Time tracking and logging
- [Versions API](REST-API-Versions) - Release and milestone management
- [Wiki API](REST-API-Wiki) - Wiki page management with history, rename, protect

### Organization & Access
- [Groups API](REST-API-Groups) - User group management (admin)
- [Memberships API](REST-API-Memberships) - Project member role assignments
- [Issue Categories API](REST-API-Issue-Categories) - Project issue categorization
- [Issue Relations API](REST-API-Issue-Relations) - Link related issues
- [Attachments API](REST-API-Attachments) - File upload and download
- [Files API](REST-API-Files) - Project file management
- [News API](REST-API-News) - Project announcements
- [Documents API](REST-API-Documents) - Project documents with attachments

### Collaboration
- [Boards API](REST-API-Boards) - Discussion forums/boards management
- [Messages API](REST-API-Messages) - Forum topics and replies

### Bulk Operations
- [Bulk Operations API](REST-API-Bulk-Operations) - Bulk update/delete issues

### Activity & Engagement
- [Activities API](REST-API-Activities) - Activity feeds and timeline
- [Reactions API](REST-API-Reactions) - Likes/reactions on issues, comments, etc.

### Search & Utilities
- [Search API](REST-API-Search) - Global content search
- [Queries API](REST-API-Queries) - Saved issue filters
- [My Account API](REST-API-My-Account) - Current user profile

### Reference Data (Read-only)
- [Trackers API](REST-API-Trackers) - Issue types (Bug, Feature, etc.)
- [Issue Statuses API](REST-API-Issue-Statuses) - Workflow states
- [Roles API](REST-API-Roles) - Permission definitions
- [Enumerations API](REST-API-Enumerations) - Priorities, activities, categories
- [Custom Fields API](REST-API-Custom-Fields) - Custom field definitions (admin)

## User Guide

A comprehensive guide for using Redmine, from basic concepts to advanced features.

### Getting Started
- **[User Guide](User-Guide)** - Main entry point with overview
- [Core Concepts](User-Guide-Concepts) - Projects, issues, trackers, statuses, and more

### Issues & Work Management
- [Working with Issues](User-Guide-Issues) - Creating, viewing, and updating issues
- [Advanced Issue Features](User-Guide-Issues-Advanced) - Subtasks, relations, watchers, labels
- [Finding Issues with Filters](User-Guide-Issue-Filters) - Filters, operators, saved queries

### Project Navigation
- [Working with Projects](User-Guide-Projects) - Project overview and navigation
- [Roadmap & Versions](User-Guide-Roadmap) - Release planning and milestones
- [Gantt & Calendar](User-Guide-Gantt-Calendar) - Timeline visualization

### Productivity
- [Time Tracking](User-Guide-Time-Tracking) - Logging hours and reports
- [Wiki Documentation](User-Guide-Wiki) - Creating project documentation
- [My Page](User-Guide-My-Page) - Personal dashboard
- [Search](User-Guide-Search) - Finding content across Redmine

### Communication
- [News](User-Guide-News) - Project announcements
- [Documents](User-Guide-Documents) - Document management
- [Forums](User-Guide-Forums) - Discussion boards
- [Files](User-Guide-Files) - Project file sharing
- [Repository](User-Guide-Repository) - Source code browsing

---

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

### Mermaid Diagrams

Built-in support for rendering Mermaid.js diagrams in Markdown content. Write flowcharts, sequence diagrams, class diagrams, and more directly in issues, wiki pages, and comments.

- [Mermaid Diagrams](Mermaid-Diagrams) - Syntax guide and examples

## Developer Guides

### Plugin Development

Comprehensive guide to developing Redmine plugins with a complete working example, edge cases, and best practices.

- [Plugin Development Tutorial](Plugin-Tutorial) - Step-by-step tutorial with "Quick Notes" example plugin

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
11. **Rails 8.1+ Compatibility** - Fixed deprecated timezone configuration for Rails compatibility

## Quick Links

- [Original Redmine Repository](https://github.com/redmine/redmine)
- [Redmine Official Website](https://www.redmine.org/)

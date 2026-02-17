# Redmine User Guide

Welcome to Redmine! This guide will help you get started and make the most of this project management tool.

---

## What is Redmine?

Redmine is a project management and issue tracking system:

- **Track work** - Create and manage tasks (issues) from start to finish
- **Collaborate** - Share information through wikis, forums, and news
- **Plan releases** - Organize work into versions and visualize on roadmaps
- **Log time** - Track hours spent on tasks
- **Stay informed** - Get notifications when things change

### Main Interface

When you log in, you'll see "My Page" - your personal dashboard:

![My Page Dashboard](images/my-page.png)

---

## Guide Contents

### Getting Started
- **[Core Concepts](User-Guide-Concepts)** - Projects, issues, trackers, statuses

### Issues
- **[Working with Issues](User-Guide-Issues)** - Create, view, update issues
  - [Viewing Issues](User-Guide-Issues-Viewing)
  - [Creating Issues](User-Guide-Issues-Creating)
  - [Updating Issues](User-Guide-Issues-Updating)
- **[Advanced Features](User-Guide-Issues-Advanced)** - Subtasks, relations, labels
- **[Finding Issues](User-Guide-Issue-Filters)** - Filters and saved queries
  - [Filter Operators](User-Guide-Filters-Operators)
  - [Common Filters](User-Guide-Filters-Common)
  - [Saved Queries](User-Guide-Filters-Queries)
  - [Grouping & Columns](User-Guide-Filters-Display)

### Projects
- **[Working with Projects](User-Guide-Projects)** - Project navigation and settings
  - [Finding Projects](User-Guide-Projects-Navigation)
  - [Project Overview](User-Guide-Projects-Overview)
  - [Activity Feed](User-Guide-Projects-Activity)
  - [Project Settings](User-Guide-Projects-Settings)
- **[Roadmap & Versions](User-Guide-Roadmap)** - Release planning

### Time & Planning
- **[Time Tracking](User-Guide-Time-Tracking)** - Log hours and reports
  - [Logging Time](User-Guide-Time-Logging)
  - [Viewing Time](User-Guide-Time-Viewing)
  - [Time Reports](User-Guide-Time-Reports)
- **[Gantt & Calendar](User-Guide-Gantt-Calendar)** - Visual planning
  - [Gantt Chart](User-Guide-Gantt)
  - [Calendar View](User-Guide-Calendar)

### Documentation
- **[Wiki](User-Guide-Wiki)** - Project documentation
  - [Viewing Pages](User-Guide-Wiki-Viewing)
  - [Creating Pages](User-Guide-Wiki-Creating)
  - [Editing Pages](User-Guide-Wiki-Editing)
  - [Formatting](User-Guide-Wiki-Formatting)
  - [Mermaid Diagrams](User-Guide-Wiki-Diagrams)
  - [History & Versions](User-Guide-Wiki-History)

### Communication
- **[Forums](User-Guide-Forums)** - Team discussions
  - [Viewing Forums](User-Guide-Forums-Viewing)
  - [Posting](User-Guide-Forums-Posting)
- **[News](User-Guide-News)** - Project announcements
- **[Documents](User-Guide-Documents)** - Document management
- **[Files](User-Guide-Files)** - Project file sharing

### Personal
- **[My Page](User-Guide-My-Page)** - Personal dashboard
  - [Dashboard Blocks](User-Guide-My-Page-Dashboard)
  - [Customizing](User-Guide-My-Page-Customize)
  - [Account Settings](User-Guide-My-Page-Account)
- **[Search](User-Guide-Search)** - Finding content
  - [Basic Search](User-Guide-Search-Basic)
  - [Advanced Search](User-Guide-Search-Advanced)

### Additional
- **[Repository](User-Guide-Repository)** - Source code browsing

---

## Issue Workflow

```mermaid
flowchart LR
    A[New Issue] --> B[Assigned]
    B --> C[In Progress]
    C --> D{Resolved?}
    D -->|Yes| E[Closed]
    D -->|No| C
    E --> F{Reopened?}
    F -->|Yes| B
    F -->|No| G[Done!]
```

---

## Tips for Success

1. **Use descriptive titles** - A good issue subject tells you what it's about
2. **Add context** - Include steps to reproduce bugs, acceptance criteria for features
3. **Update status** - Keep issues up-to-date so your team knows what's happening
4. **Watch important items** - Click "Watch" to get notifications
5. **Use filters** - Don't scroll through hundreds of issues - filter to find what you need

---

*This guide covers user features. For administrator tasks, contact your Redmine administrator.*

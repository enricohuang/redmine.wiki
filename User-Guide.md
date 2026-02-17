# Redmine User Guide

Welcome to Redmine! This guide will help you get started and make the most of this powerful project management tool.

## What is Redmine?

Redmine is a project management and issue tracking system. Think of it as your team's central hub where you can:

- **Track work** - Create and manage tasks (called "issues") from start to finish
- **Collaborate** - Share information with your team through wikis, forums, and news
- **Plan releases** - Organize work into versions and visualize progress on roadmaps
- **Log time** - Track hours spent on tasks for reporting and billing
- **Stay informed** - Get notifications when things change

## Quick Start

### Your First Steps

1. **Log in** to your Redmine account
2. **Visit a project** - Click on a project name in the top menu or sidebar
3. **Browse issues** - Click "Issues" in the project menu to see current tasks
4. **Create an issue** - Click "New issue" to report a bug or request a feature

### The Main Interface

When you log in, you'll see "My Page" - your personal dashboard:

![My Page Dashboard](images/my-page.png)

**Key areas:**

- **Top menu** - Quick links to your account, projects, and help
- **Project menu** - Navigate between project features (Issues, Wiki, etc.)
- **Sidebar** - Filters, saved queries, and project information
- **Content area** - The main workspace

## Understanding Key Concepts

Before diving in, let's understand some important terms:

| Term | What it means |
|------|---------------|
| **Project** | A container that holds all related work - like a folder for everything about one product or initiative |
| **Issue** | A single piece of work - could be a bug, feature request, task, or any trackable item |
| **Tracker** | The type of issue (Bug, Feature, Task, Support, etc.) |
| **Status** | Where the issue is in its lifecycle (New, In Progress, Resolved, Closed) |
| **Version** | A release milestone that groups issues together |
| **Priority** | How urgent the issue is (Low, Normal, High, Urgent) |

For more details, see [Understanding Core Concepts](User-Guide-Concepts).

## How Issues Flow Through the System

```mermaid
flowchart LR
    A[New Issue Created] --> B[Assigned to Team Member]
    B --> C[Work In Progress]
    C --> D{Issue Resolved?}
    D -->|Yes| E[Resolved/Closed]
    D -->|No| C
    E --> F{Reopened?}
    F -->|Yes| B
    F -->|No| G[Done!]
```

This is the typical lifecycle of an issue. Your team may have different statuses and rules.

## Guide Contents

### Getting Started
- **[Core Concepts](User-Guide-Concepts)** - Deep dive into projects, issues, and how they connect

### Working with Issues
- **[Managing Issues](User-Guide-Issues)** - Create, view, update, and track issues
- **[Advanced Issue Features](User-Guide-Issues-Advanced)** - Subtasks, relations, labels, bulk operations
- **[Finding Issues](User-Guide-Issue-Filters)** - Filters, queries, and search

### Project Features
- **[Projects](User-Guide-Projects)** - Project overview and navigation
- **[Roadmap & Versions](User-Guide-Roadmap)** - Planning releases and tracking progress
- **[Time Tracking](User-Guide-Time-Tracking)** - Logging and reporting time spent
- **[Wiki](User-Guide-Wiki)** - Creating and managing documentation
- **[Gantt & Calendar](User-Guide-Gantt-Calendar)** - Visual planning tools

### More Features
- **[My Page & Account](User-Guide-My-Page)** - Personalization and settings
- **[Search](User-Guide-Search)** - Finding information across Redmine
- **[Forums](User-Guide-Forums)** - Team discussions
- **[News & Documents](User-Guide-News)** - Project announcements and files

## Tips for Success

1. **Use descriptive titles** - A good issue subject tells you what it's about at a glance
2. **Add context** - Include steps to reproduce bugs, acceptance criteria for features
3. **Update status** - Keep issues up-to-date so your team knows what's happening
4. **Watch important items** - Click "Watch" to get notifications on issues you care about
5. **Use filters** - Don't scroll through hundreds of issues - filter to find what you need

## Need Help?

- **Search** - Use the search bar in the top right to find issues, wiki pages, and more
- **Ask your team** - Check the project wiki or forums for team-specific guidance
- **Check this guide** - Browse the sections above for detailed instructions

---

*This guide covers Redmine's user features. For administrator tasks like user management and configuration, please contact your Redmine administrator.*

# Understanding Core Concepts

This page explains the fundamental concepts you need to understand to use Redmine effectively.

## The Big Picture

```mermaid
graph TB
    subgraph Project["📁 Project"]
        I1[Issue: Bug #1]
        I2[Issue: Feature #2]
        I3[Issue: Task #3]
        V[Version: v2.0]
        W[Wiki Pages]
        F[Forums]
    end

    I1 --> V
    I2 --> V

    U1[👤 User] -->|Member of| Project
    U2[👤 User] -->|Member of| Project

    I1 -->|Assigned to| U1
    I2 -->|Assigned to| U2
```

Everything in Redmine lives inside **Projects**. Projects contain **Issues** (your work items), and users become **Members** of projects with specific **Roles** that determine what they can do.

---

## Projects

**What is a Project?**

A project is a container that holds everything related to a specific initiative, product, or team effort. Think of it like a folder that organizes all related work.

**What's inside a Project?**

- Issues (tasks, bugs, features)
- Wiki (documentation)
- Forums (discussions)
- News (announcements)
- Files and documents
- Roadmap and versions
- Time tracking

**Project Hierarchy**

Projects can have sub-projects, creating a tree structure:

```
Company
├── Product A
│   ├── Frontend
│   └── Backend
└── Product B
```

![Project Overview](images/project-overview.png)

---

## Issues

**What is an Issue?**

An issue is a single, trackable piece of work. It could be:
- A **bug** to fix
- A **feature** to build
- A **task** to complete
- A **support request** to handle

Every issue has:
- **Subject** - A short description (title)
- **Description** - Detailed information
- **Tracker** - The type of issue
- **Status** - Current state
- **Priority** - How urgent it is
- **Assignee** - Who's responsible

![Issue Detail Page](images/issue-detail.png)

**Issue Example**

| Field | Example Value |
|-------|---------------|
| Subject | "Login page shows error on mobile" |
| Tracker | Bug |
| Status | In Progress |
| Priority | High |
| Assignee | John Smith |
| Version | v2.0 |

---

## Trackers (Issue Types)

**What is a Tracker?**

A tracker defines the *type* of issue. Common trackers include:

| Tracker | When to use |
|---------|-------------|
| **Bug** | Something is broken or not working correctly |
| **Feature** | A new capability or enhancement |
| **Task** | A piece of work that needs to be done |
| **Support** | A question or help request |

Your Redmine may have different trackers based on your organization's needs.

**Why does it matter?**

- Different trackers can have different fields
- Trackers affect workflows (what status changes are allowed)
- You can filter issues by tracker

---

## Status

**What is Status?**

Status shows where an issue is in its lifecycle. A typical workflow:

```mermaid
stateDiagram-v2
    [*] --> New: Issue Created
    New --> InProgress: Work Starts
    InProgress --> Resolved: Work Complete
    Resolved --> Closed: Verified
    Resolved --> InProgress: Needs More Work
    Closed --> [*]
```

**Common Statuses**

| Status | Meaning |
|--------|---------|
| **New** | Just created, not started |
| **In Progress** | Someone is working on it |
| **Resolved** | Work is done, awaiting verification |
| **Feedback** | Waiting for input from someone |
| **Closed** | Completely done |
| **Rejected** | Will not be done |

**Open vs Closed**

Issues are either "open" (active, needs attention) or "closed" (done). The status determines this - "Closed" and sometimes "Resolved" are considered closed.

---

## Priority

**What is Priority?**

Priority indicates how urgent an issue is:

| Priority | Meaning |
|----------|---------|
| **Low** | Nice to have, do when time permits |
| **Normal** | Standard priority |
| **High** | Important, address soon |
| **Urgent** | Critical, needs immediate attention |
| **Immediate** | Drop everything and fix this |

**Setting the Right Priority**

Ask yourself:
- How many users are affected?
- Is there a workaround?
- What's the deadline?
- What's the impact if not done?

---

## Versions (Milestones)

**What is a Version?**

A version represents a release or milestone. It groups issues that should be completed together.

**Example:**
- **v2.0** - Major release planned for March
- **v2.1** - Bug fix release planned for April
- **Backlog** - Future work, not yet scheduled

![Roadmap showing Versions](images/roadmap.png)

**Version Status**

| Status | Meaning |
|--------|---------|
| **Open** | Accepting new issues |
| **Locked** | No new issues, but work continues |
| **Closed** | Released and complete |

**Why use Versions?**

- Plan what goes into each release
- Track progress toward milestones
- Generate roadmaps and changelogs

---

## Members and Roles

**Who can access a Project?**

Users become **members** of projects. Each member has one or more **roles** that define what they can do.

**Common Roles:**

| Role | Typical Permissions |
|------|---------------------|
| **Manager** | Full access - create, edit, delete everything |
| **Developer** | Work on issues, log time, edit wiki |
| **Reporter** | Create issues, add comments |
| **Viewer** | Read-only access |

**Your Role Affects What You See**

If certain features seem missing, it may be because your role doesn't include permission for those actions.

---

## How Everything Connects

```mermaid
erDiagram
    PROJECT ||--o{ ISSUE : contains
    PROJECT ||--o{ VERSION : has
    PROJECT ||--o{ MEMBER : has

    ISSUE }o--|| TRACKER : "is type"
    ISSUE }o--|| STATUS : "has status"
    ISSUE }o--|| PRIORITY : "has priority"
    ISSUE }o--o| VERSION : "targets"
    ISSUE }o--o| USER : "assigned to"
    ISSUE ||--o{ TIME_ENTRY : logs
    ISSUE ||--o{ COMMENT : has

    MEMBER }o--|| USER : is
    MEMBER }o--|| ROLE : has
```

**Key Relationships:**

1. **Issues belong to Projects** - Every issue exists within a project
2. **Issues have Trackers** - The tracker defines what kind of issue it is
3. **Issues have Status** - Status shows workflow progress
4. **Issues target Versions** - Optional, for release planning
5. **Issues are assigned to Users** - Someone responsible for the work
6. **Users are Members of Projects** - With specific roles and permissions

---

## Summary

| Concept | Purpose |
|---------|---------|
| **Project** | Container for all related work |
| **Issue** | Single trackable work item |
| **Tracker** | Type of issue (Bug, Feature, etc.) |
| **Status** | Workflow state (New, In Progress, etc.) |
| **Priority** | Urgency level |
| **Version** | Release milestone |
| **Role** | Permission level in a project |

---

## Next Steps

Now that you understand the concepts, learn how to:
- [Create and manage issues](User-Guide-Issues)
- [Navigate projects](User-Guide-Projects)
- [Use the roadmap](User-Guide-Roadmap)

---

[← Back to User Guide](User-Guide)

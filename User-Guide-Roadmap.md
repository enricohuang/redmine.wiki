# Roadmap and Versions

The Roadmap helps you plan releases and track progress toward milestones. This guide shows you how to use versions and the roadmap view.

## Understanding Versions

A **version** (also called a milestone) represents a release or goal that groups related issues together.

### Example Versions

| Version | Type | Use Case |
|---------|------|----------|
| v2.0 | Release | Major feature release |
| v2.1 | Release | Bug fix release |
| Sprint 5 | Sprint | Agile sprint |
| Q1 Goals | Milestone | Quarterly objectives |
| Backlog | Bucket | Future work, not scheduled |

### Version Properties

| Property | Description |
|----------|-------------|
| **Name** | Version identifier (e.g., "v2.0") |
| **Description** | What's included in this release |
| **Status** | Open, Locked, or Closed |
| **Due date** | Target completion date |
| **Wiki page** | Link to release notes |

---

## The Roadmap View

Access the Roadmap from the project menu:

![Roadmap](images/roadmap.png)

### What You'll See

For each version:
- **Progress bar** - Visual completion indicator
- **Issue counts** - Open vs. closed issues
- **Due date** - When it's targeted
- **Issue list** - What's included

### Reading the Progress Bar

```
v2.0 [████████░░░░░░░░░░░░] 40%
      ↑ Closed            ↑ Open
```

- Green = completed/closed issues
- Empty = open issues
- Percentage = ratio of closed to total

---

## Version Details

Click a version name to see details:

![Version Detail](images/version-detail.png)

### Detail Page Shows

- All issues assigned to this version
- Progress breakdown by tracker
- Estimated vs. spent time
- Related wiki page (if linked)

### Filtering Version Issues

On the version page, you can:
- Filter by status, tracker, assignee
- Group by any field
- Export issue list

---

## Working with Versions

### Assigning Issues to Versions

1. Open an issue
2. Set **Target version** field
3. Submit

**Or bulk assign:**
1. Select multiple issues
2. Right-click → Edit
3. Set Target version
4. Submit

### Version Workflow

```mermaid
stateDiagram-v2
    [*] --> Open: Version Created
    Open --> Locked: Feature Freeze
    Locked --> Closed: Released
    Closed --> [*]

    Open --> Open: Issues Added
    Locked --> Open: Reopened
```

| Status | Meaning |
|--------|---------|
| **Open** | Accepting new issues |
| **Locked** | No new issues, work continues |
| **Closed** | Released and complete |

---

## Planning with Versions

### Release Planning Example

```mermaid
gantt
    title Release Timeline
    dateFormat  YYYY-MM-DD

    section v2.0
    Development    :2024-01-01, 30d
    Testing        :2024-01-25, 10d
    Release        :milestone, 2024-02-05, 0d

    section v2.1
    Bug fixes      :2024-02-06, 14d
    Release        :milestone, 2024-02-20, 0d
```

### Sprint Planning Example

| Sprint | Duration | Focus |
|--------|----------|-------|
| Sprint 1 | Jan 1-14 | User authentication |
| Sprint 2 | Jan 15-28 | Dashboard features |
| Sprint 3 | Jan 29-Feb 11 | Reporting module |

---

## Version Best Practices

### Naming Conventions

| Pattern | Example | Use |
|---------|---------|-----|
| Semantic | v1.2.3 | Software releases |
| Date-based | 2024-Q1 | Quarterly releases |
| Sprint | Sprint 5 | Agile sprints |
| Descriptive | Beta Release | Milestone names |

### Tips

1. **Set realistic due dates** - Better to move dates than constantly miss them
2. **Keep versions focused** - Don't overload a single version
3. **Close completed versions** - Keeps the roadmap clean
4. **Use Backlog version** - For future ideas not yet scheduled
5. **Link wiki pages** - Document release notes

---

## Viewing Roadmap Options

### Include Subprojects

- Check "Include subprojects" to see subproject issues
- Useful for parent project roadmaps

### Completed Versions

- By default, closed versions are hidden
- Check "Show completed versions" to see all

### Filter by Tracker

- Show only bugs, features, or specific types
- Helps focus on specific work categories

---

## Progress Tracking

### What Counts as Progress

| Metric | Calculation |
|--------|-------------|
| **Issue count** | Closed issues ÷ Total issues |
| **Issue weight** | Based on issue estimated hours |

### Understanding Progress

Example version with 10 issues:
- 6 closed, 4 open = 60% complete
- Progress bar shows 60% green

### When Progress Seems Wrong

- Check if all relevant issues are assigned to the version
- Verify issue statuses are correct
- Look for blocking issues preventing progress

---

## Roadmap vs. Other Views

| View | Best For |
|------|----------|
| **Roadmap** | High-level release planning |
| **Gantt** | Timeline visualization |
| **Calendar** | Date-specific work |
| **Issue list** | Detailed issue management |

---

## Summary

| Task | How To |
|------|--------|
| View roadmap | Project menu → Roadmap |
| See version details | Click version name |
| Assign issue to version | Issue → Target version field |
| Track progress | Check version progress bars |
| View all versions | Include completed versions option |

---

## Next Steps

- [Time Tracking](User-Guide-Time-Tracking)
- [Gantt & Calendar](User-Guide-Gantt-Calendar)

---

[← Back to User Guide](User-Guide)

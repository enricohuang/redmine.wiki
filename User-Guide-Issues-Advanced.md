# Advanced Issue Features

Beyond basic issue tracking, Redmine offers powerful features for organizing complex work.

---

## Subtasks

Break down large issues into smaller, manageable pieces.

### What are Subtasks?

Subtasks are child issues that:
- Belong to a parent issue
- Inherit some parent properties
- Roll up progress to parent
- Help break down complex work

![Issue Subtasks](images/issue-subtasks.png)

### Creating Subtasks

**Method 1: From Parent Issue**
1. Open the parent issue
2. Click **Add** in the Subtasks section
3. Create the new issue
4. It automatically becomes a child

**Method 2: Set Parent on Any Issue**
1. Edit any issue
2. Set the **Parent task** field
3. Save

### Subtask Behavior

| Parent Field | Behavior |
|--------------|----------|
| **% Done** | Calculated from subtasks |
| **Start date** | Earliest subtask start |
| **Due date** | Latest subtask due date |
| **Estimated hours** | Sum of subtasks |

### Best Practices

- Use subtasks for work that spans multiple days
- Keep subtask subjects specific
- Assign subtasks to different people if needed
- Close subtasks as completed, parent closes last

---

## Issue Relations

Link related issues to show dependencies and connections.

### Viewing Relations

Related issues appear on the issue detail page:

![Issue Relations](images/issue-relations.png)

### Relation Types

| Type | Meaning | Example |
|------|---------|---------|
| **related to** | General connection | API doc relates to API feature |
| **duplicates** | Same as another issue | Bug #2 duplicates Bug #1 |
| **blocks** | Must complete first | Database must be done before API |
| **precedes** | Scheduling dependency | Design comes before implementation |
| **copied to/from** | Issue was copied | Template copied to new issue |

### Creating Relations

1. Open an issue
2. Find the **Related issues** section
3. Click **Add**
4. Select relation type
5. Enter related issue number
6. Save

### Using Relations

- **Duplicates**: Close duplicates, keep one open
- **Blocks**: Track dependencies
- **Related**: Find connected issues quickly
- **Precedes**: Gantt chart uses these for scheduling

---

## Labels (Tags)

Labels provide quick visual categorization with colored badges.

### What are Labels?

Labels are:
- Colored tags on issues
- Project-specific
- Filterable
- Multiple per issue

![Issue with Labels](images/issue-with-labels.png)

### Viewing Labels

Labels appear:
- In issue lists
- On issue detail pages
- In filter options

### Managing Labels

Project settings → Labels:

![Labels Settings](images/labels-settings.png)

### Using Labels

| Label | Use Case |
|-------|----------|
| `critical` | Urgent attention needed |
| `enhancement` | Improvements |
| `documentation` | Docs needed |
| `ui` | User interface related |
| `performance` | Speed/efficiency |
| `security` | Security concerns |
| `good-first-issue` | For new contributors |

### Filtering by Label

In the issue list:
1. Add filter → Label
2. Select label(s)
3. Apply

---

## Bulk Operations

Update multiple issues at once.

### Selecting Issues

In the issue list:
1. Check boxes next to issues
2. Or use "Select all" checkbox
3. Selected issues highlight

### Bulk Edit

After selecting:
1. Right-click selected issues
2. Choose **Edit**
3. Change common fields
4. Apply to all selected

### Bulk Actions

| Action | What it does |
|--------|--------------|
| **Edit** | Change fields on all |
| **Copy** | Duplicate selected |
| **Move** | Move to another project |
| **Delete** | Remove selected |

### Bulk Update Fields

Fields you can bulk update:
- Status
- Priority
- Assignee
- Target version
- Start/Due dates
- % Done
- Labels

---

## Copy and Move Issues

### Copying an Issue

1. Open the issue
2. Click **Copy**
3. Choose target project
4. Adjust fields
5. Save

**Copy options:**
- Include subtasks
- Include attachments
- Include relations
- Link to original

### Moving an Issue

1. Open the issue
2. Click **Move**
3. Select target project
4. Confirm

**Move considerations:**
- Issue number stays same
- History preserved
- Subtasks move too
- Must have permission in target

---

## Issue Templates

While Redmine doesn't have built-in templates, you can create them:

### Manual Templates

1. Create a template issue
2. Keep it in "Template" status
3. Copy when needed

### Template Tips

- Use clear naming: "[TEMPLATE] Bug Report"
- Fill in standard sections
- Include checklists
- Add default labels

---

## Custom Workflows

Issues follow workflows based on tracker type:

### Workflow Basics

```mermaid
stateDiagram-v2
    [*] --> New
    New --> InProgress: Start work
    InProgress --> Resolved: Work done
    Resolved --> Closed: Verified
    InProgress --> New: Blocked
    Resolved --> InProgress: Needs more work
```

### Role-Based Workflows

Different roles may have different allowed transitions:
- Developer: Can set In Progress, Resolved
- Manager: Can set all statuses
- Reporter: Can only add comments

---

## Time Tracking on Issues

### Logging Time

On any issue:
1. Open the issue
2. Scroll to **Log time** or use Update section
3. Enter hours
4. Select activity type
5. Add comment
6. Submit

### Viewing Time

Issue detail shows:
- **Estimated hours** - Original estimate
- **Spent time** - Total logged
- **Remaining** - If calculated

---

## Issue Export

### Export Formats

From issue list:
- **CSV** - Spreadsheet format
- **PDF** - Print-ready
- **Atom** - Feed reader

### Exporting

1. Go to issue list
2. Apply filters (optional)
3. Click export link at bottom
4. Choose format

### Export Tips

- Filter first to export subset
- CSV includes all selected columns
- PDF good for reports
- Atom for monitoring

---

## Summary

| Feature | How To Access |
|---------|---------------|
| Add subtask | Issue → Subtasks → Add |
| Add relation | Issue → Related issues → Add |
| Add label | Edit issue → Labels field |
| Bulk edit | Select issues → Right-click → Edit |
| Copy issue | Issue → Copy |
| Move issue | Issue → Move |
| Log time | Issue → Log time |
| Export | Issue list → Export links |

---

## Next Steps

- [Finding Issues with Filters](User-Guide-Issue-Filters)
- [Roadmap & Versions](User-Guide-Roadmap)

---

[← Back to Issues](User-Guide-Issues) | [← Back to User Guide](User-Guide)

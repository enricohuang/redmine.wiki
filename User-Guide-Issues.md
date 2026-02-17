# Working with Issues

Issues are the core of Redmine - they represent tasks, bugs, features, or any unit of work you want to track.

## What is an Issue?

An issue is a trackable work item with:
- A unique number (#123)
- A subject (title)
- A description
- Status, priority, and other attributes
- History of all changes

---

## Viewing the Issue List

### The Issues Tab

Go to **Project menu → Issues** to see all issues:

![Issue List](images/issue-list.png)

### What You See

| Column | Meaning |
|--------|---------|
| **#** | Issue number (click to view) |
| **Tracker** | Type (Bug, Feature, etc.) |
| **Subject** | Issue title |
| **Status** | Current state |
| **Priority** | Urgency level |
| **Assignee** | Who's responsible |
| **Updated** | Last change date |

### Sorting and Columns

- Click column headers to sort
- Multiple clicks cycle through ascending/descending
- Customize columns via **Options**

---

## Filtering Issues

Use filters to find specific issues:

![Filter Panel](images/filter-panel.png)

### Adding Filters

1. Click **Add filter** dropdown
2. Select a field (Status, Assignee, etc.)
3. Choose operator and value
4. Click **Apply**

### Common Filters

| Filter | Use Case |
|--------|----------|
| Status = Open | Show only active issues |
| Assignee = me | My assigned work |
| Priority = High/Urgent | Important issues |
| Updated in last 7 days | Recent activity |

See [Finding Issues with Filters](User-Guide-Issue-Filters) for advanced filtering.

---

## Grouping Issues

Organize issues by grouping them:

### Group by Status

![Issues Grouped by Status](images/issue-list-grouped.png)

### Group by Assignee

![Issues by Assignee](images/issue-list-by-assignee.png)

### Group by Priority

![Issues by Priority](images/issue-list-by-priority.png)

### How to Group

1. Click **Options** below filters
2. Set **Group by** to desired field
3. Click **Apply**

---

## Viewing Issue Details

Click any issue number or subject to see full details:

![Issue Detail](images/issue-detail.png)

### Issue Header

- **Subject** - Issue title
- **Tracker** and **Status** - Type and state
- **Priority** - Urgency level
- **Author** - Who created it
- **Assignee** - Who's working on it

### Attributes Section

| Attribute | Description |
|-----------|-------------|
| **Start date** | When work begins |
| **Due date** | Deadline |
| **% Done** | Progress percentage |
| **Estimated hours** | Time estimate |
| **Target version** | Release milestone |

### Description

The main content explaining what needs to be done.

### Labels

Issues can have colored labels for quick categorization:

![Issue with Labels](images/issue-with-labels.png)

---

## Issue History

Every issue tracks its complete history:

![Issue Comments](images/issue-comments.png)

### What's Tracked

- All field changes (status, assignee, etc.)
- Comments and notes
- File attachments
- Time logged

### Reading History

Each entry shows:
- Who made the change
- When it happened
- What changed (old → new values)
- Any notes added

---

## Creating an Issue

### New Issue Form

Go to **Project menu → New issue**:

![Create Issue Form](images/create-issue-form.png)

### Required Fields

| Field | Description |
|-------|-------------|
| **Tracker** | Issue type (Bug, Feature, Support) |
| **Subject** | Brief title |

### Optional Fields

| Field | Description |
|-------|-------------|
| **Description** | Detailed explanation |
| **Status** | Initial state (usually "New") |
| **Priority** | Urgency level |
| **Assignee** | Who should work on it |
| **Target version** | Release milestone |
| **Start date** | When to begin |
| **Due date** | Deadline |
| **Estimated hours** | Time estimate |
| **% Done** | Initial progress |

### Filling the Form

![Create Issue Form Filled](images/create-issue-form-filled.png)

### Tips for Good Issues

1. **Clear subject** - Summarize the issue in one line
2. **Detailed description** - Include steps to reproduce, expected behavior
3. **Set priority** - Help team prioritize
4. **Assign if known** - Speed up workflow
5. **Add labels** - Enable easy categorization

---

## Updating an Issue

### Quick Update

On the issue page, use the **Update** section at the bottom:
- Add notes/comments
- Change status, assignee, etc.
- Log time spent

### Full Edit

Click **Edit** for the complete form:

![Edit Issue Form](images/edit-issue-form.png)

### Common Updates

| Action | How |
|--------|-----|
| Change status | Update → Status dropdown |
| Add comment | Update → Notes field |
| Reassign | Update → Assignee dropdown |
| Update progress | Update → % Done |
| Log time | Update → Log time |

---

## Adding Comments

### Writing a Comment

1. Scroll to **Update** section
2. Enter text in **Notes** field
3. Optionally change other fields
4. Click **Submit**

### Comment Tips

- **Be specific** - Reference what you did
- **Update status** - Change status when appropriate
- **Mention people** - Use @username to notify
- **Attach files** - Add screenshots or logs

---

## Attaching Files

### Adding Attachments

1. In Update or Edit mode
2. Click **Choose Files** under Attachments
3. Select file(s)
4. Submit the form

### Supported Files

- Documents (PDF, Word, etc.)
- Images (PNG, JPG, GIF)
- Archives (ZIP, TAR)
- Any file type

### Attachment Tips

- Add screenshots for bugs
- Include log files for errors
- Attach design mockups
- Keep file sizes reasonable

---

## Watching Issues

Get notified about issue changes:

### How to Watch

1. Open the issue
2. Click **Watch** (star icon)

### What Happens

- Email notifications for updates
- Watched issues appear on My Page
- Unwatch anytime by clicking again

### Who Gets Notified

- Issue author
- Current assignee
- Watchers
- Anyone mentioned (@username)

---

## Summary

| Task | How To |
|------|--------|
| View issues | Project menu → Issues |
| Filter issues | Add filter → set criteria → Apply |
| Group issues | Options → Group by → Apply |
| View details | Click issue number or subject |
| Create issue | Project menu → New issue |
| Update issue | Open issue → Update section |
| Add comment | Open issue → Notes → Submit |
| Watch issue | Open issue → Watch icon |

---

## Next Steps

- [Advanced Issue Features](User-Guide-Issues-Advanced) - Subtasks, relations, bulk operations
- [Finding Issues with Filters](User-Guide-Issue-Filters) - Advanced filtering

---

[← Back to User Guide](User-Guide)

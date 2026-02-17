# Managing Issues

Issues are at the heart of Redmine. This guide shows you how to create, view, update, and track issues effectively.

## Viewing Issues

### Issue List

Click **Issues** in the project menu to see all issues:

![Issue List](images/issue-list.png)

**What you'll see:**
- Issue number and subject
- Tracker type (Bug, Feature, etc.)
- Status and priority
- Assignee
- Updated date

**Quick Actions:**
- Click an issue number or subject to open it
- Click column headers to sort
- Use checkboxes for bulk actions

### Issue Detail Page

Click any issue to see its full details:

![Issue Detail](images/issue-detail.png)

**Key Sections:**

1. **Header** - Issue number, subject, and quick action buttons
2. **Properties** - Status, priority, assignee, dates, and custom fields
3. **Description** - Full details about the issue
4. **Subtasks** - Child issues (if any)
5. **Related Issues** - Links to other issues
6. **History** - All changes and comments

---

## Creating an Issue

### Step-by-Step

1. Go to your project
2. Click **New issue** in the project menu
3. Fill out the form
4. Click **Create**

![Create Issue Form](images/create-issue-form.png)

### Required Fields

| Field | What to enter |
|-------|---------------|
| **Tracker** | Select the type (Bug, Feature, Task, etc.) |
| **Subject** | A clear, descriptive title |

### Optional But Helpful Fields

| Field | When to use |
|-------|-------------|
| **Description** | Always! Add context, steps, acceptance criteria |
| **Status** | Usually defaults to "New" |
| **Priority** | Set if it's not "Normal" |
| **Assignee** | If you know who should handle it |
| **Version** | If targeting a specific release |
| **Start/Due date** | For scheduling and Gantt charts |
| **Estimated time** | For time planning |
| **% Done** | Usually set later as work progresses |

### Writing a Good Description

**For Bugs:**
```
## Steps to Reproduce
1. Go to the login page
2. Enter valid credentials
3. Click "Login"

## Expected Result
User should be logged in and redirected to dashboard

## Actual Result
Error message "Server error" appears

## Environment
- Browser: Chrome 120
- OS: Windows 11
```

**For Features:**
```
## User Story
As a user, I want to export reports as PDF so that I can share them with stakeholders.

## Acceptance Criteria
- [ ] Export button on report page
- [ ] PDF includes all visible data
- [ ] Works in all supported browsers
```

---

## Updating an Issue

### Quick Update

1. Open the issue
2. Scroll to the bottom
3. Make changes in the update form
4. Add a comment explaining your changes
5. Click **Submit**

### What You Can Update

- **Status** - Move through the workflow
- **Assignee** - Reassign to someone else
- **% Done** - Update progress
- **Priority** - Escalate or de-escalate
- **Version** - Change target release
- **Add notes** - Comment on progress

### Best Practices

- **Always add a comment** when making changes - explain why
- **Update status promptly** - helps the team know what's happening
- **Be specific** - "Fixed the login bug" is better than "Done"

---

## Adding Comments

Comments (called "notes" in Redmine) are how you communicate about an issue.

### When to Comment

- Starting work on an issue
- Asking for clarification
- Providing updates
- Explaining a decision
- Documenting findings

### Formatting Comments

You can use formatting in comments:

| Format | Syntax | Result |
|--------|--------|--------|
| Bold | `*bold*` | **bold** |
| Italic | `_italic_` | *italic* |
| Code | `@code@` | `code` |
| Link | `[[WikiPage]]` | Link to wiki |
| Issue | `#123` | Link to issue #123 |

### Private Notes

If your role allows, you can mark notes as **Private**. Private notes are only visible to users with permission - useful for internal discussions.

---

## Attaching Files

### How to Attach

1. Scroll to the **Files** section on an issue
2. Click **Choose Files** or drag and drop
3. Add a description (optional but helpful)
4. Submit the update

### Tips

- **Screenshots** - Always helpful for bugs
- **Log files** - For debugging
- **Documents** - Specs, designs, etc.
- **Size limits** - Check with your admin for maximum file size

---

## Watching Issues

"Watching" an issue means you'll receive notifications when it changes.

### How to Watch

- Click the **Watch** link on any issue
- You automatically watch issues you create
- You may automatically watch issues assigned to you

### Managing Watched Issues

Go to **My page** to see issues you're watching, or check your notification settings in **My account**.

---

## Issue Workflow Tips

### Moving Issues Through Status

```mermaid
graph LR
    A[New] -->|Assign & Start| B[In Progress]
    B -->|Complete Work| C[Resolved]
    C -->|Verify| D[Closed]
    C -->|Issues Found| B
```

**Typical Flow:**

1. **New** → Issue is created
2. **In Progress** → Someone is working on it
3. **Resolved** → Work is done
4. **Closed** → Verified and complete

### When to Change Status

| Situation | Action |
|-----------|--------|
| You start working | → In Progress |
| Work is done | → Resolved |
| Waiting for someone | → Feedback |
| Verified and complete | → Closed |
| Issue can't/won't be fixed | → Rejected |

---

## Common Tasks

### Find Issues Assigned to Me

1. Go to **My page**
2. Look at "Issues assigned to me" block

Or:

1. Go to project **Issues**
2. Filter: Assignee = me

### Find My Recently Updated Issues

1. Click **Issues** → your project
2. Sort by "Updated" (descending)

### Reopen a Closed Issue

1. Open the closed issue
2. Change status back to "New" or "In Progress"
3. Add a comment explaining why it's reopened

---

## Summary

| Task | How To |
|------|--------|
| View issues | Project menu → Issues |
| Create issue | Project menu → New issue |
| Update issue | Open issue → scroll down → Submit |
| Add comment | Open issue → Notes field → Submit |
| Attach file | Open issue → Files section → Choose |
| Watch issue | Click "Watch" link on issue |

---

## Next Steps

- [Advanced Issue Features](User-Guide-Issues-Advanced) - Subtasks, relations, bulk editing
- [Finding Issues](User-Guide-Issue-Filters) - Filters and saved queries

---

[← Back to User Guide](User-Guide)

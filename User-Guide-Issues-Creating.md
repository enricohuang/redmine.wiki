# Creating Issues

Learn how to create new issues to report bugs, request features, or track tasks.

---

## New Issue Form

Go to **Project menu → New issue**:

![Create Issue Form](images/create-issue-form.png)

---

## Issue Fields

### Required Fields

| Field | Description |
|-------|-------------|
| **Tracker** | Issue type (Bug, Feature, Support) |
| **Subject** | Brief title describing the issue |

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
| **Labels** | Colored tags |

---

## Filling the Form

Here's an example of a completed form:

![Create Issue Form Filled](images/create-issue-form-filled.png)

---

## Choosing the Tracker

Select the appropriate issue type:

| Tracker | Use For |
|---------|---------|
| **Bug** | Something that doesn't work correctly |
| **Feature** | New functionality request |
| **Task** | General work item |
| **Support** | Help requests or questions |

---

## Writing Good Subjects

The subject should summarize the issue in one line.

| Good | Bad |
|------|-----|
| "Login button doesn't respond on mobile" | "Bug" |
| "Add dark mode support" | "New feature" |
| "Update API documentation for v2" | "Docs" |

---

## Writing Good Descriptions

### For Bugs

Include:
1. **Steps to reproduce** - How to trigger the bug
2. **Expected behavior** - What should happen
3. **Actual behavior** - What actually happens
4. **Environment** - Browser, OS, version

Example:
```
## Steps to Reproduce
1. Go to login page
2. Enter valid credentials
3. Click "Login" button

## Expected
User is logged in and redirected to dashboard

## Actual
Nothing happens, button appears unresponsive

## Environment
- Browser: Chrome 121
- OS: macOS 14.2
```

### For Features

Include:
1. **Problem statement** - What problem does this solve?
2. **Proposed solution** - How should it work?
3. **Acceptance criteria** - How do we know it's done?

---

## Setting Priority

Choose based on urgency and impact:

| Priority | When to Use |
|----------|-------------|
| **Low** | Nice to have, no deadline |
| **Normal** | Standard work items |
| **High** | Important, needs attention soon |
| **Urgent** | Critical, needs immediate action |

---

## Adding Labels

Labels help categorize issues visually:

1. Click in the **Labels** field
2. Select from existing labels
3. Or type to search/create

Common labels:
- `frontend`, `backend`, `api`
- `documentation`
- `needs-review`
- `blocked`

---

## Attaching Files

Add relevant files to your issue:

1. Scroll to **Files** section
2. Click **Choose Files**
3. Select file(s) to attach

**Helpful attachments:**
- Screenshots for visual bugs
- Log files for errors
- Design mockups for features
- Sample data files

---

## Assigning Issues

If you know who should work on this:

1. Set **Assignee** to the team member
2. They'll receive a notification
3. Issue appears on their "My Page"

**Tip:** Leave unassigned if you're not sure.

---

## Setting Target Version

Link the issue to a release:

1. Select **Target version** from dropdown
2. Issue will appear on the roadmap
3. Helps with release planning

---

## After Creating

Once you click **Create**:
- Issue gets a unique number (#123)
- Author and watchers are notified
- Issue appears in the issue list
- You can continue editing

---

## Tips for Good Issues

| Tip | Why |
|-----|-----|
| One issue = one problem | Easier to track and close |
| Be specific | Helps others understand |
| Include context | Saves back-and-forth |
| Use screenshots | Worth a thousand words |
| Set realistic priority | Helps with planning |

---

## Next Steps

- [Updating Issues](User-Guide-Issues-Updating)
- [Back to Issues Guide](User-Guide-Issues)

---

[← Back to Issues Guide](User-Guide-Issues)

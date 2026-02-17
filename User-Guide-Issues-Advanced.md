# Advanced Issue Features

This guide covers advanced features for managing issues: subtasks, relations, labels, and bulk operations.

## Subtasks

Subtasks let you break down large issues into smaller, manageable pieces.

### How Subtasks Work

```mermaid
graph TB
    P["#1 Redesign Login Page<br/>(Parent Issue)"]
    C1["#2 Create mockups<br/>(Subtask)"]
    C2["#3 Implement frontend<br/>(Subtask)"]
    C3["#4 Add validation<br/>(Subtask)"]

    P --> C1
    P --> C2
    P --> C3
```

- Parent issue contains the overall goal
- Subtasks are the individual steps
- Progress rolls up to the parent

### Creating a Subtask

**Method 1: From Parent Issue**
1. Open the parent issue
2. Click **Add** in the Subtasks section
3. Fill out the subtask form
4. Submit

**Method 2: From New Issue**
1. Create a new issue
2. Set the **Parent task** field to the parent issue number
3. Submit

### Subtask Benefits

| Benefit | Example |
|---------|---------|
| **Break down work** | Large feature → multiple tasks |
| **Track progress** | Parent shows % complete based on subtasks |
| **Assign separately** | Different people work on different subtasks |
| **Independent status** | Each subtask has its own workflow |

### Tips for Subtasks

- Keep subtasks focused on one piece of work
- Use consistent naming: "Parent: Specific action"
- Don't nest too deep (2-3 levels max)

---

## Issue Relations

Relations link issues together to show dependencies and connections.

### Types of Relations

| Relation | Meaning | Example |
|----------|---------|---------|
| **Related to** | General connection | Issues about the same feature |
| **Duplicates** | This issue is a duplicate | Bug reported twice |
| **Duplicated by** | Another issue duplicates this | Inverse of above |
| **Blocks** | Must be done first | Auth system blocks user features |
| **Blocked by** | Waiting on another issue | Inverse of above |
| **Precedes** | Should be done before | Design before development |
| **Follows** | Should be done after | Testing after development |
| **Copied to/from** | Issue was copied | Cloned for another project |

### Creating a Relation

1. Open an issue
2. Find the **Related issues** section
3. Click **Add**
4. Select relation type and enter the related issue number
5. Click **Add**

### Understanding Blocks/Blocked By

```mermaid
graph LR
    A["#10: Build API<br/>(Blocks #11)"] --> B["#11: Build UI<br/>(Blocked by #10)"]
```

When issue #10 (API) **blocks** issue #11 (UI):
- UI work can't be completed until API is done
- Redmine shows this dependency on both issues

### Using Relations Effectively

- Use "blocks/blocked by" for true dependencies
- Use "related to" for loose connections
- Mark duplicates to avoid double work
- Check related issues before starting work

---

## Labels (Tags)

Labels are colored tags that help categorize and filter issues.

### What Labels Look Like

Labels appear as colored badges on issues:
- 🔵 **frontend** - UI-related work
- 🟢 **backend** - Server-side work
- 🔴 **urgent** - Needs immediate attention
- 🟡 **needs-review** - Waiting for review

### Adding Labels to an Issue

1. Open or create an issue
2. Find the **Labels** field
3. Start typing to search available labels
4. Select labels to add
5. Submit

### Filtering by Label

1. Go to the issue list
2. Add filter: **Labels**
3. Select the label(s) you want to see
4. Apply filter

### Label Tips

- Use labels for cross-cutting concerns
- Keep label names short and clear
- Use colors consistently (e.g., red = urgent)
- Don't over-label - 2-3 labels per issue is usually enough

---

## Bulk Operations

Bulk operations let you update multiple issues at once.

### Selecting Issues

1. Go to the issue list
2. Check the boxes next to issues you want to change
3. Or check the top checkbox to select all visible issues

### Available Bulk Actions

Click **Right-click** or use the menu at the bottom:

| Action | What it does |
|--------|--------------|
| **Edit** | Change fields on all selected issues |
| **Move** | Move issues to another project |
| **Copy** | Duplicate issues to another project |
| **Delete** | Remove selected issues |

### Bulk Edit Example

**Scenario:** Assign 10 issues to version 2.0

1. Filter issues to show the ones you want
2. Select all (checkbox in header)
3. Right-click → Edit
4. Set "Target version" to v2.0
5. Submit

### Bulk Edit Fields

You can change:
- Status
- Priority
- Assignee
- Version
- Start/due dates
- Done ratio
- Add notes (applied to all)
- Add labels

---

## Exporting Issues

### Export to CSV

1. Go to the issue list
2. Apply filters if needed
3. Click **Also available in: CSV** (bottom of page)

The CSV includes:
- All visible columns
- Filter results only (not all issues)
- Can be opened in Excel/Sheets

### Export Tips

- Adjust columns before exporting (Options → Columns)
- Use filters to limit what's exported
- Large exports may take time

---

## Copying Issues

### Copy a Single Issue

1. Open the issue
2. Click **Copy** (top right)
3. Choose destination project
4. Modify fields if needed
5. Submit

### What Gets Copied

- Subject and description
- Tracker, status, priority
- Assignee (if valid in new project)
- Custom fields (if available in new project)

### What Doesn't Get Copied

- Comments/history
- Time entries
- Attachments (optional)
- Watchers

---

## Issue Templates (via Description)

While Redmine doesn't have built-in templates, you can create them using wiki pages:

### Creating a Template

1. Create a wiki page: `Bug_Template`
2. Add your template structure:
   ```
   ## Steps to Reproduce
   1.
   2.
   3.

   ## Expected Result


   ## Actual Result


   ## Environment
   - Browser:
   - OS:
   ```
3. When creating issues, copy from the template

---

## Summary

| Feature | Use Case |
|---------|----------|
| **Subtasks** | Break large work into small pieces |
| **Relations** | Show dependencies between issues |
| **Labels** | Categorize and filter issues |
| **Bulk Operations** | Update many issues at once |
| **Export** | Get data into spreadsheets |
| **Copy** | Duplicate issues to other projects |

---

## Next Steps

- [Finding Issues](User-Guide-Issue-Filters) - Filters and saved queries
- [Back to Issues Basics](User-Guide-Issues)

---

[← Back to User Guide](User-Guide)

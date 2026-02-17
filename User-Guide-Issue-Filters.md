# Finding Issues with Filters

With many issues in a project, finding what you need quickly is essential. This guide shows you how to use filters and saved queries.

## The Filter Panel

When you view the issue list, you'll see filter options:

![Filter Panel](images/filter-panel.png)

### Adding Filters

1. Click **Add filter** dropdown
2. Select the field to filter by
3. Choose an operator (is, is not, contains, etc.)
4. Enter or select value(s)
5. Click **Apply**

### Common Filters

| Filter | Use Case |
|--------|----------|
| **Status** | Show only open issues |
| **Assignee** | Show issues assigned to someone |
| **Tracker** | Show only bugs or features |
| **Priority** | Show urgent issues |
| **Version** | Show issues for a release |
| **Updated** | Show recently changed issues |
| **Created** | Show new issues |

---

## Filter Operators

Different fields have different operators:

### Text Fields (Subject, Description)

| Operator | Meaning | Example |
|----------|---------|---------|
| **contains** | Text includes word | "login" finds "Login page error" |
| **doesn't contain** | Text excludes word | Not "test" excludes test issues |
| **is** | Exact match | Exact subject match |
| **starts with** | Beginning of text | "API" finds "API endpoint broken" |

### List Fields (Status, Tracker, Priority)

| Operator | Meaning |
|----------|---------|
| **is** | Equals selected value(s) |
| **is not** | Not equal to selected value(s) |
| **any** | Has any value (not blank) |
| **none** | Is blank/empty |

### Date Fields (Created, Updated, Due Date)

| Operator | Meaning | Example |
|----------|---------|---------|
| **is** | Exact date | Due on Jan 15 |
| **>=** | On or after | Created since Jan 1 |
| **<=** | On or before | Due before Feb 1 |
| **between** | Date range | Updated between Jan 1-31 |
| **in the last** | Recent period | Updated in last 7 days |
| **in the next** | Future period | Due in next 2 weeks |
| **this week** | Current week | |
| **this month** | Current month | |

### User Fields (Assignee, Author)

| Operator | Meaning |
|----------|---------|
| **is** | Specific user |
| **is not** | Not this user |
| **<<me>>** | Current logged-in user |
| **any** | Assigned to someone |
| **none** | Unassigned |

---

## Common Filter Combinations

### My Open Issues

```
Status: is open
Assignee: is <<me>>
```

### Unassigned Bugs

```
Tracker: is Bug
Assignee: none
Status: is open
```

### High Priority, Due This Week

```
Priority: is High, Urgent
Due date: this week
Status: is open
```

### Recently Updated (Last 3 Days)

```
Updated: in the last 3 days
```

### Overdue Issues

```
Due date: <= today
Status: is open
```

### Issues Created This Month

```
Created: this month
```

---

## Saving Queries

Save filter combinations you use often as "Custom queries."

### Creating a Saved Query

1. Set up your filters
2. Choose columns to display
3. Click **Save** (right side of filter panel)
4. Enter a name
5. Choose options:
   - **For all projects** - available in all projects
   - **For all users** - others can see it (if permitted)
6. Click **Save**

### Using Saved Queries

- Saved queries appear in the sidebar
- Click a query name to apply those filters instantly
- Project queries appear under the project
- Global queries appear everywhere

### Managing Queries

- Edit: Click query name, then **Edit**
- Delete: Click query name, then **Delete**
- Reorder: Drag in the sidebar (if permitted)

---

## Grouping Results

Group issues by any field for better organization.

### How to Group

1. Open the **Options** panel (below filters)
2. Set **Group by** to your chosen field
3. Apply changes

### Useful Groupings

| Group By | See |
|----------|-----|
| **Status** | Issues organized by workflow state |
| **Assignee** | Who's working on what |
| **Priority** | Urgency breakdown |
| **Version** | Release planning view |
| **Tracker** | Types of issues |
| **Category** | Functional areas |

### Example: Group by Status

```
📂 New (5 issues)
  #101: Login bug
  #102: Dashboard error
  ...

📂 In Progress (3 issues)
  #95: Feature implementation
  ...

📂 Resolved (8 issues)
  ...
```

---

## Choosing Columns

Customize which columns appear in the issue list.

### Adding/Removing Columns

1. Click **Options** below the filter panel
2. Move columns between "Available" and "Selected"
3. Reorder selected columns
4. Apply changes

### Recommended Columns

| Column | Why include |
|--------|-------------|
| **#** | Issue number (always) |
| **Subject** | Issue title (always) |
| **Status** | Current state |
| **Priority** | Urgency |
| **Assignee** | Who's responsible |
| **Updated** | Recent activity |
| **Due date** | Deadlines |

---

## Quick Search

For simple searches, use the search bar in the top right.

### Search Tips

- Search finds issues by subject, description, comments
- Add `#123` to go directly to issue 123
- Results show matching issues, wiki pages, and more

---

## Filtering Workflow

```mermaid
graph LR
    A[Issue List] --> B{Need specific issues?}
    B -->|Yes| C[Add Filters]
    C --> D{Use often?}
    D -->|Yes| E[Save Query]
    D -->|No| F[Apply & Work]
    B -->|No| F
```

### Daily Workflow Example

1. **Morning:** Check "My Open Issues" query
2. **Sprint Planning:** Use "Version = Next Release" filter
3. **Bug Triage:** Use "Tracker = Bug, Status = New" filter
4. **End of Day:** Check "Updated today" to see activity

---

## Tips

### Filter Tips

- **Start broad, then narrow** - Don't add too many filters at once
- **Use "is not"** - Sometimes easier to exclude than include
- **Combine filters** - Multiple filters use AND logic
- **Date operators** - "in the last 7 days" updates automatically

### Query Tips

- **Name clearly** - "Q1 Sprint Bugs" not "Query 1"
- **Don't over-save** - Only save queries you'll reuse
- **Share useful queries** - Help your team with good queries
- **Review periodically** - Delete outdated queries

---

## Summary

| Task | How To |
|------|--------|
| Add filter | Add filter dropdown → select field → set value |
| Multiple filters | Add multiple filters (AND logic) |
| Save query | Set filters → Save → name it |
| Load query | Click query name in sidebar |
| Group issues | Options → Group by → select field |
| Change columns | Options → move columns → Apply |

---

## Next Steps

- [Project Navigation](User-Guide-Projects)
- [Back to Issues](User-Guide-Issues)

---

[← Back to User Guide](User-Guide)

# Filter Operators

Learn how to use different operators to find exactly what you need.

---

## Adding a Filter

1. Click **Add filter** dropdown
2. Select the field to filter by
3. Choose an operator
4. Enter or select value(s)
5. Click **Apply**

![Adding Filters](images/filter-add-dropdown.png)

---

## Text Field Operators

For fields like Subject and Description:

| Operator | Meaning | Example |
|----------|---------|---------|
| **contains** | Text includes word | "login" finds "Login page error" |
| **doesn't contain** | Text excludes word | Not "test" excludes test issues |
| **is** | Exact match | Matches exact subject |
| **starts with** | Beginning of text | "API" finds "API endpoint broken" |
| **ends with** | End of text | "error" finds "Database connection error" |

### Example: Find Login Issues

```
Subject: contains "login"
```

Finds:
- "Login page not loading"
- "Fix login button"
- "User login fails"

---

## List Field Operators

For fields like Status, Tracker, Priority:

| Operator | Meaning |
|----------|---------|
| **is** | Equals selected value(s) |
| **is not** | Not equal to selected value(s) |
| **any** | Has any value (not blank) |
| **none** | Is blank/empty |

### Example: Open Bugs

```
Tracker: is Bug
Status: is New, In Progress
```

### Example: Not Low Priority

```
Priority: is not Low
```

---

## Date Field Operators

For fields like Created, Updated, Due Date:

| Operator | Meaning | Example |
|----------|---------|---------|
| **is** | Exact date | Due on Jan 15 |
| **>=** | On or after | Created since Jan 1 |
| **<=** | On or before | Due before Feb 1 |
| **between** | Date range | Updated Jan 1-31 |
| **in the last** | Recent period | Updated in last 7 days |
| **in the next** | Future period | Due in next 2 weeks |
| **this week** | Current week | |
| **this month** | Current month | |
| **today** | Today only | |

### Example: Recent Issues

```
Updated: in the last 7 days
```

### Example: Overdue

```
Due date: <= today
Status: is not Closed
```

---

## User Field Operators

For Assignee, Author fields:

| Operator | Meaning |
|----------|---------|
| **is** | Specific user |
| **is not** | Not this user |
| **<<me>>** | Current logged-in user |
| **any** | Assigned to someone |
| **none** | Unassigned |

### Example: My Issues

```
Assignee: is <<me>>
```

### Example: Unassigned Issues

```
Assignee: none
Status: is Open
```

---

## Combining Operators

Multiple filters use AND logic - all conditions must match.

### Example: High Priority Bugs Due This Week

```
Tracker: is Bug
Priority: is High, Urgent
Due date: this week
Status: is not Closed
```

---

## Tips

| Tip | Why |
|-----|-----|
| Start broad | Don't add too many filters at once |
| Use "is not" | Sometimes easier to exclude |
| Try <<me>> | Quick way to filter your items |
| Use relative dates | "Last 7 days" stays current |

---

## Next Steps

- [Common Filters](User-Guide-Filters-Common)
- [Back to Filters Guide](User-Guide-Issue-Filters)

---

[← Back to Filters Guide](User-Guide-Issue-Filters)

# Time Tracking

Time tracking helps you log hours spent on work, enabling reporting, billing, and productivity analysis.

---

## Why Track Time?

- **Billing** - Invoice clients for hours worked
- **Planning** - Compare estimates vs. actual time
- **Reporting** - Understand where time goes
- **Analysis** - Identify bottlenecks and inefficiencies

---

## Logging Time

### From an Issue

The most common way to log time:

1. Open the issue you worked on
2. Click **Log time** (in the issue header)
3. Fill out the form
4. Submit

### From the Time Menu

1. Go to project menu → **Spent time** → **Log time**
2. Select the issue (optional)
3. Fill out the form
4. Submit

### Log Time Form

![Log Time Form](images/log-time-form.png)

### Time Entry Fields

| Field | Description | Required |
|-------|-------------|----------|
| **Hours** | Time spent (decimal: 1.5 = 1h 30m) | Yes |
| **Date** | When the work was done | Yes |
| **Activity** | Type of work (Development, Testing, etc.) | Yes |
| **Issue** | Related issue | Depends on settings |
| **Comment** | Description of work done | Recommended |

---

## Time Entry Tips

### Entering Hours

| Format | Equivalent |
|--------|------------|
| 1 | 1 hour |
| 1.5 | 1 hour 30 minutes |
| 0.25 | 15 minutes |
| 2.75 | 2 hours 45 minutes |
| 1h30m | 1 hour 30 minutes |
| 45m | 45 minutes |

### Activity Types

Common activities:
- **Development** - Writing code
- **Testing** - QA and testing
- **Design** - UI/UX work
- **Documentation** - Writing docs
- **Meeting** - Meetings and calls
- **Support** - Helping users

*Your organization may have different activities.*

### Good Comments

| Bad | Good |
|-----|------|
| "Work" | "Fixed login validation bug" |
| "Meeting" | "Sprint planning meeting with team" |
| "Dev" | "Implemented user profile API endpoint" |

---

## Viewing Spent Time

### On an Issue

Each issue shows:
- Total estimated hours
- Total spent hours
- Remaining hours (if calculated)

### Project Spent Time

Go to **Spent time** in the project menu:

![Time Entries](images/time-entries.png)

Shows:
- All time entries in the project
- Filterable by date, user, activity
- Sortable by any column

---

## Time Reports

### Report Options

| Report Type | Shows |
|-------------|-------|
| **Details** | Individual time entries |
| **Report** | Aggregated summaries |

### Creating a Report

![Time Report](images/time-report.png)

1. Go to **Spent time**
2. Click **Report** tab
3. Choose grouping (by user, issue, activity, etc.)
4. Set date range
5. Apply

### Report Groupings

| Group By | See |
|----------|-----|
| **User** | Hours per team member |
| **Issue** | Hours per task |
| **Activity** | Hours by type of work |
| **Version** | Hours per release |
| **Month** | Hours over time |

### Example Report

```
Time Report - January 2024

By User:
  John Smith      42.5 hours
  Jane Doe        38.0 hours
  Bob Wilson      35.5 hours
                 ───────────
  Total:         116.0 hours
```

---

## Filtering Time Entries

### Quick Filters

- **Date range** - This week, last month, custom
- **User** - Your entries or specific people
- **Activity** - Development only, etc.
- **Issue** - Specific issue or all

### Advanced Filters

Add filters for:
- Project
- Tracker
- Version
- Custom fields

---

## Estimates vs. Actuals

### On Issues

| Field | Meaning |
|-------|---------||
| **Estimated hours** | How long you think it will take |
| **Spent time** | How long it actually took |
| **Remaining** | Estimated - Spent (if negative, over budget) |

### Tracking Accuracy

```mermaid
graph LR
    A[Estimated: 8h] --> B{Actual?}
    B -->|6h| C[Under estimate]
    B -->|8h| D[Spot on!]
    B -->|12h| E[Over estimate]
```

### Improving Estimates

- Track estimates vs. actuals over time
- Look for patterns in over/under estimation
- Adjust future estimates based on history

---

## Best Practices

### When to Log Time

| Approach | Pros | Cons |
|----------|------|------|
| **Real-time** | Accurate | Interrupts work |
| **End of day** | Convenient | May forget details |
| **Weekly** | Easy | Often inaccurate |

**Recommendation:** Log at end of day while work is fresh.

### What to Track

| Track | Don't Track |
|-------|-------------|
| Active work on issues | Personal breaks |
| Meetings about work | Checking email |
| Research and learning | General browsing |
| Code review | Waiting time |

### Tips

1. **Be honest** - Track actual time, not "should have taken"
2. **Be consistent** - Same standards across team
3. **Add context** - Good comments help reports
4. **Review weekly** - Catch missing entries
5. **Use activities properly** - Enables better reporting

---

## Editing Time Entries

### Edit Your Entry

1. Go to **Spent time**
2. Find your entry
3. Click the pencil icon (edit)
4. Make changes
5. Save

### Delete Your Entry

1. Find your entry
2. Click the trash icon (delete)
3. Confirm

*Note: You may only be able to edit/delete recent entries depending on permissions.*

---

## Summary

| Task | How To |
|------|--------|
| Log time from issue | Issue → Log time |
| Log time directly | Spent time → Log time |
| View entries | Project → Spent time |
| Create report | Spent time → Report tab |
| Edit entry | Find entry → pencil icon |
| Filter entries | Add filters at top of list |

---

## Next Steps

- [Wiki Documentation](User-Guide-Wiki)
- [Gantt & Calendar](User-Guide-Gantt-Calendar)

---

[← Back to User Guide](User-Guide)

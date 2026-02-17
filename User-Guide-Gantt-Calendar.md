# Gantt Charts and Calendar

Visualize your project timeline with Gantt charts and calendar views. These tools help you understand when work is happening and spot scheduling conflicts.

---

## Gantt Chart

The Gantt chart shows issues and versions on a timeline.

### Accessing the Gantt Chart

Go to **Project menu → Gantt**:

![Gantt Chart](images/gantt-chart.png)

### What You See

| Element | Meaning |
|---------|---------|
| **Blue bars** | Issue duration (start to due date) |
| **Green bars** | Version/milestone duration |
| **Diamond** | Milestone with no duration |
| **Progress fill** | How complete the issue is |
| **Red text** | Overdue items |

### Reading the Chart

```
Jan 1        Jan 15       Jan 31
|------------|------------|
████████████░░░░░░░░░░░░░  Issue #1 (50% done)
     ████████████████████  Issue #2 (in progress)
          ◆                v1.0 Release
              ████████░░░  Issue #3 (75% done)
```

- Solid fill = completed portion
- Empty = remaining work
- Position shows when work happens

---

## Gantt Chart Controls

### Time Scale

Change the view period:

| Zoom | Shows |
|------|-------|
| **Days** | Detailed day-by-day view |
| **Weeks** | Week columns |
| **Months** | Month overview |

### Zoomed View

![Gantt Chart Months](images/gantt-chart-months.png)

### Navigation

- **← →** arrows move through time
- **Today** button returns to current date
- Date range selector for specific periods

### Filtering

Apply filters to show specific issues:
- By tracker (Bugs, Features)
- By assignee
- By status
- By version

---

## Understanding Gantt Bars

### Issue Bars

```mermaid
gantt
    dateFormat  YYYY-MM-DD
    title Issue Timeline Example

    section Features
    Login feature    :done, 2024-01-01, 2024-01-10
    Dashboard        :active, 2024-01-08, 2024-01-20
    Reports          :2024-01-15, 2024-01-25

    section Bugs
    Fix login error  :crit, 2024-01-05, 2024-01-07
```

### What Determines Bar Position

| Field | Effect |
|-------|--------|
| **Start date** | Left edge of bar |
| **Due date** | Right edge of bar |
| **% Done** | Fill amount |
| **Status** | Color/style |

### Missing Dates

- No start date: Bar starts at project start or today
- No due date: Bar extends to version due date or indefinitely
- Neither: Issue may not appear on Gantt

---

## Version Milestones

Versions appear as markers on the timeline:

| Version Status | Display |
|----------------|---------|
| **Open** | Diamond marker at due date |
| **Locked** | Different color marker |
| **Closed** | Filled marker (completed) |

### Version Grouping

Issues can be grouped under their target version:
- Expand/collapse version groups
- See all issues planned for a release
- Track version progress visually

---

## Calendar View

The calendar shows issues by due date in a month view.

### Accessing the Calendar

Go to **Project menu → Calendar**:

![Calendar](images/calendar.png)

### What You See

- Monthly grid with days
- Issues placed on their due dates
- Color coding by tracker or priority
- Today highlighted

---

## Calendar Features

### Navigation

- **← →** Move between months
- **Today** Return to current month
- Click a specific date

### Issue Display

Each issue shows:
- Issue number (#123)
- Subject (truncated if long)
- Tracker type (color coded)

### Multiple Issues

When several issues share a date:
- Stacked vertically
- Scrollable if many issues
- Click to expand/view all

---

## Calendar vs. Gantt

| Feature | Calendar | Gantt |
|---------|----------|-------|
| **Best for** | Day-specific deadlines | Duration planning |
| **Shows** | Due dates only | Start to end range |
| **View** | Month grid | Timeline |
| **Progress** | No | Yes (% done) |
| **Dependencies** | No | Some support |

### When to Use Each

```mermaid
graph TD
    A[What do you need?] --> B{Duration info?}
    B -->|Yes| C[Use Gantt]
    B -->|No| D{Specific dates?}
    D -->|Yes| E[Use Calendar]
    D -->|No| F[Use Issue List]
```

---

## Gantt Best Practices

### For Accurate Charts

1. **Set start dates** - Know when work begins
2. **Set due dates** - Know when work should end
3. **Update % done** - Show actual progress
4. **Use versions** - Group related issues

### Common Problems

| Problem | Solution |
|---------|----------|
| Issues don't appear | Add start/due dates |
| Bars too long | Set realistic due dates |
| No progress shown | Update % done field |
| Overlapping work | Review assignments |

---

## Filtering Both Views

### Quick Filters

Both Gantt and Calendar support:
- Tracker filter
- Assignee filter
- Version filter
- Status filter

### Example Filters

| Goal | Filter |
|------|--------|
| My upcoming work | Assignee = me, Status = open |
| Release planning | Version = v2.0 |
| Bug deadlines | Tracker = Bug |
| This sprint | Version = Sprint 5 |

---

## Exporting

### Gantt Export

- **PNG image** - Visual snapshot
- **PDF** - Printable format

### Calendar Export

- Some installations support iCal export
- Subscribe in external calendar apps

---

## Tips

### Gantt Tips

- Use the zoom to find the right detail level
- Group by version for release planning
- Check for overlapping assignee work
- Print/export for meetings

### Calendar Tips

- Good for sprint/weekly planning meetings
- Quickly spot deadline clusters
- Check assignee availability
- Use for scheduling discussions

### Planning Tips

```mermaid
graph LR
    A[Plan Work] --> B[Set Dates]
    B --> C[View Gantt]
    C --> D{Realistic?}
    D -->|No| E[Adjust Dates]
    E --> C
    D -->|Yes| F[Track Progress]
    F --> G[Update % Done]
    G --> C
```

---

## Summary

| Task | How To |
|------|--------|
| View Gantt | Project menu → Gantt |
| View Calendar | Project menu → Calendar |
| Change time scale | Zoom controls in Gantt |
| Filter issues | Add filters above chart |
| See issue details | Click issue in chart |
| Navigate time | Arrow buttons or date picker |

---

## Next Steps

- [Time Tracking](User-Guide-Time-Tracking)
- [Wiki Documentation](User-Guide-Wiki)

---

[← Back to User Guide](User-Guide)

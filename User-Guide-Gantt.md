# Gantt Chart

Visualize your project timeline with the Gantt chart.

---

## Accessing the Gantt Chart

Go to **Project menu → Gantt**:

![Gantt Chart](images/gantt-full.png)

---

## Understanding the Chart

| Element | Meaning |
|---------|---------|
| **Blue bars** | Issue duration (start to due date) |
| **Green bars** | Version/milestone duration |
| **Diamond** | Milestone with no duration |
| **Progress fill** | How complete the issue is |
| **Red text** | Overdue items |

---

## Reading Bars

```
Jan 1        Jan 15       Jan 31
|------------|------------|
████████████░░░░░░░░░░░░░  Issue #1 (50% done)
     ████████████████████  Issue #2 (in progress)
          ◆                v1.0 Release
              ████████░░░  Issue #3 (75% done)
```

- **Solid fill** = completed portion
- **Empty** = remaining work
- **Position** = when work happens

---

## Time Scale Controls

Change the view period:

| Zoom | Shows |
|------|-------|
| **Days** | Detailed day-by-day view |
| **Weeks** | Week columns |
| **Months** | Month overview |

### Zoomed Out View

![Gantt Chart Months](images/gantt-chart-months.png)

---

## Navigation

- **← →** arrows move through time
- **Today** button returns to current date
- Date range selector for specific periods

---

## Filtering the Gantt

Apply filters to show specific issues:

| Filter | Effect |
|--------|--------|
| **Tracker** | Show only Bugs or Features |
| **Assignee** | Show specific person's work |
| **Status** | Show only open issues |
| **Version** | Show specific release |

---

## What Determines Bar Position

| Field | Effect |
|-------|--------|
| **Start date** | Left edge of bar |
| **Due date** | Right edge of bar |
| **% Done** | Fill amount |
| **Status** | Color/style |

### Missing Dates

- No start date: Bar starts at project start or today
- No due date: Bar extends to version due date
- Neither: Issue may not appear

---

## Version Milestones

Versions appear as markers:

| Version Status | Display |
|----------------|---------|
| **Open** | Diamond at due date |
| **Locked** | Different color |
| **Closed** | Filled (completed) |

### Grouping by Version

Expand/collapse version groups to:
- See all issues in a release
- Track release progress visually
- Focus on specific milestones

---

## Best Practices

### For Accurate Charts

1. **Set start dates** - Know when work begins
2. **Set due dates** - Know when work ends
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

## Exporting

### PNG/PDF Export

- Click export link
- Get visual snapshot
- Use for presentations

---

## Tips

- Use zoom to find right detail level
- Group by version for release planning
- Check for overlapping assignee work
- Print/export for meetings

---

## Next Steps

- [Calendar View](User-Guide-Calendar)
- [Back to Gantt & Calendar](User-Guide-Gantt-Calendar)

---

[← Back to Gantt & Calendar](User-Guide-Gantt-Calendar)

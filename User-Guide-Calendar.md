# Calendar View

See issues by due date in a monthly calendar format.

---

## Accessing the Calendar

Go to **Project menu → Calendar**:

![Calendar View](images/calendar-full.png)

---

## What You See

- Monthly grid with days
- Issues placed on their due dates
- Color coding by tracker or priority
- Today highlighted

---

## Issue Display

Each issue shows:
- Issue number (#123)
- Subject (truncated if long)
- Tracker type (color coded)

### Multiple Issues

When several issues share a date:
- Stacked vertically
- Scrollable if many issues
- Click to view all

---

## Navigation

| Action | How |
|--------|-----|
| **Previous month** | ← arrow |
| **Next month** | → arrow |
| **Today** | Today button |
| **Specific date** | Click date picker |

---

## Filtering

Filter which issues appear:

| Filter | Effect |
|--------|--------|
| **Tracker** | Show only Bugs or Features |
| **Assignee** | Show specific person's work |
| **Status** | Show only open issues |
| **Version** | Show specific release |

---

## Understanding Due Dates

The calendar shows issues based on:

| Date Type | Display |
|-----------|---------|
| **Due date** | Primary position |
| **Start date** | May show separately |

Issues without due dates don't appear.

---

## Calendar vs Gantt

| Feature | Calendar | Gantt |
|---------|----------|-------|
| **Best for** | Day deadlines | Duration planning |
| **Shows** | Due dates only | Start to end range |
| **View** | Month grid | Timeline |
| **Progress** | No | Yes (% done) |
| **Dependencies** | No | Some support |

### When to Use Calendar

```mermaid
graph TD
    A[What do you need?] --> B{Duration info?}
    B -->|Yes| C[Use Gantt]
    B -->|No| D{Specific dates?}
    D -->|Yes| E[Use Calendar]
    D -->|No| F[Use Issue List]
```

---

## Calendar Uses

### Sprint Planning

- View sprint deadline dates
- Identify deadline clusters
- Balance workload across days

### Personal Planning

- See your upcoming deadlines
- Filter to your issues
- Plan your week

### Team Coordination

- Spot scheduling conflicts
- Identify busy periods
- Coordinate releases

---

## Tips

- Good for sprint/weekly planning meetings
- Quickly spot deadline clusters
- Check assignee availability
- Use for scheduling discussions

---

## Exporting

Some installations support iCal export:
- Subscribe in external calendar apps
- Sync with Google Calendar, Outlook

---

## Next Steps

- [Gantt Chart](User-Guide-Gantt)
- [Back to Gantt & Calendar](User-Guide-Gantt-Calendar)

---

[← Back to Gantt & Calendar](User-Guide-Gantt-Calendar)

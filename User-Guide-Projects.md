# Working with Projects

Projects are the containers that organize all your work in Redmine. This guide shows you how to navigate and use project features effectively.

---

## Finding Projects

### Projects List

Click **Projects** in the top menu to see all accessible projects:

![Projects List](images/projects-list.png)

### Project Jump Menu

Use the project dropdown (top-left corner) to:
- See recent projects
- Quick switch between projects
- Access project directly

---

## Project Overview

When you open a project, you see its overview page:

![Project Overview](images/project-overview.png)

### What You'll See

- **Project description** - What the project is about
- **Subprojects** - Child projects (if any)
- **Issue tracking** - Quick stats on issues
- **Members** - Who's on the team
- **Latest news** - Recent announcements

---

## Project Menu

Once in a project, you'll see these tabs:

| Tab | What it shows |
|-----|---------------|
| **Overview** | Project summary and quick stats |
| **Activity** | Recent changes and events |
| **Roadmap** | Version/release planning |
| **Issues** | Task tracking |
| **New issue** | Create an issue |
| **Gantt** | Timeline visualization |
| **Calendar** | Date-based view |
| **News** | Announcements |
| **Documents** | File collections |
| **Wiki** | Documentation |
| **Files** | Uploaded files |
| **Forums** | Discussions |
| **Settings** | Project configuration (if permitted) |

*Note: Some tabs may be hidden based on your role or project configuration.*

---

## Activity Feed

The Activity page shows everything happening in the project:

![Activity Page](images/activity-page.png)

### What's Tracked

- Issue creation and updates
- Wiki page changes
- News posts
- Document uploads
- Forum messages
- Time entries
- Repository commits

### Filtering Activity

Use checkboxes to show/hide:
- Issues
- Changesets
- News
- Documents
- Files
- Wiki edits
- Messages

### Activity Feed Tips

- Check daily to stay informed
- Look for unexpected changes
- Use as a project "heartbeat" indicator

---

## Project Hierarchy

Projects can be organized in a hierarchy:

```mermaid
graph TB
    A["Company Projects"]
    B["Product A"]
    C["Product B"]
    D["Frontend"]
    E["Backend"]
    F["Mobile"]

    A --> B
    A --> C
    B --> D
    B --> E
    C --> F
```

### Subprojects

- Subprojects inherit members and settings from parents
- Issues can be scoped to subprojects
- Roadmaps can include or exclude subprojects

### Navigating Hierarchy

- Breadcrumbs show your location: Company → Product A → Frontend
- Parent projects appear in project listings
- Click parent name to go up a level

---

## Project Members

See who's on the project team:

![Project Members](images/project-members.png)

### Viewing Members

1. Go to project **Settings**
2. Click **Members** tab
3. See all members and roles

### Member Information

- **Name** - Team member
- **Role** - Their permission level (Manager, Developer, etc.)
- **Email** - Contact (may be hidden based on settings)

### Why Members Matter

- Only members can access private projects
- Roles determine what each person can do
- Assignees must be project members

---

## Project Settings

If you have Manager or similar role, you can access settings:

![Project Settings](images/project-settings.png)

### Information Tab

- Project name and identifier
- Description
- Homepage URL
- Public/private visibility

### Modules Tab

Enable/disable features:
- Issue tracking
- Time tracking
- News
- Documents
- Wiki
- And more

### Members Tab

- Add/remove members
- Assign roles

### Versions Tab

- Create release milestones
- Set target dates

### Issue Tracking Tab

- Enable trackers
- Define categories
- Set default assignee

---

## Project Modules

Redmine features can be enabled/disabled per project:

### Common Modules

| Module | Provides |
|--------|----------|
| **Issue tracking** | Issues, queries, categories |
| **Time tracking** | Log and report time |
| **News** | Announcements |
| **Documents** | Document management |
| **Files** | File storage |
| **Wiki** | Documentation |
| **Repository** | Code browsing |
| **Forums** | Discussions |
| **Calendar** | Date view |
| **Gantt** | Timeline view |

### Why Modules Matter

- Only enabled modules appear in the project menu
- Projects can be customized for different needs
- Keeps the interface clean and focused

*If you don't see an expected feature, the module may be disabled or you may lack permission.*

---

## Cross-Project Features

Some features work across multiple projects:

### Global Issues

- **My page** shows issues from all projects
- **Issues** tab (global) shows issues across projects
- Cross-project queries available

### Global Search

- Search bar searches all accessible content
- Results organized by project
- Filter results by project

---

## Switching Projects

### Quick Switch

Use the project dropdown in the top-left corner:
- Shows your recent projects
- Click to switch instantly

### Projects List

Click **Projects** in the main menu:
- See all accessible projects
- Filter by name or other criteria
- Star favorite projects (if enabled)

---

## Tips

### Organization Tips

- Use subprojects for large initiatives
- Keep descriptions up-to-date
- Archive completed projects

### Navigation Tips

- Bookmark frequently-used projects
- Use the jump menu for quick switching
- Check Activity daily

### Access Tips

- If something's missing, check your role
- Contact project admin for access changes
- Public projects are visible to all

---

## Summary

| Task | How To |
|------|--------|
| Find projects | Main menu → Projects |
| Switch project | Project dropdown (top-left) |
| View overview | Project menu → Overview |
| View activity | Project menu → Activity |
| See members | Settings → Members tab |
| Check what's enabled | Look at project menu tabs |

---

## Next Steps

- [Roadmap & Versions](User-Guide-Roadmap)
- [Issues](User-Guide-Issues)

---

[← Back to User Guide](User-Guide)

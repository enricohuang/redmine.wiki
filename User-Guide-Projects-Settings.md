# Project Settings

Configure project options (requires Manager role or higher).

---

## Accessing Settings

Click **Settings** in the project menu:

![Project Settings](images/project-settings.png)

---

## Information Tab

Basic project information:

| Field | Description |
|-------|-------------|
| **Name** | Project display name |
| **Description** | What the project is about |
| **Identifier** | URL-friendly ID (unchangeable) |
| **Homepage** | External URL link |
| **Public** | Visible to non-members |
| **Subproject of** | Parent project |

---

## Modules Tab

Enable or disable project features:

![Project Modules](images/project-settings-modules.png)

### Available Modules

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

### How Modules Work

- Checked = feature appears in project menu
- Unchecked = feature hidden
- Data is preserved when disabled

---

## Members Tab

Manage project team:

![Project Members](images/project-members.png)

### Adding Members

1. Go to Members tab
2. Click **New member**
3. Select user(s)
4. Choose role(s)
5. Save

### Roles

| Role | Typical Permissions |
|------|---------------------|
| **Manager** | Full access, settings |
| **Developer** | Create/edit issues, wiki |
| **Reporter** | Create issues, comment |

*Roles are defined by administrators.*

### Removing Members

1. Find member in list
2. Click delete icon
3. Confirm

---

## Versions Tab

Manage release milestones:

![Project Versions](images/project-settings-versions.png)

### Creating Versions

1. Go to Versions tab
2. Click **New version**
3. Fill in details:

![New Version Form](images/version-new-form.png)

| Field | Description |
|-------|-------------|
| **Name** | Version identifier (v2.0) |
| **Description** | What's included |
| **Status** | Open, Locked, Closed |
| **Due date** | Target completion |
| **Wiki page** | Link to release notes |
| **Sharing** | Share with subprojects |

### Version Status

| Status | Meaning |
|--------|---------|
| **Open** | Accepting new issues |
| **Locked** | No new issues, work continues |
| **Closed** | Complete, released |

---

## Issue Tracking Tab

Configure issue categories and defaults:

![Issue Tracking Settings](images/project-settings-tracking.png)

### Issue Categories

Organize issues by functional area:
- Create categories (UI, Backend, API)
- Assign default assignee per category
- Use in issue filters

### Default Settings

- Default assignee for new issues
- Enabled trackers

---

## Repository Tab

Link source code repositories:
- Configure repository URL
- Set authentication
- Enable code browsing

*Repository setup may require admin access.*

---

## Forums Tab

Manage discussion boards:
- Create new forums
- Set forum descriptions
- Reorder forums

---

## Tips for Managers

### Setting Up a New Project

1. Set name and description
2. Enable needed modules only
3. Add team members with roles
4. Create initial versions
5. Set up issue categories

### Maintaining Projects

- Review members periodically
- Close completed versions
- Archive finished projects
- Keep description current

---

## Next Steps

- [Back to Projects Guide](User-Guide-Projects)

---

[← Back to Projects Guide](User-Guide-Projects)

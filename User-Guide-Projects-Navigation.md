# Finding Projects

Learn how to browse and switch between projects in Redmine.

---

## Projects List

Click **Projects** in the top menu to see all accessible projects:

![Projects List](images/projects-list.png)

---

## What You See

The projects list shows:
- Project name and description
- Subproject hierarchy (indented)
- Public/private indicator
- Your role (if member)

---

## Finding a Specific Project

### Using the List

1. Go to **Projects** in the top menu
2. Scroll or use browser search (Ctrl+F)
3. Click the project name

### Using the Jump Menu

The project dropdown in the top-left corner provides quick access:

1. Click the project dropdown
2. See your recent projects
3. Click to switch instantly

### Using Search

1. Use the search bar (top-right)
2. Type the project name
3. Results include matching projects

---

## Project Hierarchy

Projects can be organized as parent/child:

```mermaid
graph TB
    A["Company Projects"]
    B["Product A"]
    C["Product B"]
    D["Frontend"]
    E["Backend"]

    A --> B
    A --> C
    B --> D
    B --> E
```

### Subprojects

- Subprojects are indented in the project list
- They inherit members and settings from parents
- Breadcrumbs show your location: Company → Product A → Frontend

### Navigating Hierarchy

- Click parent name in breadcrumbs to go up
- Click subproject name to go down
- Use project dropdown for quick jumps

---

## Switching Projects

### Quick Switch

Use the project dropdown:
1. Click the dropdown (top-left)
2. Shows your recent projects
3. Click to switch instantly

### From Project Menu

1. Click any project in the Projects list
2. You're now in that project
3. Menu changes to show project features

---

## Favorite Projects

Some Redmine installations support project bookmarks:
- Star important projects
- Starred projects appear first
- Quick access to frequently used projects

---

## Cross-Project Features

Some features work across projects:

| Feature | Access |
|---------|--------|
| **My Page** | Shows issues from all projects |
| **Global Issues** | View issues across projects |
| **Search** | Search all accessible content |

---

## Next Steps

- [Project Overview](User-Guide-Projects-Overview)
- [Back to Projects Guide](User-Guide-Projects)

---

[← Back to Projects Guide](User-Guide-Projects)

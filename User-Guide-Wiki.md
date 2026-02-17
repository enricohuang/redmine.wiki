# Using the Wiki

The Wiki is your project's documentation hub. It's where you can create guides, document decisions, and share knowledge with your team.

---

## What is the Wiki?

The Wiki is a collection of pages that:
- Anyone with permission can edit
- Track full change history
- Link to each other
- Support formatting and diagrams

**Common uses:**
- Project documentation
- How-to guides
- Meeting notes
- Technical specs
- FAQ pages

---

## Viewing Wiki Pages

### Main Wiki Page

Click **Wiki** in the project menu to see the start page:

![Wiki Page](images/wiki-page.png)

### Wiki Index

View all wiki pages:

![Wiki Index](images/wiki-index.png)

### Navigating Pages

- **Sidebar** - Quick links to important pages
- **Links** - Click wiki links within pages
- **Index** - Shows all pages
- **Search** - Use Redmine search to find wiki content

---

## Creating a Wiki Page

### Method 1: Create Link First

1. Edit an existing page
2. Add a link: `[[New Page Name]]`
3. Save the page
4. Click the red link (page doesn't exist yet)
5. Create the new page

### Method 2: Direct URL

Navigate to: `/projects/your-project/wiki/Page_Name`

If the page doesn't exist, you'll be prompted to create it.

### Page Naming

| Format | Example |
|--------|---------|
| Spaces become underscores | "Getting Started" → `Getting_Started` |
| Case sensitive | "Setup" ≠ "setup" |
| Keep it simple | Avoid special characters |

---

## Editing Wiki Pages

Click **Edit** on any wiki page:

![Wiki Edit](images/wiki-edit.png)

### Edit Form

| Field | Purpose |
|-------|---------|
| **Content** | The page text (uses wiki formatting) |
| **Comment** | Describe your changes |
| **Parent page** | Organize hierarchy |

### After Editing

- Click **Save** to publish changes
- Or **Preview** to check formatting first

---

## Wiki Formatting

### Basic Formatting

| Syntax | Result |
|--------|--------|
| `*bold*` | **bold** |
| `_italic_` | *italic* |
| `+underline+` | underline |
| `-strikethrough-` | ~~strikethrough~~ |
| `@code@` | `code` |

### Headings

```
h1. Heading 1
h2. Heading 2
h3. Heading 3
```

### Lists

**Bullet list:**
```
* Item one
* Item two
  * Nested item
* Item three
```

**Numbered list:**
```
# First
# Second
# Third
```

### Links

| Type | Syntax | Example |
|------|--------|---------|
| Wiki page | `[[Page Name]]` | [[FAQ]] |
| Wiki with text | `[[Page Name|Display Text]]` | [[FAQ|Questions]] |
| Issue | `#123` | Link to issue #123 |
| External | `http://example.com` | Auto-linked |

### Code Blocks

```
<pre>
def hello():
    print("Hello, world!")
</pre>
```

Or with syntax highlighting:

```
<pre><code class="python">
def hello():
    print("Hello, world!")
</code></pre>
```

---

## Mermaid Diagrams

You can create diagrams directly in wiki pages using Mermaid:

### Flowchart

~~~
```mermaid
graph LR
    A[Start] --> B[Process]
    B --> C[End]
```
~~~

### Sequence Diagram

~~~
```mermaid
sequenceDiagram
    User->>Server: Request
    Server->>Database: Query
    Database->>Server: Result
    Server->>User: Response
```
~~~

### Supported Diagram Types

- Flowcharts
- Sequence diagrams
- Class diagrams
- State diagrams
- Gantt charts
- Pie charts
- And more!

---

## Page Hierarchy

### Creating Hierarchy

1. Edit a page
2. Set the **Parent page** field
3. Save

### Example Structure

```
Project Documentation
├── Getting Started
│   ├── Installation
│   └── Configuration
├── User Guide
│   ├── Basic Features
│   └── Advanced Features
└── Developer Guide
    ├── API Reference
    └── Contributing
```

### Child Pages

Wiki child pages appear in the sidebar:

![Wiki Child Page](images/wiki-child-page.png)

### Sidebar Page

Create a page named `Sidebar` for navigation links:

```
h3. Navigation

* [[Home|Wiki Home]]
* [[Getting Started]]
* [[FAQ]]
* [[Contact]]
```

---

## Wiki History

### Viewing History

![Wiki History](images/wiki-history.png)

1. Open a wiki page
2. Click **History** tab
3. See all versions

### What History Shows

- Version number
- Who made changes
- When changes were made
- Change comments

### Comparing Versions

1. Select two versions (checkboxes)
2. Click **View differences**
3. See what changed

### Reverting Changes

If you have permission:
1. View history
2. Click on an older version
3. Click **Rollback to this version**

---

## Wiki Best Practices

### Organization

- Use clear page names
- Create a logical hierarchy
- Maintain an index/home page
- Use the sidebar for navigation

### Writing

- Keep pages focused on one topic
- Use headings for sections
- Include examples
- Update regularly

### Collaboration

- Add comments when editing
- Review recent changes periodically
- Discuss major changes first
- Don't overwrite others' work

---

## Wiki Tips

### For Readers

- Use search to find content
- Check page history if something seems wrong
- Click "Watch" to get notified of changes

### For Writers

- Preview before saving
- Use descriptive edit comments
- Link to related pages
- Include a "Last updated" note for time-sensitive info

### For Teams

- Agree on style conventions
- Assign page "owners" for maintenance
- Regular review of outdated content
- Use templates for consistency

---

## Summary

| Task | How To |
|------|--------|
| View wiki | Project menu → Wiki |
| View all pages | Wiki → Index |
| Create page | Add [[Link]], then click it |
| Edit page | Click "Edit" button |
| View history | Page → History tab |
| Add diagram | Use Mermaid code blocks |
| Set parent | Edit page → Parent page field |

---

## Next Steps

- [Gantt & Calendar](User-Guide-Gantt-Calendar)
- [Back to Projects](User-Guide-Projects)

---

[← Back to User Guide](User-Guide)

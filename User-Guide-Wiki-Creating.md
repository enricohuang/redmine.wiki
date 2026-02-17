# Creating Wiki Pages

Learn how to add new pages to your project's wiki.

---

## Creating a New Page

There are two methods to create a wiki page.

### Method 1: Create Link First (Recommended)

1. Edit an existing page
2. Add a link: `[[New Page Name]]`
3. Save the page
4. Click the red link (page doesn't exist yet)
5. You'll be taken to the create form

This method ensures your new page is linked from somewhere.

### Method 2: Direct URL

Navigate to: `/projects/your-project/wiki/Page_Name`

If the page doesn't exist, you'll see the create form:

![Create New Wiki Page](images/wiki-create-new.png)

---

## The Create Form

![Create New Wiki Page](images/wiki-create-new.png)

| Field | Description |
|-------|-------------|
| **Content** | The page text (uses wiki formatting) |
| **Comment** | Describe what you're creating (optional) |
| **Parent page** | Set hierarchy (optional) |

---

## Page Naming

| Rule | Example |
|------|---------|
| Spaces become underscores | "Getting Started" → `Getting_Started` |
| Case sensitive | "Setup" ≠ "setup" |
| Use letters and numbers | Avoid special characters |
| Keep it descriptive | "Installation Guide" not "page1" |

**Good names:**
- `Getting_Started`
- `API_Reference`
- `Release_Notes_2024`

**Avoid:**
- `doc1`
- `info`
- `new_page`

---

## Setting Up Page Hierarchy

When creating a page, you can set its parent:

1. In the create form, find **Parent page**
2. Select the parent page from the dropdown
3. Save

This creates a tree structure:

```
Documentation
├── Getting Started
│   ├── Installation
│   └── Configuration
├── User Guide
│   └── FAQ
└── Developer Guide
```

---

## Creating a Sidebar

Create a special page named **Sidebar** for navigation:

1. Go to `/projects/your-project/wiki/Sidebar`
2. Add navigation content:

```
h3. Navigation

* [[Wiki|Home]]
* [[Getting_Started|Getting Started]]
* [[FAQ]]
* [[Contact]]
```

The sidebar appears on every wiki page.

---

## After Creating

Once you create a page:
1. Click **Save** to publish
2. The page is immediately visible
3. Other users can view and edit it (if permitted)
4. It appears in the wiki index

---

## Tips for Creating Pages

| Tip | Why |
|-----|-----|
| Plan your structure | Makes navigation easier |
| Use clear names | Helps users find content |
| Set parent pages | Creates logical hierarchy |
| Link from existing pages | Prevents orphan pages |
| Add a description | Helps with search |

---

## Next Steps

- [Editing Wiki Pages](User-Guide-Wiki-Editing)
- [Wiki Formatting](User-Guide-Wiki-Formatting)
- [Back to Wiki Guide](User-Guide-Wiki)

---

[← Back to Wiki Guide](User-Guide-Wiki)

# Advanced Search

Filters and options for precise searching.

---

## Search Scope

### Project Search

When in a project:
- Search defaults to current project
- Include subprojects option available
- Check "All projects" to search everywhere

![Project Search](images/search-project-results.png)

### Global Search

From the Projects page or main menu:
- Searches all accessible projects
- Filter results by project

---

## Filtering Results

After searching, filter by content type:

![Search Filtered](images/search-results-filtered.png)

### Type Filters

Check/uncheck to show:
- Issues
- News
- Documents
- Wiki pages
- Changesets
- Messages

### Other Options

| Option | Effect |
|--------|--------|
| **Titles only** | Only match titles/subjects |
| **All words** | All terms must match |
| **Open issues only** | Exclude closed issues |

---

## Search Flow

```mermaid
graph TD
    A[Search] --> B{Where are you?}
    B -->|In a project| C[Search this project]
    B -->|Global| D[Search all projects]
    C --> E[Option: Include subprojects]
    C --> F[Option: All projects]
```

---

## Getting Better Results

| Tip | Example |
|-----|---------||
| **Be specific** | "API authentication" not just "API" |
| **Use key terms** | Technical terms, error messages |
| **Try variations** | "login" and "authentication" |
| **Use filters** | Narrow by type or project |

### When Results Are Too Many

1. Add more search terms
2. Use AND operator
3. Filter by type
4. Filter by project
5. Check "Titles only"

### When Results Are Too Few

1. Remove some terms
2. Try synonyms
3. Remove type filters
4. Expand to all projects
5. Uncheck "All words"

---

## Finding Wiki Pages

### Page Content

Search finds text within wiki pages:
- Page titles
- Page content
- Both searched by default

### Wiki-Specific Search

In the Wiki section:
- Search is scoped to wiki
- Use wiki index for browsing

---

## Issue-Specific Searches

For detailed issue searching, use filters instead:

| Need | Use |
|------|-----||
| Quick keyword search | Search box |
| Complex criteria | Issue filters |
| Saved searches | Custom queries |

See [Finding Issues with Filters](User-Guide-Issue-Filters) for advanced filtering.

---

## Tips

| Tip | Why |
|-----|-----|
| Start specific | Narrow results first |
| Use quotes | Find exact phrases |
| Try type filters | Focus on one content type |
| Check all projects | Don't miss cross-project content |

---

## Elasticsearch Advanced Search

When Elasticsearch is enabled, a dedicated **Advanced Search** page provides more powerful search options.

### Accessing Advanced Search

Look for the "Advanced Search" link on the standard search page (top-right area):

![Advanced Search Link](images/search-with-advanced-link.png)

### Advanced Search Options

Click "Search Options" to expand all filtering capabilities:

![Advanced Search Options](images/advanced-search-options.png)

| Option | Description |
|--------|-------------|
| **Search in** | All fields, Title only, or Content only |
| **Content types** | Filter by Issues, Wiki pages, News, Messages, Documents, Changesets, Projects |
| **Date range** | Search within a specific date range |
| **Sort by** | Relevance, Date (newest/oldest), or Last updated |
| **Include closed issues** | Include or exclude closed issues |
| **Projects** | Multi-select to search specific projects (hold Ctrl to select multiple) |

### Modern Card-Based Results

Results are displayed as cards with rich metadata:

![Advanced Search Results](images/advanced-search-results.png)

Each card includes:
- **Type badge** - Color-coded (PROJECT, FEATURE, WIKI PAGE, etc.)
- **Status pill** - For issues: New (green), In Progress (blue), Closed (gray)
- **Highlighted title** - Search terms shown in yellow
- **Content snippet** - Preview with highlighted matches
- **Metadata** - Project, author, assignee, relative time
- **Relevance score** - Numeric score showing match quality

### Faceted Sidebar

The sidebar provides powerful filtering:
- **Content types** - Filter by Project, Wiki page, Issue, etc. with counts
- **Projects** - Filter by specific projects with result counts
- **Link to standard search** - Switch back to basic search

Click any facet to filter results to just that type or project.

### When to Use Advanced Search

| Scenario | Recommendation |
|----------|----------------|
| Quick keyword search | Use standard search |
| Need to filter by date | Use Advanced Search |
| Search titles only | Either works, Advanced has radio buttons |
| Sort by date | Use Advanced Search |
| Filter by multiple projects | Use Advanced Search |

---

## Next Steps

- [Back to Search Guide](User-Guide-Search)

---

[← Back to Search Guide](User-Guide-Search)

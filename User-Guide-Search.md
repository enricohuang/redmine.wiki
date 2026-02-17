# Searching in Redmine

Find issues, wiki pages, documents, and more with Redmine's search features.

---

## Quick Search

### Using the Search Box

The search box is in the top-right corner of every page.

1. Type your search term
2. Press Enter
3. View results

### Quick Tips

- Search `#123` to jump directly to issue #123
- Search works across all accessible content
- Results grouped by type

---

## Search Results

View your search results:

![Search Results](images/search-results.png)

### Result Types

Search finds content in:

| Type | What's Searched |
|------|-----------------|
| **Issues** | Subject, description, comments |
| **News** | Title and content |
| **Documents** | Title and content |
| **Wiki** | Page title and content |
| **Changesets** | Commit messages |
| **Messages** | Forum posts |

### Result Display

Each result shows:
- Content type icon
- Title/subject
- Snippet with matched text highlighted
- Project name
- Date

---

## Search Scope

### Project Search

When in a project:
- Search defaults to current project
- Include subprojects option available
- Check "All projects" to search everywhere

### Global Search

From the Projects page or main menu:
- Searches all accessible projects
- Filter results by project

```mermaid
graph TD
    A[Search] --> B{Where are you?}
    B -->|In a project| C[Search this project]
    B -->|Global| D[Search all projects]
    C --> E[Option: Include subprojects]
    C --> F[Option: All projects]
```

---

## Filtering Search Results

Filter by content type:

![Search Results Filtered](images/search-results-filtered.png)

### Type Filters

After searching, filter results:
- Issues
- News
- Documents
- Wiki pages
- Changesets
- Messages

Uncheck types you don't need.

### Other Options

| Option | Effect |
|--------|--------|
| **Titles only** | Only match titles/subjects |
| **All words** | All terms must match |
| **Open issues only** | Exclude closed issues |

---

## Search Syntax

### Basic Search

| Search | Finds |
|--------|-------|
| `login` | Anything with "login" |
| `login bug` | "login" OR "bug" |
| `login AND bug` | Both words required |

### Phrases

Use quotes for exact phrases:
- `"login page"` finds "login page" together
- Without quotes: finds login OR page

### Exclusions

Use minus to exclude:
- `login -password` finds login but not if password appears

---

## Finding Issues

### By Issue Number

The fastest way:
- Type `#123` in search
- Or just `123` works too
- Goes directly to the issue

### By Subject

Search keywords from the subject:
- `login error` finds issues about login errors
- More specific = better results

### By Content

Search also checks:
- Issue description
- Comments and notes
- Custom field values (if searchable)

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

## Search Tips

### Getting Better Results

| Tip | Example |
|-----|---------|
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

## Issue-Specific Searches

For detailed issue searching, use the issue filter instead:

| Need | Use |
|------|-----|
| Quick keyword search | Search box |
| Complex criteria | Issue filters |
| Saved searches | Custom queries |

See [Finding Issues with Filters](User-Guide-Issue-Filters) for advanced filtering.

---

## Summary

| Task | How To |
|------|--------|
| Quick search | Type in search box, press Enter |
| Go to issue | Search `#123` |
| Phrase search | Use quotes: `"exact phrase"` |
| Exclude term | Use minus: `term -exclude` |
| Filter results | Check/uncheck content types |
| Project scope | Select project or "All projects" |

---

## Next Steps

- [Issue Filters](User-Guide-Issue-Filters)
- [Back to User Guide](User-Guide)

---

[← Back to User Guide](User-Guide)

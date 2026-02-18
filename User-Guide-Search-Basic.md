# Basic Search

Quick ways to find what you need.

---

## Using the Search Box

The search box is in the top-right corner:

1. Type your search term
2. Press Enter
3. View results

---

## Quick Tips

### Jump to Issue

Search `#123` to go directly to issue #123.

Or just type `123` - it works too!

### Search Works Across

- Issues (subject, description, comments)
- Wiki pages
- News
- Documents
- Forum messages
- Changesets

---

## Search Syntax

### Basic Search

| Search | Finds |
|--------|-------|
| `login` | Anything with "login" |
| `login bug` | "login" OR "bug" |
| `login AND bug` | Both words required |

### Exact Phrases

Use quotes for exact phrases:

| Search | Finds |
|--------|-------|
| `"login page"` | "login page" together |
| `login page` | login OR page |

### Exclusions

Use minus to exclude:

| Search | Finds |
|--------|-------|
| `login -password` | "login" but not if "password" appears |

---

## Search Results

![Search Results](images/search-with-options.png)

### Result Types

| Type | Badge Color | What's Searched |
|------|-------------|-----------------|
| **Issues** | Blue (Bug: Red, Feature: Green) | Subject, description, comments |
| **News** | Purple | Title and content |
| **Documents** | Teal | Title and content |
| **Wiki** | Orange | Page title and content |
| **Changesets** | Gray | Commit messages |
| **Messages** | Pink | Forum posts |
| **Projects** | Amber | Name and description |

### Result Cards

Each result is displayed as a card showing:
- **Type badge** - Color-coded label identifying the content type
- **Status pill** - For issues: New, In Progress, Closed with color coding
- **Title** - Clickable link with highlighted matches
- **Snippet** - Content preview with search terms highlighted in yellow
- **Metadata footer** - Project link, author, assignee, attachment count, relative time

### Sidebar Filters

Use the sidebar to refine your search:
- **Filter by Type** - Click a type to show only those results
- **Options** - All words, Search titles only, Open issues only
- **Files** - Search attachment content (if enabled)

---

## Finding Issues Quickly

### By Issue Number

The fastest way:
- Type `#123` in search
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

## Next Steps

- [Advanced Search](User-Guide-Search-Advanced)
- [Back to Search Guide](User-Guide-Search)

---

[← Back to Search Guide](User-Guide-Search)

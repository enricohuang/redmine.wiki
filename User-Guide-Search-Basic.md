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

| Type | What's Searched |
|------|-----------------||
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

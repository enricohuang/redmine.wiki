# Searching in Redmine

Find issues, wiki pages, documents, and more.

---

## Quick Search

The search box is in the top-right corner of every page.

1. Type your search term
2. Press Enter
3. View results

---

## Search Results

![Search Results](images/search-with-options.png)

Results show:
- Content type icon
- Title with highlighted matches
- Preview snippet
- Date and project

---

## Guide Contents

- **[Basic Search](User-Guide-Search-Basic)** - Quick searches and syntax
- **[Advanced Search](User-Guide-Search-Advanced)** - Filters and options

---

## Quick Reference

| Task | How To |
|------|--------|
| Quick search | Type in search box, press Enter |
| Go to issue | Search `#123` |
| Phrase search | Use quotes: `"exact phrase"` |
| Exclude term | Use minus: `term -exclude` |
| Filter results | Check/uncheck content types |
| Project scope | Select project or "All projects" |

---

## Elasticsearch (Optional)

This Redmine fork supports Elasticsearch for faster, more powerful search.

### For Users

When Elasticsearch is enabled:
- **Faster results** - Especially on large databases
- **Better relevance** - Results ranked by match quality
- **Highlighted matches** - Search terms highlighted in yellow
- **Advanced Search page** - Dedicated page with more filtering options

### Advanced Search Page

When Elasticsearch is enabled, you'll see an "Advanced Search" link on the standard search page:

![Advanced Search Link](images/search-with-advanced-link.png)

Click it to access the **Advanced Search** page with more powerful options:

![Advanced Search Results](images/advanced-search-results.png)

See **[Advanced Search](User-Guide-Search-Advanced#elasticsearch-advanced-search)** for details on all available options.

### For Administrators

See **[Elasticsearch Search](Elasticsearch-Search)** for setup instructions:

1. **Requirements**: Elasticsearch 8.x server
2. **Configuration**: Edit `config/elasticsearch.yml`
3. **Setup commands**:
   ```bash
   bundle exec rake redmine:elasticsearch:create_index
   bundle exec rake redmine:elasticsearch:reindex_all
   ```

### Permission Note

Search results respect all Redmine permissions:
- You only see content from projects you have access to
- Private issues only visible to authorized users
- Role-based visibility settings are enforced

---

[← Back to User Guide](User-Guide)

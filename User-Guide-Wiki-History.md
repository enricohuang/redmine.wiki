# Wiki History & Versions

Track changes and revert to previous versions of wiki pages.

---

## Viewing History

Every wiki page tracks its complete change history.

### Access History

1. Open a wiki page
2. Click **History** tab

![Wiki History](images/wiki-history.png)

### What History Shows

| Column | Description |
|--------|-------------|
| **Version** | Version number (1, 2, 3...) |
| **Date** | When the change was made |
| **Author** | Who made the change |
| **Comment** | Description of the change |

---

## Understanding Versions

Each save creates a new version:

```
Version 5 - "Added installation steps" - Jane
Version 4 - "Fixed typo" - John
Version 3 - "Updated configuration section" - Jane
Version 2 - "Added troubleshooting" - Admin
Version 1 - "Initial page creation" - Admin
```

**Current version** is always the latest.

---

## Comparing Versions

See what changed between versions:

1. Go to the page History
2. Select two versions (checkboxes)
3. Click **View differences**

The diff shows:
- **Green/Added** - New content
- **Red/Removed** - Deleted content
- **Context** - Unchanged surrounding text

---

## Viewing Old Versions

To see a page as it was at a specific version:

1. Go to History
2. Click on a version number
3. View that version's content

**Note:** You're viewing a historical snapshot, not the current page.

---

## Reverting Changes

If a change needs to be undone:

### Rollback to Previous Version

1. Go to History
2. Click on the version you want to restore
3. Click **Rollback to this version**
4. Confirm the rollback

The old content becomes a new version (history is preserved).

### Example

```
Version 6 - "Rolled back to version 3" - Admin
Version 5 - "Problematic changes" - User
Version 4 - "More changes" - User
Version 3 - "Good content" - Jane  <-- Restored content
Version 2 - ...
Version 1 - ...
```

---

## Annotate (Blame)

See who wrote each line:

1. Go to the page
2. Click **Annotate** (if available)

Shows:
- Version when each line was last changed
- Author of each line
- Helps identify who to ask about specific content

---

## Deleting Pages

If you have permission to delete wiki pages:

1. Go to the page
2. Click **Delete**
3. Confirm deletion

**Warning:** Deletion is permanent. Consider renaming or archiving instead.

---

## Best Practices

### Writing Good Comments

| Good | Bad |
|------|-----|
| "Added Python code examples" | "Updated" |
| "Fixed broken link to API docs" | "Fix" |
| "Reorganized installation section" | "Changes" |

### Before Major Changes

1. Check if others are editing
2. Consider discussing first
3. Make incremental changes
4. Use meaningful comments

### Recovering Content

If content is accidentally deleted:
1. Go to History
2. Find the version before deletion
3. Copy the content or rollback

---

## History Limitations

| What's Tracked | What's Not |
|----------------|------------|
| Content changes | View counts |
| Author | Page reads |
| Timestamps | File downloads |
| Comments | |

---

## Tips

- Use history to understand how a page evolved
- Check recent changes before editing
- Use rollback sparingly - communicate with authors
- Write descriptive comments for future reference

---

## Summary

| Task | How To |
|------|--------|
| View history | Page → History tab |
| Compare versions | Select two versions → View differences |
| View old version | History → Click version number |
| Rollback | View old version → Rollback to this version |

---

## Related

- [Editing Wiki Pages](User-Guide-Wiki-Editing)
- [Back to Wiki Guide](User-Guide-Wiki)

---

[← Back to Wiki Guide](User-Guide-Wiki)

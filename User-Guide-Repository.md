# Repository

The Repository module lets you browse source code and view commit history directly in Redmine.

## What is the Repository?

Redmine can connect to version control systems:
- Git
- Subversion (SVN)
- Mercurial
- Others

This allows you to:
- Browse code without a separate tool
- View commit history
- Link commits to issues

---

## Accessing the Repository

Go to **Project menu → Repository**:

*Note: Not all projects have repositories configured.*

### What You See

- File and folder listing
- Revision/commit history
- Branch selector (Git)

---

## Browsing Code

### Navigate Folders

- Click folders to open them
- Click files to view content
- Breadcrumbs show your location

### View a File

Clicking a file shows:
- File contents
- Syntax highlighting
- Line numbers
- Revision history for that file

### Download

- Download individual files
- Some setups allow folder downloads

---

## Viewing History

### Revision List

See commit history:
- Commit message
- Author
- Date
- Changed files

### Commit Details

Click a revision to see:
- Full commit message
- List of changed files
- Diff view

### Diffs

View what changed:
- Added lines (green)
- Removed lines (red)
- Side-by-side or unified view

---

## Repository and Issues

### Linking Commits to Issues

When committing code, reference issues:

```
git commit -m "Fix login validation bug

refs #123
```

Keywords:
- `refs #123` - References issue
- `fixes #123` - References and may close issue
- `closes #123` - References and closes issue

### Viewing Related Commits

On an issue page:
- Associated revisions shown
- Click to see commit details
- Track code changes per issue

---

## Branch Navigation (Git)

### Switching Branches

- Use branch dropdown
- Select branch to browse
- View branch-specific history

### Common Branches

| Branch | Purpose |
|--------|---------|
| `main` / `master` | Production code |
| `develop` | Development work |
| Feature branches | Specific features |

---

## Repository Tips

### For Code Review

- Browse recent commits
- Check diffs for changes
- Review before merging

### For Investigation

- Find when code changed
- See who made changes
- Understand file history

### For Documentation

- Link wiki to code files
- Reference commits in issues
- Track implementation progress

---

## What You Can't Do

The repository browser is read-only:
- Can't edit files
- Can't commit changes
- Can't manage branches

Use your local development environment for those tasks.

---

## Summary

| Task | How To |
|------|--------|
| Browse code | Repository → navigate folders |
| View file | Click file name |
| See history | Repository → Revisions |
| View diff | Click revision → see changes |
| Link to issues | Use `refs #123` in commits |

---

## Next Steps

- [Back to User Guide](User-Guide)

---

[← Back to User Guide](User-Guide)

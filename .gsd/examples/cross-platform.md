# 💻 macOS Native Terminal Commands Reference

> **Optimized macOS Unix/Bash commands for GSD Creative Writing workflows.**

---

## 📂 Common Manuscript Operations

| Operation | macOS Terminal Command | Description / Details |
| :--- | :--- | :--- |
| **Test if chapter exists** | `test -f "books/book1-title/manuscript.md"` | Returns exit code `0` if the file exists and is a regular file. |
| **Test if worldbuilding folder exists** | `test -d "shared/world-building"` | Checks for the existence of the worldbuilding directory. |
| **Create new book directory** | `mkdir -p "books/new-book-title"` | Safely creates nested directories without throwing errors if they exist. |
| **List manuscript chapters** | `ls books/book1-title/*.md` | Lists all Markdown files within the specific book directory. |
| **Search entire project for keyword** | `grep -r "Aria" shared/ books/` | Searches recursively for occurrences of a character/keyword. |
| **Count draft manuscript words** | `wc -w < books/book1-title/manuscript.md` | Provides a clean word count by feeding the file via stdin. |
| **Append a scene to manuscript** | `cat scene1.md >> books/book1-title/manuscript.md` | Concatenates and appends a scene file to the end of the manuscript. |
| **Wipe a temporary artifact log** | `rm -rf artifacts/temp_log.md` | Force-removes temporary logs/artifacts safely. |

---

## 🔄 Workspace Sync (Git Backups)

Ensure your creative assets, lore files, and drafts are regularly committed and pushed to your remote repository.

```bash
# Stage all changes (new files, edits, deletions)
git add -A

# Commit with a clear, contextual message
git commit -m "Drafting update: Completed Chapter scene"

# Push updates to the remote origin
git push

# Display a clean, concise status of the repository
git status --short
```

> [!TIP]
> Consider setting up a terminal alias in your `~/.zshrc` (e.g., `alias gsd-sync="git add -A && git commit -m 'sync' && git push"`) to bundle the workspace backup sequence into a single quick command!
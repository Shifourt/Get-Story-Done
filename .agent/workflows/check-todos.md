---
description: This reads the task list you're compiling, filtering out what is resolved and showing you open plot holes or editing notes left to fix in the manuscript.
---

```markdown
Scan, consolidate, and list outstanding manuscript tasks, plot holes, and editing notes

Content

# /check-todos Workflow

<objective>
Provide a scannable, comprehensive bird's-eye view of all unresolved editing notes, continuity fixes, and character adjustments across the workspace.

**Reads:**
- Outstanding items across manuscript files and tracking documentation.
</objective>

<process>
## Phase 1: Directory Scan
Locate all active action lists and todo logs across your project book subdirectories.

## Phase 2: Analysis & Consolidation
Scan the `.md` tracker sheets for open checkboxes (`- [ ]`) and group them logically for clean reading (e.g., sorting Character Profile modifications away from general prose touch-ups).

**Bash Execution to Extract Open Items:**
```bash
BOOK_DIR=$(find books -maxdepth 1 -type d -not -name "books" | head -n 1)
if [ -f "$BOOK_DIR/todos.md" ]; then
    echo -e "### Active Manuscript Tasks:\n"
    grep -n "\- \[[[:space:]]\]" "$BOOK_DIR/todos.md" || echo "✨ All clear! No pending tasks found in your manuscript todo file."
else
    echo "No task tracking file found at $BOOK_DIR/todos.md."
fi
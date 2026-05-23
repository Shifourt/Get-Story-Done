---
description: This is your fast-capture tool for tracking inline story fixes, continuity anomalies, character behavior tweaks, or plot holes you notice while writing.
---

```markdown
Log a micro-task, plot hole fix, or continuity action item to the workspace trackers

Content

# /add-todo Workflow

<objective>
Quickly register highly specific writing, worldbuilding, or editing tasks into the project's tracking flow without breaking your creative momentum.

**Modifies/Creates:**
- `.gsd/TODO.md` or a central tracking checklist inside the active book folder.
</objective>

<process>
## Phase 1: Environment Readiness
Verify that a tracking layout exists to capture the creative action item.

**Bash:**
```bash
BOOK_DIR=$(find books -maxdepth 1 -type d -not -name "books" | head -n 1)
mkdir -p "$BOOK_DIR"
if [ ! -f "$BOOK_DIR/todos.md" ]; then
    echo -e "# Manuscript Action Items & Fixes\n\n## Unresolved Items\n" > "$BOOK_DIR/todos.md"
fi
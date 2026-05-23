---
description: This is your **Live Production Dashboard**. It scans your entire project space, calculates exactly how many words are in your manuscripts, monitors what milestones are complete vs. remaining, and prints a gorgeous status tracking layout.
---

```markdown
Scan the workspace files to compile word count analytics, draft progress, and milestone completion metrics

Content

# /progress Workflow

<objective>
Provide a comprehensive, real-time analytics dashboard of your active novel or series. This aggregates your live word count tracking data, chapter completion velocities, outstanding checklist status bars, and overall project health states.

**Reads:**
- `books/` (All active manuscript text files)
- `books/[active-book]/outline.md` (Milestone progress trackers)
- `books/[active-book]/todos.md` (Unresolved action lists)
</objective>

<process>
## Phase 1: Live Manuscript Scans
**MANDATORY FIRST STEP – Execute file system metrics pass:**

1. **Locate Active Manuscripts:** Pinpoint the book sub-folders currently running inside the workspace.
2. **Word Count Extraction:** Run high-speed system text audits to count exact word lengths of the working drafts.

**Bash Script to Calculate Current Word Counts:**
```bash
echo -e "### 📊 PROJECT PRODUCTION ANALYTICS 📊\n"
BOOK_DIR=$(find books -maxdepth 1 -type d -not -name "books" | head -n 1)
if [ -d "$BOOK_DIR" ]; then
    echo "Active Manuscript: $(basename "$BOOK_DIR")"
    echo "--------------------------------------------------"
    # Use standard word count tool across manuscript markdown files
    RAW_WORDS=$(wc -w "$BOOK_DIR"/*.md 2>/dev/null | awk '{print $1}' | tail -n 1)
    echo "Total Manuscript Word Count: $RAW_WORDS words"
else
    echo "No active book manuscript directory detected."
fi
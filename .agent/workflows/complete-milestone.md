---
description: Finalize a manuscript chapter or structural milestone and update the project roadmap
---

Content

# /complete-milestone Workflow

<objective>
Mark a structural chapter or narrative act milestone as officially completed. This updates your book's master outline tracking, updates status indicators, and compiles overall progress metrics.

**Modifies:**
- `books/[active-book]/outline.md`
- Core project roadmap milestones

**After this command:** Run `/progress` to view updated totals, or launch the next chapter via `/new-milestone`.
</objective>

<process>
## Phase 1: Identify Target Milestone
**MANDATORY FIRST STEP – Verify target chapter or act existence:**

1. **Locate Active Manuscript:** Find the active book directory within the `books/` folder.
2. **Scan Milestone Status:** Read the `outline.md` file to verify the current uncompleted milestones.

## Phase 2: Metadata Processing
Prompt the author to verify completion details or auto-extract metrics from the written file:
- **Milestone Target:** Which Chapter or Act is being closed out?
- **Word Count Metric:** Calculate or record the exact final word count for this segment.
- **Narrative Hand-off:** Confirm that any key plot setups, character locations, and emotional cliffhangers planned for this milestone were successfully executed.

## Phase 3: Committing the Milestone
Execute system updates to officially mark the milestone as resolved.

**Bash Script to Check off Milestone:**
```bash
BOOK_DIR=$(find books -maxdepth 1 -type d -not -name "books" | head -n 1)
if [ -f "$BOOK_DIR/outline.md" ]; then
    # Automatically replace the first open milestone matching the target with a completed checkbox
    # Note: Creative writing agents will parse and handle precise target matching during execution.
    sed -i '' 's/- \[ \]\(.*Milestone.*\)/- \[x\]\1/g' "$BOOK_DIR/outline.md" 2>/dev/null || sed -i 's/- \[ \]\(.*Milestone.*\)/- \[x\]\1/g' "$BOOK_DIR/outline.md"
    echo "Updated outline.md milestone status to completed."
else
    echo "Warning: outline.md not found. Progress logged to session states."
fi
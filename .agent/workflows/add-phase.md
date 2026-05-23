---
description: Inject a new major Story Arc or developmental Phase into the project timeline
---

Content

# /add-phase Workflow

<objective>
Dynamically add a new narrative phase or editing pass to the active project tracking files. This ensures your agent orchestrator can track high-level pacing shifts, character subplots, or developmental edit iterations cleanly.

**Modifies:**
- `books/[active-book]/outline.md`
- Core project roadmap milestones

**After this command:** Run `/plan` to realign adjacent chapters, or `/new-milestone` to build individual chapters for this phase.
</objective>

<process>
## Phase 1: Context Verification
**MANDATORY FIRST STEP – Identify the structural point of insertion:**

1. **Check for existing project architecture:**
   **Bash:**
   ```bash
   if [ ! -d "shared/series-bible" ]; then
       echo "Error: Active workspace not found. Run /new-project first." >&2
       exit 1
   fi
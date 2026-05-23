---
description: Architect a comprehensive structural outline and chapter layout for the manuscript
---

# /plan Workflow

<objective>
Translate a high-concept premise or series setup into a concrete structural blueprint (e.g., Three-Act Structure, Save the Cat, Hero's Journey) for a specific book.

This command builds the milestone map, dividing the book into structural acts, sequencing chapters, identifying key character arcs, and tracking critical subplots so the writing agents have a flawless roadmap to execute.

**Modifies/Creates:**
- `books/[book-title]/outline.md` - The structural breakdown, acts, and chapter summaries.
- Updates `.gsd/ROADMAP.md` or internal agent milestone registries to align with chapters/milestones.

**After this command:** Run `/new-milestone` to lock in individual chapters for execution, or `/list-phase-assumptions` to verify narrative logic.
</objective>

<process>
## Phase 1: Environment Validation
**MANDATORY FIRST STEP – Verify workspace integrity:**

1. **Verify project state exists:**
   **Bash:**
   ```bash
   if [ ! -d "shared/series-bible" ]; then
       echo "Error: Workspace not found. Please run /new-project first to initialize the environment." >&2
       exit 1
   fi
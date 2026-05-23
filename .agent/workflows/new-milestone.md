---
description: Initialize a new chapter milestone with detailed scene distributions and narrative goals
---

Content

# /new-milestone Workflow

<objective>
Pre-configure a specific chapter slot from your outline into an actionable drafting instruction set. This maps out individual scenes, selects the point-of-view (POV) character, sets word count boundaries, and assigns active character arcs so your creative writer agent has a pristine roadmap to follow.

**Modifies:**
- `books/[active-book]/outline.md` (Updates chapter tracking state)

**After this command:** Run `/plan-milestone-gaps` to screen for missing plot setups, or invoke your `chapter-writer` skill directly to draft the chapter.
</objective>

<process>
## Phase 1: Target Location & Allocation
**MANDATORY FIRST STEP – Isolate the target slot:**

1. **Check project state:**
   **Bash:**
   ```bash
   if [ ! -d "shared/series-bible" ]; then
       echo "Error: Creative workspace not found. Run /new-project first." >&2
       exit 1
   fi
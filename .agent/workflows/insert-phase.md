---
description: Insert an intermediate story block, chapter slot, or narrative setup between existing milestones
---

Content

# /insert-phase Workflow

<objective>
Inject a brand new structural chapter slot or micro-arc cleanly between two already established milestones. This ensures subsequent chapters automatically shift downstream while preserving the overarching narrative dependencies.

**Modifies:**
- `books/[active-book]/outline.md`

**After this command:** Run `/plan` to review the newly adjusted pacing flow, or `/new-milestone` to flesh out the inserted slot.
</objective>

<process>
## Phase 1: Dependency Mapping
**MANDATORY FIRST STEP – Identify structural boundaries:**

1. **Verify workspace presence:**
   **Bash:**
   ```bash
   if [ ! -d "shared/series-bible" ]; then
       echo "Error: Active workspace not found." >&2
       exit 1
   fi
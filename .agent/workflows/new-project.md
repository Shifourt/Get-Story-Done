---
description: Initialize a new book series workspace with deep creative context gathering
---

# /new-project Workflow

<objective>
Initialize a new novel or multi-book series workspace through a structured flow: Creative Questioning → Lore Discovery → Outline Requirements → Folder Architecture Setup.

This command sets up the entire literary universe, ensuring the agent cluster has access to consistent world rules, character files, and manuscript trackings from day one.

**Creates:**
- `shared/series-bible/` - Timeline, central themes, and meta-narrative constraints
- `shared/world-building/` - Core systems (magic, tech, history, geography)
- `shared/characters/` - Character profiles and relationships ledger
- `books/` - Targeted book manuscript folders with initial plot outlines
- `artifacts/` - Analysis tracking for plot holes, pacing, and revisions
- `.antigravity/workspace-specific-rules` - Tailored instructions for your agents

**After this command:** Run `/plan` to outline Book 1 or `/research-phase` to drill down on deep lore.
</objective>

<process>
## Phase 1: Environment Setup
**MANDATORY FIRST STEP – Execute these checks before ANY user interaction:**

1. **Abort if workspace is already initialized:**
   **Bash:**
   ```bash
   if [ -d "shared/series-bible" ] || [ -f ".antigravity/workspace-specific-rules" ]; then
       echo "Error: Creative workspace already initialized in this directory. Use /progress to view status." >&2
       exit 1
   fi
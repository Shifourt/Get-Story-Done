---
description: Initiate a structured world-building, historical lore, or system constraints research pass
---

Content

# /research-phase Workflow

<objective>
Coordinate deep-dive world-building, rule definition, or lore exploration passes. This workflow directs specialized agents to flesh out specific elements of your universe (magic, political systems, history, geography) and systematically commit them to the shared lore repositories.

**Modifies/Creates files within:**
- `shared/world-building/`
- `shared/series-bible/`

**After this command:** Run `/list-phase-assumptions` to verify how these newly established rules constrain your active chapter outline.
</objective>

<process>
## Phase 1: Topic Target and Scope Insulation
Identify which aspect of the world needs development and verify file path readiness.

**Bash:**
```bash
if [ ! -d "shared/world-building" ]; then
    echo "Error: Core worldbuilding tracking layout missing. Run /new-project first." >&2
    exit 1
fi
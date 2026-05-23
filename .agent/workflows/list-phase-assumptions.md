---
description: In creative writing, this maps to your **Lore Rules and Narrative Constraints**. When writing a specific section of the book, you use this to list the specific facts that *must* be true during this arc (e.g., *"Aria does not have her magic amulet dur
---

```markdown
Scan, verify, and list active world laws, lore rules, and character constraints for the current narrative arc

Content

# /list-phase-assumptions Workflow

<objective>
Consolidate and review all underlying lore constraints, world-building rules, and hidden character agendas that are active during the current drafting phase. This prevents continuity breaks and keeps writing agents perfectly aligned with your universe's rules.

**Reads:**
- `shared/world-building/`
- `shared/characters/character-profiles.md`
- Active milestone constraints
</objective>

<process>
## Phase 1: Active Context Isolation
Identify the specific book chapter or narrative arc currently on the table.

## Phase 2: Compilation of Story Rules
The agent automatically scans your shared lore files and active chapter goals to extract the "True Constraints" governing the scene. It structures them into three pillars for the user:

1. **Environmental & World Rules:** (e.g., *From magic-system.md: Magic is dampened inside the library walls. From geography.md: It is currently a midnight winter blizzard outside.*)
2. **Character & Knowledge States:** (e.g., *From character-profiles.md: Aria believes her mother is dead. Marcus knows she is alive but cannot speak of it yet.*)
3. **Timeline Constraints:** (e.g., *The Royal Guard will arrive in exactly two hours.*)

## Phase 3: Presenting the Constraint Ledger
Render a clean, hyper-focused list of what the writing agents will assume to be absolute truth while drafting this section.

**Bash Script to Verify File Sync:**
```bash
echo "### Active Story Constraints & Lore Parameters:"
echo "--------------------------------------------------"
cat shared/world-building/magic-system.md | grep -i "limit" || echo "Note: No specific magic system limits isolated yet."
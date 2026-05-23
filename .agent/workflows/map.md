---
description: this is your **Timeline and World Narrative Map** tool. It generates or updates a macro-level tracking file that shows exactly where characters are located geographically.
---

```markdown
Generate and update the master macro-timeline and character location matrix

Content

# /map Workflow

<objective>
Generate or update a bird's-eye matrix tracking your story's chronological timeline alongside character geographic locations. This gives you a clear visual anchor of who is where, and when, preventing characters from magically tele-transporting across your world map.

**Modifies/Creates:**
- `shared/series-bible/timeline.md`
- `artifacts/narrative_geography_map.md`
</objective>

<process>
## Phase 1: Environment Alignment
Confirm that your central world-building files exist to map against.

**Bash:**
```bash
if [ ! -d "shared/world-building" ]; then
    echo "Error: Core worldbuilding assets missing. Run /new-project first." >&2
    exit 1
fi
mkdir -p artifacts
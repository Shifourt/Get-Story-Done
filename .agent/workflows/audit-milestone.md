---
description: In a novel writing project, a "Milestone Audit" is essentially a **Developmental or Structural Editing Pass** for a completed chapter or act. This workflow triggers an analysis agent to check a freshly drafted piece of manuscript against your charact
---

```markdown
Analyze a completed chapter or manuscript milestone against world building logic and character arcs

Content

# /audit-milestone Workflow

<objective>
Execute a deep structural, logical, and continuity pass on a completed manuscript milestone (e.g., a freshly written Chapter or Act). This ensures that character voices stay consistent, magic system constraints aren't violated, and narrative stakes land perfectly before moving forward.

**Analyzes:**
- `books/[active-book]/manuscript.md` (Target Chapter text)
- `shared/world-building/` (Lore constraints)
- `shared/characters/` (Emotional tracking states)

**Creates:**
- `artifacts/audit-[chapter-number].md` - Detailed breakdown of plot hole warnings and pacing recommendations.
</objective>

<process>
## Phase 1: Environment & File Target
Locate the specific portion of the manuscript that requires a developmental audit.

**Bash:**
```bash
if [ ! -d "shared/series-bible" ]; then
    echo "Error: Creative context files missing. Cannot complete audit." >&2
    exit 1
fi
mkdir -p artifacts
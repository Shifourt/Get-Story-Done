# 📖 GSD Creative Quick Reference Card

## 🔄 Narrative Drafting Lifecycle

Below is the standard iteration flow for designing, auditing, and executing book chapters.

```mermaid
graph TD
    A["📍 <b>/map</b><br>Spatial & Chronological Timeline Sync"] --> B["📐 <b>/plan</b><br>Define Macro Acts & Milestones"]
    B --> C["📝 <b>/new-milestone</b><br>Stage Chapter Blueprint & Objectives"]
    C --> D["⚡ <b>/plan-milestone-gaps</b><br>Pre-Draft Plot Hole Scan"]
    D -->|Plot Gaps Found| C
    D -->|Clean Pass| E["✍️ <b>Prose Drafting</b><br>Generate Chapter Content"]
    E --> F["🔍 <b>/audit-milestone</b><br>Developmental Edit & Continuity Check"]
    F -->|Anomalies Found| G["⚠️ <b>/add-todo</b><br>Log Inline Fix / Adjust Blueprint"]
    G --> E
    F -->|Clear Audit| H["🏁 <b>Complete Chapter</b><br>Update Series Bible Progress"]
```

---

## 🛠️ All Literary Commands

| Command | Arguments | Purpose / Description |
| :--- | :--- | :--- |
| **`/new-project`** | — | Initialize multi-book series structure and directories. |
| **`/map`** | — | Re-index macro-timelines and geography maps. |
| **`/plan`** | — | Design high-level act boundaries and structural flow. |
| **`/add-phase`** | — | Inject a major story arc or subplot thread into the outline. |
| **`/discuss-phase`** | — | Brainstorm character motives and arc logic with an editor agent. |
| **`/new-milestone`** | — | Stage point-of-view, word targets, and scene structures. |
| **`/plan-milestone-gaps`** | — | Scan upcoming chapter layout for pre-draft plot holes. |
| **`/audit-milestone`** | — | Run deep developmental edits and continuity law reviews. |
| **`/progress`** | — | Aggregate written word counts and draft progress logs. |
| **`/add-todo`** | `[item]` | Rapidly lock in an inline manuscript edit or continuity fix. |
| **`/check-todos`** | — | Scan and list outstanding character or world corrections. |

---

## 📌 Core Tracking Rules

| Rule | Enforcement Details |
| :--- | :--- |
| **🔒 Planning Lock** | No scene drafting can occur until the chapter milestone outline is officially staged. |
| **💾 State Persistence** | Always update active tracking files and geography maps after structural changes. |
| **🧹 Context Hygiene** | Prose target limit is strictly capped at 2,500 words per pass to maintain focus and quality. |
| **✅ Empirical Validation** | Continuity audits are mandatory before milestones are checked off as complete. |

---

## 🗄️ Key Workspace Files

| File Path | Purpose | Updated By |
| :--- | :--- | :--- |
| `books/[book]/outline.md` | Master chapter blueprints and scene trackers | `/plan`, `/new-milestone` |
| `books/[book]/todos.md` | Inline prose adjustments and continuity fixes | `/add-todo` |
| `shared/series-bible/timeline.md` | Core chronological series event history | `/map` |
| `shared/characters/character-profiles.md` | Psychological wounds, arcs, and voice traits | `character-developer` skill |
| `shared/world-building/magic-system.md` | Fixed universal constraints, costs, and limits | `worldbuilder` skill |
| `artifacts/latest_manuscript_audit.md` | Developmental critique logs and logic alarms | `/audit-milestone` |

---

## 🏗️ Chapter Milestone Staging Template

Staged inside the active book's `outline.md` file:

```markdown
# Milestone: Chapter [Number] — [Title]
- **Point of View (POV):** {Character Name}
- **Primary Location:** {Setting from geography.md}
- **Core Structural Goal:** {Target tension shift or plot catalyst}
- **Target Word Count:** {2,500 words max boundary}

### Granular Scene Breakdown
1. **Scene 1:** {Sensory hook, entry stakes, active character rules}
2. **Scene 2:** {Pacing development, dialogue beats, emotional friction}
3. **Scene 3:** {Climax payload, revelation, or chapter cliffhanger}
```

---

## ⚠️ Narrative Severity Indicators

| Discrepancy Level | Icon | Threat Impact |
| :--- | :--- | :--- |
| **Critical Paradox** | 🔴 | Hard break in worldbuilding laws or timeline chronology. Needs immediate revision. |
| **Character Drift** | 🟡 | Out-of-character choice, flat voice, or unearned motive switch. |
| **Prose Touch-Up** | 🟢 | Style adjustments, sensory descriptive gaps, or pacing slumps. |
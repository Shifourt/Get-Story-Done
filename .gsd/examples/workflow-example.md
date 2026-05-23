# 🚀 GSD Creative Workflow Example

> **A complete walkthrough of using the GSD Literary Framework from start to finish.**
> 
> **Scenario:** Drafting *Chapter 5: The Forbidden Library*

---

### 📖 Step 1: Initialize the Universe (First-Time Only)

Before any writing begins, set up the universal boundaries and shared repositories:

```bash
/new-project
```

This sets up your `shared/` rules (magic systems, character profiles, timelines) and places your core constraints into the workspace-specific rules.

---

### 🗺️ Step 2: Map the Narrative Architecture

Execute a spatial and structural scan to locate characters and sync chronological progression:

```bash
/map
```

This command runs a structural and spatial scan, updating your master timeline tracker (`shared/series-bible/timeline.md`) and generating visual narrative geography map artifacts to lock in exactly where every character is located chronologically.

---

### 📐 Step 3: Design the Chapter Milestone Blueprint

When you are ready to tackle a new chapter, stage its tactical constraints and scene sequences:

```bash
/new-milestone
```

This populates the chapter structural metadata slots directly inside your active book's `outline.md` file:

```markdown
# Milestone: Chapter 5 — The Forbidden Library

## 🎯 Strategic Chapter Objectives
- **Point of View (POV) Character:** Aria
- **Primary Setting Location:** The Forbidden Library (Midnight)
- **Core Conflict/Goal:** Infiltrate the archives and recover the Chronicle
- **Target Word Count:** 2,500 words maximum

## 🎬 Granular Scene Distributions

### Scene 1: Infiltration (650 words)
- **Goal:** Aria and Marcus bypass the exterior magical wards. Establishing emotional tension between them.

### Scene 2: The Librarian (750 words)
- **Goal:** Negotiating with the blind, all-seeing Librarian. Lore delivery on historical timeline boundaries.

### Scene 3: The Search & Revelation (1,100 words)
- **Goal:** Evading the Guardian Wraiths, uncovering her mother's journal, and hitting the time-paradox cliffhanger.
```

---

### 🔍 Step 4: Run a Continuity Pre-Flight Check

Before letting an agent write prose, check the upcoming chapter blueprint against your world history and character lore to spot plot holes before they are written:

```bash
/plan-milestone-gaps
```

The system cross-references your planned scenes with your `shared/` files and alerts you to any active logical paradoxes:

> [!WARNING]
> **[CONFINEMENT WARNING]:** Scene 1 plans active magic casting, but according to `shared/world-building/magic-system.md`, the library exterior completely dampens all spell craft.
> 
> **[RESOLUTION]:** Instruct the `chapter-writer` agent to substitute physical lock-picking mechanics for the breach scene to preserve lore integrity.

---

### ✍️ Step 5: Execute and Draft the Prose

With the outline verified, invoke your `chapter-writer` skill layer to draft high-quality prose scene-by-scene, adhering strictly to the 2,500-word ceiling to maintain elite styling rhythms:

> **System Action:** Agent clusters invoke the `chapter-writer` skill to generate text and append it directly to `books/book1-midstory/manuscript.md`.

---

### 🔬 Step 6: Audit the Completed Pass

Once the draft text is committed to the manuscript, run an automated structural edit and pacing review pass:

```bash
/audit-milestone
```

GSD analyzes the raw prose, compiling an analytical critique inside `artifacts/latest_manuscript_audit.md` mapping:
* **Lore Compliance Passes:** Verifies no hidden rules or character knowledge boundaries were breached.
* **Dialogue & Rhythm Profiles:** Evaluates conversational pacing against internal exposition blocks.

---

### 📌 Step 7: Log Tracking Tasks & Fast-Capture Fixes

If the audit highlights a line-editing fix or continuity anomaly that you don't want to stop and fix mid-draft, log it instantly to get it out of your head:

```bash
/add-todo "In Chapter 5, make sure Aria notices the scratch on the Librarian's monocle before she speaks."
```

To view all your open character adjustments, prose touch-ups, and structural edits across the workspace, review them anytime with:

```bash
/check-todos
```

---

## 🛠️ Workspace Quick Commands Reference

| Command | When to Use |
| :--- | :--- |
| **`/new-project`** | Initialize a new multi-book series and build lore directories. |
| **`/map`** | Re-index macro-timelines and character geographic locations. |
| **`/plan`** | Generate high-level narrative architecture and act breakdowns. |
| **`/add-phase`** | Inject a completely new story arc or subplot layer into the outline. |
| **`/discuss-phase`** | Collaborative brainstorming with an agent editor over upcoming arcs. |
| **`/new-milestone`** | Stage scene allocations, POV goals, and setups for an upcoming chapter. |
| **`/plan-milestone-gaps`** | Audit an upcoming chapter layout for plot holes before writing. |
| **`/audit-milestone`** | Perform developmental editing and continuity checks over written text. |
| **`/add-todo`** | Rapidly log an inline manuscript fix, line edit note, or loose thread. |
| **`/check-todos`** | View a clean, unified index of all outstanding writing tasks. |
| **`/progress`** | View your live word counts, draft completion velocities, and metrics. |
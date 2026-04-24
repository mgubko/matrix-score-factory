# User Guide: Matrix Score Factory Interface

## Overview

The Matrix Score Factory UI is organized into a **left sidebar navigation** and a **right work area** with tabbed views. This guide walks you through each section and common workflows.

## Interface Layout

```
┌─────────────────────────────────────────────────────────────────┐
│                                                                 │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │ Left Sidebar                │ Right Work Area            │  │
│  │                             │                            │  │
│  │ • Brand & Title             │ ╔═══════════════════════╗  │  │
│  │ • Navigation Buttons        │ ║ SCALES VIEW           ║  │  │
│  │ • Intro & Help              │ ║ METRICS VIEW (tabs):  ║  │  │
│  │ • Import/Export             │ ║ • Definition          ║  │  │
│  │ • Activity Log              │ ║ • Simulation          ║  │  │
│  │                             │ ║ • Calculation         ║  │  │
│  │                             │ ╚═══════════════════════╝  │  │
│  └──────────────────────────────────────────────────────────┘  │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## Getting Started

### 1. Open the Application

1. Open `matrix-score-factory.html` in a modern web browser (Chrome, Firefox, Safari, Edge)
2. The app loads with a sample configuration (Infrastructure, Data, Expertise readiness model)

### 2. Understand the Navigation

**Left Sidebar Buttons:**
- **Scales** — Define value sets (ordinal classes)
- **Metrics** — Create and compose metrics
- **Help/Info** — Learn about features (future expansion)
- **Import/Export** — Save and load configurations

---

## Section 1: Scales View

### What is a Scale?

A **scale** is a set of ordinal values that define allowed ratings for metrics. Example:

- **Risk Color Scale:** 1-green, 2-yellow, 3-red
- **Readiness Scale:** 1-Low, 2-Medium, 3-High
- **Priority Scale:** 1-Monitor, 2-Plan, 3-Prioritize, 4-Escalate, 5-Critical

### Adding a Scale

1. Click the **Scales** button in the sidebar
2. In the right panel, click **+ Add Scale**
3. Enter a name (e.g., "Risk Level")
4. Enter value labels separated by `|` (e.g., `1-Low | 2-Medium | 3-High`)
5. Click **Save**

**Tip:** Use consistent naming: `N-Label` format (number-hyphen-description) for clarity.

### Viewing Scales

The **Scale Catalog** displays all defined scales with their values as colored chips. Click any scale to edit in the **Scale Manager** panel.

### Editing a Scale

1. Click a scale in the catalog
2. Change its name or values in the **Scale Manager**
3. Add new values by extending the label list
4. Click **Save**

**Warning:** Changing a scale's value count may invalidate matrices. The app warns you if a scale is in use.

### Deleting a Scale

1. Click a scale
2. Click **Delete** (only available if the scale is not used by any metric)

### Quick Facts

Below the Scale Catalog, **Quick Facts** shows:
- Total scales defined
- Scales per value count (how many 1–3 scales, 1–5 scales, etc.)
- Unused scales (good cleanup candidates)

---

## Section 2: Metrics View

The Metrics View has three tabs: **Definition**, **Simulation**, and **Calculation**.

### Tab 2.1: Metrics Definition

This is where you model metric dependencies and composition rules.

#### Metric Catalog

Lists all **primary metrics** (measurement inputs) and **calculated metrics** (compositions).

**Primary Metric** (blue icon)
- Direct input from assessor
- Example: "Infrastructure Readiness"
- No dependencies

**Calculated Metric** (purple icon)
- Composed from two other metrics via a matrix
- Example: "Project Readiness" = Capability × Expertise
- Can have a lock badge indicating it's version-controlled

#### Adding a Primary Metric

1. Click **+ Add Metric** in the toolbar
2. Ensure **Metric Type** is set to "Primary"
3. Enter a name (e.g., "Infrastructure Readiness")
4. Select a scale (e.g., "Readiness 1-3")
5. Click **Save**

The metric appears in the catalog and is immediately available for use in compositions.

#### Adding a Calculated Metric

1. Click **+ Add Metric**
2. Set **Metric Type** to "Calculated"
3. Enter a name (e.g., "Project Readiness")
4. Select output scale (e.g., "Readiness 1-3")
5. Choose **Left Input** metric (e.g., "Capability")
6. Choose **Right Input** metric (e.g., "Expertise")
7. Fill the composition matrix:
   - Rows correspond to left input values
   - Columns correspond to right input values
   - Cell values are output class assignments
8. Optionally **Lock** the metric to prevent accidental edits
9. Click **Save**

#### Matrix Editing

When adding/editing a calculated metric, a matrix table appears:

```
      Right Input (Expertise)
      1      2      3
L 1  [cell] [cell] [cell]
e 2  [cell] [cell] [cell]
f 3  [cell] [cell] [cell]
t
```

Click any cell and select the output value. Colored backgrounds help distinguish value categories.

#### Locking Metrics

**Lock** a calculated metric to prevent accidental changes (useful for validated, production metrics).

- Locked metrics show a **lock badge** in the catalog
- To unlock, click the metric and toggle the lock before editing

#### Viewing Dependencies

The **Calculation Graph** visualizes metric hierarchy:
- Layers show composition depth (Layer 0 = primary, Layer 1 = composed from primary, etc.)
- Click the "Show Graph" toggle to expand/collapse

Example graph:
```
Layer 0 (Primary):
  Infrastructure Readiness
  Data Readiness
  Expertise Readiness

Layer 1 (Composed):
  Capability (Infrastructure × Data)

Layer 2 (Composed):
  Project Readiness (Capability × Expertise)
```

#### Version & Change History

For each calculated metric:
- **Snapshots** list prior matrix versions with timestamps
- **Changes** track what cells were modified and when
- Click **Restore** to revert to a prior snapshot

Example:
```
Snapshot 1: Created initial M1 matrix (2026-04-20 10:30)
Snapshot 2: Adjusted edge cases (2026-04-21 14:15) → current
Change: M1[1,2] changed from 1 to 2 (reason: team feedback)
```

---

### Tab 2.2: Simulation

Validate metric behavior by running exhaustive combinatorial evaluation.

#### Running Simulation

1. Click the **Simulation** tab
2. Click **Run Simulation** button
3. The system evaluates all combinations of primary metric values and displays:

#### Visual Explanation

A **dependency graph** shows how inputs flow through compositions to final outputs. Click any node to highlight its path.

#### Value Frequency Statistics

Shows numeric summaries:
- **Count & Percentage** — How many scenarios produce each output value
- **Mean, Min, Max** — Central tendency and range
- **Entropy** — Distribution spread; high entropy = uniform distribution, low entropy = concentrated

Example output:
```
Final Rank = 1 (Low):     12 scenarios (44%)
Final Rank = 2 (Medium):   9 scenarios (33%)
Final Rank = 3 (High):     6 scenarios (22%)

Mean: 1.78 | Min: 1 | Max: 3 | Entropy: 0.92
```

#### Final Value Distribution

A **histogram** or **frequency chart** visualizing the distribution.

**Policy Check:** Does the distribution match expectations? (E.g., "I expect about half of projects to be not-ready, so seeing 44% at level 1 is good.")

#### Simulation Table

A **row-by-row breakdown** showing:
- All combinations of primary metric values (e.g., Infra=1, Data=2, Expertise=3)
- Intermediate values (e.g., Capability=2)
- Final output (e.g., Project Readiness=2)
- Color-coded for quick scanning

**Export:** Click **Export Simulation to CSV** to save results for external analysis or audit.

---

### Tab 2.3: Calculation

Manual what-if scenarios and row-by-row evaluation.

#### Entering Values Manually

1. Click the **Calculation** tab
2. In the **Calculation Controls** section, enter primary metric values:
   - Infrastructure Readiness: [dropdown or input]
   - Data Readiness: [dropdown or input]
   - Expertise Readiness: [dropdown or input]
3. Click **Calculate** or press Enter
4. The system evaluates intermediate and final values and displays in the table below

#### Calculation Table

Shows a single row with:
- **Input Values** (Infrastructure, Data, Expertise selections)
- **Intermediate Values** (Capability, etc.)
- **Final Output** (Project Readiness)

**Use case:** "What if we have High infrastructure, Medium data, and Low expertise?"

#### Bulk Entry

1. Click **Import Scenarios** to load a CSV file with rows of input combinations
2. Select uploaded file
3. System validates and evaluates all rows
4. Results displayed in table with export option

#### Export Options

- **Export Calculation Table to CSV** — Saves current results for external review
- **Export Config as JSON** — Saves entire system state (scales, metrics, matrices, versioning) for backup or sharing

---

## Section 3: Sidebar Features

### Import/Export

**Export Full Configuration:**
Saves complete system state as JSON:
- All scales and metrics
- All matrix definitions
- Versioning snapshots
- Current simulation state

Use for:
- Backups before major changes
- Sharing configuration with colleagues
- Version control (commit JSON to git)
- Audit trails (compare JSON diffs before/after policy change)

**Import Configuration:**
Loads a previously saved JSON state. Useful for:
- Restoring from backup
- Switching between project configurations
- A/B testing different policies

### Activity Log

Records all user actions:
- Metrics added/edited/deleted
- Matrices changed
- Simulations run
- Imports/exports performed

**Audit Use:** "Who changed the Project Readiness matrix, and when?"

---

## Common Workflows

### Workflow 1: Create a New Scoring Model from Scratch

1. **Define Scales** — Click Scales; add all ordinal scales you need (e.g., Readiness 1–3, Priority 1–5)
2. **Add Primary Metrics** — Click Metrics > Definition; add one metric per input dimension
3. **Create First Composition** — Add a calculated metric combining first two primary metrics
4. **Create Final Output** — Add another calculated metric combining intermediate + third primary metric
5. **Validate** — Switch to Simulation tab; run simulation and review output distribution
6. **Export** — Click Export to save JSON configuration for backup

### Workflow 2: Adapt an Existing Model

1. **Import** — Click Import; load a prior configuration (provided template or from backup)
2. **Review** — Browse Metrics Definition tab to understand current structure
3. **Modify** — Edit matrix cells, add/remove metrics, or adjust scales
4. **Test** — Run Simulation; verify new distribution matches policy intent
5. **Snapshot** — Once validated, save a snapshot before deploying changes
6. **Share** — Export JSON for stakeholder review

### Workflow 3: Investigate an Unexpected Output

1. **Manual Calculation** — Go to Calculation tab; enter the values that produced unexpected result
2. **Trace Path** — See intermediate values step-by-step, identify which matrix caused the surprise
3. **Review Matrix** — Go back to Definition tab; inspect the specific matrix cell
4. **Discuss** — Determine if behavior is correct policy (intended) or a bug (needs matrix fix)
5. **Update** — If needed, edit matrix and re-test

---

## Governance Features

### Metric Locking & Unlock Workflow

**Lock a Metric:**
1. Select metric in Definition tab
2. Check the **Lock** checkbox
3. Save

**Locked metrics cannot be edited.** This prevents accidental changes to production scoring rules.

**Unlock to Edit:**
1. Select locked metric
2. Uncheck the **Lock** checkbox
3. Confirm unlock
4. Edit matrix
5. Re-lock once edits are validated

### Versioning via Snapshots

Each calculated metric maintains a **snapshot history**:

- Initial creation is Snapshot 1
- Each save after editing creates a new snapshot
- Click any snapshot to **Restore** to that state

**Practice:** Before making experimental changes, take a snapshot. If things go wrong, restore quickly.

### Change Tracking

The UI logs which matrix cells were changed and when:
- Snapshot history shows timestamp
- Diff view (if available UI extension) shows before/after matrix

**Audit benefit:** "Can I prove that matrix M2 wasn't changed between 2026-04-15 and 2026-04-20?"

---

## Tips & Best Practices

✅ **Do:**
- Use consistent scale naming (e.g., `1-Low | 2-Medium | 3-High`)
- Test all 3×3×3 scenarios via Simulation before deployment
- Lock production matrices to prevent accidental edits
- Export configuration regularly as backup
- Document policy decisions in matrix comments (future UI enhancement)

❌ **Avoid:**
- Mixing too many scale sizes (stick to 3–5 values per scale)
- Creating overly deep hierarchies (more than 3–4 composition levels gets hard to reason about)
- Modifying a matrix without re-running Simulation
- Deleting metrics without checking if they're used elsewhere (UI warns you)

---

## Troubleshooting

**Q: I can't edit a metric. What's wrong?**  
A: Check if the metric is locked. Locked metrics show a lock badge. Click to unlock first.

**Q: Simulation shows an unexpected output distribution. How do I debug?**  
A: Use the Calculation tab to manually test specific input combinations. Trace through the matrices step-by-step to find the unexpected cell.

**Q: Can I export the matrices as a spreadsheet?**  
A: Export the full configuration as JSON, then manually copy matrix data to Excel, or use a JSON-to-CSV converter.

**Q: What if I delete a metric by accident?**  
A: Use browser back/undo, or restore from the last exported JSON backup.

---

## References

- [THEORY.md](THEORY.md) — Understand the mathematical model
- [SCORING_MODEL.md](SCORING_MODEL.md) — See a worked example
- [GOVERNANCE.md](GOVERNANCE.md) — Learn versioning and audit practices

---

**Version:** 1.0  
**Last Updated:** April 2026

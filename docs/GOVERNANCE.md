# Governance: Versioning, Validation, and Audit

## Overview

This document outlines best practices for governing the Matrix Score Factory in production environments where policy stability and auditability are critical.

---

## Version Control & Snapshots

### What is a Snapshot?

A **snapshot** is a point-in-time record of a calculated metric's matrix definition. Each snapshot includes:
- Complete matrix state (all cells)
- Timestamp of creation
- Optional label (e.g., "v1.0 - Approved by stakeholders")

### Creating Snapshots

**Automatic:** The UI automatically creates a snapshot each time you save a calculated metric after editing.

**Manual:** Before making experimental changes, explicitly create a labeled snapshot:
1. Click the metric in the Definition tab
2. Note the **Snapshot History** section
3. Before editing, click **Save Snapshot** with a label (e.g., "Pre-experiment baseline")

### Why Snapshots Matter

- **Audit Trail** — Prove which matrix was in use at a specific time
- **Rollback** — Quickly revert to a known-good configuration if issues arise
- **Policy Change Tracking** — Document evolution of organizational decisions
- **Compliance** — Demonstrate that policy changes were deliberate and tracked

### Restoring from a Snapshot

1. Select a calculated metric in the Definition tab
2. In the **Snapshot History**, select a prior snapshot
3. Click **Restore**
4. Confirm the restoration (this creates a new current snapshot showing the restore operation)

---

## Change Tracking

### What Gets Tracked?

Every modification to a calculated metric records:
- **Cell Location** (e.g., M1[row 2, col 3])
- **Old Value** (prior output class)
- **New Value** (new output class)
- **Timestamp** (when change occurred)
- **User** (if authentication is implemented; currently uses browser session)

### Viewing Change History

1. Select a calculated metric
2. Expand the **Changes** section in the Definition tab
3. See a chronological log of all edits to that metric

Example:
```
2026-04-21 14:45 | M2[2,1] changed from 1 to 2 | Reason: team feedback—medium capability + low expertise should not be lowest readiness
2026-04-20 10:30 | M2[1,3] changed from 2 to 1 | Reason: policy alignment—low capability can't be salvaged by high expertise alone
```

### Export Change History

Export the change log as JSON or CSV for compliance documentation:
1. Select metric
2. Click **Export Changes** in the Changes section
3. Receive a file with full edit history

---

## Validation

### Dependency Cycle Detection

The system automatically detects and warns about **circular dependencies**:

- If Metric A depends on Metric B, and B depends on A, that's invalid
- The UI prevents saving configurations with cycles
- A warning appears in the Definition tab's validation banner

**Policy Check:** Cyclic metrics indicate design confusion; refactor the hierarchy.

### Scale Mismatch Detection

When creating or editing a calculated metric:
- **Left Input Scale:** Must have N values
- **Right Input Scale:** Must have M values
- **Output Scale:** Size is user-defined
- **Matrix Dimensions:** Rows = N, Columns = M, Cell Values ∈ Output Scale values

If matrix dimensions don't match scale sizes, the UI flags the error and prevents save.

### Unused Metrics

Over time, metrics may become obsolete. The **Metric Catalog** shows:
- **Dependency Count** — How many other metrics depend on this one
- **0 Dependencies** can mean the metric is a final output (good) or unused (cleanup candidate)

Periodic hygiene: Remove explicitly unused metrics to reduce confusion.

### Validation Report

Before deploying a configuration, run a **validation check**:
1. Click **Validate Configuration** in the toolbar
2. Receive a report on:
   - Cycle detection ✓/✗
   - Scale matching ✓/✗
   - Orphaned metrics (used by nothing)
   - Unused scales
   - Coverage (how many output values are actually used in the final metric?)

---

## Audit & Compliance Workflows

### Workflow 1: Policy Change Request

**Scenario:** Policy owner wants to adjust matrix M2 based on team feedback. How do we ensure approval and auditability?

**Steps:**

1. **Baseline Snapshot**
   - Create labeled snapshot: "Pre-change v1.0 — Production Policy"
   - Export as JSON: Save with metadata (date, approver names)

2. **Experimental Change**
   - Edit the matrix in the UI
   - Run Simulation; verify new distribution
   - Document reasoning in a separate document (why each cell changed)

3. **Stakeholder Review**
   - Export the new configuration as JSON
   - Share JSON + simulation results + change document with 3–5 stakeholders
   - Gather approval confirmation

4. **Formal Approval**
   - Once approved, create a new snapshot: "v1.1 — Approved [Date] by [Names]"
   - Update documentation with new policy version

5. **Audit Record**
   - Archive both old and new JSON versions
   - Save approval email/logs
   - Link experimental vs. approved simulations

6. **Rollback Plan**
   - Document that if issues arise, we can restore to v1.0 via snapshot
   - Define rollback criteria (e.g., "if X% of projects score incorrectly")

### Workflow 2: Compliance Verification

**Scenario:** Auditor asks: "Prove no unauthorized changes to the Project Readiness scoring matrix between Jan 1 and Mar 31."

**Evidence Provided:**

1. **Change History Export**
   - From Definition tab, export all changes to the metric
   - Show no changes during the date range (or show specific changes with approvals)

2. **Snapshot Archive**
   - Show snapshots from Jan 1 and Apr 1
   - Demonstrate they are identical (same matrix)

3. **Import/Export Log**
   - From Activity Log, show no unauthorized imports/exports

4. **Approval Record**
   - Provide signed stakeholder approval from last matrix change (prior to Jan 1)

**Result:** Auditor satisfied that matrix was stable during the review period.

### Workflow 3: Policy Evolution Across Teams

**Scenario:** Multiple teams use the same metric but with different policy preferences. How do we manage variants?

**Approach:**

1. **Baseline Shared Model**
   - Create master Readiness configuration
   - Export as "ReadinessFramework-v1.0.json"
   - Share with all teams

2. **Team Customization**
   - Each team imports the baseline
   - Local team adapts matrices per their context
   - Each exports its own version (e.g., "ReadinessFramework-v1.0-TeamA.json")

3. **Change Governance**
   - All teams must file policy change requests with central governance board
   - Board reviews, approves/rejects
   - Approved changes are pushed back to master; all teams updated

4. **Audit Trail**
   - Central JSON repository tracks all versions and team variants
   - Snapshot history shows which team used which version when

---

## Production Checklist

Before deploying a configuration to an operational environment:

- [ ] **Stakeholder Approval** — Policy change approved by at least 3 stakeholders; email or signed document on file
- [ ] **Simulation Validation** — Ran Simulation; output distribution matches policy intent; no unexpected concentrations
- [ ] **Edge Case Review** — Manually tested boundary scenarios (e.g., all 1s, all max values, mixed combinations); behavior acceptable
- [ ] **Dependency Validation** — Configuration passes Validate Configuration check; no cycles, no mismatches
- [ ] **Snapshot Created** — Created and labeled snapshot (e.g., "Production Approved 2026-04-21")
- [ ] **JSON Exported & Archived** — Saved JSON configuration with metadata (version, date, approvers) in central repository
- [ ] **Documentation Updated** — Updated README and SCORING_MODEL docs to reflect new policy
- [ ] **Team Training** — Briefed users on new matrices and their policy intent
- [ ] **Rollback Plan Defined** — Documented procedures and metrics for rolling back if issues arise
- [ ] **Monitor for 1 Week** — Observe real-world use; track if output distributions match predictions

---

## Governance Metrics

Track these metrics over time to identify governance issues:

1. **Change Frequency** — How often are matrices changed? (Steady = healthy; frequent = unstable policy)
2. **Change Size** — How many cells are modified per change? (Small = targeted fixes; large = significant rethinking)
3. **Snapshot Density** — How many snapshots per matrix? (Low = few changes; high = many experiments)
4. **Stakeholder Consensus** — How many approval rounds per change? (One = easy consensus; many = disagreement)
5. **Production Rollbacks** — How often do we revert to prior snapshots? (Zero = good; more than one per year = policy problems)

---

## Best Practices

✅ **Do:**
- Create snapshots before any matrix editing
- Document policy reasoning (why specific cells have specific values)
- Request stakeholder approval for production changes
- Export and archive JSON regularly
- Test all combinations via Simulation before deployment
- Track change history for compliance

❌ **Avoid:**
- Making ad-hoc changes without stakeholder consensus
- Skipping Simulation validation before deployment
- Deleting or overwriting old snapshots (keep full history)
- Changing production metrics without creating a labeled snapshot
- Using the tool without importing from an approved baseline (always know which version is deployed)

---

## Integration with External Systems

### Git/Version Control

Export the JSON configuration and commit to Git:

```bash
git add matrix-config-v1.0.json
git commit -m "Production Policy v1.0 approved 2026-04-21"
git tag v1.0
```

This creates a version-controlled history of policy changes alongside code changes.

### Spreadsheet Audit

Export matrices as JSON, convert to CSV, maintain in shared spreadsheet for stakeholder review:

1. Export JSON → metrics, scales, matrices
2. Transform into spreadsheet format (one tab per matrix)
3. Share read-only view with stakeholders for approval
4. Once approved, import back to production

### Change Notification

On each matrix change, send notification:
```
Policy Change Alert:
- Metric: Project Readiness (M2)
- Cells Changed: 3 (M2[1,3], M2[2,1], M2[3,1])
- Old → New: 2→1, 1→2, 1→2
- Reason: Team feedback on expertise criticality
- Effective: 2026-04-21 14:45 UTC
- Approved By: Alice Smith, Bob Johnson
```

---

## References

- [USER_GUIDE.md](USER_GUIDE.md) — How to create snapshots and export configurations in the UI
- [SCORING_MODEL.md](SCORING_MODEL.md) — Example of governance applied to the sample readiness model
- [REFERENCES.md](REFERENCES.md) — Academic grounding in mechanism design and control theory

---

**Version:** 1.0  
**Last Updated:** April 2026

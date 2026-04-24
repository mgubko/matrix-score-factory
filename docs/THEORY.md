# Theory: Hierarchical Assessment and Pairwise Composition

## Overview

Matrix Score Factory implements a **hierarchical assessment mechanism** where complex multi-dimensional evaluations are constructed from simple pairwise matrix compositions. This document explains the mathematical and conceptual foundations.

## Problem Statement

Organizations often need to assess complex objects using multiple dimensions:
- Project readiness (infrastructure, data, expertise, value, risk)
- Quality criticality (severity, frequency, recovery)
- Vendor qualification (cost, capability, reliability, support)

The challenge: **How do we combine heterogeneous ordinal metrics (classes, categories) with cardinal metrics (numeric scores) into a single, explainable decision?**

Traditional approaches often rely on:
- **Hidden formulas** with buried coefficients (opacity)
- **Ad-hoc weightings** that lack audit trail (inconsistency)
- **Non-monotonic scales** that prevent meaningful aggregation (brittleness)

## Solution: Hierarchical Matrix Convolution

Instead, we use **explicit pairwise composition** — every aggregation is a visible lookup table (matrix) that combines two metrics into one.

### Example: Three-Metric Hierarchy

Suppose we assess a project using three dimensions:
- Dimension A: **Infrastructure Readiness** (1–3 scale)
- Dimension B: **Data Readiness** (1–3 scale)
- Dimension C: **Expertise Readiness** (1–3 scale)

**Step 1:** Compose A × B using Matrix M1, producing intermediate metric **I1** (1–3 scale)

```
      B=1  B=2  B=3
A=1   1    1    2
A=2   1    2    2
A=3   2    2    3
```

**Step 2:** Compose I1 × C using Matrix M2, producing final metric **Combined Readiness** (1–3 scale)

```
        C=1  C=2  C=3
I1=1    1    1    2
I1=2    1    2    3
I1=3    2    3    3
```

**Result:** Every output value (1, 2, or 3) can be traced back to the specific input pair and the matrix cell decision.

## Mathematical Grounding

This approach is inspired by the **Kolmogorov-Arnold Representation Theorem**, which states that multivariate continuous functions can be represented as superpositions (compositions) of continuous univariate functions. In enterprise practice, this principle manifests as:

**Policy-Implementable Representation:** A tree of two-variable lookup matrices is a robust and explainable approximation framework for complex organizational decision logic.

### Core Properties

1. **Compositionality** — Complex metrics are built from simpler metrics; complexity is visible and modular
2. **Transparency** — Each aggregation step is a policy-visible matrix cell, not a hidden formula
3. **Determinism** — Same input always produces same output; no randomness or hidden state
4. **Tractability** — Easy to simulate all combinations; output distributions are auditable
5. **Scalability** — Any number of dimensions can be composed hierarchically; each step remains interpretable

## Scale Transformation Pipeline

### 1. Classification Layer

Raw measurements are converted into **ordinal classes**:

**Example:** Project infrastructure readiness assessment

| Raw Assessment | Class |
|---|---|
| Missing VCS, no CI/CD pipeline, manual deployments | 1 - Low |
| Partial automation, development environment exists | 2 - Medium |
| Full CI/CD, staging and production, monitoring tools | 3 - High |

Classification rules are deterministic and auditable (no black-box ML classifiers).

### 2. Composition Layer

Ordinal classes are composed pairwise into new ordinal classes via matrices:

**Infrastructure × Data Readiness → Combined Readiness**

The matrix captures the organization's policy: "When both dimensions are strong, combined readiness is strong; when either is weak, the combination degrades." This is a **policy artifact**, not a mathematical formula.

### 3. Output Layer

Final metric classes feed into operational triggers:

| Combined Readiness | Action |
|---|---|
| 1 - Low | Monitor & plan: allocate prep budget |
| 2 - Medium | Plan: schedule work in next cycle |
| 3 - High | Prioritize: execute now |

## Ordinal vs. Cardinal Semantics

A critical distinction:

- **Ordinal scales** (categories): 1 < 2 < 3 (ranking, but no meaningful distance)
- **Cardinal scales** (numeric): Distances between values are meaningful

Traditional weighted formulas mix these freely:

$$\text{Score} = 0.4 \times \text{Category} + 0.6 \times \text{Frequency}$$

This implicitly claims "category and frequency can be added together," which is mathematically questionable when one is ordinal and one is cardinal.

**Our approach:** Maps both onto **common ordinal scales first**, then composes ordinally. If cardinal outputs are needed (e.g., 1–100 indices), those are derived *after* compositional aggregation, not before.

## Multi-Metric Outputs

From the same intermediate classes, we can derive **multiple decision metrics in parallel**:

**Example: Quality Assessment**

Input classes: Severity (1–5), Frequency (1–5), Recovery (1–5)

Intermediate: Criticality (via Severity × Frequency)

**Output metrics:**
- **Priority** (Criticality × Recovery) → decision class for immediate action
- **Escalation** (Criticality alone) → threshold for management review
- **SLA** (Severity alone) → service-level commitment class
- **Customer Impact** (Severity + Recovery interaction) → external communication class

Each output is independent, yet all share the same input validation and intermediate calculations. Changes to a single matrix propagate predictably.

## Governance & Auditability

### Versioning

Each calculated metric stores:
- Its dependency graph (left input, right input, parent metric)
- Matrix history (snapshots of policy versions)
- Timestamp of last change
- Audit trail of edits (who changed what, when)

### Validation

The system detects:
- **Cycles** (A depends on B, B depends on A)
- **Orphaned metrics** (no path to output)
- **Unused metrics** (computed but never used)
- **Scale mismatches** (matrix row count ≠ left input scale size)

### Policy Simulation

Before deploying a new matrix version, simulate all combinations to see:
- Distribution of outputs (does new policy concentrate decisions where expected?)
- Sensitivity analysis (which input changes most affect the output?)
- Edge cases (are boundary values handled as policy intends?)

## Connection to Mechanism Design

The framework implements insights from **mechanism design theory** (Burkov, Goubko, et al.):

1. **Principal-Agent Framework**: Policy owner (principal) designs the scoring mechanism; evaluators (agents) supply input class assessments
2. **Incentive Compatibility**: Transparent matrix policies reduce incentive to misreport (vs. opaque formulas where gaming is easier)
3. **Implementability**: Ordinal classes are easier for agents to assign consistently than cardinal scores
4. **Robustness**: Mechanism's output structure is stable across policy tweaks (changes to one matrix don't cascade unpredictably)

## Scale Sizing & Practice

**Optimal scale size:** 3–5 values per dimension

- **Too few (2 values):** Binary choices lack granularity
- **3–4 values:** Goldilocks zone; easy to define, explain, and fill matrices; compatible with Gartner-style quadrants
- **5+ values:** More granular; increases matrix size and fills larger decision space; still manageable
- **10+ values:** Approaches continuous; loses simplicity and auditability benefits

## Examples from Practice

### Project Portfolio Management (3-Dimension)

**Dimensions:** Infrastructure (1–3), Data (1–3), Expertise (1–3)

**Hierarchy:**
- M1: Infrastructure × Data → Capability  
- M2: Capability × Expertise → Project Readiness  
- M3: Project Readiness → Final Rank (1–5 scale)

**Outcome:** Projects ranked for execution order; every decision traceable to specific readiness dimensions.

### Quality Defect Scoring (3-Dimension)

**Dimensions:** Severity (1–5), Frequency (1–5), Recovery (1–5)

**Hierarchy:**
- M1: Severity × Frequency → Occurrence Signal
- M2: Occurrence Signal × Recovery → Criticality Index

**Output:** Maintenance priority; dashboard showing how many defects per criticality class.

### Vendor Evaluation (4-Dimension)

**Dimensions:** Cost (1–3), Capability (1–4), Reliability (1–3), Support (1–3)

**Hierarchy:**
- M1: Cost × Capability → Value
- M2: Reliability × Support → Stability
- M3: Value × Stability → Overall Rank (1–5)

**Output:** Top-3 vendors ranked; trade-off analysis between cost and quality visible.

## Limitations & Trade-Offs

✅ **What This Approach Is Good For**
- Multi-stakeholder decisions requiring transparent logic
- Governance-heavy environments (audit, compliance, policy control)
- Iterative policy tuning (matrix changes are localized and testable)
- Explainability (every decision has a traceable path)

❌ **What This Approach Is Not For**
- Real-time, millisecond-level decisions (not performance-critical for computation, but requires policy maturity)
- Fully unsupervised ML scenarios (requires human policy definition; not data-driven discovery)
- Continuous linear functions (matrices are discrete; discontinuities at category boundaries are expected)

## Further Reading

- See [REFERENCES.md](REFERENCES.md) for academic foundations (Burkov, Goubko, et al.)
- See [SCORING_MODEL.md](SCORING_MODEL.md) for a worked example with sample data
- See [GOVERNANCE.md](GOVERNANCE.md) for version control and policy audit practices

---

**Mathematical Grounding:** Kolmogorov-Arnold Representation Theorem (adapted to discrete ordinal domains)  
**Mechanism Design Foundation:** Burkov et al., *Control Theory in Organizations* and *Mechanism Design & Management*  
**Last Updated:** April 2026

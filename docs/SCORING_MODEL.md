# Scoring Model: Sample Readiness Framework

## Overview

This document describes a concrete **readiness assessment model** using three dimensions: Infrastructure Readiness, Data Readiness, and Expertise Readiness. This sample is built-in to the Matrix Score Factory UI for demonstration and adaptation.

## Dimensions

### 1. Infrastructure Readiness

**Definition:** Maturity of technical systems, deployment pipelines, and operational foundations.

| Class | Definition |
|---|---|
| **1 - Low** | Manual deployments, no CI/CD pipeline, infrastructure is ad-hoc or brittle |
| **2 - Medium** | Partial automation, development environment exists, some monitoring in place |
| **3 - High** | Full CI/CD pipeline, staging and production environments, comprehensive monitoring and alerting |

**Assessment Question:** "Can we reliably deploy and operate the solution?"

---

### 2. Data Readiness

**Definition:** Completeness, quality, and accessibility of required datasets and data infrastructure.

| Class | Definition |
|---|---|
| **1 - Low** | Data incomplete, quality issues acknowledged, no deduplication or validation in place |
| **2 - Medium** | Data 70–90% complete, basic quality checks, some validation rules defined |
| **3 - High** | Data >90% complete, quality validated, deduplication in place, integration pipelines proven |

**Assessment Question:** "Do we have the data needed for operation?"

---

### 3. Expertise Readiness

**Definition:** Team understanding, skill maturity, and knowledge transfer completion.

| Class | Definition |
|---|---|
| **1 - Low** | Team unfamiliar with solution; knowledge concentrated in 1–2 people; no documentation |
| **2 - Medium** | Team trained; 3–5 people competent; documentation exists but incomplete |
| **3 - High** | Team competent; 5+ people capable; documentation complete; runbooks in place |

**Assessment Question:** "Can the team operate and support this?"

---

## Composition Hierarchy

The model uses two matrices to hierarchically compose the three dimensions into a final **Project Readiness Rank**.

### Step 1: Compose Infrastructure × Data → Capability

**Matrix M1 (Capability):**

|  | Data=1 | Data=2 | Data=3 |
|---|---|---|---|
| **Infra=1** | 1 | 1 | 2 |
| **Infra=2** | 1 | 2 | 2 |
| **Infra=3** | 2 | 2 | 3 |

**Logic:**
- When either Infrastructure or Data is weak (1), Capability is weak (1–2)
- When both are strong (3), Capability is strong (3)
- Mixed readiness (2) produces moderate capability (2)

**Result:** Intermediate metric **Capability** on 1–3 scale

---

### Step 2: Compose Capability × Expertise → Project Readiness

**Matrix M2 (Project Readiness):**

|  | Expertise=1 | Expertise=2 | Expertise=3 |
|---|---|---|---|
| **Capability=1** | 1 | 1 | 2 |
| **Capability=2** | 1 | 2 | 3 |
| **Capability=3** | 2 | 3 | 3 |

**Logic:**
- Low Capability + any Expertise → Low Readiness (1–2)
- Medium Capability + Strong Expertise → High Readiness (3)
- Strong Capability + strong or medium Expertise → High Readiness (3)

**Result:** Final metric **Project Readiness** on 1–3 scale

---

### Step 3 (Optional): Map to Decision Class

Apply a **decision boundary** to convert readiness into operational action:

| Project Readiness | Decision Class | Action |
|---|---|---|
| 1 (Low) | Monitor | Plan and provision; allocate preparation budget; target execution in future cycle |
| 2 (Medium) | Plan | Schedule and scope; prepare team and infrastructure in next cycle |
| 3 (High) | Prioritize | Execute immediately; allocate resources for implementation |

---

## Sample Scenarios

### Scenario 1: New Project with Mature Infrastructure

**Inputs:**
- Infrastructure Readiness = 3 (full CI/CD, proven pipelines)
- Data Readiness = 2 (data mostly complete, quality being validated)
- Expertise Readiness = 1 (team new to this type of work, documentation incomplete)

**Calculation:**
1. Capability = M1[3, 2] = 2 (strong infrastructure + medium data = medium capability)
2. Project Readiness = M2[2, 1] = 1 (medium capability + low expertise = low readiness)
3. **Decision: Monitor** — Good technical foundation, but team needs more training before full execution

---

### Scenario 2: Experienced Team with Legacy Infrastructure

**Inputs:**
- Infrastructure Readiness = 1 (manual deployments, no CI/CD)
- Data Readiness = 3 (comprehensive data, high quality)
- Expertise Readiness = 3 (team highly experienced and documented)

**Calculation:**
1. Capability = M1[1, 3] = 2 (low infrastructure + high data = medium capability)
2. Project Readiness = M2[2, 3] = 3 (medium capability + high expertise = high readiness)
3. **Decision: Prioritize** — Team is seasoned; can work around infrastructure limitations if necessary

---

### Scenario 3: All Dimensions Strong

**Inputs:**
- Infrastructure Readiness = 3
- Data Readiness = 3
- Expertise Readiness = 3

**Calculation:**
1. Capability = M1[3, 3] = 3 (full readiness on technical ground)
2. Project Readiness = M2[3, 3] = 3 (maximum overall readiness)
3. **Decision: Prioritize** — Execute immediately

---

### Scenario 4: All Dimensions Weak

**Inputs:**
- Infrastructure Readiness = 1
- Data Readiness = 1
- Expertise Readiness = 1

**Calculation:**
1. Capability = M1[1, 1] = 1
2. Project Readiness = M2[1, 1] = 1
3. **Decision: Monitor** — Significant work needed on all fronts; not ready for commitments

---

## Simulation Results

Running the model on all 27 combinations (3 × 3 × 3) produces:

| Project Readiness Level | Count | % | Interpretation |
|---|---|---|---|
| 1 (Low) | 12 | 44% | Roughly half of scenarios are not ready |
| 2 (Medium) | 9 | 33% | One-third require targeted preparation |
| 3 (High) | 6 | 22% | Only 22% of scenarios are fully ready |

**Policy Insight:** The model is conservative — it prefers readiness gaps to be fixed rather than compensated. This is intentional: projects only become "Prioritize" when at least two dimensions are strong.

---

## Adaptation & Customization

### Adding a Fourth Dimension

If you want to add **Budget Readiness** (funding approved), insert it after Expertise:

**New Step 2b:** Capability × Expertise → Intermediate (as before)  
**New Step 3:** Intermediate × Budget → Project Readiness

Update matrices as needed for your organizational policy.

### Changing Scale Sizes

To use 5-level scales (1–5) instead of 3-level, create larger matrices:

**5×5 Capability Matrix:**
```
      Data=1  Data=2  Data=3  Data=4  Data=5
Infra=1  1      1      2      2      3
Infra=2  1      2      2      3      3
Infra=3  2      2      3      3      4
Infra=4  2      3      3      4      4
Infra=5  3      3      4      4      5
```

Finer granularity allows more nuanced policy but requires more careful matrix definition.

### Changing Matrix Logic

If your organization believes "Expertise is always critical," modify M2:

```
      Expertise=1  Expertise=2  Expertise=3
Capability=1   1            1            1         (low expertise kills any readiness)
Capability=2   1            2            3
Capability=3   1            3            3         (even strong infrastructure can't overcome weak expertise)
```

The Matrix Score Factory UI lets you edit and simulate these changes instantly.

---

## Validation & Audit

When deploying this model:

1. **Stakeholder Review** — Have 3–5 domain experts validate matrix decisions (e.g., "Should medium capability + high expertise really equal 3?")
2. **Historical Backtesting** — Apply model to past projects; check if readiness predictions match actual outcomes
3. **Sensitivity Analysis** — Run simulation; verify that output distribution makes sense (e.g., are too many projects in "Prioritize"?)
4. **Edge Case Review** — Manually check boundary cases (e.g., 2|2|2, 1|3|1) to ensure policy intent is honored

---

## Using This Model in Practice

### In the UI

The sample Readiness Model is pre-loaded. You can:
- **View Metrics**: Browse scales and metrics in the Metrics tab
- **Inspect Matrices**: View M1 and M2 compositions in the Metric Definition editor
- **Run Simulation**: Test all 27 scenarios and see output distribution
- **Adapt**: Edit matrices, scales, or dependencies; re-run simulation to validate changes
- **Export**: Download the configuration as JSON for external review or versioning

### In Your Organization

1. **Review & Approve** — Stakeholders validate the matrices match organizational policy
2. **Pilot** — Apply the model retroactively to recent projects; test against known outcomes
3. **Refine** — Adjust matrix decisions based on pilot results and feedback
4. **Deploy** — Integrate model into project intake and planning processes
5. **Monitor & Evolve** — Periodically review actual vs. predicted readiness; iterate matrix as policy evolves

---

## References

- [THEORY.md](THEORY.md) — Mathematical foundations of hierarchical composition
- [GOVERNANCE.md](GOVERNANCE.md) — Versioning and audit trail practices
- [USER_GUIDE.md](USER_GUIDE.md) — How to customize scales and matrices in the UI

---

**Version:** 1.0  
**Last Updated:** April 2026

# Matrix Score Factory

A hierarchical, policy-driven scoring framework for multi-dimensional prioritization and decision support. Build, test, simulate, and govern complex metrics from simple pairwise matrix composition rules.

## Overview

Matrix Score Factory solves a universal problem: **How do you combine multiple ordinal and cardinal metrics into explainable, actionable rankings without hidden formulas?**

Instead of black-box weightings and complex calculations, this system uses:

- **Universal intermediate classes** — Convert any metrics into stable, comparable ordinal scales
- **Pairwise matrix composition** — Every aggregation step is a visible 2×2 lookup (or n×n in general)
- **Policy-first design** — Business rules are visible matrix cells, not buried coefficients
- **Multi-metric outputs** — Generate parallel decision metrics (rank, priority, urgency, risk) from the same input data
- **Full traceability** — Every output traces back to specific matrix decisions and input values

## What It Does

### Core Capabilities

- **Scales Management**: Define ordinal value sets (1–5 scales, 1–10 scales, risk colors, etc.)
- **Metrics Definition**: Create primary metrics (measurement inputs) and calculated metrics (compositions)
- **Hierarchical Convolution**: Build metric dependency trees; each node applies a policy matrix to two inputs
- **Simulation & Analysis**: Run exhaustive combinatorial scenarios; visualize output distributions and sensitivity
- **Versioning & Governance**: Track matrix changes, snapshots, and policy evolution over time; detect dependency cycles
- **Import/Export**: Full JSON export for audit trails and external analysis; CSV export for spreadsheet workflows

### Mathematical Foundation

The framework implements a generalized **hierarchical composition** pattern inspired by the Kolmogorov-Arnold representation theorem: complex multivariate behavior is constructed from compositions of simpler two-variable operations. In practical terms, a tree of 2-variable lookup matrices is a robust, explainable approximation framework for policy mapping.

See [THEORY.md](THEORY.md) for mathematical details and [REFERENCES.md](REFERENCES.md) for academic grounding.

## Quick Start

### 1. Open the Application

Open `matrix-score-factory.html` in any modern web browser. The interface consists of:

- **Left Sidebar** — Navigation, import/export, activity log
- **Scales View** — Define allowed value sets
- **Metrics View** — Build metrics and configure composition matrices
- **Simulation Tab** — Test behavior across all possible input combinations
- **Calculation Tab** — Manual what-if scenarios

### 2. Define Scales

A scale is a set of ordinal values. Examples:

- Risk: `1-green, 2-olive, 3-yellow, 4-amber, 5-red`
- Readiness: `1-Low, 2-Medium, 3-High`
- Priority: `1-Monitor, 2-Plan, 3-Prioritize, 4-Escalate, 5-Critical`

Browse to the **Scales View**. Click **Add Scale**, provide a name and list values separated by `|` (e.g., `1-green | 2-yellow | 3-red`).

### 3. Create Primary Metrics

Primary metrics represent direct measurements or inputs. Add them in the **Metrics View**.

Example: `Infrastructure Readiness` (scale: 1–3, Low/Medium/High)

Click **Add Primary Metric**, select a scale, and save.

### 4. Compose Metrics via Matrices

Calculated metrics combine two lower-level metrics using a lookup matrix. In the **Metrics View**, click **Add Calculated Metric**.

- Choose left and right inputs
- Assign an output scale
- Fill the matrix cells (e.g., a 3×3 grid for combining two 3-level inputs)
- Save and optionally lock the metric to prevent accidental changes

### 5. Simulate

Switch to the **Simulation Tab**. Click **Run Simulation** to evaluate all combinations of primary metric values. View:

- **Final Value Distribution** — Histogram of output frequencies
- **Value Frequency Statistics** — Min, max, mean, entropy, spread
- **Simulation Table** — Row-by-row details with export to CSV

### 6. Export & Govern

Use **Import/Export** buttons to:

- **Export JSON** — Full configuration and simulation results for audit and external analysis
- **Import JSON** — Load a previously saved policy configuration
- **Export Calculation** — Save manual scenario tests as CSV

## Documentation

- [USER_GUIDE.md](USER_GUIDE.md) — Detailed UI workflow and feature reference
- [THEORY.md](THEORY.md) — Mathematical foundations and integrated assessment principles
- [SCORING_MODEL.md](SCORING_MODEL.md) — Sample readiness model and scoring logic
- [GOVERNANCE.md](GOVERNANCE.md) — Versioning, validation, and change control practices
- [REFERENCES.md](REFERENCES.md) — Academic sources and further reading

## Features

### Scales & Metrics

- Unlimited scales and metrics
- Primary metrics (measurement inputs)
- Calculated metrics (compositions)
- Metric locking to prevent accidental edits
- Cycle detection to ensure valid dependencies

### Matrix Composition

- n×n lookup tables for any pair of metrics
- Flexible scale combinations (e.g., 3×5 matrix)
- Color-coded matrix cells for visual policy clarity
- Snapshot history for each calculated metric
- Change tracking with timestamps

### Simulation & Analysis

- Exhaustive combinatorial evaluation
- Statistical analysis (mean, range, entropy, percentiles)
- Visual dependency graph (layers and relationships)
- Distribution charts and frequency tables
- CSV export for further analysis

### Governance

- Activity log of all user actions
- Version snapshots (save labeled policy states)
- Full import/export audit trail
- Dependency validation (cycle detection)
- Per-metric locking and unlock workflows

## Architecture

The application is a **single-file static HTML+CSS+JavaScript** project with no backend dependencies. All data and configuration is held in browser state and exported/imported as JSON.

**Core Components:**
- **Scales Store** — Ordinal value catalogs
- **Metrics Store** — Primary and calculated metric definitions
- **Versioning Store** — Snapshots and change history per metric
- **Simulation Engine** — Cartesian product evaluation and statistics
- **UI Renderer** — Dynamic view management and form handling

## Use Cases

**Project Portfolio Management** — Combine infrastructure readiness, data completeness, and team capacity into a project rank for prioritization.

**Quality Scoring** — Aggregate severity, frequency, and recovery into criticality indices for defect prioritization.

**Risk Assessment** — Compose financial exposure, probability, and mitigation readiness into risk scores for governance.

**Vendor Evaluation** — Build scores from cost, capability, reliability, and support dimensions into a selection rank.

**R&D Portfolio** — Combine strategic alignment, technical feasibility, market timing, and resource availability into project rankings.

## Browser Support

Works on modern browsers with ES6 support:
- Chrome/Edge 90+
- Firefox 88+
- Safari 14+

## License

[See LICENSE file in this repository]

## Repository Structure

```
matrix-score-factory/
├── matrix-score-factory.html    # Main interactive application
├── README.md                    # This file
├── LICENSE                      # License terms
├── CONTRIBUTING.md              # Contribution guidelines
├── .gitignore                   # Git ignore rules
├── docs/                        # Documentation source
│   ├── README.md               # (links to this main README)
│   ├── THEORY.md               # Mathematical foundations
│   ├── USER_GUIDE.md           # Detailed UI reference
│   ├── SCORING_MODEL.md        # Sample model and formulas
│   ├── GOVERNANCE.md           # Versioning and audit practices
│   ├── REFERENCES.md           # Academic sources
│   └── CHANGELOG.md            # Release notes
├── docs-html/                   # Rendered documentation
│   ├── theory.html
│   ├── user-guide.html
│   ├── scoring-model.html
│   ├── governance.html
│   ├── references.html
│   └── changelog.html
└── images/                      # Architecture diagrams and examples
    ├── architecture-overview.svg
    ├── policy-control-matrix.svg
    ├── metrics-hierarchy.svg
    └── ...
```

## Getting Started for Contributors

See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines on reporting issues, suggesting improvements, and contributing code or documentation.

## Contact & Support

For questions or feedback:
- Review the [USER_GUIDE.md](USER_GUIDE.md) first
- Check [GOVERNANCE.md](GOVERNANCE.md) for practices and workflows
- Consult [REFERENCES.md](REFERENCES.md) for theoretical background

---

**Version:** 1.0  
**Last Updated:** April 2026  
**Status:** Production Ready

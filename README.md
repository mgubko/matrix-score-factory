# Matrix Score Factory

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
![Status: Production Ready](https://img.shields.io/badge/Status-Production%20Ready-brightgreen)
![Version: 1.0](https://img.shields.io/badge/Version-1.0-blue)

A policy-driven hierarchical scoring system for transparent decision-making. Define scoring policies as explicit lookup matrices, compose them hierarchically, and maintain complete audit trails.

## 🎯 Features

- **Hierarchical Policy Composition** — Build complex scores from simple pairwise matrices
- **Complete Transparency** — Every decision traces back to source inputs and explicit policy cells
- **Full Versioning** — Snapshots, change tracking, and complete audit trails
- **Bulk Evaluation** — Score hundreds of scenarios in seconds
- **Interactive Simulation** — Understand output distributions and policy impact
- **Zero-Backend** — Runs entirely in the browser; no backend infrastructure required

## 🚀 Quick Start

1. **Open the application:**
   ```
   open matrix-score-factory.html
   ```
   (Or drag-and-drop into any modern browser)

2. **Create scales** — Define ordinal value sets (e.g., Low, Medium, High)

3. **Define metrics** — Create primary inputs bound to scales

4. **Compose hierarchically** — Define calculated metrics using pairwise lookup matrices

5. **Simulate** — Run exhaustive evaluation across all combinations

6. **Export** — Save configuration as .json for version control and audit

## 📚 Documentation

| Document | Purpose | Audience |
|----------|---------|----------|
| [README (HTML)](docs-html/readme.html) | Quick start and features | Everyone |
| [THEORY](docs/THEORY.md) | Mathematical foundations | Architects |
| [USER GUIDE](docs/USER_GUIDE.md) | Complete UI reference | End Users |
| [SCORING MODEL](docs/SCORING_MODEL.md) | Worked examples (3-dimension project readiness assessment) | Business Users |
| [GOVERNANCE](docs/GOVERNANCE.md) | Versioning, audit, compliance | Administrators |
| [REFERENCES](docs/REFERENCES.md) | Academic citations (Burkov et al.) | Researchers |
| [CHANGELOG](docs/CHANGELOG.md) | Release notes and roadmap | Everyone |

**Start here:** [Read the full documentation](docs-html/index.html)

## 🏗️ Repository Structure

```
matrix-score-factory/
├── matrix-score-factory.html           # Main application (single-file)
├── matrix-score-factory.json           # Sample configuration
├── docs/                               # Markdown documentation
│   ├── README.md
│   ├── THEORY.md
│   ├── USER_GUIDE.md
│   ├── SCORING_MODEL.md
│   ├── GOVERNANCE.md
│   ├── REFERENCES.md
│   └── CHANGELOG.md
├── docs-html/                          # HTML documentation
│   ├── index.html                      # Navigation hub
│   ├── readme.html
│   ├── theory.html
│   ├── etc.
├── LICENSE                             # MIT License
├── CONTRIBUTING.md                     # Contribution guidelines
├── .gitignore                          # Git ignore patterns
└── README.md                           # This file
```

## 🌐 Browser Support

| Browser | Version | Support |
|---------|---------|---------|
| Chrome / Chromium | 90+ | ✅ Full |
| Firefox | 88+ | ✅ Full |
| Safari | 14+ | ✅ Full |
| Edge | 90+ | ✅ Full |
| Internet Explorer | Any | ❌ Not supported |

## 📋 Use Cases

- **Project Management** — Assess project readiness (infrastructure, data, expertise)
- **Quality Management** — Score defect criticality (severity, frequency, recovery impact)
- **Vendor Evaluation** — Qualify vendors (cost, capability, support, reliability)
- **Risk Assessment** — Multi-dimensional risk scoring with hierarchical aggregation
- **Portfolio Prioritization** — Rank opportunities based on strategic and financial factors

## 🔬 Academic Foundation

This project is grounded in mechanism design theory and organizational control methodology:

- **Burkov, V.N., et al.** *Introduction to Theory of Control in Organizations.* Taylor & Francis, 2013. DOI: 10.1201/b18152
- **Burkov, V., et al.** *Mechanism Design & Management: Mathematical Methods for Smart Organizations.* Nova Science, 2013. ISBN: 978-1-62618-609-5

See [REFERENCES.md](docs/REFERENCES.md) for detailed citations and relevance annotations.

## 💾 Getting Started

### No Installation Required
Matrix Score Factory runs entirely in your browser. Just open `matrix-score-factory.html` and start creating scales and metrics.

### Data Persistence
- **Browser LocalStorage** — Current configuration auto-saved
- **Export/Import** — Save configurations as .json for backup and version control
- **Version Control** — Store .json snapshots in git for policy evolution tracking

### Example Workflow

1. Open `matrix-score-factory.html` in your browser
2. Go to Scales → add infrastructure3, data3, expertise3 scales
3. Go to Metrics → create Infrastructure Readiness, Data Readiness, Expertise Readiness primary metrics
4. Create calculated metrics by composing via matrices
5. Run simulation to analyze output distribution
6. Export configuration as JSON
7. Commit to git: `git add config-v1.0.json && git commit -m "v1.0 project readiness model"`

## 🛠️ Development

### Making Changes
1. Edit matrix logic directly in the UI
2. Test with simulation tab (see distribution impact)
3. Create snapshot to capture policy version
4. Export configuration and commit to version control

### Governance Best Practices
- Create snapshots before major policy changes
- Use semantic versioning (v1.0, v1.1, v2.0)
- Maintain change history in version control
- Run stakeholder approval before deployment to production
- See [GOVERNANCE.md](docs/GOVERNANCE.md) for detailed practices

## 📝 Contributing

Contributions are welcome! Please see [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines on:
- Reporting issues
- Submitting changes
- PR process
- Code standards
- Testing requirements

## 📄 License

Matrix Score Factory is released under the **MIT License**. See [LICENSE](LICENSE) file for full text.

## 🤝 Support

- **Documentation** — Start with [User Guide](docs/USER_GUIDE.md)
- **Examples** — See [Scoring Model](docs/SCORING_MODEL.md) for worked examples
- **Theory** — Read [THEORY.md](docs/THEORY.md) for mathematical foundations
- **Issues** — Report bugs via GitHub Issues
- **Discussions** — Community Q&A (if available)

## 🗺️ Roadmap

**Planned for v1.1–v2.0:**
- Backend API for multi-device sync
- Authentication and role-based access
- Real-time collaboration features
- Advanced visualization (dependency graphs, heatmaps)
- Data integration (Salesforce, Jira, databases)
- Formula support in calculated metrics
- Pre-built policy templates

See [CHANGELOG.md](docs/CHANGELOG.md) for complete roadmap.

---

**Matrix Score Factory** — Transparent Decision Logic Through Clear Composition

*Built with mechanism design theory and organizational control methodology.*

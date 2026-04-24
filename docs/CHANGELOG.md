# Changelog

All notable changes to Matrix Score Factory are documented here.

## [1.0] - 2026-04-24

### Initial Release

#### Features
- **Scales Management**: Create and manage ordinal value sets (1–N scales)
- **Metrics Definition**: Define primary metrics (inputs) and calculated metrics (compositions)
- **Hierarchical Composition**: Build metric dependency trees using pairwise matrix lookups
- **Simulation Engine**: Exhaustive evaluation of all input combinations with statistical analysis
- **Versioning**: Snapshot-based version control for each calculated metric with change tracking
- **Import/Export**: Full configuration export as JSON for audit trails and backups; CSV export for analysis
- **Dependency Validation**: Cycle detection and scale mismatch warnings
- **Activity Log**: Comprehensive audit trail of all user actions

#### UI Components
- **Sidebar Navigation**: Brand, menu buttons, help section, import/export controls, activity log
- **Scales View**: Scale catalog with quick facts; scale manager for CRUD operations
- **Metrics Definition Tab**: Metric catalog, editor, calculation graph, matrix composer, versioning panel
- **Metrics Simulation Tab**: Statistical analysis, distribution visualization, dependency tracing, simulation table with export
- **Metrics Calculation Tab**: Manual what-if scenarios, bulk CSV import/evaluation, row-level export

#### Sample Configuration
- Pre-loaded **Readiness Assessment Model** with 3 dimensions (Infrastructure, Data, Expertise)
- Hierarchical composition: Capability (Infra × Data) → Project Readiness (Capability × Expertise)
- 27 possible scenarios; demonstrates theory-to-practice application

#### Documentation
- **README.md**: Quick-start guide and feature overview
- **THEORY.md**: Mathematical foundations (Kolmogorov-Arnold, hierarchical composition, ordinal semantics)
- **USER_GUIDE.md**: Detailed UI walkthrough and common workflows
- **SCORING_MODEL.md**: Worked example of readiness model with sample scenarios
- **GOVERNANCE.md**: Versioning, audit, and compliance practices
- **REFERENCES.md**: Academic sources (Burkov et al., control theory, mechanism design)
- **CHANGELOG.md**: This file

#### Known Limitations
- Single-file static application; no backend persistence (data stored in browser, must export for persistence)
- No user authentication (activity log uses browser session only)
- No matrix cell annotations/comments (planned future enhancement)
- Limited to browser performance for very large scale sizes (tested up to 1–100 scales)
- No direct git integration (manual JSON export/commit workflow recommended)

#### Browser Support
- Chrome/Edge 90+
- Firefox 88+
- Safari 14+

### Next Steps

Future versions may include:
- Backend persistence (save configurations to cloud/database)
- User authentication and role-based access control
- Collaborative editing with live change notifications
- Matrix cell commenting and policy documentation
- Advanced visualizations (heatmaps, sensitivity analysis plots)
- Integration with external data sources for automated metric input
- Custom formula support for non-matrix compositions (optional advanced mode)
- API for programmatic configuration and evaluation

---

## [0.9] - 2026-04-20 (Pre-Release / Internal)

### Beta Testing Phase
- UI mockup released for internal stakeholder review
- Sample readiness model tested against historical project data
- Simulation and statistics validated against manual calculations
- Template configurations prepared for organizational rollout

---

**Last Updated:** April 24, 2026

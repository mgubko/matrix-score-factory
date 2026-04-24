# Contributing to Matrix Score Factory

Thank you for your interest in contributing to Matrix Score Factory!

## How to Contribute

### Reporting Issues
- **Bug reports:** Please include steps to reproduce, expected behavior, and actual behavior
- **Feature requests:** Describe use case and how it would benefit users
- **Questions:** Check existing documentation first; then open a discussion

### Submitting Changes

1. **Fork** the repository
2. **Create a feature branch:** `git checkout -b feature/your-feature-name`
3. **Make changes** to your local copy
4. **Test thoroughly:**
   - Verify matrix calculations with known scenarios
   - Check import/export .json files
   - Test across browsers (Chrome, Firefox, Safari)
   - Validate that scales/metrics round-trip correctly
5. **Commit with clear messages:**
   ```
   git commit -m "Brief description of change"
   ```
6. **Push to your fork** and **create a Pull Request**

### Pull Request Guidelines

- **Title:** Clear, concise description of changes
- **Description:** Explain what changed and why
- **Testing:** Document manual testing steps if applicable
- **Screenshots:** Include before/after for UI changes
- **License:** Confirm you accept MIT License for your contributions

## Code Standards

### JavaScript
- Use ES2015+ syntax
- No external dependencies (keep single-file architecture)
- Clear variable and function names
- Comments for complex logic

### Documentation
- Update docs/ markdown files if you modify functionality
- Keep CHANGELOG.md current with version changes
- Link between related documentation pages

### Matrix Logic
- Matrix changes should be accompanied by impact analysis (simulation results)
- All matrix values must be valid scale IDs
- No circular metric dependencies

## Development Workflow

### Making Changes to Matrices
1. Create snapshot of current state
2. Edit matrix
3. Run simulation to verify impact
4. Document expected vs. actual behavior changes
5. Create PR with before/after matrices

### Adding New Scales/Metrics
- Follow existing naming conventions
- Ensure scale IDs are URL-safe (lowercase, hyphens only)
- Update docs/THEORY.md if introducing new patterns
- Provide example usage

### Updating Documentation
- Build on existing examples from docs/
- Cross-link between related sections
- Include both markdown (.md) and HTML (.html) versions
- Test all links work

## Release Process

1. **Version update:** Update CHANGELOG.md with new features/fixes
2. **Testing:** Full cross-browser compatibility check
3. **Snapshot:** Create snapshot tagged with version (v1.0, v1.1, etc.)
4. **Git tag:** `git tag v1.0 -m "Release notes here"`
5. **Archive:** Store snapshot .json in version control

## License

By contributing, you agree that your contributions are licensed under the MIT License.

## Questions?

- Check the [docs/](docs/) directory for comprehensive documentation
- Review existing [GitHub Issues](../../issues) for similar discussions
- Refer to [docs/GOVERNANCE.md](docs/GOVERNANCE.md) for policy management practices

Thank you for helping improve Matrix Score Factory!

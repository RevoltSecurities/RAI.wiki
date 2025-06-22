# Contributing to RAI

Thank you for your interest in contributing to RAI! This document provides guidelines and information for contributors.

## Getting Started

### Prerequisites
- Python 3.12 or newer
- Git
- uv package manager
- Basic understanding of Python, YAML, and cybersecurity concepts

### Setting Up Development Environment

1. **Fork the Repository**
   ```bash
   git clone https://github.com/your-username/RAI.git
   cd RAI
   ```

2. **Install Dependencies**
   ```bash
   uv sync
   ```

3. **Install in Development Mode**
   ```bash
   uv pip install -e .
   ```

4. **Verify Installation**
   ```bash
   rai --version
   ```

## Project Structure

```
RAI/
├── rai/                    # Main package
│   ├── modules/           # Modular components
│   │   ├── agentbuilder/  # Agent building logic
│   │   ├── agentcli/      # CLI interface
│   │   ├── cli/           # Command-line parsing
│   │   ├── config/        # Configuration management
│   │   ├── gui/           # GUI components
│   │   ├── help/          # Help documentation
│   │   ├── logger/        # Logging utilities
│   │   ├── modelconfig/   # Model configuration
│   │   ├── teamconfig/    # Team configuration
│   │   ├── toolconfig/    # Tool configuration
│   │   ├── version/       # Version management
│   │   ├── banner/        # Banner display
│   │   └── gitutils/      # Git utilities
│   ├── rai.py             # Main entry point
│   └── __init__.py
├── static/                # Static assets
├── tests/                 # Test files
├── pyproject.toml         # Project configuration
├── requirements.txt       # Dependencies
├── agents.yaml           # Sample configuration
└── README.md             # Project documentation
```

## Development Guidelines

### Code Style
- Follow PEP 8 style guidelines
- Use type hints where appropriate
- Write docstrings for all functions and classes
- Keep functions small and focused
- Use meaningful variable and function names

### Testing
- Write tests for new features
- Ensure all tests pass before submitting
- Use pytest for testing
- Aim for good test coverage

### Documentation
- Update documentation for new features
- Add examples where appropriate
- Keep README and wiki pages current
- Document any breaking changes

## Areas for Contribution

### High Priority
- **Bug Fixes:** Fix reported issues and bugs
- **Documentation:** Improve existing documentation
- **Testing:** Add more comprehensive tests
- **Performance:** Optimize existing code

### Medium Priority
- **New Features:** Add new capabilities
- **Tool Integration:** Add support for new tools
- **UI/UX Improvements:** Enhance GUI and CLI
- **Error Handling:** Improve error messages and handling

### Low Priority
- **Code Refactoring:** Improve code structure
- **Optimization:** Performance improvements
- **Examples:** Add more usage examples
- **Translations:** Add support for other languages

## Contributing Process

### 1. Create an Issue
Before making changes, create an issue to discuss:
- What you want to contribute
- How it fits into the project
- Any questions or concerns

### 2. Fork and Clone
```bash
git clone https://github.com/your-username/RAI.git
cd RAI
```

### 3. Create a Branch
```bash
git checkout -b feature/your-feature-name
```

### 4. Make Changes
- Write your code following the guidelines
- Add tests for new functionality
- Update documentation as needed

### 5. Test Your Changes
```bash
# Run tests
pytest

# Test the CLI
rai --help

# Test with sample configuration
rai -cp agents.yaml
```

### 6. Commit Your Changes
```bash
git add .
git commit -m "feat: add new feature description"
```

Use conventional commit messages:
- `feat:` for new features
- `fix:` for bug fixes
- `docs:` for documentation changes
- `test:` for test additions
- `refactor:` for code refactoring

### 7. Push and Create Pull Request
```bash
git push origin feature/your-feature-name
```

Then create a pull request on GitHub with:
- Clear description of changes
- Reference to related issues
- Screenshots for UI changes
- Test results

## Specific Contribution Areas

### Adding New LLM Providers
1. Research the provider's API
2. Add provider support in the appropriate module
3. Update the supported providers list
4. Add tests for the new provider
5. Update documentation

### Enhancing GUI
1. Familiarize yourself with CustomTkinter
2. Follow existing GUI patterns
3. Ensure cross-platform compatibility
4. Add appropriate error handling
5. Test on different platforms

### Improving CLI
1. Follow existing CLI patterns
2. Add appropriate help text
3. Ensure backward compatibility
4. Add command validation
5. Test with different configurations

### Adding New Tools
1. Understand the tool's interface
2. Implement SSE or stdio integration
3. Add proper error handling
4. Document the tool integration
5. Add examples and tests

## Code Review Process

1. **Automated Checks:** Ensure CI/CD passes
2. **Code Review:** At least one maintainer must approve
3. **Testing:** Verify functionality works as expected
4. **Documentation:** Ensure documentation is updated
5. **Merge:** Changes are merged into main branch

## Getting Help

### Questions and Discussions
- Use GitHub Discussions for questions
- Join the community chat (if available)
- Check existing issues and pull requests

### Reporting Bugs
When reporting bugs, include:
- RAI version (`rai --version`)
- Operating system and Python version
- Steps to reproduce
- Expected vs actual behavior
- Error messages and logs
- Configuration file (with sensitive data removed)

### Feature Requests
When requesting features, include:
- Clear description of the feature
- Use case and benefits
- Implementation suggestions (if any)
- Priority level

## Release Process

### Versioning
RAI follows semantic versioning (SemVer):
- **Major:** Breaking changes
- **Minor:** New features (backward compatible)
- **Patch:** Bug fixes (backward compatible)

### Release Checklist
- [ ] All tests pass
- [ ] Documentation is updated
- [ ] Version is updated in `pyproject.toml`
- [ ] Changelog is updated
- [ ] Release notes are prepared
- [ ] Tag is created and pushed

## Recognition

Contributors will be recognized in:
- GitHub contributors list
- Release notes
- Project documentation
- Community acknowledgments

## Code of Conduct

Please read and follow our [Code of Conduct](CODE_OF_CONDUCT.md) to ensure a welcoming and inclusive community.

## License

By contributing to RAI, you agree that your contributions will be licensed under the MIT License.

## Questions?

If you have questions about contributing, please:
1. Check this document first
2. Search existing issues and discussions
3. Create a new issue for specific questions
4. Reach out to maintainers if needed

Thank you for contributing to RAI! 🚀 
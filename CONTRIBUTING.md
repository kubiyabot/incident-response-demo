# Contributing to Kubiya Incident Response Demo

Thank you for your interest in contributing to the Kubiya Incident Response Demo project! This document provides guidelines and instructions for contributing.

## Table of Contents

- [Code of Conduct](#code-of-conduct)
- [Getting Started](#getting-started)
- [How to Contribute](#how-to-contribute)
- [Development Setup](#development-setup)
- [Coding Standards](#coding-standards)
- [Submitting Changes](#submitting-changes)
- [Reporting Issues](#reporting-issues)

## Code of Conduct

This project adheres to the Contributor Covenant Code of Conduct. By participating, you are expected to uphold this code. Please report unacceptable behavior to the project maintainers.

## Getting Started

1. Fork the repository on GitHub
2. Clone your fork locally
3. Set up your development environment (see [Development Setup](#development-setup))
4. Create a feature branch for your changes
5. Make your changes and commit them
6. Push to your fork and submit a pull request

## How to Contribute

### Types of Contributions

We welcome various types of contributions:

- **Bug fixes**: Fix issues and improve stability
- **Features**: Add new functionality or enhance existing features
- **Documentation**: Improve or expand documentation
- **Tests**: Add or improve test coverage
- **Examples**: Create new workflow examples or improve existing ones
- **Refactoring**: Improve code quality and maintainability

### What to Work On

- Check the [issue tracker](../../issues) for open issues
- Look for issues tagged with `good first issue` for beginner-friendly tasks
- Look for issues tagged with `help wanted` for areas where we need assistance
- Propose new features by opening an issue for discussion first

## Development Setup

### Prerequisites

- Python 3.8 or higher
- pip and virtualenv
- Git

### Setup Instructions

1. Clone your fork:
   ```bash
   git clone https://github.com/YOUR_USERNAME/incident-response-demo.git
   cd incident-response-demo
   ```

2. Run the development setup script:
   ```bash
   ./dev-setup.sh
   ```

   This will:
   - Create a virtual environment
   - Install all dependencies
   - Install development tools (pytest, black, flake8, mypy)
   - Set up pre-commit hooks (if available)

3. Activate the virtual environment:
   ```bash
   source venv/bin/activate
   ```

### Running Tests

```bash
# Run all tests
pytest

# Run with coverage
pytest --cov=. --cov-report=html

# Run specific test file
pytest tests/test_workflow.py
```

### Code Quality Tools

```bash
# Format code with black
black .

# Run linter
flake8 .

# Run type checker
mypy .
```

## Coding Standards

### Python Style Guide

- Follow [PEP 8](https://www.python.org/dev/peps/pep-0008/) style guidelines
- Use [Black](https://black.readthedocs.io/) for code formatting (line length: 88)
- Use type hints where appropriate
- Write docstrings for all public functions and classes

### Code Quality

- Maintain test coverage above 80%
- All tests must pass before submitting a PR
- Code must pass linting (flake8) and type checking (mypy)
- Keep functions focused and single-purpose
- Use meaningful variable and function names

### Documentation

- Update README.md if adding new features
- Add docstrings to all public functions and classes
- Include examples for new functionality
- Update CHANGELOG.md with your changes

### Commit Messages

Follow conventional commit format:

```
<type>(<scope>): <subject>

<body>

<footer>
```

Types:
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation changes
- `style`: Code style changes (formatting, etc.)
- `refactor`: Code refactoring
- `test`: Adding or updating tests
- `chore`: Maintenance tasks

Example:
```
feat(workflow): add support for custom notification channels

Add ability to specify custom Slack channels for notifications
based on incident severity level.

Closes #123
```

## Submitting Changes

### Pull Request Process

1. **Create a feature branch:**
   ```bash
   git checkout -b feature/your-feature-name
   ```

2. **Make your changes:**
   - Write clean, well-documented code
   - Add tests for new functionality
   - Update documentation as needed

3. **Test your changes:**
   ```bash
   # Run tests
   pytest

   # Check code quality
   black .
   flake8 .
   mypy .
   ```

4. **Commit your changes:**
   ```bash
   git add .
   git commit -m "feat: your feature description"
   ```

5. **Push to your fork:**
   ```bash
   git push origin feature/your-feature-name
   ```

6. **Open a Pull Request:**
   - Go to the original repository on GitHub
   - Click "New Pull Request"
   - Select your branch
   - Fill out the PR template with details about your changes
   - Link any related issues

### Pull Request Guidelines

- **Title**: Use a clear, descriptive title
- **Description**: Explain what changes you made and why
- **Testing**: Describe how you tested your changes
- **Documentation**: Note any documentation updates
- **Breaking Changes**: Clearly mark any breaking changes
- **Screenshots**: Include screenshots for UI changes (if applicable)

### PR Review Process

1. A maintainer will review your PR
2. Address any feedback or requested changes
3. Once approved, a maintainer will merge your PR
4. Your contribution will be included in the next release

## Reporting Issues

### Bug Reports

When reporting bugs, please include:

- **Title**: Clear, descriptive title
- **Description**: Detailed description of the issue
- **Steps to Reproduce**: Step-by-step instructions
- **Expected Behavior**: What you expected to happen
- **Actual Behavior**: What actually happened
- **Environment**: Python version, OS, relevant dependencies
- **Logs/Screenshots**: Any relevant logs or screenshots
- **Additional Context**: Any other relevant information

### Feature Requests

When requesting features, please include:

- **Title**: Clear, descriptive title
- **Problem Statement**: What problem does this solve?
- **Proposed Solution**: How should it work?
- **Alternatives**: Other solutions you've considered
- **Use Case**: Real-world scenario where this would be useful
- **Additional Context**: Any other relevant information

## Demo Project Notice

This is a demonstration project showcasing Kubiya's incident response workflow capabilities. Contributions should:

- Maintain the demo/example nature of the project
- Keep examples clear and educational
- Focus on demonstrating best practices
- Avoid over-complicating the workflows

## Questions?

If you have questions about contributing:

- Check existing [documentation](README.md)
- Search [existing issues](../../issues)
- Ask in a new issue with the `question` label

## License

By contributing to this project, you agree that your contributions will be licensed under the Apache License 2.0.

Thank you for contributing to the Kubiya Incident Response Demo project!

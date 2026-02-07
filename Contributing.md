# Contributing to DFBU

Thank you for your interest in contributing to DFBU! This guide will help you get started with development.

## Quick Start

```bash
# Clone repository
git clone https://github.com/L3DigitalNet/DFBU-Dotfiles-Backup-Utility.git
cd DFBU-Dotfiles-Backup-Utility

# Run setup script
./scripts/setup.sh

# Activate virtual environment
source .venv/bin/activate

# Run application
python DFBU/dfbu_gui.py

# Run tests
pytest DFBU/tests/
```

## Development Prerequisites

| Requirement | Version | Purpose |
|-------------|---------|---------|
| **Python** | 3.14+ | Language runtime |
| **Git** | Latest | Version control |
| **UV** | Latest | Package manager (recommended) |
| **Linux** | 64-bit | Development platform |

### Installing Prerequisites

```bash
# UV (recommended)
curl -LsSf https://astral.sh/uv/install.sh | sh

# Python 3.14
uv python install 3.14

# Dependencies
uv sync --all-extras --dev
```

## Architecture Guidelines

DFBU follows strict architectural principles. Understanding these is essential for contributions.

### MVVM Pattern

- **Model** (`DFBU/gui/model.py`, components): Business logic, pure Python
- **ViewModel** (`DFBU/gui/viewmodel.py`): Presentation logic, QObject-based
- **View** (`DFBU/gui/view.py`): PySide6 UI, minimal logic

**Layer Responsibilities**:
- **View**: ONLY UI rendering and user input capture
- **ViewModel**: State management, signals, worker thread coordination
- **Model**: Business rules, data persistence, file operations

**Restrictions**:
- View MUST NOT access Model directly
- Model MUST NOT import Qt (except signals in facade)
- ViewModel MUST NOT manipulate UI widgets

### SOLID Principles

All contributions must adhere to:
- **S**ingle Responsibility: One class, one purpose
- **O**pen/Closed: Open for extension, closed for modification
- **L**iskov Substitution: Derived classes maintain contracts
- **I**nterface Segregation: Minimal, focused interfaces
- **D**ependency Inversion: Depend on abstractions

### Component Architecture

Model layer uses **Facade pattern**:
- `DFBUModel`: Facade coordinating all components
- `ConfigManager`: Configuration management
- `FileOperations`: File system operations
- `BackupOrchestrator`: Backup/restore coordination
- `StatisticsTracker`: Operation metrics
- Additional specialized components

Each component has single, clear responsibility.

## Development Workflow

### 0. Branch Protection

**CRITICAL**: Work on `testing` branch, NEVER modify `main` directly.

```bash
# Check current branch
git branch --show-current

# Switch to testing if needed
git checkout testing

# Create feature branch
git checkout -b feature/your-feature
```

### 1. Test-Driven Development

**REQUIRED**: Write tests before implementation.

```bash
# Create test file
touch DFBU/tests/test_your_feature.py

# Write failing tests
# Implement feature
# Tests pass
pytest DFBU/tests/test_your_feature.py -v
```

### 2. Type Hints (MANDATORY)

**100% type hint coverage required**. No exceptions.

**Required type hints**:
- ALL function parameters
- ALL function return values (including `-> None`)
- ALL class attributes in `__init__`
- ALL module-level variables

**Modern Python 3.10+ syntax**:
```python
# ✅ Correct
def process(items: list[str]) -> dict[str, int]:
    return {item: len(item) for item in items}

value: str | None = None

# ❌ Wrong (old syntax)
from typing import List, Dict, Optional

def process(items: List[str]) -> Dict[str, int]:
    return {}

value: Optional[str] = None
```

### 3. Code Quality Checks

**MANDATORY before committing**:

```bash
# Type checking (MUST pass with 0 errors)
mypy DFBU/

# Tests (MUST pass all)
pytest DFBU/tests/

# Coverage (target: 80%+)
pytest DFBU/tests/ --cov=DFBU --cov-report=html

# Optional: Format
black DFBU/
isort DFBU/

# Optional: Lint
pylint DFBU/
```

**Mypy must pass with ZERO errors**. Strict mode enabled.

### 4. Commit Standards

Use conventional commit format:

```bash
feat: add new backup mode
fix: resolve permission error in restore
docs: update README installation steps
test: add tests for ProfileManager
refactor: extract validation logic
style: format code with black
chore: update dependencies
```

## Code Standards

### Docstrings

**Required for all public APIs**. Use Google style:

```python
def backup_file(source: Path, dest: Path, verify: bool = True) -> bool:
    """Backup single file with optional verification.

    Copies source file to destination, preserving metadata.
    Optionally verifies backup integrity.

    Args:
        source: Source file path
        dest: Destination file path
        verify: Enable post-backup verification

    Returns:
        True if backup successful, False otherwise

    Raises:
        PermissionError: If insufficient permissions
        FileNotFoundError: If source doesn't exist
    """
```

### Testing Standards

**Use Arrange-Act-Assert pattern**:

```python
def test_config_manager_loads_valid_yaml(tmp_path):
    """ConfigManager should load valid YAML configuration."""
    # Arrange
    config_file = tmp_path / "settings.yaml"
    config_file.write_text("paths:\n  mirror_dir: ~/backups")
    manager = ConfigManager(config_file)

    # Act
    success, message = manager.load_config()

    # Assert
    assert success is True
    assert "~/backups" in message
```

**Test Markers**:
```python
@pytest.mark.unit          # Fast, isolated
@pytest.mark.integration   # Multi-component
@pytest.mark.gui          # Qt/GUI tests
@pytest.mark.slow         # > 1 second
```

**Run specific markers**:
```bash
pytest -m unit            # Only unit tests
pytest -m "not slow"      # Skip slow tests
pytest -m "gui or integration"  # GUI or integration
```

## What to Contribute

### Good Contributions ✅

- Bug fixes with tests
- New features following MVVM/SOLID
- Documentation improvements
- Test coverage improvements
- Performance optimizations
- Example configurations
- Translation support (future)

### Needs Discussion ⚠️

Open issue first for:
- Breaking API changes
- New dependencies
- Architecture modifications
- Major refactoring

## Pull Request Process

### Before Submitting

- [ ] Working on `testing` branch (NOT `main`)
- [ ] Tests written and passing
- [ ] Type hints added (100% coverage)
- [ ] Mypy passes with 0 errors
- [ ] Documentation updated
- [ ] Code follows MVVM architecture
- [ ] SOLID principles maintained
- [ ] Conventional commits used
- [ ] No merge conflicts

### PR Template

```markdown
## Description
Brief description of changes

## Type
- [ ] Bug fix
- [ ] New feature
- [ ] Documentation
- [ ] Refactoring
- [ ] Performance improvement

## Testing
- [ ] Unit tests added/updated
- [ ] Integration tests added/updated
- [ ] Manual testing performed

## Checklist
- [ ] Tests pass
- [ ] Mypy passes
- [ ] Documentation updated
- [ ] MVVM architecture followed
- [ ] SOLID principles maintained
```

### Review Process

1. **Automated Checks**: CI runs tests, mypy, coverage
2. **Code Review**: Maintainer reviews code quality
3. **Testing**: Maintainer tests changes locally
4. **Merge**: Merged to `testing` branch
5. **Release**: Included in next release

## Development Setup Details

### Directory Structure

```
DFBU-DotFiles-Backup-Utility/
├── DFBU/                    # Main application
│   ├── dfbu_gui.py         # Entry point
│   ├── gui/                # MVVM components
│   ├── core/               # Shared utilities
│   ├── tests/              # Test suite
│   ├── data/               # Configuration
│   └── docs/               # Documentation
├── scripts/                # Setup scripts
├── .github/workflows/      # CI/CD
└── pyproject.toml          # Project config
```

### Running Tests

```bash
# All tests
pytest DFBU/tests/

# Specific test file
pytest DFBU/tests/test_model.py -v

# Specific test function
pytest DFBU/tests/test_model.py::test_load_config -v

# With coverage
pytest DFBU/tests/ --cov=DFBU --cov-report=html

# Coverage report
firefox htmlcov/index.html
```

### Type Checking

```bash
# Check all code
mypy DFBU/

# Check specific file
mypy DFBU/gui/model.py

# Strict mode (project default)
mypy --strict DFBU/
```

### Code Formatting

```bash
# Format code
black DFBU/

# Check formatting
black --check DFBU/

# Sort imports
isort DFBU/
```

## Common Development Tasks

### Adding a New Component

1. **Create Component File**: `DFBU/gui/your_component.py`
2. **Define Protocol** (if needed): `DFBU/gui/protocols.py`
3. **Implement Component**: Follow SRP, type hints, docstrings
4. **Write Tests**: `DFBU/tests/test_your_component.py`
5. **Integrate with Facade**: Update `DFBU/gui/model.py`
6. **Update ViewModel**: Add methods/signals if needed

### Adding a New Feature

1. **Write Tests**: Define expected behavior
2. **Implement Model Logic**: Business rules in Model layer
3. **Update ViewModel**: Add presentation logic, signals
4. **Update View**: Add UI elements
5. **Connect Signals**: Wire View ↔ ViewModel
6. **Test Integration**: Manual testing + integration tests
7. **Document**: Update docs, add examples

### Fixing a Bug

1. **Write Failing Test**: Reproduce bug in test
2. **Debug**: Identify root cause
3. **Fix**: Implement solution
4. **Verify**: Test passes
5. **Regression Test**: Ensure no side effects
6. **Document**: Update CHANGELOG if user-facing

## Resources

### Documentation

- [ARCHITECTURE.md](https://github.com/L3DigitalNet/DFBU-Dotfiles-Backup-Utility/blob/main/DFBU/docs/ARCHITECTURE.md): Detailed architecture
- [CLAUDE.md](https://github.com/L3DigitalNet/DFBU-Dotfiles-Backup-Utility/blob/main/CLAUDE.md): AI coding guidelines
- [tests/README.md](https://github.com/L3DigitalNet/DFBU-Dotfiles-Backup-Utility/blob/main/DFBU/tests/README.md): Testing docs

### Community

- [GitHub Discussions](https://github.com/L3DigitalNet/DFBU-Dotfiles-Backup-Utility/discussions)
- [GitHub Issues](https://github.com/L3DigitalNet/DFBU-Dotfiles-Backup-Utility/issues)

### Tools

- [PySide6 Documentation](https://doc.qt.io/qtforpython-6/)
- [pytest Documentation](https://docs.pytest.org/)
- [mypy Documentation](https://mypy.readthedocs.io/)

## License

By contributing, you agree your contributions will be licensed under the MIT License.

---

**Navigation**: [Home](Home) | [Architecture](Architecture) | [Features](Features) | [User Guide](User-Guide)

# Development Guide

Guide for developers who want to contribute to, test, or modify the Debian Gaming Setup Script.

## Development Setup

### Prerequisites

- Python 3.12+
- pytest and pytest-cov
- Git

### Clone and Setup

```bash
git clone https://github.com/Sandler73/Debian-Gaming-Setup-Project.git
cd Debian-Gaming-Setup-Project
pip install pytest pytest-cov
```

### Install Pre-commit Hooks

```bash
pip install pre-commit
pre-commit install
```

This installs hooks that run automatically on every commit: py_compile, bash -n, anti-pattern grep, and no-shell-true validation.

## Running Tests

### Full Suite

```bash
make check      # Lint + test + security (recommended)
make test       # Tests only
pytest tests/ -v --tb=short
```

### Specific Categories

```bash
make test-unit         # Unit tests (42 tests)
make test-integration  # Integration tests (24 tests)
make security          # Security + host safety tests (24 tests)
```

### With Coverage

```bash
make test-coverage
pytest tests/ -v --cov=. --cov-report=term-missing
```

## Test Architecture

The test suite has 90 tests across 3 modules:

### test_unit_pure.py (42 tests)
Pure function tests with no external dependencies. Covers `_parse_version`, `parse_arguments`, `Color`, all StrEnums, all dataclasses, constants, and `get_real_user`.

### test_integration.py (24 tests)
Tests for methods that interact with subprocess and filesystem. All external calls are mocked — no real packages are installed. Covers `run_command`, package detection, Flatpak detection, file I/O (state/manifest), `confirm`, distro detection.

### test_security.py (24 tests)
Split into two classes:
- **TestSecurityStatic** (13 tests): AST-based static analysis checking for shell=True, eval/exec, hardcoded secrets, unsafe /tmp paths, unbounded reads, TOCTOU patterns, bare except, hallucinated URLs.
- **TestHostSafety** (11 tests): Runtime behavior tests for dry-run mode, confirmation requirements, no curl|bash patterns, checksum verification, tempfile usage.

### conftest.py
Shared fixtures for safe module import. The script has top-level side effects (directory creation, logging setup), so the import process creates real temporary directories and mocks `os.chown`.

## CI/CD Pipeline

Located at `.github/workflows/ci.yml` with 4 jobs:

1. **lint** — py_compile, bash -n, anti-pattern grep, no shell=True, no eval/exec
2. **test** — pytest on Python 3.12 + 3.13 matrix with coverage
3. **security** — Bandit static analysis + security test suite
4. **release** — Creates GitHub release on version tag push (requires all other jobs to pass)

### Triggering a Release

```bash
git tag v3.4.1
git push origin v3.4.1
```

The CI verifies the tag version matches `SCRIPT_VERSION` before creating the release.

## Coding Patterns

### Adding a New Install Method

1. Add CLI flag to `parse_arguments()` and `InstallationConfig`
2. Create `install_X(self)` method following the pre-install detection pattern:
   ```python
   def install_X(self):
       if self.is_package_installed("x"):
           version = self.get_package_version("x")
           # Report existing, offer reinstall
       self.run_command(["apt-get", "install", "-y", "x"], "Installing X")
   ```
3. Add the call to `run()` in the correct installation phase
4. Update `sync_function.md` with the new method and its dependencies
5. Add tests in `test_integration.py`

### Subprocess Safety Rules

- **Never** use `shell=True` — always pass commands as lists
- **Never** use `eval()` or `exec()` in Python code
- **Always** use `run_command()` wrapper (includes timeout, logging, rollback recording)
- **Always** use specific exception types, not bare `except:`

### File Operations Safety

- Use `tempfile.mkdtemp()` for temporary files, never hardcode `/tmp/`
- Wrap temp file usage in `try/finally` with `shutil.rmtree()`
- Use `try/except FileNotFoundError` instead of `if os.path.exists: os.remove`
- Always specify `encoding='utf-8'` in text-mode `open()` calls
- Use atomic writes (`os.replace()`) for state and manifest files

### Version Bumping

1. Update `SCRIPT_VERSION` constant
2. Update header banner to match
3. Add CHANGELOG.md entry
4. Update `sync_function.md`
5. Commit and tag: `git tag v{version}`

## Governance

All changes follow the workflow: **Plan → Review → Execute → Validate → Record**

Every change must update these 4 tracking files:
1. `tasks/todo.md` — Active plan
2. `tasks/todo_complete.md` — Delivery history
3. `docs/CHANGELOG.md` — User-facing changelog
4. `tasks/sync_function.md` — Code cross-reference map

See `tasks/general_reminders.md` for the complete governance framework and `tasks/lessons.md` for anti-patterns to avoid.

## Mandatory Verification Checklist

Before any delivery, confirm ALL of the following:

- [ ] `python3 -m py_compile debian_gaming_setup.py` passes
- [ ] `bash -n` passes on extracted launch_game.sh
- [ ] `grep -E 'TIMEOUT_API0|GPUType|RoyalHighgrass|DadSchoworseorse'` finds nothing
- [ ] `make check` passes (lint + 90 tests + security)
- [ ] No removed functionality (unless explicitly instructed)
- [ ] All 4 tracking files updated
- [ ] Version number updated if applicable

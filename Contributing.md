# Contributing

Thank you for your interest in contributing to the Debian Gaming Setup Script! This guide covers everything you need to know.

## Ways to Contribute

- **Bug reports** — Found an issue? [Open an issue](https://github.com/Sandler73/Debian-Gaming-Setup-Project/issues/new)
- **Feature requests** — Have an idea? [Start a discussion](https://github.com/Sandler73/Debian-Gaming-Setup-Project/issues/new)
- **Code contributions** — Submit a pull request (see below)
- **Documentation** — Fix typos, improve guides, add examples
- **Testing** — Test on your distro and report results

## Code Contribution Process

### 1. Fork and Clone

```bash
git clone https://github.com/YOUR-USERNAME/Debian-Gaming-Setup-Project.git
cd Debian-Gaming-Setup-Project
pip install pytest pytest-cov pre-commit
pre-commit install
```

### 2. Create a Branch

```bash
git checkout -b feature/your-feature-name
```

### 3. Make Changes

Follow these rules:
- Read `tasks/general_reminders.md` for governance rules
- Read `tasks/lessons.md` for known anti-patterns to avoid
- Consult `tasks/sync_function.md` for code dependencies
- Follow existing code patterns and naming conventions

### 4. Test

```bash
make check  # Must pass: lint + 90 tests + security
```

### 5. Submit PR

- Write a clear description of what changed and why
- Reference any related issues
- Ensure all CI checks pass

## Code Standards

### Python

- Python 3.12+ features are encouraged (StrEnum, walrus, PEP 585/604 type hints)
- Zero external dependencies — only Python standard library
- All functions need docstrings
- Use `run_command()` for subprocess calls — never call `subprocess.run()` directly in install methods
- Specific exception types — no bare `except:` or broad `except Exception`
- `encoding='utf-8'` on all text-mode `open()` calls
- `logging.info("message %s", var)` format (not f-strings in logging)

### Security

- No `shell=True` in subprocess calls
- No `eval()` or `exec()` in Python
- No `eval` in embedded bash
- No hardcoded `/tmp/` paths — use `tempfile.mkdtemp()`
- No hardcoded credentials, tokens, or API keys
- Bounded `response.read(MAX_RESPONSE_BYTES)` on all network reads
- `try/except FileNotFoundError` instead of `if os.path.exists: os.remove`

### Documentation

- Update CHANGELOG.md with every change
- Update sync_function.md if code structure changes
- Update FAQ/Usage Guide if user-facing behavior changes

## Bug Reports

Please include:
- Distribution and version (e.g., Ubuntu 24.04)
- Python version (`python3 --version`)
- GPU type (NVIDIA/AMD/Intel/VM)
- Full error output or log file content
- Steps to reproduce
- Script version (`grep SCRIPT_VERSION debian_gaming_setup.py`)

## License

By contributing, you agree that your contributions will be licensed under the MIT License.

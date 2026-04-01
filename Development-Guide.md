# Development Guide

This guide covers everything developers need to contribute to the Debian Gaming Setup Script: code standards, testing, CI/CD pipeline, release process, and governance rules.

## Table of Contents

- [Development Environment](#development-environment)
- [Code Standards](#code-standards)
- [Testing](#testing)
- [CI/CD Pipeline](#cicd-pipeline)
- [Pre-Commit Hooks](#pre-commit-hooks)
- [Governance Rules](#governance-rules)
- [Release Process](#release-process)
- [Anti-Hallucination Checks](#anti-hallucination-checks)

---

## Development Environment

### Setup

```bash
git clone https://github.com/Sandler73/Debian-Gaming-Setup-Project.git
cd Debian-Gaming-Setup-Project
make install-dev       # pytest, pytest-cov, pre-commit
make install-all-dev   # + Bandit security scanner
make check             # Verify everything works
```

### Required Tools

| Tool | Version | Purpose |
|:---|:---|:---|
| Python | 3.12+ | StrEnum, slots, walrus, PEP 585/604 |
| pytest | 7.0+ | Test framework |
| pytest-cov | 4.0+ | Coverage reporting |
| pre-commit | 3.0+ | Git hooks |
| Bandit | 1.7+ | Security scanning (optional) |
| GNU Make | 4.0+ | Build system (43 targets) |

See [Setup Guide](Setup-Guide) for complete Makefile reference.

---

## Code Standards

### Python 3.12+ Requirements

| Feature | Usage |
|:---|:---|
| Type hints | PEP 585 (`list[str]`), PEP 604 (`str \| None`) |
| Enums | `StrEnum` (not `Enum`) — members are UPPERCASE |
| Dataclasses | `@dataclass(slots=True)` for data containers |
| String formatting | f-strings for print, `%`-formatting for `logging.*()` calls |
| Walrus operator | `:=` for inline assignment where it improves clarity |
| Imports | Standard library ONLY — zero external dependencies |

### Logging Rules

All logging calls MUST use `%`-formatting for lazy evaluation:

```python
# CORRECT — string not built if log level filters it
logging.info("Detected %s GPU: %s", vendor, model)

# WRONG — f-string always builds the string even when filtered
logging.info(f"Detected {vendor} GPU: {model}")
```

This applies to single-line AND multiline logging calls. The project has zero f-string logging calls — enforced by CI.

### Naming Conventions

| Element | Convention | Example |
|:---|:---|:---|
| Classes | PascalCase | `GamingSetup`, `SystemInfo` |
| Methods | snake_case | `install_steam`, `detect_gpu` |
| Private methods | `_` prefix | `_resolve_package_name` |
| Constants | UPPER_SNAKE | `TIMEOUT_INSTALL`, `MAX_RESPONSE_BYTES` |
| StrEnum members | UPPERCASE | `GPUVendor.NVIDIA`, `VMType.VMWARE` |
| CLI flags | `--kebab-case` | `--ge-proton`, `--all-platforms` |

### Security Rules (Non-Negotiable)

| Rule | CWE | Rationale |
|:---|:---|:---|
| No `shell=True` in subprocess | CWE-78 | Command injection |
| No `eval()` or `exec()` in Python | CWE-95 | Code injection |
| No `eval` in embedded bash | CWE-95 | Code injection |
| No hardcoded `/tmp/` paths | CWE-377 | Insecure temp files |
| No bare `except:` | CWE-755 | Catches SystemExit |
| All `response.read()` bounded | CWE-400 | Resource exhaustion |
| All `open()` specify `encoding` | — | Text handling consistency |
| All `os.chown` in try/except | — | May fail on symlinks/permissions |

---

## Testing

### Test Suite Structure (136 tests)

| File | Tests | Coverage |
|:---|:---:|:---|
| `test_unit_pure.py` | 42 | Version parser, argparse, Color, Enums, dataclasses, constants |
| `test_integration.py` | 24 | run_command, package detection, file I/O, confirm, distro family |
| `test_extended_integration.py` | 46 | Detection, prompts, state, maintenance, safety, install methods |
| `test_security.py` | 24 | 13 static CWE-mapped checks + 11 host safety runtime tests |

### Running Tests

```bash
make test               # All 136 tests (verbose)
make test-unit          # 42 unit tests
make test-integration   # 24 integration tests
make test-security      # 24 security + host safety
make test-failed        # Re-run only previously failed
make coverage           # With terminal coverage report
make coverage-html      # With HTML report
```

### Writing Tests

All tests that touch external systems must mock them:

```python
# CORRECT — mocks prevent real subprocess calls
with patch.object(mock_setup, "run_command", return_value=(True, "", "")), \
     patch("shutil.which", return_value=None), \
     patch.object(mock_setup, "is_package_installed", return_value=True):
    mock_setup.install_vm_tools("VMware")

# WRONG — will execute real apt-get on CI runners
mock_setup.install_vm_tools("VMware")  # No mocks!
```

Key principle: **CI runners are real Ubuntu machines** — if you don't mock `shutil.which`, `subprocess.run`, or network calls, they will execute real system commands.

### Coverage Target

- **Critical method coverage:** 100% (26/26 methods)
- **Statement coverage:** ~52% (mocked integration tests cover logic, not all branches)
- New features require tests; new install methods need at minimum a smoke test

---

## CI/CD Pipeline

The pipeline has 7 jobs with 43 steps total:

```
lint ──┬──→ test ────────────┐
       ├──→ security ────────┤
       ├──→ performance ─────┼──→ quality-gate ──→ release
       └──→ docs-check ──────┘
```

### Job Details

| Job | Steps | Gate | Blocks Release? |
|:---|:---:|:---:|:---:|
| **lint** | 7 | Required | ✅ |
| **test** | 4 | Required | ✅ |
| **security** | 5 | Required | ✅ |
| **performance** | 5 | Advisory | ⚠️ warns only |
| **docs-check** | 4 | Advisory | ⚠️ warns only |
| **quality-gate** | 1 | Aggregator | ✅ |
| **release** | 4 | On tag | — |

### Lint Checks (7)

1. `py_compile` — Python syntax validation
2. `bash -n` — Embedded bash script syntax
3. Anti-pattern grep — 4 known hallucinated strings
4. `shell=True` — AST-based detection (CWE-78)
5. `eval/exec` — AST-based detection (CWE-95)
6. Encoding — All `open()` calls have `encoding` parameter
7. Imports — No deprecated modules

### Performance Thresholds

| Metric | Threshold | Action |
|:---|:---|:---|
| Script load time | < 5s | Error |
| Argument parsing | < 50ms/call | Warning |
| Memory footprint | < 100MB | Error |
| Test suite speed | < 30s | Warning |

---

## Pre-Commit Hooks

4 hooks run before every commit:

```yaml
- py_compile          # Python syntax
- bash -n             # Embedded bash syntax
- anti-patterns       # Hallucination prevention
- shell-true          # No shell=True
```

Install: `pre-commit install` (included in `make install-dev`).

---

## Governance Rules

### 4-File Tracking Rule

Every code change must update:

1. `tasks/todo.md` — Active plan (mark items complete)
2. `tasks/todo_complete.md` — Delivery history
3. `docs/CHANGELOG.md` — User-facing changelog
4. `tasks/sync_function.md` — Code cross-reference (if code changed)

### Verification Checklist

Before every delivery:

```bash
make check         # lint + 136 tests + security
make docs-sync     # Version consistency across all files
```

### Anti-Hallucination Grep

4 known bad strings are checked in every build:

| Pattern | Origin |
|:---|:---|
| `TIMEOUT_API0` | Typo hallucination (should be `TIMEOUT_API`) |
| `GPUType` | Class name hallucination (should be `GPUVendor`) |
| `RoyalHighgrass` | Codename hallucination |
| `DadSchoworseorse` | vkBasalt username hallucination (should be `DadSchoorse`) |

---

## Release Process

### Version Bump

```bash
make version-bump NEW=3.5.0    # Updates SCRIPT_VERSION + header + all docs
```

This single command:
1. Updates `SCRIPT_VERSION` in the script
2. Updates the header banner and VERSION field
3. Runs `make docs-sync` to propagate across 11 patterns in all docs/wiki files
4. Verifies no stale version references remain

### Tagging and Release

```bash
git tag v3.5.0
git push origin v3.5.0
```

The CI/CD pipeline automatically:
1. Verifies tag matches `SCRIPT_VERSION`
2. Creates a ZIP archive with all project files
3. Creates a GitHub Release with auto-generated notes
4. Attaches the script and archive as release assets

---

## Anti-Hallucination Checks

### What This Means

When Claude generates code, it can sometimes hallucinate:
- Non-existent variable names, class names, or method names
- Incorrect GitHub usernames or repository URLs
- Package names that don't exist
- Version numbers that were never used

### Prevention Measures

1. **4 known patterns** are grepped in every build (CI + pre-commit + Makefile)
2. **URL verification** — The CI pipeline checks that `Sandler73/Debian-Gaming-Setup-Project` appears in the script
3. **Hardcoded secrets scan** — Regex patterns detect accidentally embedded credentials
4. **Test assertions use dynamic values** — `gaming_module.SCRIPT_VERSION` instead of hardcoded strings

### Lesson: Always Verify External Data

The project maintains `tasks/lessons.md` (360+ lines) documenting every hallucination, false positive, and anti-pattern discovered during development. This file is reviewed at the start of every session.

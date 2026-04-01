# Contributing

Thank you for your interest in contributing to the Debian Gaming Setup Script. This page covers how to contribute, the PR process, code standards, and governance rules.

## Ways to Contribute

| Contribution | Description | Skill Level |
|:---|:---|:---:|
| Bug reports | Report issues via the [bug template](https://github.com/Sandler73/Debian-Gaming-Setup-Project/issues/new?template=bug_report.yml) | Beginner |
| Documentation | Fix typos, improve guides, add examples | Beginner |
| Testing | Test on your distro and report results | Beginner |
| Feature requests | Suggest via the [feature template](https://github.com/Sandler73/Debian-Gaming-Setup-Project/issues/new?template=feature_request.yml) | Beginner |
| Bug fixes | Fix reported issues | Intermediate |
| New features | Implement new functionality | Advanced |
| Security review | Vulnerability assessment and fixes | Advanced |

## Quick Start for Contributors

```bash
git clone https://github.com/Sandler73/Debian-Gaming-Setup-Project.git
cd Debian-Gaming-Setup-Project
make install-dev    # Install pytest, pre-commit
make check          # Verify all 136 tests pass
```

## Code Standards

See [Development Guide](Development-Guide) for complete details. Key rules:

- Python 3.12+ features required (StrEnum, slots, PEP 585/604)
- `%`-formatting for all `logging.*()` calls (never f-strings)
- No `shell=True`, no `eval()`, no bare `except:`
- All `open()` calls must specify `encoding`
- All `os.chown` calls must be in `try/except`

## Pull Request Process

1. **Fork** the repository and create a feature branch
2. **Make changes** following the code standards above
3. **Run** `make check` — all 136 tests must pass
4. **Update** tracking files (CHANGELOG, todo.md, sync_function.md)
5. **Submit** PR using the [PR template](https://github.com/Sandler73/Debian-Gaming-Setup-Project/blob/main/.github/PULL_REQUEST_TEMPLATE.md)

## Commit Message Format

```
type(scope): brief description

Longer explanation if needed.
Refs: #issue-number
```

Types: `fix`, `feat`, `docs`, `test`, `refactor`, `security`, `perf`, `infra`, `chore`

## Governance Rules

Every change must update 4 tracking files. See [Development Guide](Development-Guide#governance-rules).

## Code of Conduct

All participants must follow the [Code of Conduct](https://github.com/Sandler73/Debian-Gaming-Setup-Project/blob/main/CODE_OF_CONDUCT.md).

## Full Contributing Guide

For comprehensive details including architecture overview, testing requirements, security rules, and review criteria, see the [CONTRIBUTING.md](https://github.com/Sandler73/Debian-Gaming-Setup-Project/blob/main/CONTRIBUTING.md) in the repository root.

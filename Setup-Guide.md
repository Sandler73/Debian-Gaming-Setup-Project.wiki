# Setup Guide

This guide covers the complete setup process for the Debian Gaming Setup Script, from downloading to development environment configuration. It covers end-user installation, developer setup via the Makefile, and all prerequisites.

## Table of Contents

- [System Requirements](#system-requirements)
- [Download and Install](#download-and-install)
- [First Run](#first-run)
- [Dry Run (Preview Mode)](#dry-run-preview-mode)
- [Preset Installation](#preset-installation)
- [Development Environment Setup](#development-environment-setup)
- [Makefile Reference](#makefile-reference)
- [Pre-Commit Hooks](#pre-commit-hooks)
- [Running Tests](#running-tests)
- [Project File Structure](#project-file-structure)
- [Updating the Script](#updating-the-script)
- [Uninstalling](#uninstalling)

---

## System Requirements

### Hardware

| Requirement | Minimum | Recommended |
|:---|:---|:---|
| **Architecture** | x86_64 (64-bit) | x86_64 |
| **RAM** | 2 GB | 8+ GB |
| **Disk space** | 5 GB free | 20+ GB free |
| **Network** | Internet connection required | Broadband |
| **GPU** | Any (NVIDIA, AMD, Intel, or VM) | Dedicated GPU |

### Software

| Requirement | Version | Check Command |
|:---|:---|:---|
| **Python** | 3.12 or newer | `python3 --version` |
| **Root/sudo access** | Required | `sudo whoami` |
| **APT package manager** | Any Debian-based | `apt --version` |
| **wget** | Any | `wget --version` |

### Supported Distributions

The script supports any Debian-based distribution. Tested and verified on:

- Ubuntu 22.04, 24.04
- Linux Mint 21.x, 22.x (including LMDE 6)
- Debian 12 (Bookworm)
- Pop!\_OS 22.04, 24.04
- Zorin OS 17
- Kali Linux (Rolling)
- Elementary OS 7
- KDE neon (User Edition)

Any other Debian/Ubuntu derivative is auto-detected via the 7-step `ID_LIKE` fallback chain in `/etc/os-release`.

---

## Download and Install

### Method 1: Direct Download (Recommended)

```bash
# Download the latest version
wget https://raw.githubusercontent.com/Sandler73/Debian-Gaming-Setup-Project/main/debian_gaming_setup.py

# Make it executable (optional — Python scripts run via python3 directly)
chmod +x debian_gaming_setup.py
```

### Method 2: Git Clone (For Development)

```bash
git clone https://github.com/Sandler73/Debian-Gaming-Setup-Project.git
cd Debian-Gaming-Setup-Project
```

### Verify the Download

```bash
# Check Python syntax is valid
python3 -m py_compile debian_gaming_setup.py

# Check the version
python3 debian_gaming_setup.py --help | head -5
```

---

## First Run

### Interactive Mode (Default)

```bash
sudo python3 debian_gaming_setup.py
```

This launches the fully interactive installer which:
1. Validates system requirements (Python version, architecture, disk space, root, network)
2. Detects your OS, GPU, and virtualization environment
3. Prompts for each component category with version information
4. Shows installed vs available versions before every install decision
5. Runs a post-install health check
6. Displays an installation summary

### Validate Requirements First

```bash
sudo python3 debian_gaming_setup.py --check-requirements
```

This runs only the system validation checks without installing anything. Use this to verify your system is ready.

---

## Dry Run (Preview Mode)

Preview what the script would do without making any changes:

```bash
# Preview interactive mode
sudo python3 debian_gaming_setup.py --dry-run

# Preview a preset
sudo python3 debian_gaming_setup.py --preset complete --dry-run

# Preview specific components
sudo python3 debian_gaming_setup.py --steam --nvidia --dry-run
```

In dry-run mode:
- All `run_command()` calls are logged but not executed
- All `confirm()` prompts auto-return True
- No packages are installed, no files are created
- The full execution flow is shown so you can review every step

---

## Preset Installation

Presets are pre-configured flag combinations for common setups:

```bash
# Minimal: GPU drivers + Steam + essentials + 32-bit
sudo python3 debian_gaming_setup.py --preset minimal -y

# Standard: Minimal + Lutris + Wine + GameMode + MangoHud + GE-Proton + codecs
sudo python3 debian_gaming_setup.py --preset standard -y

# Complete: Standard + Heroic + ProtonUp-Qt + vkBasalt + Waydroid + SOBER + Discord
sudo python3 debian_gaming_setup.py --preset complete -y

# Streaming: Steam + MangoHud + GameMode + Discord + optimizations
sudo python3 debian_gaming_setup.py --preset streaming -y
```

The `-y` flag auto-confirms all prompts. Remove it for interactive confirmation at each step.

### What Each Preset Includes

| Component | Minimal | Standard | Complete | Streaming |
|:---|:---:|:---:|:---:|:---:|
| GPU drivers | ✅ | ✅ | ✅ | ✅ |
| Steam | ✅ | ✅ | ✅ | ✅ |
| Essential packages | ✅ | ✅ | ✅ | ✅ |
| 32-bit libraries | ✅ | ✅ | ✅ | ✅ |
| Lutris | | ✅ | ✅ | |
| Wine | | ✅ | ✅ | |
| GE-Proton | | ✅ | ✅ | |
| GameMode | | ✅ | ✅ | ✅ |
| MangoHud | | ✅ | ✅ | ✅ |
| Codecs | | ✅ | ✅ | |
| Launcher | | ✅ | ✅ | |
| Heroic | | | ✅ | |
| ProtonUp-Qt | | | ✅ | |
| Goverlay | | | ✅ | |
| vkBasalt | | | ✅ | |
| Waydroid | | | ✅ | |
| SOBER | | | ✅ | |
| Discord | | | ✅ | ✅ |
| Mumble | | | ✅ | |
| Mod managers | | | ✅ | |
| System optimization | | | ✅ | ✅ |

---

## Development Environment Setup

### Install Dev Dependencies

```bash
# Clone the repository
git clone https://github.com/Sandler73/Debian-Gaming-Setup-Project.git
cd Debian-Gaming-Setup-Project

# Install core dev tools (pytest, pytest-cov, pre-commit)
make install-dev

# Or install everything including security tools
make install-all-dev
```

### Verify Setup

```bash
# Run all quality gates
make check

# Expected output: lint PASS, 136 tests PASS, security PASS
```

### Required Dev Tools

| Tool | Version | Purpose | Install |
|:---|:---|:---|:---|
| Python | 3.12+ | Runtime + testing | System package |
| pytest | 7.0+ | Test framework | `make install-dev` |
| pytest-cov | 4.0+ | Coverage reporting | `make install-dev` |
| pre-commit | 3.0+ | Git hooks | `make install-dev` |
| Bandit | 1.7+ | Security scanning | `make install-security` |
| GNU Make | 4.0+ | Build system | System package |

---

## Makefile Reference

The project includes a comprehensive Makefile with 43 targets across 9 categories.

### Quick Reference

```bash
make help           # Show all targets with descriptions
make check          # Run ALL quality gates (lint + test + security)
make verify         # Full pre-delivery verification
make report         # Generate project health report
```

### Categories

#### Information (4 targets)

| Target | Description |
|:---|:---|
| `make help` | Show all targets with descriptions |
| `make version` | Show current SCRIPT_VERSION |
| `make info` | Show comprehensive project statistics |
| `make count` | Count lines of code, tests, docs |

#### Code Analysis (2 targets)

| Target | Description |
|:---|:---|
| `make methods` | List all methods in GamingSetup class |
| `make classes` | List all classes in the script |

#### Lint (8 targets)

| Target | Description |
|:---|:---|
| `make lint` | Run ALL 7 lint checks |
| `make lint-python` | Python syntax check (py_compile + AST) |
| `make lint-bash` | Bash syntax check (extracts and validates launch_game.sh) |
| `make lint-patterns` | Anti-hallucination pattern check |
| `make lint-shell-true` | No shell=True check (CWE-78) |
| `make lint-eval` | No eval/exec check (CWE-95) |
| `make lint-encoding` | All open() have encoding parameter |
| `make lint-imports` | No deprecated imports |

#### Testing (7 targets)

| Target | Description |
|:---|:---|
| `make test` | Run all 136 tests (verbose) |
| `make test-unit` | Unit tests only (42) |
| `make test-integration` | Integration tests only (24) |
| `make test-security` | Security + host safety (24) |
| `make test-failed` | Re-run previously failed tests |
| `make coverage` | Tests with terminal coverage |
| `make coverage-html` | Tests with HTML coverage report |

#### Security (3 targets)

| Target | Description |
|:---|:---|
| `make security` | All security checks |
| `make security-scan` | Bandit static analysis |
| `make security-audit` | Full audit (Bandit + tests + lint) |

#### Documentation (2 targets)

| Target | Description |
|:---|:---|
| `make docs-check` | All documentation checks |
| `make docs-versions` | Check for stale version references |

#### Packaging (3 targets)

| Target | Description |
|:---|:---|
| `make package` | Create distributable (default: zip) |
| `make package-zip` | Create ZIP archive |
| `make package-tar` | Create tar.gz archive |

#### Cleanup (4 targets)

| Target | Description |
|:---|:---|
| `make clean` | Remove build artifacts |
| `make clean-dist` | Remove distribution archives |
| `make clean-cache` | Remove Python/tool caches |
| `make clean-all` | Remove everything |

#### Meta (2 targets)

| Target | Description |
|:---|:---|
| `make check` | ALL quality gates (lint + test + security) |
| `make verify` | Full pre-delivery verification |

---

## Pre-Commit Hooks

The project uses pre-commit hooks to catch issues before they're committed:

```yaml
# .pre-commit-config.yaml
repos:
  - hooks:
    - id: py_compile     # Python syntax validation
    - id: bash-n         # Embedded bash syntax validation
    - id: anti-patterns  # Hallucination prevention grep
    - id: shell-true     # No shell=True detection
```

### Setup

```bash
# Install pre-commit hooks (included in make install-dev)
pre-commit install

# Run manually
pre-commit run --all-files
```

---

## Running Tests

### Full Suite

```bash
make test           # 136 tests, verbose output
# or
pytest tests/ -v
```

### By Category

```bash
make test-unit          # 42 unit tests (pure functions, parsing, enums)
make test-integration   # 24 integration tests (mocked subprocess/IO)
make test-security      # 24 security tests (CWE checks + host safety)
pytest tests/test_extended_integration.py -v  # 46 extended integration tests
```

### With Coverage

```bash
make coverage           # Terminal report
make coverage-html      # HTML report (open htmlcov/index.html)
```

### Only Failed Tests

```bash
make test-failed        # Re-run only previously failed tests
```

---

## Project File Structure

```
Debian-Gaming-Setup-Project/
├── debian_gaming_setup.py       # Main script (single file, zero dependencies)
├── Makefile                     # 43 development targets
├── .pre-commit-config.yaml      # 4 pre-commit hooks
├── .gitignore                   # 170 exclusion patterns
├── LICENSE                      # MIT + liability + warranty
├── CONTRIBUTING.md              # Contribution guide
├── CODE_OF_CONDUCT.md           # Contributor Covenant v2.1
│
├── .github/
│   ├── FUNDING.yml              # GitHub Sponsors configuration
│   ├── PULL_REQUEST_TEMPLATE.md # PR template (13 sections)
│   ├── workflows/
│   │   └── ci.yml               # CI/CD pipeline (7 jobs, 43 steps)
│   └── ISSUE_TEMPLATE/
│       ├── config.yml           # Template chooser
│       ├── bug_report.yml       # Bug report form (20 fields)
│       ├── feature_request.yml  # Feature request form
│       └── security_vulnerability.yml  # Security report form
│
├── tests/
│   ├── conftest.py              # Shared fixtures, safe module import
│   ├── test_unit_pure.py        # 42 unit tests
│   ├── test_integration.py      # 24 integration tests
│   ├── test_extended_integration.py  # 46 extended tests
│   └── test_security.py         # 24 security + host safety tests
│
├── docs/                        # User documentation
│   ├── README.md                # Project README with shields
│   ├── Quick_Start.md           # Step-by-step first-run guide
│   ├── Usage_Guide.md           # Complete CLI reference
│   ├── FAQ.md                   # 50+ Q&As across 12 categories
│   ├── LAUNCHER_GUIDE.md        # Performance launcher docs
│   ├── CHANGELOG.md             # Version history
│   ├── SECURITY.md              # Security model + vulnerability reporting
│   └── Enhancement_Roadmap.md   # Future plans
│
├── wiki/                        # GitHub Wiki pages
│   └── (15 .md files)
│
└── tasks/                       # Development tracking
    ├── todo.md                  # Active sprint plan
    ├── todo_complete.md         # Delivery history
    ├── sync_function.md         # Code cross-reference map
    ├── lessons.md               # Anti-pattern lessons learned
    ├── general_reminders.md     # Governance rules
    ├── audit_report.md          # Security audit v3.0
    └── audit_report_v3.4.0.md  # Technical audit v3.4.0
```

---

## Updating the Script

### Self-Update

```bash
sudo python3 debian_gaming_setup.py --self-update
```

This queries the GitHub API for newer versions, validates the download with `py_compile`, creates a backup, and replaces the current script atomically via `os.replace()`.

### Manual Update

```bash
wget -O debian_gaming_setup.py \
  https://raw.githubusercontent.com/Sandler73/Debian-Gaming-Setup-Project/main/debian_gaming_setup.py
```

### Update Installed Components

```bash
sudo python3 debian_gaming_setup.py --update
```

This updates all previously installed components: APT packages, Flatpak applications, and GE-Proton versions.

---

## Uninstalling

### Rollback Last Session

```bash
# Preview what would be rolled back
sudo python3 debian_gaming_setup.py --rollback --dry-run

# Execute rollback
sudo python3 debian_gaming_setup.py --rollback
```

### Full Uninstall

```bash
sudo python3 debian_gaming_setup.py --uninstall
```

This scans for all known gaming components, displays a categorized inventory, and removes them in reverse dependency order after confirmation.

### Remove the Script Itself

```bash
rm debian_gaming_setup.py
rm -rf ~/gaming_setup_logs/
rm -rf ~/gaming_setup_backups/
rm ~/launch-game.sh
rm -rf ~/.config/MangoHud/
rm -rf ~/.config/vkBasalt/
```

# Changelog

All notable changes to the Debian Gaming Setup Script. Full details in [docs/CHANGELOG.md](https://github.com/Sandler73/Debian-Gaming-Setup-Project/blob/main/docs/CHANGELOG.md).

## v3.5.0 (2026-03-26)

**LICENSE Expansion, Documentation Accuracy, Version Automation**

- LICENSE expanded to 311 lines (10 sections: warranty, liability, indemnification, user responsibility, authorized use, third-party deps, support, modifications, termination, severability)
- Fixed README "What's New" frozen at v3.4.2 — now shows all versions through current
- Fixed inline "update to vX.Y.Z" prose in FAQ/troubleshooting
- `docs-sync` enhanced to 14 patterns (added inline prose, Makefile version comment)
- CI/CD file paths corrected for standard GitHub root locations

## v3.4.4 (2026-03-26)

**CI/CD Overhaul & Node 24 Migration**

- All GitHub Actions upgraded to v6 (Node 24 compatible) — eliminates deprecation warnings
- Added 8th lint check: f-string logging detection
- Added test count regression guard (blocks if <136 tests)
- Added subprocess timeout verification (AST-based)
- Full release workflow: pre-release tests, 3 archive formats, auto-generated release notes
- Pipeline summary job with GITHUB_STEP_SUMMARY table
- 8 jobs, 49 steps, 698 lines

## v3.4.3 (2026-03-26)

**CI Fix, Wiki Expansion, Version Automation**

- Fixed CI test failure: `test_install_vm_tools` now properly mocks `shutil.which` and `run_command`
- Fixed broken CI/CD badge in README (replaced with shields.io static badge)
- Added wiki: Launcher Guide (~290 lines) and Setup Guide (~310 lines)
- Added Makefile `version-bump` and `docs-sync` targets for automated version management
- Expanded wiki Home page with navigation tables and feature overview
- Updated sidebar with new page links

## v3.4.2 (2026-03-26)

**User-Reported Bug Fixes**

- Fixed GE-Proton checksum verification failing in `--dry-run` mode (file not downloaded but checksum still attempted)
- Fixed Health Check Summary showing only counts — now lists specific warning/failure details

## v3.4.1 (2026-03-26)

**Technical Code Quality Audit & Remediation**

- Fixed runtime bug: mixed %-format/f-string logging causing TypeError at system detection
- Fixed AMD GPU false detection ('ati' matching 'compatible' in every lspci VGA line)
- Fixed multiarch :i386 version display stripping in essential packages and uninstall
- Converted all 20 f-string logging calls to lazy %-formatting
- Wrapped 2 unprotected os.chown groups in try/except
- Applied atomic write pattern to save_installation_state()
- Test suite expanded: 90 → 136 tests, critical method coverage 19% → 100% (26/26)

## v3.4.0 (2026-03-25)

**Project Infrastructure & Documentation**

- GitHub Sponsors funding configuration (FUNDING.yml)
- Issue templates: bug report, feature request, security vulnerability (YAML forms)
- Comprehensive .gitignore (353 lines, 170 patterns, 9 sections)
- Pull request template (217 lines, 13 sections, 42 checkboxes)
- Makefile expanded to 482 lines with 43 targets (7 lint checks, docs validation, security audit, report generation, multi-format packaging)
- In-code annotations updated: header VERSION corrected, 11 stub docstrings fixed, 6 stale fragments cleaned
- All documentation comprehensively updated to v3.4.2
- CONTRIBUTING.md, CODE_OF_CONDUCT.md, MIT LICENSE created
- CI/CD pipeline expanded with performance and security testing

## v3.3.0 (2026-03-25)

**Enhancements & Uninstall Mode**

- Full `--uninstall` mode: scans, inventories, and removes all gaming components
- Version-aware prompts: all install methods show installed + available versions (APT and Flatpak)
- VM Tools: shows available version alongside installed for informed update decisions
- Essential packages: pre-detection with version display before prompting
- Fixed `_check_package_available` using `apt-cache policy` (fixes ZorinOS "no installation candidate")
- Codecs: per-package installed vs available version display
- Comprehensive README rewrite with dynamic CI badge, OS support table

## v3.2.0 (2026-03-25)

**Bug Fixes**

- Fixed system upgrade hang (dpkg --force-confold/confdef, TIMEOUT_UPDATE)
- Flatpak update checking via get_flatpak_available_version()
- GE-Proton pre-detection before confirm prompt
- Enhanced run_command logging (stdout/stderr at DEBUG level)
- Comprehensive Makefile rewrite (18 targets)

## v3.1.0 (2026-03-23)

**Testing & CI/CD**

- 90-test automated suite: unit (42), integration (24), security/host-safety (24)
- GitHub Actions CI/CD pipeline: lint, test (Python 3.12+3.13), security scan, release
- Pre-commit hooks: py_compile, bash -n, anti-pattern grep, no-shell-true
- Makefile with development targets

## v3.0.0 (2026-03-23)

**Python 3.12+ & Security Audit**

- ⚠️ **Breaking:** Python 3.12+ now required (was 3.7+)
- Security audit with STRIDE threat model and CWE/SANS Top 25 mapping
- 9 security remediations: bounded reads, secure tempfile, eval elimination, TOCTOU fixes
- StrEnum for all 5 enums, dataclass `slots=True`, 16 walrus operators
- PEP 585/604 type hints (`list[]`, `dict[]`, `X | None`)
- 70 logging calls converted to lazy %-formatting

## v2.6.0 (2026-02-19)

**Consistency & Polish**

- Pre-install detection for 7 installation methods
- Flatpak-aware command resolver in performance launcher
- launch_game.sh `--help` flag and empty-argument fix
- LAUNCHER_GUIDE.md and FAQ.md documentation

## v2.5.0 (2026-02-18)

**Security & Polish**

- Eliminated all `shell=True` subprocess calls
- Specific exception handling (no bare `except:`)
- Signal handlers (SIGTERM/SIGINT) with state preservation
- `ensure_flatpak_ready()` deduplicated Flatpak setup
- Post-install health check
- Performance launcher rewrite (MANGOHUD=1, ldconfig validation)
- Categorized timeout constants

## v2.4.0 (2026-02-18)

**UX & Maintenance**

- `--update` mode for component updates
- `--self-update` with py_compile validation
- `--preset minimal|standard|complete|streaming`
- System pre-checks (`--check-requirements`)
- `_preflight_packages()` batch availability check

## v2.3.0 (2026-02-17)

**Rollback Engine**

- Action-based rollback with 7 action types
- Auto-recording hook in `run_command()`
- GE-Proton SHA512 checksum verification
- Dry-run rollback preview
- Atomic manifest writes (os.replace)

## v2.2.0 (2026-02-17)

**Foundation**

- 7-step dynamic codename resolution chain
- 3-method NVIDIA driver detection
- Interactive/targeted mode flow control
- Network connectivity checks
- Package availability pre-check
- Wine URL validation
- Derivative codename mapping tables

## v1.0.0

**Initial Release**

- Basic gaming setup automation for Ubuntu
- ~1,000 lines

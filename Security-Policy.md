# Security Policy

Comprehensive security documentation covering the script's threat model, security controls, supported versions, vulnerability reporting, and security audit history.

## Table of Contents

- [Supported Versions](#supported-versions)
- [Security Design Principles](#security-design-principles)
- [Threat Model (STRIDE)](#threat-model-stride)
- [Security Controls](#security-controls)
- [Vulnerability Reporting](#vulnerability-reporting)
- [Security Audit History](#security-audit-history)
- [CWE Coverage](#cwe-coverage)

---

## Supported Versions

| Version | Status | Notes |
|:---|:---:|:---|
| 3.5.x | ✅ Supported | Current release, all security patches |
| 3.0–3.4 | ⚠️ Upgrade | Functional but missing security fixes |
| 2.x.x | ❌ Upgrade to 3.5.0+ | Missing bounded reads, eval elimination, TOCTOU fixes |
| 1.x.x | ❌ Upgrade to 3.5.0+ | No security hardening |

---

## Security Design Principles

The script operates with **root privileges** on production systems, making security non-negotiable. Five principles govern all code:

1. **No injection vectors** — No `shell=True` in subprocess, no `eval()` or `exec()` in Python, no `eval` in embedded bash
2. **Bounded inputs** — All `response.read()` calls limited to `MAX_RESPONSE_BYTES` (1MB), all subprocess calls have timeout parameters
3. **Atomic state persistence** — Rollback manifests and state files use temp-file + `os.replace()` to prevent corruption on crash
4. **Defense in depth** — Signal handlers (SIGTERM/SIGINT) save state before exit; temp files use `tempfile.mkdtemp()` with `try/finally` cleanup
5. **Verify before trust** — SHA512 checksum verification for GE-Proton downloads; `py_compile` validation before self-update replacement

---

## Threat Model (STRIDE)

### Attack Surface

| Entry Point | Trust Boundary | Data Sensitivity |
|:---|:---|:---|
| CLI arguments | User → Script | Low (boolean flags) |
| `/etc/os-release` | OS → Script | Medium (determines repos) |
| `lspci` output | Hardware → Script | Medium (determines drivers) |
| GitHub API | Network → Script | High (version info, download URLs) |
| APT repositories | Network → Script | High (package installation) |
| Flatpak remotes | Network → Script | High (app installation) |
| GE-Proton tarball | Network → Script | High (binary extraction) |
| Waydroid installer | Network → Script | High (shell script download) |

### STRIDE Analysis

| Threat | Risk | Mitigation |
|:---|:---|:---|
| **Spoofing** — Fake GitHub release | Medium | SHA512 checksum verification, HTTPS only |
| **Tampering** — Modified package | Medium | APT GPG signatures, Flatpak verification |
| **Repudiation** — Deny changes | Low | Comprehensive logging, rollback manifest |
| **Information Disclosure** — Log sensitive data | Low | No credentials logged, bounded reads |
| **Denial of Service** — Script hangs | Medium | Categorized timeouts (5s–600s) on all external calls |
| **Elevation of Privilege** — Script already runs as root | N/A | Script requires root by design; minimizes damage via targeted operations |

---

## Security Controls

### Command Injection Prevention (CWE-78)

All 20+ direct subprocess calls use list form. The `run_command()` wrapper enforces this pattern. The CI pipeline includes an AST-based check that fails on any `shell=True`.

```python
# ALWAYS — list form
subprocess.run(["apt-get", "install", "-y", "steam"], ...)

# NEVER — shell form (blocked by CI)
subprocess.run("apt-get install -y steam", shell=True, ...)
```

### Code Injection Prevention (CWE-95)

Zero `eval()` or `exec()` in Python code. The embedded bash script (~250 lines) uses a `case` statement for command dispatch — no `eval` in bash either.

### Resource Exhaustion Prevention (CWE-400)

All `response.read()` calls are bounded by `MAX_RESPONSE_BYTES` (1,048,576 bytes = 1MB). All subprocess calls have explicit `timeout` parameters from 6 categorized constants.

### Insecure Temp File Prevention (CWE-377)

Both temporary directory usages (GE-Proton download, Waydroid setup) use `tempfile.mkdtemp()` with `try/finally` cleanup via `shutil.rmtree(tmp_dir, ignore_errors=True)`.

### Race Condition Prevention (CWE-367)

All `os.remove()` calls use `try/except FileNotFoundError` instead of check-then-act. State and rollback files use atomic writes (`os.replace()`).

### Download Verification

- **GE-Proton:** SHA512 checksum downloaded from GitHub and compared against local hash
- **Self-update:** Downloaded script validated with `py_compile` before replacing current script
- **Waydroid installer:** Downloaded script validated (shebang check, size check) before execution

### Logging Security

- No credentials, tokens, or secrets are logged
- Log files are owned by the real user (not root)
- Per-session log files with timestamps prevent log injection via filename

---

## Vulnerability Reporting

### How to Report

For security vulnerabilities, use **private reporting**:

- **GitHub Security Advisories:** [Create Private Advisory](https://github.com/Sandler73/Debian-Gaming-Setup-Project/security/advisories/new)
- **Issue Template:** [Security Vulnerability Form](https://github.com/Sandler73/Debian-Gaming-Setup-Project/issues/new?template=security_vulnerability.yml) (for non-critical issues)

### Response Timeline

| Action | Timeline |
|:---|:---|
| Acknowledgment | Within 48 hours |
| Initial assessment | Within 72 hours |
| Fix or mitigation | Within 7 days |
| Public disclosure | After fix is released |

### What to Include

1. Description of the vulnerability
2. Steps to reproduce
3. Affected version(s)
4. Potential impact assessment
5. Suggested fix (if any)

---

## Security Audit History

| Version | Date | Findings | Status |
|:---|:---|:---|:---|
| 3.4.1 | 2026-03-26 | Mixed %-format/f-string logging (TypeError), AMD GPU false detection, unprotected os.chown | All fixed |
| 3.4.0 | 2026-03-25 | Full audit: 0 CRITICAL, 0 HIGH, 6 MEDIUM | All MEDIUM fixed |
| 3.0.0 | 2026-03-23 | STRIDE model, 25 findings, 9 remediations | Completed |
| 2.6.0 | 2026-03 | Initial security review | Superseded by v3.0 |

---

## CWE Coverage

The project actively mitigates these CWE weaknesses:

| CWE | Name | Status |
|:---|:---|:---:|
| CWE-20 | Improper Input Validation | ✅ Mitigated |
| CWE-78 | OS Command Injection | ✅ Eliminated (no shell=True) |
| CWE-95 | Eval Injection | ✅ Eliminated (no eval/exec) |
| CWE-116 | Improper Output Encoding | ✅ N/A (CLI tool) |
| CWE-367 | TOCTOU Race Condition | ✅ Mitigated (atomic writes) |
| CWE-377 | Insecure Temp File | ✅ Mitigated (tempfile module) |
| CWE-400 | Resource Exhaustion | ✅ Mitigated (bounded reads, timeouts) |
| CWE-755 | Improper Exception Handling | ✅ Mitigated (no bare except) |
| CWE-798 | Hardcoded Credentials | ✅ Verified absent |

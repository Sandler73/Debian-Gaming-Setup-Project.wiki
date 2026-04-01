# Security Policy

## Reporting Vulnerabilities

If you discover a security vulnerability, please report it responsibly:

1. **Do NOT** open a public GitHub issue for security vulnerabilities
2. Email details to the repository owner via GitHub's private vulnerability reporting
3. Include: vulnerability description, reproduction steps, potential impact, and suggested fix
4. Allow 72 hours for initial response

## Supported Versions

| Version | Supported |
|---------|-----------|
| 3.1.x | ✅ Current — security updates |
| 3.0.x | ✅ Security updates only |
| 2.x.x | ❌ Upgrade to 3.4.1+ |
| 1.x.x | ❌ Upgrade to 3.4.1+ |

## Security Architecture

### What the Script Does as Root

The script requires root privileges for package management (`apt-get`), driver installation, and system configuration. It minimizes root exposure through specific subprocess calls without shell interpretation.

### Security Controls

| Control | Implementation |
|---------|---------------|
| **No shell injection** | All subprocess calls use list form, never `shell=True` |
| **No code injection** | No `eval()` or `exec()` in Python, no `eval` in bash |
| **Bounded network reads** | All `response.read()` limited to 1MB (`MAX_RESPONSE_BYTES`) |
| **Secure temp files** | `tempfile.mkdtemp()` with `try/finally` cleanup |
| **Specific exceptions** | No bare `except:` — all handlers catch specific types |
| **Download verification** | GE-Proton uses SHA512 checksum, self-update uses py_compile |
| **Atomic file writes** | State/manifest files use `os.replace()` pattern |
| **No hardcoded secrets** | No passwords, tokens, or API keys in source |
| **Explicit encoding** | All `open()` calls specify `encoding='utf-8'` |
| **Race condition prevention** | `try/except FileNotFoundError` instead of check-then-act |

### Security Audit (v3.0.0)

A comprehensive security audit was conducted with the following results:

| Severity | Count | Status |
|----------|-------|--------|
| CRITICAL | 0 | PASS |
| HIGH | 1 | Fixed (json.JSONDecodeError handler) |
| MEDIUM | 10 | 7 fixed, 3 deferred to structural improvements |
| LOW | 14 | 3 fixed, remainder informational |

Standards applied: OWASP CRG, NIST SP 800-218 (SSDF), CWE/SANS Top 25, SEI CERT.

Full audit report: `tasks/audit_report.md`

### Automated Security Testing

The CI/CD pipeline includes 24 security-focused tests that verify:

- No `shell=True` in subprocess calls (CWE-78)
- No `eval`/`exec` in Python or bash (CWE-95)
- No hardcoded secrets (CWE-798)
- No hardcoded `/tmp/` paths (CWE-377)
- All `response.read()` calls bounded (CWE-400)
- No TOCTOU check-then-remove patterns (CWE-367)
- No bare `except:` handlers (CWE-755)
- Valid Python syntax (py_compile)
- Valid bash syntax (bash -n)
- No known hallucinated patterns
- Correct GitHub URL
- Self-update validates syntax
- Self-update creates backup
- No curl-pipe-bash patterns
- Waydroid validates downloads
- GE-Proton uses SHA512 checksums
- Temp files use tempfile module
- Temp files have finally cleanup

### Security Changelog

| Version | Security Change |
|---------|----------------|
| 3.4.1 | 90-test suite with 24 security tests, CI/CD with security gates, pre-commit hooks |
| 3.0.0 | Bounded reads, secure tempfile, eval elimination, TOCTOU fixes, Python 3.12+ |
| 2.6.0 | Pre-install detection, Flatpak resolver, URL correction |
| 2.5.0 | Eliminated shell=True, specific exceptions, signal handlers, categorized timeouts |
| 2.4.0 | Self-update py_compile validation, atomic script replacement |
| 2.3.0 | Atomic manifest writes, GE-Proton SHA512 verification |
| 2.2.0 | Wine URL validation, network pre-check, package availability validation |

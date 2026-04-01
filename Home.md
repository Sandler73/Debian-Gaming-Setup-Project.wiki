<p align="center">
  <img src="https://raw.githubusercontent.com/Sandler73/Debian-Gaming-Setup-Project/main/assets/header-debian-gaming.png" 
       alt="Debian Gaming Setup Project" 
       width="50%" />
</p>


# Debian Gaming Setup Script

Welcome to the wiki for the **Debian Gaming Setup Script** — an open-source, single-file Python automation tool that transforms any Debian-based Linux distribution into a complete gaming environment.

## Quick Facts

| Property | Value |
|:---|:---|
| **Version** | 3.5.0 |
| **Language** | Python 3.12+ (zero external dependencies) |
| **License** | [MIT](https://github.com/Sandler73/Debian-Gaming-Setup-Project/blob/main/LICENSE) |
| **Script size** | ~5,800 lines |
| **Test suite** | 136 tests (100% critical method coverage) |
| **CI/CD** | 7 jobs, 43 steps |
| **Supported distros** | 10+ (Ubuntu, Debian, Mint, Pop!_OS, Zorin, Kali, and more) |
| **Repository** | [github.com/Sandler73/Debian-Gaming-Setup-Project](https://github.com/Sandler73/Debian-Gaming-Setup-Project) |

## What It Does

The script automates the complete setup of a gaming environment on Debian-based systems. In a single run, it can:

- **Detect** your GPU (NVIDIA, AMD, Intel) or virtual machine type and install appropriate drivers
- **Install** 8 gaming platforms (Steam, Lutris, Heroic, ProtonUp-Qt, SOBER, Waydroid, Discord, OBS)
- **Configure** compatibility layers (Wine, GE-Proton with SHA512 verification)
- **Optimize** performance (GameMode, MangoHud, vkBasalt, CPU governor tuning)
- **Generate** a performance launcher script (`~/launch-game.sh`) for optimized game launching
- **Track** every change for safe rollback or complete uninstall

## Getting Started

| Guide | Best For |
|:---|:---|
| **[Quick Start](Quick-Start)** | First-time users — download and run in 2 minutes |
| **[Setup Guide](Setup-Guide)** | Detailed installation, prerequisites, Makefile, development environment |
| **[Usage Guide](Usage-Guide)** | Complete CLI reference with all 43 flags and presets |

## Key Features

### Installation & Detection
- Automatic GPU detection (NVIDIA/AMD/Intel) with dynamic driver selection
- VM detection (VMware, VirtualBox, KVM, Hyper-V, Xen, Parallels) with guest tool installation
- 7-step codename resolution chain for any Debian/Ubuntu derivative
- Pre-install detection with version comparison before every install prompt

### Safety & Recovery
- **Rollback engine** — 7 action types tracked with LIFO reversal
- **Full uninstall** — Scans system for all gaming components regardless of when installed
- **Signal handling** — SIGTERM/SIGINT save state before exit
- **Atomic writes** — State and rollback files written via temp-file + `os.replace()`
- **Dry-run mode** — Preview all changes without executing anything

### Performance
- **Performance launcher** — `~/launch-game.sh` wraps games with CPU governor, GameMode, and MangoHud
- **Zero external Python dependencies** — standard library only
- **Categorized timeouts** — 6 levels from 5s (local ops) to 600s (system upgrades)

### Security
- No `shell=True` anywhere — all subprocess calls use list form
- No `eval()` or `exec()` in Python or bash
- Bounded network reads (1MB maximum)
- Secure temporary files via `tempfile.mkdtemp()` with `try/finally` cleanup
- SHA512 checksum verification for GE-Proton downloads
- `py_compile` validation before self-update script replacement

## Wiki Navigation

### User Guides
| Page | Description |
|:---|:---|
| [Quick Start](Quick-Start) | Download, first run, presets, verify |
| [Setup Guide](Setup-Guide) | Requirements, installation, Makefile, dev environment, project structure |
| [Usage Guide](Usage-Guide) | All CLI flags, presets, usage examples, automation |
| [Launcher Guide](Launcher-Guide) | Performance launcher creation, features, configuration, troubleshooting |
| [Configuration Reference](Configuration-Reference) | All 43 CLI flags, InstallationConfig fields, environment variables, file locations |
| [Troubleshooting Guide](Troubleshooting-Guide) | Common issues, error messages, driver problems, log analysis |
| [FAQ](Frequently-Asked-Questions) | Quick answers to common questions |

### Technical
| Page | Description |
|:---|:---|
| [Architecture and Design](Architecture-and-Design) | Class structure, method map, data flow, design decisions |
| [Security Policy](Security-Policy) | Threat model, security controls, vulnerability reporting |
| [Development Guide](Development-Guide) | Code standards, testing, CI/CD, release process |
| [Contributing](Contributing) | How to contribute, PR process, governance |

### Project
| Page | Description |
|:---|:---|
| [Changelog](Changelog) | Version history from v1.0 to current |

## Documentation

Full documentation is also available in the repository:

| Document | Path |
|:---|:---|
| README | [`docs/README.md`](https://github.com/Sandler73/Debian-Gaming-Setup-Project/blob/main/docs/README.md) |
| Quick Start | [`docs/Quick_Start.md`](https://github.com/Sandler73/Debian-Gaming-Setup-Project/blob/main/docs/Quick_Start.md) |
| Usage Guide | [`docs/Usage_Guide.md`](https://github.com/Sandler73/Debian-Gaming-Setup-Project/blob/main/docs/Usage_Guide.md) |
| FAQ | [`docs/FAQ.md`](https://github.com/Sandler73/Debian-Gaming-Setup-Project/blob/main/docs/FAQ.md) |
| Launcher Guide | [`docs/LAUNCHER_GUIDE.md`](https://github.com/Sandler73/Debian-Gaming-Setup-Project/blob/main/docs/LAUNCHER_GUIDE.md) |
| Security | [`docs/SECURITY.md`](https://github.com/Sandler73/Debian-Gaming-Setup-Project/blob/main/docs/SECURITY.md) |
| Changelog | [`docs/CHANGELOG.md`](https://github.com/Sandler73/Debian-Gaming-Setup-Project/blob/main/docs/CHANGELOG.md) |

## Support

- **[Report a Bug](https://github.com/Sandler73/Debian-Gaming-Setup-Project/issues/new?template=bug_report.yml)**
- **[Request a Feature](https://github.com/Sandler73/Debian-Gaming-Setup-Project/issues/new?template=feature_request.yml)**
- **[Security Issue](https://github.com/Sandler73/Debian-Gaming-Setup-Project/security/advisories/new)** (private)
- **[GitHub Discussions](https://github.com/Sandler73/Debian-Gaming-Setup-Project/discussions)**
- **[Sponsor](https://github.com/sponsors/Sandler73)**
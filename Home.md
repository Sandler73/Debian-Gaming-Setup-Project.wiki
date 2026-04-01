<p align="center">
  <img src="[assets/header-debian-gaming.png](https://github.com/Sandler73/Debian-Gaming-Setup-Project/blob/main/assets/header-debian-gaming.png)" alt="Debian Gaming Setup Project" width="50%" />
</p>


# Debian Gaming Setup Script — Wiki

Welcome to the official wiki for the **Debian Gaming Setup Script**, a comprehensive automation tool that transforms Debian-based Linux distributions into fully equipped gaming systems.

## About the Project

| | |
|---|---|
| **Version** | 3.4.1 |
| **Python** | 3.12+ required |
| **License** | MIT |
| **Tests** | 90 automated (unit, integration, security, host safety) |
| **CI/CD** | GitHub Actions (lint → test → security → release) |
| **Repository** | [github.com/Sandler73/Debian-Gaming-Setup-Project](https://github.com/Sandler73/Debian-Gaming-Setup-Project) |

## What It Does

With a single command, this script installs and configures:

- **GPU Drivers** — NVIDIA (auto-detected), AMD (Vulkan + Mesa), Intel (Arc support), VM guest tools
- **Gaming Platforms** — Steam, Lutris, Heroic Games Launcher, ProtonUp-Qt, SOBER (Roblox), Waydroid (Android)
- **Compatibility Layers** — Wine/Proton with WineHQ validation, GE-Proton with SHA512 verification
- **Performance Tools** — GameMode, MangoHud, Goverlay, vkBasalt, GreenWithEnvy
- **System Optimizations** — CPU governor tuning, sysctl tweaks, 32-bit support

## Quick Navigation

| Page | Description |
|------|-------------|
| [Quick Start](Quick-Start) | Get gaming in under 30 minutes |
| [Usage Guide](Usage-Guide) | Complete reference for all features and options |
| [Configuration Reference](Configuration-Reference) | All CLI flags, presets, and environment variables |
| [Architecture and Design](Architecture-and-Design) | System design, class structure, and data flow |
| [Security Policy](Security-Policy) | Security model, vulnerability reporting, audit results |
| [FAQ](Frequently-Asked-Questions) | 50+ answers across 12 categories |
| [Troubleshooting Guide](Troubleshooting-Guide) | Common issues and solutions |
| [Development Guide](Development-Guide) | Setup, testing, CI/CD, and coding patterns |
| [Contributing](Contributing) | How to contribute, code standards, PR process |
| [Changelog](Changelog) | Version history from v1.0 to v3.4.1 |

## Getting Started

```bash
# Download
wget https://raw.githubusercontent.com/Sandler73/Debian-Gaming-Setup-Project/main/debian_gaming_setup.py

# Run (interactive mode)
sudo python3 debian_gaming_setup.py

# Run (automated with preset)
sudo python3 debian_gaming_setup.py --preset standard -y
```

See the [Quick Start](Quick-Start) guide for detailed first-run instructions.

# Quick Start

Get up and running in under 5 minutes. This guide covers download, system validation, your first installation, and verification.

## Table of Contents

- [Prerequisites](#prerequisites)
- [Download](#download)
- [Validate Your System](#validate-your-system)
- [Preview Mode (Dry Run)](#preview-mode-dry-run)
- [Interactive Installation](#interactive-installation)
- [Preset Installation (Recommended)](#preset-installation-recommended)
- [What Happens During Installation](#what-happens-during-installation)
- [After Installation](#after-installation)
- [Verify Installation](#verify-installation)
- [Next Steps](#next-steps)
- [Common First-Run Issues](#common-first-run-issues)

---

## Prerequisites

Before running the script, ensure you have:

| Requirement | How to Check | Expected Result |
|:---|:---|:---|
| Debian-based OS | `cat /etc/os-release` | Ubuntu, Mint, Debian, Pop!_OS, Zorin, Kali, etc. |
| Python 3.12+ | `python3 --version` | `Python 3.12.x` or newer |
| Root/sudo access | `sudo whoami` | `root` |
| Internet connection | `ping -c 1 google.com` | Replies received |
| 5+ GB free disk | `df -h /` | 5 GB+ available |
| x86_64 architecture | `uname -m` | `x86_64` |

---

## Download

### One-Line Download

```bash
wget https://raw.githubusercontent.com/Sandler73/Debian-Gaming-Setup-Project/main/debian_gaming_setup.py
```

### Verify the Download

```bash
# Syntax check — should produce no output
python3 -m py_compile debian_gaming_setup.py

# Version check
grep SCRIPT_VERSION debian_gaming_setup.py | head -1
```

---

## Validate Your System

Before installing anything, verify your system meets all requirements:

```bash
sudo python3 debian_gaming_setup.py --check-requirements
```

This checks:
- Python version (3.12+ required)
- CPU architecture (x86_64 required)
- Available disk space (5 GB+ required)
- Root/sudo access
- Network connectivity (HTTP probe to Ubuntu archive)
- dpkg lock availability (no other package managers running)

If all checks pass, you'll see a green summary. Fix any red items before proceeding.

---

## Preview Mode (Dry Run)

See exactly what the script would do without making any changes:

```bash
# Preview with a preset
sudo python3 debian_gaming_setup.py --preset standard --dry-run

# Preview specific components
sudo python3 debian_gaming_setup.py --steam --nvidia --gamemode --dry-run
```

In dry-run mode:
- Every command is logged but NOT executed
- Every prompt auto-confirms
- No packages installed, no files created, no repos added
- You see the complete execution flow

This is strongly recommended for first-time users.

---

## Interactive Installation

The simplest way to install — the script asks about each component:

```bash
sudo python3 debian_gaming_setup.py
```

The script will:

1. **Validate** your system (Python, architecture, disk, network)
2. **Detect** your OS (distribution, version, family, codename)
3. **Detect** your GPU (NVIDIA, AMD, Intel) or VM type
4. **Ask** about each component category with version information
5. **Install** only what you confirm
6. **Verify** everything with a post-install health check
7. **Display** a summary of what was installed

At each prompt, you'll see:
```
✓ Steam installed (1.0.0.78, APT) — Up to date
Reinstall/update Steam? (y/n):
```

Or if not installed:
```
Steam not installed (available: 1.0.0.78, APT)
Install Steam? (y/n):
```

---

## Preset Installation (Recommended)

Presets are pre-configured component sets for common use cases:

### Minimal (GPU + Steam + Essentials)

```bash
sudo python3 debian_gaming_setup.py --preset minimal -y
```

Installs: GPU drivers (auto-detected), Steam, essential build packages, 32-bit libraries.

### Standard (Recommended for Most Users)

```bash
sudo python3 debian_gaming_setup.py --preset standard -y
```

Adds to minimal: Lutris, Wine Staging, GE-Proton (with SHA512 verification), GameMode, MangoHud, multimedia codecs, performance launcher.

### Complete (Everything)

```bash
sudo python3 debian_gaming_setup.py --preset complete -y
```

Adds to standard: Heroic, ProtonUp-Qt, Goverlay, vkBasalt, Waydroid, SOBER, Discord, Mumble, mod managers, system optimizations.

### Streaming

```bash
sudo python3 debian_gaming_setup.py --preset streaming -y
```

Focused set: Steam, MangoHud, GameMode, Discord, system optimizations.

The `-y` flag auto-confirms all prompts. Remove it for interactive confirmation.

---

## What Happens During Installation

A standard preset installation performs these steps in order:

| Step | What Happens | Time |
|:---|:---|:---|
| System validation | Checks Python, arch, disk, network | 2-5s |
| OS detection | Reads `/etc/os-release`, detects distro family | 1s |
| GPU detection | Runs `lspci`, identifies GPU vendor and model | 1-2s |
| VM detection | Runs `systemd-detect-virt`, checks dmesg | 1s |
| System update | `apt-get update && upgrade` | 30-120s |
| 32-bit support | `dpkg --add-architecture i386` | 2s |
| GPU drivers | Install vendor-specific driver packages | 30-60s |
| Essential packages | Build tools, dev libraries, utilities | 15-30s |
| Codecs | Multimedia codec packages | 10-20s |
| Steam | Steam client via APT | 15-30s |
| Lutris | Lutris (APT or Flatpak) | 10-20s |
| Wine Staging | WineHQ repository + packages | 30-60s |
| GE-Proton | GitHub download + SHA512 verification | 15-30s |
| GameMode | GameMode + 32-bit library | 10s |
| MangoHud | MangoHud + config file | 10s |
| Performance launcher | Generate `~/launch-game.sh` + MangoHud config | 2s |
| Health check | Verify all packages, binaries, Flatpaks | 5s |
| Summary | Display installed components | 1s |

**Total time: 3-8 minutes** (depends on internet speed and number of packages)

---

## After Installation

### Reboot

A reboot is required for GPU drivers to load:

```bash
sudo reboot
```

### Verify GPU Driver

After reboot:

```bash
# NVIDIA
nvidia-smi

# AMD
glxinfo | grep "OpenGL renderer"
# Should show your AMD GPU model, NOT "llvmpipe"

# Intel
glxinfo | grep "OpenGL renderer"
# Should show Intel GPU model
```

### Launch Steam

```bash
steam
```

First launch downloads Steam updates. Then: Settings → Compatibility → Enable Steam Play for all titles → Select Proton version.

### Use the Performance Launcher

```bash
# Launch Steam with CPU governor + GameMode + MangoHud
~/launch-game.sh steam

# Launch Lutris
~/launch-game.sh lutris

# See all options
~/launch-game.sh --help
```

---

## Verify Installation

### Quick Health Check

```bash
# Check key binaries
which steam lutris wine mangohud gamemoded
```

### Full Health Check

```bash
sudo python3 debian_gaming_setup.py --check-requirements
```

### Review Logs

```bash
# Latest session log
ls -t ~/gaming_setup_logs/gaming_setup_*.log | head -1 | xargs cat

# Search for errors
grep ERROR ~/gaming_setup_logs/gaming_setup_*.log
```

---

## Next Steps

| What to Do | Guide |
|:---|:---|
| Learn all CLI options | [Usage Guide](Usage-Guide) |
| Configure the performance launcher | [Launcher Guide](Launcher-Guide) |
| Understand the architecture | [Architecture and Design](Architecture-and-Design) |
| Set up for development | [Setup Guide](Setup-Guide) |
| Troubleshoot issues | [Troubleshooting Guide](Troubleshooting-Guide) |

---

## Common First-Run Issues

### "Python 3.12 not found"

Ubuntu 22.04 ships with Python 3.10. Install 3.12+:
```bash
sudo add-apt-repository ppa:deadsnakes/ppa
sudo apt-get update
sudo apt-get install python3.12
sudo python3.12 debian_gaming_setup.py
```

### "dpkg lock" errors

Another package manager is running. Wait for it to finish or check:
```bash
ps aux | grep -E 'apt|dpkg'
```

### "E: Unable to locate package"

Run `sudo apt-get update` first. The script checks availability before installing and skips unavailable packages.

### NVIDIA driver installation hangs

Ensure Secure Boot is disabled in BIOS. NVIDIA proprietary drivers are not signed by default.

### Script exits immediately

Check the log file for the error:
```bash
cat ~/gaming_setup_logs/gaming_setup_*.log | tail -20
```

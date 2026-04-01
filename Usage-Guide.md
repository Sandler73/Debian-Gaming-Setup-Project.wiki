# Usage Guide

Complete reference for all features and operating modes of the Debian Gaming Setup Script.

## Operating Modes

### Interactive Mode (Default)

Run with no arguments to use the guided interactive installer:

```bash
sudo python3 debian_gaming_setup.py
```

The script detects your system, GPU, and VM status, then prompts for each component. Answer `y` or `n` at each step.

### Targeted Mode

Specify exactly what to install via CLI flags:

```bash
sudo python3 debian_gaming_setup.py --nvidia --steam --lutris --mangohud
```

Only the specified components are installed — no prompts for unspecified items.

### Preset Mode

Apply a predefined configuration:

```bash
sudo python3 debian_gaming_setup.py --preset standard -y
```

See [Configuration Reference](Configuration-Reference) for preset details.

### Dry Run Mode

Preview what would happen without making any changes:

```bash
sudo python3 debian_gaming_setup.py --preset complete --dry-run
```

All actions are logged with `[DRY RUN]` prefix. No packages are installed, no files are created.

### Update Mode

Update all previously installed gaming components:

```bash
sudo python3 debian_gaming_setup.py --update
```

Checks APT packages, Flatpak apps, and GE-Proton for available updates.

### Self-Update Mode

Check for newer versions of the script itself:

```bash
sudo python3 debian_gaming_setup.py --self-update
```

Downloads, validates (py_compile), backs up the current version, and replaces.

### Rollback Mode

Reverse all changes from the last installation:

```bash
# Preview what would be undone
sudo python3 debian_gaming_setup.py --rollback --dry-run

# Execute rollback
sudo python3 debian_gaming_setup.py --rollback
```

The rollback engine processes actions in LIFO order (repos removed before packages that came from them).

### Uninstall Mode

For complete removal of all gaming components (not just the last session):

```bash
sudo python3 debian_gaming_setup.py --uninstall
```

The uninstall mode scans for all known gaming components (APT packages, Flatpak apps, GE-Proton versions, config files), displays a categorized inventory with versions, then removes in reverse dependency order after confirmation. This differs from `--rollback` which only undoes the most recent session.

## Installation Workflow

When running a full installation, the script executes in this order:

1. **System Detection** — OS, GPU, VM, desktop environment, codename resolution
2. **Pre-Checks** — Disk space, RAM, architecture, network, dpkg lock
3. **System Update** — `apt-get update && upgrade`
4. **32-bit Support** — Enables `i386` architecture if needed
5. **Essential Packages** — Core dependencies for gaming
6. **GPU Drivers** — NVIDIA, AMD, or Intel (auto-detected or specified)
7. **VM Tools** — Guest tools for VMware, VirtualBox, KVM, Hyper-V, Xen
8. **Codecs** — Multimedia codecs (ubuntu-restricted-extras equivalent)
9. **Gaming Platforms** — Steam, Lutris, Heroic, ProtonUp-Qt, SOBER, Waydroid
10. **Wine & Proton** — Wine staging, GE-Proton with checksum verification
11. **Performance Tools** — GameMode, MangoHud, Goverlay, vkBasalt, GWE
12. **System Optimizations** — sysctl tuning, vm.max_map_count
13. **Performance Launcher** — Generates `~/launch-game.sh`
14. **Health Check** — Verifies all installed components
15. **Summary** — Shows what was installed and next steps

## The Performance Launcher

The script generates `~/launch-game.sh`, a 250-line bash wrapper that:

- Detects and enables GameMode (if library is available)
- Enables MangoHud via `MANGOHUD=1` environment variable
- Sets CPU governor to "performance" for the game session
- Restores CPU governor on exit
- Resolves Flatpak apps automatically (Lutris, Heroic, Discord)
- Provides `--help` documentation

### Usage

```bash
~/launch-game.sh steam              # Launch Steam with optimizations
~/launch-game.sh lutris             # Auto-resolves to Flatpak if needed
~/launch-game.sh heroic             # Auto-resolves to Flatpak if needed
~/launch-game.sh /path/to/game      # Any executable
~/launch-game.sh --help             # Show documentation
```

### Steam Launch Options

For per-game configuration in Steam, use Launch Options:

```
MANGOHUD=1 gamemoderun %command%
```

See [LAUNCHER_GUIDE.md](https://github.com/Sandler73/Debian-Gaming-Setup-Project/blob/main/docs/LAUNCHER_GUIDE.md) for the complete launcher documentation.

## System Requirements

| Requirement | Minimum | Recommended |
|------------|---------|-------------|
| Distribution | Any Debian-based | Ubuntu 24.04 LTS |
| Python | 3.12+ | 3.12+ |
| Disk Space | 5 GB free | 10+ GB free |
| RAM | 2 GB | 4+ GB |
| Architecture | x86_64 | x86_64 |
| Network | Required | Required |
| Privileges | Root/sudo | Root/sudo |

Verify your system:

```bash
sudo python3 debian_gaming_setup.py --check-requirements
```

## Supported Distributions

Tested and supported through the dynamic codename resolution chain:

- Ubuntu 20.04, 22.04, 24.04
- Linux Mint 20.x, 21.x, 22.x (including LMDE)
- Pop!_OS 22.04, 24.04
- Debian 11 (Bullseye), 12 (Bookworm)
- Kali Linux (rolling)
- Elementary OS
- Zorin OS
- KDE neon

Other Debian derivatives should work via the ID_LIKE fallback chain.

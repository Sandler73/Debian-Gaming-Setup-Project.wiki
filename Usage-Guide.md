# Usage Guide

Complete reference for every execution mode, CLI flag, combination, and automation pattern.

## Table of Contents

- [Execution Modes](#execution-modes)
- [Interactive Mode](#interactive-mode)
- [Automated Mode](#automated-mode)
- [Dry-Run Mode](#dry-run-mode)
- [Preset Mode](#preset-mode)
- [Maintenance Modes](#maintenance-modes)
- [CLI Flag Reference](#cli-flag-reference)
- [Flag Combinations](#flag-combinations)
- [Usage Examples by Scenario](#usage-examples-by-scenario)
- [Exit Codes](#exit-codes)
- [Combining Flags and Presets](#combining-flags-and-presets)
- [Scripting and Automation](#scripting-and-automation)

---

## Execution Modes

The script operates in one of five modes depending on flags:

| Mode | Trigger | Description |
|:---|:---|:---|
| **Interactive** | No install flags | Prompts for each component |
| **Automated** | Install flags + `-y` | Installs specified components, no prompts |
| **Dry-run** | `--dry-run` | Previews without executing |
| **Preset** | `--preset <name>` | Pre-configured component sets |
| **Maintenance** | `--update`, `--rollback`, `--uninstall`, `--self-update` | System maintenance operations |

---

## Interactive Mode

When no install flags are specified, the script enters interactive mode and prompts for each component:

```bash
sudo python3 debian_gaming_setup.py
```

The interactive flow:

1. System validation and detection complete automatically
2. GPU driver installation is prompted based on detected hardware
3. Each component category is offered with version information
4. You answer `y` or `n` for each prompt
5. Post-install verification runs automatically

Every prompt shows:
- Whether the component is already installed
- Current installed version (APT or Flatpak)
- Available version from repositories
- Whether an update is available

---

## Automated Mode

Specify exactly what to install and auto-confirm:

```bash
sudo python3 debian_gaming_setup.py --steam --nvidia --gamemode --mangohud -y
```

The `-y` (or `--yes`) flag auto-confirms all prompts. Only the specified components are installed.

### All-Platforms Shortcut

Install all gaming platforms at once:

```bash
sudo python3 debian_gaming_setup.py --all-platforms -y
```

This activates: `--steam`, `--lutris`, `--heroic`, `--protonup`.

---

## Dry-Run Mode

Preview all operations without executing:

```bash
sudo python3 debian_gaming_setup.py --preset complete --dry-run
```

In dry-run mode:
- All `run_command()` calls log the command but skip execution
- All `confirm()` prompts return `True` automatically
- No files are written, no packages installed, no repos added
- Checksum verification is skipped (file doesn't exist since wget didn't run)
- The full execution path is displayed for review

---

## Preset Mode

Four presets provide common configurations:

```bash
# Minimal: GPU + Steam + essentials
sudo python3 debian_gaming_setup.py --preset minimal -y

# Standard: Gaming essentials (most users)
sudo python3 debian_gaming_setup.py --preset standard -y

# Complete: Everything
sudo python3 debian_gaming_setup.py --preset complete -y

# Streaming: Stream-focused
sudo python3 debian_gaming_setup.py --preset streaming -y
```

See [Configuration Reference](Configuration-Reference#presets) for the full preset component matrix.

---

## Maintenance Modes

### Update All Components

```bash
sudo python3 debian_gaming_setup.py --update
```

Checks and updates: APT packages, Flatpak applications, GE-Proton versions. Only updates components that were previously installed.

### Rollback Last Session

```bash
# Preview
sudo python3 debian_gaming_setup.py --rollback --dry-run

# Execute
sudo python3 debian_gaming_setup.py --rollback
```

Processes actions in LIFO order: removes packages, restores files, cleans repos.

### Full Uninstall

```bash
sudo python3 debian_gaming_setup.py --uninstall
```

Scans the entire system for all known gaming components (regardless of when they were installed), displays a categorized inventory, and removes them in reverse dependency order.

### Self-Update

```bash
sudo python3 debian_gaming_setup.py --self-update
```

Queries the GitHub API for newer versions, downloads the new script, validates with `py_compile`, creates a backup, and atomically replaces via `os.replace()`.

### Check Requirements Only

```bash
sudo python3 debian_gaming_setup.py --check-requirements
```

Validates system requirements without installing anything.

### Cleanup

```bash
sudo python3 debian_gaming_setup.py --cleanup
```

Cleans APT package cache, removes orphaned packages, fixes broken repos.

---

## CLI Flag Reference

All 45 flags organized by category. See [Configuration Reference](Configuration-Reference) for full details.

### Quick Reference Table

```
GENERAL:        --dry-run  --yes/-y  --verbose  --skip-update  --no-backup
GPU/DRIVERS:    --nvidia  --amd  --intel  --vm-tools
PLATFORMS:      --steam  --lutris  --heroic  --protonup  --sober  --waydroid  --all-platforms
COMPATIBILITY:  --wine  --winetricks  --ge-proton  --dxvk  --vkd3d
PERFORMANCE:    --gamemode  --mangohud  --goverlay  --gwe  --vkbasalt  --reshade  --optimize  --launcher
COMMUNICATION:  --discord  --obs  --mumble  --teamspeak  --controllers  --mod-managers
SYSTEM:         --essential  --codecs  --custom-kernel
MAINTENANCE:    --update  --rollback  --uninstall  --self-update  --check-requirements  --cleanup
PRESETS:        --preset minimal|standard|complete|streaming
```

---

## Flag Combinations

### NVIDIA Gaming PC (Maximum)

```bash
sudo python3 debian_gaming_setup.py -y \
    --nvidia --all-platforms --sober --wine --ge-proton \
    --gamemode --mangohud --gwe --vkbasalt \
    --discord --obs --mod-managers --controllers \
    --essential --codecs --optimize --launcher
```

### AMD Gaming PC

```bash
sudo python3 debian_gaming_setup.py -y \
    --amd --all-platforms --wine --ge-proton \
    --gamemode --mangohud --vkbasalt \
    --discord --controllers --essential --codecs --optimize
```

### Intel Laptop (Battery-Conscious)

```bash
sudo python3 debian_gaming_setup.py -y \
    --intel --steam --lutris --wine \
    --gamemode --essential --codecs
```

### VM Guest (VirtualBox)

```bash
sudo python3 debian_gaming_setup.py -y \
    --vm-tools --steam --essential
```

### Retro Gaming (Wine Focus)

```bash
sudo python3 debian_gaming_setup.py -y \
    --wine --winetricks --ge-proton --dxvk --vkd3d \
    --lutris --essential --codecs
```

### Communication Only

```bash
sudo python3 debian_gaming_setup.py -y \
    --discord --obs --mumble
```

---

## Usage Examples by Scenario

### "I just want to play Steam games"

```bash
sudo python3 debian_gaming_setup.py --preset minimal -y
sudo reboot
steam
```

### "I want the best gaming setup possible"

```bash
sudo python3 debian_gaming_setup.py --preset complete -y
sudo reboot
~/launch-game.sh steam
```

### "I want to test before I commit"

```bash
sudo python3 debian_gaming_setup.py --preset standard --dry-run
# Review output, then:
sudo python3 debian_gaming_setup.py --preset standard -y
```

### "I need to undo what I just did"

```bash
sudo python3 debian_gaming_setup.py --rollback --dry-run
# If it looks right:
sudo python3 debian_gaming_setup.py --rollback
```

### "I want to remove everything gaming-related"

```bash
sudo python3 debian_gaming_setup.py --uninstall
```

### "I want to update all my gaming software"

```bash
sudo python3 debian_gaming_setup.py --update
```

### "I want to add Heroic to my existing setup"

```bash
sudo python3 debian_gaming_setup.py --heroic -y
```

---

## Exit Codes

| Code | Meaning |
|:---|:---|
| `0` | Success |
| `1` | Error (check logs) |
| `130` | Interrupted by user (Ctrl+C) |

---

## Combining Flags and Presets

Presets set a base configuration. Individual flags can extend it:

```bash
# Standard preset + add Discord and OBS
sudo python3 debian_gaming_setup.py --preset standard --discord --obs -y

# Minimal preset + add Wine and GE-Proton
sudo python3 debian_gaming_setup.py --preset minimal --wine --ge-proton -y
```

Individual flags always take effect in addition to the preset.

---

## Scripting and Automation

### Non-Interactive Automation

```bash
#!/bin/bash
sudo python3 debian_gaming_setup.py --preset standard -y 2>&1 | tee gaming_setup_output.log
echo "Exit code: $?"
```

### Conditional Installation

```bash
#!/bin/bash
# Only install if not already present
if ! command -v steam &>/dev/null; then
    sudo python3 debian_gaming_setup.py --steam -y
fi
```

### Scheduled Updates

```bash
# crontab: weekly gaming component update
0 3 * * 0 sudo python3 /path/to/debian_gaming_setup.py --update 2>&1 >> /var/log/gaming_update.log
```

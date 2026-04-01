# Configuration Reference

Complete reference for all CLI flags, presets, environment variables, and configuration files.

## CLI Flags

### Script Behavior

| Flag | Short | Description |
|------|-------|-------------|
| `--dry-run` | | Preview all actions without making changes |
| `--yes` | `-y` | Auto-accept all prompts (non-interactive mode) |
| `--verbose` | | Enable verbose output |
| `--preset NAME` | | Apply a configuration preset (see below) |
| `--rollback` | | Reverse all changes from the last installation |
| `--uninstall` | | Full removal of all gaming components installed by script |
| `--update` | | Update all installed gaming components |
| `--self-update` | | Check for and install newer script versions |
| `--check-requirements` | | Validate system prerequisites and exit |

### GPU Drivers

| Flag | Description |
|------|-------------|
| `--nvidia` | Install NVIDIA drivers (auto-detected version) |
| `--amd` | Install AMD GPU drivers with Vulkan support |
| `--intel` | Install Intel GPU drivers with Arc support |
| `--vm-tools` | Install virtual machine guest tools |

### Gaming Platforms

| Flag | Description |
|------|-------------|
| `--steam` | Install Steam (native .deb) |
| `--lutris` | Install Lutris (APT or Flatpak) |
| `--heroic` | Install Heroic Games Launcher (Flatpak) |
| `--protonup` | Install ProtonUp-Qt for Proton management |
| `--sober` | Install SOBER (Roblox for Linux) |
| `--waydroid` | Install Waydroid (Android on Linux) |
| `--all-platforms` | Install all gaming platforms |

### Compatibility Layers

| Flag | Description |
|------|-------------|
| `--wine` | Install Wine staging from WineHQ |
| `--ge-proton` | Install latest GE-Proton with SHA512 verification |

### Performance Tools

| Flag | Description |
|------|-------------|
| `--mangohud` | Install MangoHud (FPS/performance overlay) |
| `--gamemode` | Install GameMode (CPU/GPU optimization) |
| `--goverlay` | Install Goverlay (MangoHud GUI configurator) |
| `--vkbasalt` | Install vkBasalt (Vulkan post-processing) |
| `--gwe` | Install GreenWithEnvy (NVIDIA fan/clock control) |
| `--optimize` | Apply system optimizations (sysctl, vm.max_map_count) |

### System Components

| Flag | Description |
|------|-------------|
| `--essentials` | Install essential gaming dependencies |
| `--codecs` | Install multimedia codecs (ubuntu-restricted-extras) |
| `--32bit` | Enable 32-bit architecture support |
| `--mumble` | Install Mumble voice chat |
| `--discord` | Install Discord |
| `--mod-managers` | Install r2modman mod manager |

## Presets

Presets set multiple flags at once. Flags you explicitly set on the command line take priority.

### `--preset minimal`
Steam, auto-detected GPU drivers, essential packages, 32-bit support.

### `--preset standard`
Everything in minimal, plus Lutris, Wine, GameMode, MangoHud, GE-Proton, codecs.

### `--preset complete`
Everything in standard, plus Heroic, ProtonUp-Qt, Goverlay, vkBasalt, Waydroid, SOBER, Discord, Mumble, mod managers, system optimizations.

### `--preset streaming`
Focused on streaming: Steam, MangoHud, GameMode, Discord, system optimizations.

## Environment Variables

These environment variables affect script behavior:

| Variable | Description |
|----------|-------------|
| `SUDO_USER` | Used to determine the real user (not root) for file ownership |
| `HOME` | Fallback home directory if SUDO_USER resolution fails |
| `DEBIAN_FRONTEND` | Set to `noninteractive` by run_command for apt operations |

## Generated Configuration Files

The script creates these files during installation:

| File | Created By | Purpose |
|------|-----------|---------|
| `~/launch-game.sh` | `create_performance_script()` | Performance launcher for games |
| `~/.config/MangoHud/MangoHud.conf` | `create_performance_script()` | MangoHud overlay configuration |
| `~/.config/vkBasalt/vkBasalt.conf` | `install_vkbasalt()` | vkBasalt post-processing config |

## State Files

| File | Purpose |
|------|---------|
| `~/gaming_setup_logs/installation_state.json` | Tracks what was installed, session info |
| `~/gaming_setup_logs/rollback_manifest.json` | Records all actions for rollback capability |
| `~/gaming_setup_logs/gaming_setup_*.log` | Per-session log files |

## Timeout Constants

All subprocess operations have categorized timeouts:

| Constant | Value | Used For |
|----------|-------|----------|
| `TIMEOUT_QUICK` | 5s | Local operations (lspci, dpkg, dmesg) |
| `TIMEOUT_NETWORK` | 10s | Network connectivity probes |
| `TIMEOUT_API` | 15s | GitHub/remote API calls |
| `TIMEOUT_DOWNLOAD` | 120s | File downloads (wget) |
| `TIMEOUT_INSTALL` | 300s | Package installations (apt-get install) |
| `TIMEOUT_UPDATE` | 600s | Full system updates (apt-get upgrade) |

## Usage Examples

```bash
# Preview a complete installation
sudo python3 debian_gaming_setup.py --preset complete --dry-run

# Automated NVIDIA gaming setup
sudo python3 debian_gaming_setup.py -y --nvidia --steam --lutris --mangohud --gamemode

# AMD setup with everything
sudo python3 debian_gaming_setup.py -y --amd --preset complete

# Update all components
sudo python3 debian_gaming_setup.py --update

# Rollback with preview
sudo python3 debian_gaming_setup.py --rollback --dry-run
```

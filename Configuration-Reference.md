# Configuration Reference

Complete reference for all CLI flags, configuration presets, environment variables, file locations, and timeout constants.

## Table of Contents

- [CLI Flags](#cli-flags)
- [Presets](#presets)
- [InstallationConfig Dataclass](#installationconfig-dataclass)
- [Timeout Constants](#timeout-constants)
- [Environment Variables](#environment-variables)
- [File Locations](#file-locations)
- [Rollback Action Types](#rollback-action-types)

---

## CLI Flags

The script accepts 45 CLI flags organized into 9 groups. All flags default to `False` (or `None` for `--preset`).

### General Options

| Flag | Short | Description |
|:---|:---:|:---|
| `--dry-run` | | Preview all operations without executing |
| `--yes` | `-y` | Auto-confirm all prompts |
| `--verbose` | | Enable verbose/debug output |
| `--skip-update` | | Skip the initial `apt-get update && upgrade` |
| `--no-backup` | | Skip backup creation before file modifications |

### GPU & Driver Options

| Flag | Description |
|:---|:---|
| `--nvidia` | Install NVIDIA proprietary drivers (auto-detects best version) |
| `--amd` | Install AMD Mesa/AMDGPU drivers and Vulkan support |
| `--intel` | Install Intel Mesa/i915 drivers with media acceleration |
| `--vm-tools` | Install guest tools for detected VM type |

### Gaming Platform Options

| Flag | Description |
|:---|:---|
| `--steam` | Install Steam client (native APT package) |
| `--lutris` | Install Lutris (APT or Flatpak) |
| `--heroic` | Install Heroic Games Launcher (Flatpak) |
| `--protonup` | Install ProtonUp-Qt (Flatpak) |
| `--sober` | Install SOBER — Roblox on Linux (Flatpak) |
| `--waydroid` | Install Waydroid — Android container for mobile games |
| `--all-platforms` | Enable all gaming platform flags at once |

### Compatibility Layer Options

| Flag | Description |
|:---|:---|
| `--wine` | Install Wine Staging from WineHQ (with codename validation) |
| `--winetricks` | Install Winetricks Wine helper |
| `--ge-proton` | Install GE-Proton (latest GitHub release with SHA512 verification) |
| `--dxvk` | Install DXVK (DirectX to Vulkan translation) |
| `--vkd3d` | Install VKD3D-Proton (DirectX 12 to Vulkan) |

### Performance Tool Options

| Flag | Description |
|:---|:---|
| `--gamemode` | Install GameMode (CPU/GPU optimization during gameplay) |
| `--mangohud` | Install MangoHud + MangoHud:i386 (FPS/performance overlay) |
| `--goverlay` | Install Goverlay (MangoHud GUI configurator) |
| `--gwe` | Install GreenWithEnvy (NVIDIA GPU fan/clock control, Flatpak) |
| `--vkbasalt` | Install vkBasalt (Vulkan post-processing) |
| `--reshade` | Install ReShade guidance and shader configuration |
| `--optimize` | Apply system-level performance optimizations (sysctl, I/O scheduler) |
| `--launcher` | Generate `~/launch-game.sh` performance launcher script |

### Communication & Utility Options

| Flag | Description |
|:---|:---|
| `--discord` | Install Discord (APT or Flatpak) |
| `--obs` | Install OBS Studio (APT or Flatpak) |
| `--mumble` | Install Mumble voice chat client |
| `--teamspeak` | Install TeamSpeak client |
| `--controllers` | Install controller/gamepad support (xboxdrv, antimicrox) |
| `--mod-managers` | Install mod managers (r2modman via Flatpak) |

### System Options

| Flag | Description |
|:---|:---|
| `--essential` | Install essential packages (build tools, libraries, utilities) |
| `--codecs` | Install multimedia codecs |
| `--custom-kernel` | Install custom/optimized kernel (Xanmod, Liquorix) |

### Maintenance Options

| Flag | Description |
|:---|:---|
| `--update` | Update all previously installed components |
| `--rollback` | Rollback the most recent installation session |
| `--uninstall` | Full uninstall — remove all gaming components |
| `--self-update` | Check GitHub for newer script version |
| `--check-requirements` | Validate system requirements without installing |
| `--cleanup` | Clean package cache and remove orphaned packages |

### Preset Option

| Flag | Values | Description |
|:---|:---|:---|
| `--preset` | `minimal`, `standard`, `complete`, `streaming` | Apply a predefined configuration preset |

---

## Presets

Presets set multiple flags simultaneously. Individual flags can be combined with presets.

| Preset | Flags Activated |
|:---|:---|
| `minimal` | `--steam`, `--essential`, GPU auto-detect, 32-bit libs |
| `standard` | Minimal + `--lutris`, `--wine`, `--ge-proton`, `--gamemode`, `--mangohud`, `--codecs`, `--launcher` |
| `complete` | Standard + `--heroic`, `--protonup`, `--goverlay`, `--vkbasalt`, `--waydroid`, `--sober`, `--discord`, `--mumble`, `--mod-managers`, `--optimize` |
| `streaming` | `--steam`, `--mangohud`, `--gamemode`, `--discord`, `--optimize` |

---

## InstallationConfig Dataclass

The `InstallationConfig` dataclass stores all 42 configuration fields (mapped from CLI flags):

```python
@dataclass
class InstallationConfig:
    install_steam: bool = False
    install_lutris: bool = False
    install_heroic: bool = False
    install_protonup: bool = False
    install_wine: bool = False
    install_winetricks: bool = False
    install_ge_proton: bool = False
    install_dxvk: bool = False
    install_vkd3d: bool = False
    install_gamemode: bool = False
    install_mangohud: bool = False
    install_goverlay: bool = False
    install_gwe: bool = False
    install_vkbasalt: bool = False
    install_reshade: bool = False
    install_discord: bool = False
    install_obs: bool = False
    install_mumble: bool = False
    install_teamspeak: bool = False
    install_sober: bool = False
    install_waydroid: bool = False
    install_controllers: bool = False
    install_mod_managers: bool = False
    install_nvidia: bool = False
    install_amd: bool = False
    install_intel: bool = False
    install_vm_tools: bool = False
    install_essential: bool = False
    install_codecs: bool = False
    install_custom_kernel: bool = False
    install_launcher: bool = False
    optimize_system: bool = False
    auto_yes: bool = False
    dry_run: bool = False
    verbose: bool = False
    skip_update: bool = False
    no_backup: bool = False
    preset: str | None = None
    update_mode: bool = False
    rollback_mode: bool = False
    uninstall_mode: bool = False
    self_update: bool = False
```

---

## Timeout Constants

All subprocess operations use categorized timeout constants to prevent hangs:

| Constant | Value | Usage |
|:---|:---:|:---|
| `TIMEOUT_QUICK` | 5 seconds | Local operations (dpkg, lspci, file checks) |
| `TIMEOUT_NETWORK` | 10 seconds | Network connectivity probes, HEAD requests |
| `TIMEOUT_API` | 15 seconds | GitHub API calls, Flatpak remote queries |
| `TIMEOUT_DOWNLOAD` | 120 seconds | File downloads (wget, GE-Proton tarball) |
| `TIMEOUT_INSTALL` | 300 seconds | Package installations (apt-get install) |
| `TIMEOUT_UPDATE` | 600 seconds | System upgrades (apt-get upgrade) |

The ordering is enforced: `QUICK < NETWORK < API < DOWNLOAD < INSTALL < UPDATE`.

---

## Environment Variables

| Variable | Used By | Description |
|:---|:---|:---|
| `SUDO_USER` | Script | Identifies the real (non-root) user |
| `HOME` | Script | Real user's home directory |
| `DEBIAN_FRONTEND` | `run_command()` | Set to `noninteractive` for all apt-get calls |
| `MANGOHUD` | Launcher | Set to `1` to enable MangoHud overlay |
| `MANGOHUD_CONFIG` | Launcher | Override MangoHud config file path |

---

## File Locations

| File | Path | Purpose |
|:---|:---|:---|
| Log files | `~/gaming_setup_logs/gaming_setup_YYYYMMDD_HHMMSS.log` | Per-session operation logs |
| State file | `~/gaming_setup_logs/installation_state.json` | Installed component inventory |
| Rollback manifest | `~/gaming_setup_logs/rollback_manifest.json` | Action history for rollback |
| Backup directory | `~/gaming_setup_backups/` | Pre-modification file backups |
| Performance launcher | `~/launch-game.sh` | GameMode + MangoHud + governor wrapper |
| MangoHud config | `~/.config/MangoHud/MangoHud.conf` | HUD overlay settings |
| vkBasalt config | `~/.config/vkBasalt/vkBasalt.conf` | Post-processing settings |

---

## Rollback Action Types

The rollback engine tracks 7 action types:

| Action Type | What's Tracked | Reversal |
|:---|:---|:---|
| `apt_install` | APT package installations | `apt-get remove` |
| `flatpak_install` | Flatpak app installations | `flatpak uninstall` |
| `repo_add` | Repository additions | Remove repo file + apt update |
| `file_create` | Files created by script | Remove file |
| `file_modify` | Files modified (backed up) | Restore from backup |
| `sysctl_write` | sysctl config changes | Remove + sysctl reload |
| `ge_proton_install` | GE-Proton extraction | Remove directory |

# Architecture and Design

Complete technical reference for the Debian Gaming Setup Script's internal architecture, class hierarchy, method catalog, data flow, and design decisions.

## Table of Contents

- [Design Philosophy](#design-philosophy)
- [Single-File Architecture](#single-file-architecture)
- [Execution Flow](#execution-flow)
- [Class Hierarchy](#class-hierarchy)
- [Module-Level Functions](#module-level-functions)
- [Enumerations](#enumerations)
- [Dataclasses](#dataclasses)
- [GamingSetup Class — Method Catalog](#gamingsetup-class--method-catalog)
- [Rollback Engine](#rollback-engine)
- [Codename Resolution Chain](#codename-resolution-chain)
- [GPU Detection Pipeline](#gpu-detection-pipeline)
- [Package Management Layer](#package-management-layer)
- [State Management](#state-management)
- [Embedded Bash Script](#embedded-bash-script)
- [Dependency Graph](#dependency-graph)
- [Constants Reference](#constants-reference)

---

## Design Philosophy

The script follows five core design principles:

1. **Single-file deployment** — One `.py` file, zero external dependencies, downloadable via `wget` and immediately executable. This is the project's defining constraint and is non-negotiable.

2. **Pre-install detection before prompting** — Every install method detects existing installations, displays current and available versions, and only then asks the user whether to proceed. No blind installs.

3. **Dynamic resolution** — No hardcoded codenames, driver versions, or repository URLs. Everything is resolved at runtime from `/etc/os-release`, `apt-cache`, `lspci`, and GitHub API.

4. **Comprehensive rollback** — Every reversible operation is tracked with enough information to undo it. The rollback manifest persists across script restarts.

5. **Defense in depth** — Multiple overlapping security controls: no shell injection vectors, bounded network reads, secure temp files, atomic file writes, signal handlers, and categorized timeouts on every external call.

---

## Single-File Architecture

The entire tool is contained in `debian_gaming_setup.py` (~5,800 lines). This is intentional:

**Why single-file:**
- Users can install with `wget <url>` — no pip, no virtualenv, no git clone required
- Zero Python dependencies — only the standard library
- No import resolution issues across different Python environments
- Deployment is trivially simple: copy one file

**How it's organized:**
The file is divided into clearly marked sections using `# ═══` separators:

| Section | Lines (approx) | Content |
|:---|:---:|:---|
| Header and imports | 1–170 | Shebang, docstring, all imports, utility functions |
| Constants | 170–275 | Timeouts, paths, GitHub config, version |
| Color class | 280–310 | Terminal color codes for formatted output |
| Enumerations | 310–355 | 5 StrEnums (GPU, VM, Distro, Phase, Action) |
| Dataclasses | 355–505 | 5 dataclasses (SystemInfo, HardwareInfo, BackupEntry, RollbackAction, InstallationConfig) |
| `parse_arguments()` | 505–670 | argparse with 45 flags across 9 groups |
| `GamingSetup` class | 670–5570 | Main class with 92+ methods |
| `main()` | 5570–5800 | Entry point, error handling, exit codes |

---

## Execution Flow

When the script runs, execution follows this path:

```
main()
  └─→ parse_arguments()           # Parse CLI flags
  └─→ GamingSetup.__init__()      # Initialize config, state, signal handlers
  └─→ GamingSetup.run()           # Main orchestrator
       ├─→ check_root()           # Verify root/sudo
       ├─→ check_debian_based()   # Verify Debian derivative
       ├─→ check_system_requirements()  # Python, arch, disk, network
       ├─→ detect_system()        # OS, GPU, VM, desktop
       │    ├─→ detect_gpu()      # NVIDIA/AMD/Intel/Virtual
       │    └─→ detect_virtualization()  # VMware/VBox/KVM/...
       ├─→ _apply_preset()        # If --preset specified
       ├─→ update_system()        # apt-get update + upgrade
       ├─→ enable_32bit_support() # dpkg --add-architecture i386
       │
       │   # === Interactive or flag-driven installation ===
       ├─→ install_nvidia_drivers() / install_amd_drivers() / install_intel_drivers()
       ├─→ install_vm_tools()
       ├─→ install_essential_packages()
       ├─→ install_codecs()
       ├─→ install_gaming_platforms()  # Steam, Lutris, Heroic, ProtonUp-Qt
       ├─→ install_wine_proton()       # Wine + GE-Proton
       ├─→ install_sober()
       ├─→ install_waydroid()
       ├─→ install_discord() / install_obs() / install_mumble()
       ├─→ install_mangohud() / install_goverlay() / install_greenwithenv()
       ├─→ install_vkbasalt() / show_reshade_info()
       ├─→ install_mod_managers()
       ├─→ optimize_system()
       ├─→ create_performance_script()  # ~/launch-game.sh
       │
       ├─→ post_install_health_check()
       ├─→ show_installation_summary()
       ├─→ save_installation_state()
       ├─→ save_rollback_manifest()
       └─→ final_steps()
```

### Maintenance Modes

When maintenance flags are used, `run()` diverts to the appropriate handler early:

| Flag | Handler | Description |
|:---|:---|:---|
| `--check-requirements` | `check_system_requirements()` | Validate only, then exit |
| `--self-update` | `check_self_update()` | GitHub API version check |
| `--update` | `perform_update()` | Update all installed components |
| `--rollback` | `perform_rollback()` | Reverse last session's changes |
| `--uninstall` | `perform_uninstall()` | Full gaming component removal |

---

## Class Hierarchy

```
Module-level functions:
  get_real_user()
  get_real_user_home()
  get_real_user_uid_gid()
  parse_arguments()
  main()

Color                          # Terminal formatting (static methods)

StrEnum subclasses:
  GPUVendor                    # NVIDIA, AMD, INTEL, VIRTUAL, UNKNOWN
  VMType                       # VMWARE, VIRTUALBOX, KVM, QEMU, HYPERV, XEN, PARALLELS, NONE
  DistroFamily                 # DEBIAN, UBUNTU, MINT, KALI, POPOS, ELEMENTARY, ZORIN, UNKNOWN
  InstallationPhase            # INIT, DETECTION, SYSTEM_UPDATE, DRIVERS, PLATFORMS, ...
  ActionType                   # APT_INSTALL, FLATPAK_INSTALL, REPO_ADD, FILE_CREATE, ...

Dataclasses:
  SystemInfo(slots=True)       # OS detection results
  HardwareInfo(slots=True)     # GPU and VM detection results
  BackupEntry(slots=True)      # File backup tracking
  RollbackAction(slots=True)   # Single rollback-capable action
  InstallationConfig           # 42 boolean/string fields from CLI

GamingSetup                    # Main class — 92+ methods
```

---

## Module-Level Functions

These run before any class instantiation:

| Function | Line | Purpose |
|:---|:---:|:---|
| `get_real_user()` | 173 | Returns `SUDO_USER` or falls back to `USER` env var |
| `get_real_user_home()` | 184 | Returns the real user's home directory as `Path` |
| `get_real_user_uid_gid()` | 197 | Returns `(uid, gid)` tuple for the real user |
| `parse_arguments()` | 509 | Builds argparse with 45 flags across 9 groups |
| `main()` | 5756 | Entry point: parse args → create GamingSetup → run |

### Top-Level Side Effects

At module import time (before `main()` runs), the script:
1. Resolves `REAL_USER`, `REAL_USER_HOME` via the functions above
2. Creates `LOG_DIR` and `BACKUP_DIR` directories (`os.makedirs`)
3. Sets up `logging.FileHandler` for per-session log file
4. Calls `os.chown` on the log/backup directories (wrapped in try/except)

This is why tests must mock `os.chown`, `os.getuid`, and `os.geteuid` before importing.

---

## Enumerations

All enumerations use `StrEnum` (Python 3.12+), meaning members are both enum members AND valid strings.

### GPUVendor

| Member | Value | Detected When |
|:---|:---|:---|
| `NVIDIA` | `"nvidia"` | `'nvidia'` in lspci or glxinfo |
| `AMD` | `"amd"` | `'amd'`, `'radeon'`, `' ati '` in lspci (word-boundary-safe) |
| `INTEL` | `"intel"` | `'intel'` + GPU keywords in lspci |
| `VIRTUAL` | `"virtual"` | VM detected, or virtual GPU indicators in lspci |
| `UNKNOWN` | `"unknown"` | No GPU detected or detection failed |

### VMType

| Member | Value | Detected Via |
|:---|:---|:---|
| `VMWARE` | `"vmware"` | `systemd-detect-virt`, dmesg, lspci |
| `VIRTUALBOX` | `"virtualbox"` | `systemd-detect-virt`, dmesg, lspci |
| `KVM` | `"kvm"` | `systemd-detect-virt` |
| `QEMU` | `"qemu"` | `systemd-detect-virt` |
| `HYPERV` | `"hyperv"` | `systemd-detect-virt` (reports `microsoft`) |
| `XEN` | `"xen"` | `systemd-detect-virt` |
| `PARALLELS` | `"parallels"` | `systemd-detect-virt` |
| `NONE` | `"none"` | All detection methods report nothing |

### DistroFamily

| Member | Value | Matched By |
|:---|:---|:---|
| `UBUNTU` | `"ubuntu"` | `ID=ubuntu` or `ID_LIKE` contains `ubuntu` |
| `DEBIAN` | `"debian"` | `ID=debian` or `ID_LIKE` contains `debian` |
| `MINT` | `"mint"` | `ID=linuxmint` |
| `KALI` | `"kali"` | `ID=kali` |
| `POPOS` | `"popos"` | `ID=pop` |
| `ELEMENTARY` | `"elementary"` | `ID=elementary` |
| `ZORIN` | `"zorin"` | `ID=zorin` |
| `UNKNOWN` | `"unknown"` | No match found |

### ActionType

| Member | Value | Tracked By |
|:---|:---|:---|
| `APT_INSTALL` | `"apt_install"` | All `apt-get install` operations |
| `FLATPAK_INSTALL` | `"flatpak_install"` | All `flatpak install` operations |
| `REPO_ADD` | `"repo_add"` | Repository file additions |
| `FILE_CREATE` | `"file_create"` | Files created by the script |
| `FILE_MODIFY` | `"file_modify"` | Files modified (backup taken) |
| `SYSCTL_WRITE` | `"sysctl_write"` | sysctl configuration changes |
| `GE_PROTON_INSTALL` | `"ge_proton_install"` | GE-Proton directory extraction |

### InstallationPhase

| Member | Value | When Active |
|:---|:---|:---|
| `INIT` | `"init"` | Script startup, argument parsing |
| `DETECTION` | `"detection"` | System, GPU, VM detection |
| `SYSTEM_UPDATE` | `"system_update"` | apt-get update/upgrade |
| `DRIVERS` | `"drivers"` | GPU driver or VM tools installation |
| `PLATFORMS` | `"platforms"` | Gaming platform installation |
| `COMPATIBILITY` | `"compatibility"` | Wine, GE-Proton installation |
| `PERFORMANCE` | `"performance"` | MangoHud, GameMode, vkBasalt |
| `UTILITIES` | `"utilities"` | Discord, OBS, controllers |
| `COMPLETE` | `"complete"` | Installation finished |

---

## Dataclasses

### SystemInfo

Populated by `detect_system()`. Stores OS detection results.

| Field | Type | Example |
|:---|:---|:---|
| `distro_name` | `str` | `"Ubuntu"` |
| `distro_version` | `str` | `"24.04"` |
| `distro_id` | `str` | `"ubuntu"` |
| `distro_family` | `DistroFamily` | `DistroFamily.UBUNTU` |
| `kernel_version` | `str` | `"6.5.0-44-generic"` |
| `architecture` | `str` | `"x86_64"` |
| `desktop_environment` | `str` | `"GNOME"` |
| `is_wsl` | `bool` | `False` |

### HardwareInfo

Populated by `detect_gpu()` and `detect_virtualization()`.

| Field | Type | Example |
|:---|:---|:---|
| `gpu_vendor` | `GPUVendor` | `GPUVendor.NVIDIA` |
| `gpu_model` | `str` | `"GeForce RTX 3060"` |
| `gpu_driver` | `str` | `"nvidia-driver-545"` |
| `vm_type` | `VMType` | `VMType.NONE` |
| `vm_info` | `str` | `""` |
| `has_hybrid_gpu` | `bool` | `False` |

### RollbackAction

One per tracked operation. Stored in the rollback manifest.

| Field | Type | Description |
|:---|:---|:---|
| `action_type` | `str` | ActionType value (e.g., `"apt_install"`) |
| `timestamp` | `str` | ISO 8601 timestamp |
| `description` | `str` | Human-readable description |
| `packages` | `list[str]` | Package names involved |
| `files` | `list[str]` | File paths involved |
| `backup_files` | `dict[str, str]` | Original → backup path mapping |
| `reversal_commands` | `list[list[str]]` | Commands to reverse the action |
| `metadata` | `dict` | Additional context |
| `success` | `bool` | Whether the action completed |

---

## GamingSetup Class — Method Catalog

The `GamingSetup` class contains 92+ methods organized into functional groups.

### Initialization (4 methods)

| Method | Purpose |
|:---|:---|
| `__init__()` | Load state, set up signal handlers, init config |
| `_setup_signal_handlers()` | Register SIGTERM/SIGINT handlers |
| `_init_config_from_args()` | Map argparse namespace to InstallationConfig |
| `_apply_preset()` | Apply preset flag combinations |

### System Requirements (2 methods)

| Method | Purpose |
|:---|:---|
| `check_system_requirements()` | Validate Python, arch, disk, network, root |
| `check_network_connectivity()` | HTTP HEAD probe to Ubuntu archive |

### Pre-Flight & Package Management (8 methods)

| Method | Purpose |
|:---|:---|
| `_preflight_packages()` | Batch-check package availability before install |
| `_check_package_available()` | `apt-cache policy` availability verification |
| `is_package_installed()` | `dpkg -s` install status check |
| `get_package_version()` | `dpkg-query` installed version |
| `get_available_version()` | `apt-cache policy` candidate version |
| `is_flatpak_installed()` | `flatpak list` presence check |
| `get_flatpak_version()` | Installed Flatpak version |
| `get_flatpak_available_version()` | Flathub remote version query |

### Version Comparison (3 methods)

| Method | Purpose |
|:---|:---|
| `check_updates_available()` | APT: installed vs available comparison |
| `check_flatpak_updates_available()` | Flatpak: installed vs remote comparison |
| `_parse_version()` | Parse version strings into comparable tuples |

### Prompting (3 methods)

| Method | Purpose |
|:---|:---|
| `prompt_install_or_update()` | Smart install/update prompt with version display |
| `confirm()` | Y/N confirmation with auto-yes and dry-run support |
| `banner()` | Section header display |

### System Detection (9 methods)

| Method | Purpose |
|:---|:---|
| `detect_system()` | OS detection from `/etc/os-release` |
| `_detect_distro_family()` | Map distro ID to DistroFamily enum |
| `_detect_desktop_environment()` | Read `XDG_CURRENT_DESKTOP` and fallbacks |
| `_get_os_release_field()` | Read single field from `/etc/os-release` |
| `_get_ubuntu_codename()` | 7-step codename resolution chain |
| `_ubuntu_version_to_codename()` | Map Ubuntu version ID to codename |
| `detect_gpu()` | GPU detection via lspci + glxinfo |
| `_extract_gpu_model()` | Parse GPU model from lspci line |
| `detect_virtualization()` | 3-method VM detection pipeline |

### Codename & Repository Resolution (5 methods)

| Method | Purpose |
|:---|:---|
| `get_wine_codename()` | Resolve WineHQ repository codename |
| `get_wine_repo_base_url()` | Determine WineHQ URL for distro |
| `get_waydroid_codename()` | Resolve Waydroid repository codename |
| `_resolve_package_name()` | Map generic names to distro-specific packages |
| `_vm_type_str_to_enum()` | Map detection string to VMType enum |

### Driver Installation (5 methods)

| Method | Purpose |
|:---|:---|
| `install_nvidia_drivers()` | Dynamic NVIDIA driver selection and install |
| `_detect_installed_nvidia_driver()` | Find currently installed NVIDIA package |
| `_get_recommended_nvidia_driver()` | Query apt-cache for best available driver |
| `install_amd_drivers()` | Mesa + AMDGPU + Vulkan driver stack |
| `install_intel_drivers()` | Mesa + i915 + media acceleration |

### VM Tools (3 methods)

| Method | Purpose |
|:---|:---|
| `install_vm_tools()` | VM-type-specific guest tool installation |
| `_install_vm_packages()` | Package install helper with required/optional split |
| `install_generic_vm_graphics()` | Fallback Mesa driver for unknown VMs |

### System Setup (4 methods)

| Method | Purpose |
|:---|:---|
| `update_system()` | apt-get update + upgrade with dpkg force options |
| `enable_32bit_support()` | Add i386 architecture via dpkg |
| `install_essential_packages()` | Build tools, libraries, utilities |
| `install_codecs()` | Multimedia codec packages |

### Gaming Platforms (5 methods)

| Method | Purpose |
|:---|:---|
| `ensure_flatpak_ready()` | Install Flatpak + add Flathub remote |
| `install_gaming_platforms()` | Steam, Lutris, Heroic, ProtonUp-Qt |
| `install_wine_proton()` | Wine Staging + GE-Proton |
| `_install_wine_dynamic()` | WineHQ repo setup with codename validation |
| `_install_ge_proton()` | GitHub release download + SHA512 verification |

### Specialized Apps (6 methods)

| Method | Purpose |
|:---|:---|
| `install_sober()` | SOBER (Roblox) via Flatpak |
| `install_waydroid()` | Waydroid Android container |
| `install_discord()` | Discord (APT or Flatpak) |
| `install_obs()` | OBS Studio (APT or Flatpak) |
| `install_mumble()` | Mumble voice chat |
| `install_mod_managers()` | r2modman via Flatpak |

### Performance & Visual (7 methods)

| Method | Purpose |
|:---|:---|
| `install_mangohud()` | MangoHud + MangoHud:i386 with config |
| `install_goverlay()` | Goverlay (MangoHud GUI) |
| `install_greenwithenv()` | GreenWithEnvy NVIDIA control |
| `install_vkbasalt()` | vkBasalt Vulkan post-processing |
| `show_reshade_info()` | ReShade shader guidance |
| `optimize_system()` | sysctl tuning, I/O scheduler |
| `create_performance_script()` | Generate `~/launch-game.sh` |

### Command Execution (2 methods)

| Method | Purpose |
|:---|:---|
| `run_command()` | Central subprocess wrapper with logging, timeout, dry-run |
| `clean_broken_repos()` | Remove repos with expired/missing GPG keys |

### Rollback Recording (7 methods)

| Method | Purpose |
|:---|:---|
| `record_action()` | Generic action recording |
| `_record_package_install()` | APT package install recording |
| `_record_flatpak_install()` | Flatpak install recording |
| `_record_repo_add()` | Repository addition recording |
| `_record_file_create()` | File creation recording |
| `_record_file_modify()` | File modification recording |
| `_auto_record_from_command()` | Auto-detect action type from command |

### State Management (4 methods)

| Method | Purpose |
|:---|:---|
| `save_rollback_manifest()` | Atomic JSON write of rollback actions |
| `load_rollback_manifest()` | Load previous manifest for rollback |
| `save_installation_state()` | Atomic JSON write of installed components |
| `load_installation_state()` | Load previous state on startup |

### Maintenance (4 methods)

| Method | Purpose |
|:---|:---|
| `perform_update()` | Update all installed components |
| `check_self_update()` | GitHub API version check + script replacement |
| `perform_rollback()` | Execute LIFO reversal of last session |
| `perform_uninstall()` | Full system scan and removal |

### Post-Install (3 methods)

| Method | Purpose |
|:---|:---|
| `post_install_health_check()` | Verify packages, binaries, Flatpaks, GPU |
| `show_installation_summary()` | Display installed component summary |
| `final_steps()` | Reboot guidance and next steps |

### Orchestration (3 methods)

| Method | Purpose |
|:---|:---|
| `run()` | Main execution orchestrator |
| `_is_interactive_mode()` | Detect if any install flags were set |
| `check_root()` | Verify root/sudo access |

---

## Rollback Engine

### Design

Every installation action is recorded as a `RollbackAction` with enough information to reverse it:

```
Action recorded: apt_install
  packages: ["steam", "steam-devices"]
  reversal_commands: [["apt-get", "remove", "-y", "steam", "steam-devices"]]
  timestamp: 2026-03-26T10:00:00
  success: True
```

### LIFO Processing

Rollback processes actions in reverse order (last-in, first-out). This handles dependency chains correctly — if package B depends on package A, B is removed before A.

### Persistence

The manifest is written atomically after each action (temp file + `os.replace()`). If the script crashes mid-install, the manifest contains all completed actions for later rollback.

### Action Types and Reversal

| Type | Recorded Data | Reversal Strategy |
|:---|:---|:---|
| `apt_install` | Package names | `apt-get remove -y <packages>` |
| `flatpak_install` | App ID | `flatpak uninstall -y <app-id>` |
| `repo_add` | Repo file paths | Remove files + `apt-get update` |
| `file_create` | File path | `os.remove(path)` |
| `file_modify` | Original + backup | Copy backup over original |
| `sysctl_write` | Config file path | Remove file + `sysctl --system` |
| `ge_proton_install` | Directory path | `rm -rf <directory>` |

---

## Codename Resolution Chain

The 7-step chain resolves the correct APT codename for WineHQ and other repos:

```
Step 1: VERSION_CODENAME from /etc/os-release
Step 2: UBUNTU_CODENAME from /etc/os-release
Step 3: Codename from /etc/lsb-release
Step 4: Map VERSION_ID to known Ubuntu codename
Step 5: Codename from lsb_release -cs command
Step 6: Codename from /etc/debian_version (Debian)
Step 7: Fallback to "jammy" (Ubuntu 22.04 LTS — widest compatibility)
```

Each step is attempted only if the previous step returned empty. The chain handles derivatives like Pop!_OS (which may not set VERSION_CODENAME) and Kali (which maps to Debian codenames).

---

## GPU Detection Pipeline

`detect_gpu()` follows this decision tree:

```
1. Check VM first (detect_virtualization())
   └─→ If VM detected → GPUVendor.VIRTUAL, return

2. Run lspci, filter VGA/3D/display lines
3. Run glxinfo (optional, may not be installed)

4. Check for virtual GPU indicators
   └─→ vmware, virtualbox, qxl, virtio, svga3d → VIRTUAL

5. Check for NVIDIA
   └─→ 'nvidia' in lspci or glxinfo → NVIDIA

6. Check for AMD (word-boundary-safe)
   └─→ 'amd', 'radeon', ' ati ', '[ati]', 'ati/' → AMD

7. Check for Intel + GPU keyword
   └─→ 'intel' + (graphics|hd|iris|uhd|arc) → INTEL

8. Unknown GPU or no GPU → UNKNOWN
```

The AMD detection uses word-boundary-safe patterns because bare `'ati'` matches `'compatible'` in every VGA lspci output line (`VGA compatible controller`).

---

## Package Management Layer

### Availability Checking

```
_check_package_available(pkg)
  └─→ subprocess.run(["apt-cache", "policy", pkg])
  └─→ Parse "Candidate:" line
  └─→ Return False if Candidate is "(none)" or empty
  └─→ Return True if valid candidate exists
```

This replaced the earlier `apt-cache show` approach which returned metadata even for packages without installable candidates (discovered on ZorinOS).

### Pre-Flight Filtering

```
_preflight_packages(packages, description)
  └─→ For each package: _check_package_available()
  └─→ Split into available[] and unavailable[]
  └─→ Log unavailable packages
  └─→ Return (available, unavailable)
```

Install methods call `_preflight_packages()` before `apt-get install` to avoid errors from unavailable packages on specific distributions.

### Version-Aware Prompting

```
prompt_install_or_update(name, package_name=, flatpak_id=)
  └─→ Check APT: is_package_installed() + get_package_version() + get_available_version()
  └─→ Check Flatpak: is_flatpak_installed() + get_flatpak_version() + get_flatpak_available_version()
  └─→ Display: "✓ Steam installed (1.0.1, APT) — Up to date"
  └─→ Or: "✓ Steam installed (1.0.0 → 1.0.1 available, APT)"
  └─→ Or: "Steam not installed"
  └─→ Prompt user with context-appropriate question
```

---

## State Management

### State File (`installation_state.json`)

Written atomically (temp file + `os.replace()`) after installation. Contains:

```json
{
  "last_updated": "2026-03-26T10:00:00",
  "distro": "Ubuntu",
  "version": "24.04",
  "script_version": "3.5.0",
  "session_id": "uuid-here",
  "installed_packages": {
    "apt": ["steam", "lutris", "mangohud"],
    "flatpak": ["com.heroicgameslauncher.hgl"]
  },
  "files_created": ["~/launch-game.sh"],
  "repos_added": ["/etc/apt/sources.list.d/winehq.sources"],
  "failed_operations": [],
  "action_count": 15
}
```

### Rollback Manifest (`rollback_manifest.json`)

Written atomically after each action. Contains the full action history with reversal commands.

---

## Embedded Bash Script

The `create_performance_script()` method contains a ~250-line bash script stored as a Python raw triple-quoted string (`r'''...'''`). This script becomes `~/launch-game.sh`.

See [Launcher Guide](Launcher-Guide) for exhaustive documentation.

### Security Properties of the Embedded Script
- `set -euo pipefail` for strict error handling
- No `eval` anywhere (including governor restoration)
- Signal trap ensures CPU governor is always restored
- `resolve_command()` uses a case statement (not eval-based dispatch)

---

## Constants Reference

| Constant | Value | Purpose |
|:---|:---|:---|
| `SCRIPT_VERSION` | `"3.5.0"` | Current version |
| `TIMEOUT_QUICK` | `5` | Local operations |
| `TIMEOUT_NETWORK` | `10` | Network probes |
| `TIMEOUT_API` | `15` | API calls |
| `TIMEOUT_DOWNLOAD` | `120` | File downloads |
| `TIMEOUT_INSTALL` | `300` | Package installs |
| `TIMEOUT_UPDATE` | `600` | System upgrades |
| `MAX_RESPONSE_BYTES` | `1048576` | Network read limit (1MB) |
| `GITHUB_REPO_OWNER` | `"Sandler73"` | Repository owner |
| `GITHUB_REPO_NAME` | `"Debian-Gaming-Setup-Project"` | Repository name |
| `ROLLBACK_SCHEMA_VERSION` | `"2"` | Manifest format version |
| `REAL_USER` | (dynamic) | Non-root user name |
| `REAL_USER_HOME` | (dynamic) | Non-root home directory |
| `LOG_DIR` | `~/gaming_setup_logs` | Log file directory |
| `BACKUP_DIR` | `~/gaming_setup_backups` | Backup directory |
| `STATE_FILE` | `~/gaming_setup_logs/installation_state.json` | State persistence |
| `ROLLBACK_FILE` | `~/gaming_setup_logs/rollback_manifest.json` | Rollback persistence |

# Architecture and Design

## Overview

The Debian Gaming Setup Script is a single-file Python utility (5,192 lines) that automates the complete configuration of a gaming environment on Debian-based Linux distributions. It follows a monolithic-by-design architecture optimized for zero-dependency deployment — the entire tool is one file with no pip requirements.

## System Architecture

```mermaid
flowchart TB
    subgraph Entry["Entry Point"]
        CLI["CLI Arguments<br/>(argparse, 42 flags)"]
        Main["main()"]
        CLI --> Main
    end

    subgraph Init["Initialization"]
        ParseArgs["parse_arguments()"]
        GS["GamingSetup.__init__()"]
        Config["InstallationConfig<br/>(42 fields)"]
        Signals["Signal Handlers<br/>(SIGTERM, SIGINT)"]
        State["Load State<br/>(JSON files)"]
        ParseArgs --> Config
        Config --> GS
        GS --> Signals
        GS --> State
    end

    subgraph Detection["System Detection"]
        DetectSys["detect_system()"]
        DetectGPU["detect_gpu()"]
        DetectVM["detect_virtualization()"]
        OSRelease["_get_os_release_field()"]
        DistroFamily["_detect_distro_family()"]
        Codename["_get_ubuntu_codename()<br/>7-step resolver chain"]
        DetectSys --> OSRelease
        DetectSys --> DistroFamily
        DetectSys --> Codename
        DetectSys --> DetectGPU
        DetectSys --> DetectVM
    end

    subgraph Install["Installation Engine"]
        Run["run()<br/>Orchestrator"]
        Drivers["GPU Drivers<br/>NVIDIA / AMD / Intel"]
        Platforms["Gaming Platforms<br/>Steam, Lutris, Heroic,<br/>SOBER, Waydroid"]
        Wine["Wine / Proton<br/>WineHQ, GE-Proton"]
        Perf["Performance Tools<br/>GameMode, MangoHud,<br/>Goverlay, vkBasalt"]
        VMTools["VM Guest Tools<br/>6 hypervisor types"]
        Run --> Drivers
        Run --> Platforms
        Run --> Wine
        Run --> Perf
        Run --> VMTools
    end

    subgraph Core["Core Services"]
        RunCmd["run_command()<br/>subprocess wrapper"]
        Confirm["confirm()<br/>user prompts"]
        Preflight["_preflight_packages()<br/>apt availability check"]
        PreInstall["prompt_install_or_update()<br/>pre-install detection"]
        RunCmd --> Rollback
        Install --> RunCmd
        Install --> Confirm
        Install --> Preflight
        Install --> PreInstall
    end

    subgraph Safety["Safety & State"]
        Rollback["Rollback Engine<br/>7 action types, LIFO"]
        Manifest["Rollback Manifest<br/>(JSON, atomic writes)"]
        StateFile["Installation State<br/>(JSON)"]
        HealthCheck["Post-Install<br/>Health Check"]
        Rollback --> Manifest
    end

    subgraph Modes["Operating Modes"]
        Interactive["Interactive Mode<br/>(no flags)"]
        Targeted["Targeted Mode<br/>(specific --flags)"]
        Preset["Preset Mode<br/>(--preset X)"]
        Update["Update Mode<br/>(--update)"]
        SelfUpdate["Self-Update<br/>(--self-update)"]
        RollbackMode["Rollback Mode<br/>(--rollback)"]
        DryRun["Dry Run<br/>(--dry-run)"]
    end

    subgraph Output["Output"]
        Launcher["launch_game.sh<br/>(239-line bash)"]
        Logs["Log Files<br/>(per-session)"]
        Summary["Installation<br/>Summary"]
    end

    Main --> Init
    Init --> Detection
    Detection --> Install
    Install --> Safety
    Install --> Output
    Modes --> Run

    style Entry fill:#1a1a2e,color:#fff
    style Detection fill:#16213e,color:#fff
    style Install fill:#0f3460,color:#fff
    style Core fill:#533483,color:#fff
    style Safety fill:#e94560,color:#fff
    style Modes fill:#1a1a2e,color:#fff
    style Output fill:#16213e,color:#fff
```

## Class Structure

### Enums (StrEnum, Python 3.11+)

| Enum | Members | Purpose |
|------|---------|---------|
| `GPUVendor` | nvidia, amd, intel, virtual, unknown | GPU type classification |
| `VMType` | vmware, virtualbox, kvm, qemu, hyperv, xen, parallels, none | VM detection |
| `DistroFamily` | debian, ubuntu, mint, kali, popos, elementary, zorin, unknown | Distro classification |
| `InstallationPhase` | 9 phases (init through finalization) | Progress tracking |
| `ActionType` | 7 types (apt_install through ge_proton_install) | Rollback action classification |

### Dataclasses

| Class | Fields | Slots | Purpose |
|-------|--------|-------|---------|
| `SystemInfo` | 12 | Yes | Distro detection results |
| `HardwareInfo` | 4 | Yes | GPU and VM detection |
| `BackupEntry` | 4 | Yes | File backup tracking |
| `RollbackAction` | 8 | Yes | Individual rollback action |
| `InstallationConfig` | 42 | No | CLI configuration |

### GamingSetup Class

The main class with 88+ methods organized into functional groups:

| Group | Methods | Key Examples |
|-------|---------|-------------|
| Core / Init | 6 | `__init__`, `run`, `banner`, `confirm`, `run_command` |
| System Detection | 10 | `detect_system`, `detect_gpu`, `detect_virtualization` |
| Distribution Resolution | 8 | `_get_ubuntu_codename` (7-step chain), `get_wine_codename` |
| Package Management | 8 | `is_package_installed`, `_preflight_packages`, `_check_package_available` |
| Rollback Engine | 8 | `record_action`, `perform_rollback`, `save_rollback_manifest` |
| Installation | 20+ | `install_nvidia_drivers`, `install_gaming_platforms`, `install_waydroid` |
| Performance | 6 | `install_mangohud`, `install_vkbasalt`, `create_performance_script` |
| Maintenance | 4 | `perform_update`, `check_self_update`, `post_install_health_check` |

## Key Design Patterns

### 1. Codename Resolution Chain

The script resolves distribution codenames through a 7-step fallback chain to support all Debian derivatives without hardcoding:

1. `UBUNTU_CODENAME` from os-release
2. `VERSION_CODENAME` for Ubuntu-family
3. Derivative mapping table (Mint → Ubuntu, Zorin → Ubuntu, etc.)
4. `VERSION_ID` to codename mapping
5. Debian-to-Ubuntu codename mapping
6. `ID_LIKE` fallback
7. Empty string (graceful degradation)

### 2. Pre-Install Detection

Every install method follows: **Detect → Report → Offer Reinstall/Skip → Install**. Detection uses `is_package_installed()`, `shutil.which()`, `is_flatpak_installed()`, or directory scanning depending on the component type.

### 3. Rollback Engine

All installation actions are automatically recorded via a hook in `run_command()`. The engine supports 7 action types with LIFO (Last-In-First-Out) reversal, dry-run preview, and manifest archiving after rollback.

### 4. Security Model

The script runs as root (required for package management) with these safeguards: no `shell=True` in subprocess calls, no `eval`/`exec` in Python, specific exception handling (no bare `except:`), bounded network reads (1MB limit), secure temporary files via `tempfile.mkdtemp()`, SHA512 checksum verification for GE-Proton, and py_compile validation for self-updates.

## Data Flow

```
CLI Arguments → InstallationConfig → GamingSetup.__init__()
                                          ↓
                                    detect_system()
                                          ↓
                                    run() orchestrator
                                          ↓
                            ┌─────────────┼─────────────┐
                            ↓             ↓             ↓
                      GPU Drivers    Platforms     Performance
                            ↓             ↓             ↓
                      run_command() ──→ auto-record → Rollback Manifest
                            ↓
                      Health Check → Summary → State File
```

## File Layout

```
debian-gaming-setup/
├── debian_gaming_setup.py          # Main script (5,192 lines)
├── Makefile                        # Dev commands (make check, test, lint)
├── .pre-commit-config.yaml         # Pre-commit hooks
├── .github/
│   └── workflows/
│       └── ci.yml                  # CI/CD pipeline (4 jobs)
├── tests/
│   ├── conftest.py                 # Shared fixtures
│   ├── test_unit_pure.py           # 42 unit tests
│   ├── test_integration.py         # 24 integration tests
│   └── test_security.py            # 24 security + host safety tests
├── docs/
│   ├── README.md                   # Project README
│   ├── Usage_Guide.md              # Full usage guide
│   ├── Quick_Start.md              # Quick start guide
│   ├── CHANGELOG.md                # Version history
│   ├── SECURITY.md                 # Security policy
│   ├── LAUNCHER_GUIDE.md           # Performance launcher docs
│   ├── FAQ.md                      # 50+ question FAQ
│   └── Enhancement_Roadmap.md      # Future plans
├── tasks/                          # Development tracking
│   ├── todo.md                     # Active plan
│   ├── todo_complete.md            # Delivery history
│   ├── lessons.md                  # Anti-patterns and lessons
│   ├── sync_function.md            # Code cross-reference map
│   ├── audit_report.md             # Security audit findings
│   └── general_reminders.md        # Governance rules
└── wiki/                           # GitHub Wiki pages
```

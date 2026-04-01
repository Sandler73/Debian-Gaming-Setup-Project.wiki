# Frequently Asked Questions

Quick answers to common questions. For detailed guides, see the linked documentation pages.

## General

### What is the Debian Gaming Setup Script?

A single-file Python 3.12+ automation tool that configures a complete gaming environment on any Debian-based Linux distribution. It installs GPU drivers, gaming platforms (Steam, Lutris, Heroic), compatibility layers (Wine, GE-Proton), performance tools (GameMode, MangoHud), and communication apps (Discord, OBS) — all with pre-install detection, version checking, and safe rollback.

### Which distributions are supported?

Any Debian-based distribution: Ubuntu (22.04, 24.04), Linux Mint (21.x, 22.x, LMDE 6), Debian 12, Pop!_OS, Zorin OS 17, Kali Linux, Elementary OS, KDE neon, and any derivative that provides `/etc/os-release` with `ID_LIKE` containing `debian` or `ubuntu`.

### Does it require external Python packages?

No. The script uses only the Python 3.12+ standard library. No pip, no virtualenv, no external dependencies.

### Can I run it multiple times?

Yes. The script detects existing installations and shows current vs available versions. Running it again only installs new components or updates existing ones.

### Is it safe? Can I undo changes?

Yes. Every action is tracked in a rollback manifest. Use `--rollback` to undo the last session, or `--uninstall` to remove all gaming components. Use `--dry-run` to preview changes first.

### Does it work in virtual machines?

Yes. The script auto-detects VMware, VirtualBox, KVM/QEMU, Hyper-V, Xen, and Parallels, and installs appropriate guest tools instead of GPU drivers.

## Installation

### How do I install it?

```bash
wget https://raw.githubusercontent.com/Sandler73/Debian-Gaming-Setup-Project/main/debian_gaming_setup.py
sudo python3 debian_gaming_setup.py
```

See [Quick Start](Quick-Start) for the full guide.

### What are the presets?

Pre-configured component sets: `minimal` (GPU+Steam), `standard` (gaming essentials), `complete` (everything), `streaming` (stream-focused). See [Configuration Reference](Configuration-Reference#presets).

### Can I install only specific components?

Yes. Use individual flags: `--steam`, `--nvidia`, `--mangohud`, etc. See [Usage Guide](Usage-Guide).

### Do I need to reboot after installation?

Yes, a reboot is required for GPU drivers to load. The script will tell you at the end.

### What's the difference between --rollback and --uninstall?

`--rollback` undoes only the most recent installation session using the recorded manifest. `--uninstall` scans the entire system for all known gaming components regardless of when they were installed and removes everything.

## GPU & Drivers

### How does GPU detection work?

The script runs `lspci` to identify VGA/3D controllers, cross-references with `glxinfo` (if available), and maps results to NVIDIA, AMD, or Intel. Word-boundary-safe patterns prevent false positives. See [Architecture](Architecture-and-Design#gpu-detection-pipeline).

### My NVIDIA driver isn't working after install

Disable Secure Boot in BIOS, then run `sudo dkms autoinstall && sudo update-initramfs -u && sudo reboot`. See [Troubleshooting](Troubleshooting-Guide#nvidia-driver-not-loading-after-install).

### Can I switch between NVIDIA and AMD drivers?

Yes. Use `--rollback` to undo the current driver, then install the other with `--nvidia` or `--amd`.

## Performance

### What does the performance launcher do?

`~/launch-game.sh` wraps games with CPU governor optimization (performance mode), GameMode integration, and MangoHud overlay. See [Launcher Guide](Launcher-Guide).

### How do I toggle MangoHud?

Press `Right Shift + F12` (default). Configure in `~/.config/MangoHud/MangoHud.conf`.

### GameMode isn't working

Check: `gamemoded --status`. Install 32-bit library: `sudo apt install libgamemode0:i386`. See [Troubleshooting](Troubleshooting-Guide#gamemode-reports-not-active).

## Maintenance

### How do I update all gaming software?

```bash
sudo python3 debian_gaming_setup.py --update
```

### How do I update the script itself?

```bash
sudo python3 debian_gaming_setup.py --self-update
```

### Where are log files?

`~/gaming_setup_logs/gaming_setup_YYYYMMDD_HHMMSS.log` — a new log file per session. State in `installation_state.json`, rollback data in `rollback_manifest.json`.

## Security

### Does the script run as root?

Yes. Installing system packages and GPU drivers requires root privileges. The script uses `SUDO_USER` to ensure files are owned by your user account, not root.

### How is security handled?

No `shell=True`, no `eval()`, bounded network reads, secure temp files, atomic state writes, SHA512 checksum verification, `py_compile` validation before self-update. See [Security Policy](Security-Policy).

### How do I report a security vulnerability?

Use [GitHub Security Advisories](https://github.com/Sandler73/Debian-Gaming-Setup-Project/security/advisories/new) for private reporting.

## Development

### How do I run the tests?

```bash
make install-dev
make test    # 136 tests
```

See [Development Guide](Development-Guide) and [Setup Guide](Setup-Guide).

### How do I contribute?

Fork, branch, make changes, run `make check`, submit PR. See [Contributing](Contributing) and [CONTRIBUTING.md](https://github.com/Sandler73/Debian-Gaming-Setup-Project/blob/main/CONTRIBUTING.md).

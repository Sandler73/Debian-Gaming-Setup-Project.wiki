# Frequently Asked Questions

## General

### What does this script do?
It automates the installation of a complete gaming environment on Debian-based Linux: GPU drivers, gaming platforms (Steam, Lutris, Heroic), compatibility layers (Wine, Proton), performance tools (MangoHud, GameMode), and system optimizations.

### Which distributions are supported?
All Debian-based distributions including Ubuntu, Linux Mint, Pop!_OS, Debian, Kali, Elementary OS, Zorin OS, and KDE neon. The script uses a 7-step codename resolution chain that handles derivatives automatically.

### Does it require root?
Yes. Package installation (`apt-get`), driver setup, and system configuration require root privileges. Run with `sudo`.

### What Python version do I need?
Python 3.12 or later. The script uses modern features (StrEnum, dataclass slots, walrus operators) that require 3.12+.

### Is it safe to run on a production system?
The script is designed for desktop gaming systems. Use `--dry-run` to preview changes, and `--rollback` is available if you need to undo. That said, always have backups of important data before making system changes.

## Installation

### How long does it take?
Typically 15-30 minutes depending on internet speed, package count, and GPU driver size.

### Can I choose what to install?
Yes. Use interactive mode (no flags) for step-by-step choices, or specify exactly what you want with CLI flags like `--steam --lutris --mangohud`.

### What are presets?
Presets are predefined bundles of components: `minimal` (Steam + drivers), `standard` (common gaming stack), `complete` (everything), and `streaming` (optimized for streaming).

### Can I run it multiple times?
Yes. The script detects already-installed components and offers to reinstall or skip them.

### Does it modify my system irreversibly?
No. The rollback engine records every action. Use `--rollback` to reverse all changes. Preview with `--rollback --dry-run` first.

## GPU Drivers

### How does it detect my GPU?
Three methods: `lspci` for hardware detection, `dpkg -s` for installed driver packages, and `ubuntu-drivers` (Ubuntu-family) or `apt-cache search` (Debian) for available drivers.

### Will it install the correct NVIDIA driver?
Yes. The script dynamically detects the recommended driver version — it never hardcodes a driver number.

### I have an AMD GPU — what gets installed?
Mesa drivers with Vulkan support (`mesa-vulkan-drivers`), including 32-bit compatibility libraries.

### I'm in a VM — will it work?
Yes. The script detects VMware, VirtualBox, KVM/QEMU, Hyper-V, Xen, and Parallels, and installs the appropriate guest tools.

## Performance

### What is the performance launcher?
`~/launch-game.sh` is a generated bash script that wraps game execution with GameMode (CPU optimization), MangoHud (FPS overlay), and CPU governor tuning. It auto-restores settings when the game exits.

### What is MangoHud?
A Vulkan/OpenGL overlay that displays FPS, CPU/GPU usage, temperatures, and frame timing. Enabled via `MANGOHUD=1` environment variable.

### What is GameMode?
A daemon by Feral Interactive that temporarily applies CPU/GPU optimizations while a game is running: governor changes, I/O priority, GPU power state.

## Maintenance

### How do I update gaming components?
```bash
sudo python3 debian_gaming_setup.py --update
```

### How do I update the script itself?
```bash
sudo python3 debian_gaming_setup.py --self-update
```

### How do I undo everything?
```bash
# Undo the last installation session
sudo python3 debian_gaming_setup.py --rollback

# Full removal of ALL gaming components (not just last session)
sudo python3 debian_gaming_setup.py --uninstall
```

### Where are log files?
`~/gaming_setup_logs/gaming_setup_YYYYMMDD_HHMMSS.log` — a new log file is created for each run.

## Security

### Does the script use shell=True?
No. All subprocess calls use list form (`subprocess.run(["cmd", "arg"])`) to prevent command injection.

### Does it download and execute scripts?
Only for Waydroid's repository setup. The downloaded script is validated (shebang check, not HTML) before execution, and temporary files use secure `tempfile.mkdtemp()` directories.

### Are downloads verified?
GE-Proton downloads are verified with SHA512 checksums. Self-updates are validated with `py_compile` before replacing the running script.

### Has the script been audited?
Yes. A comprehensive security audit was conducted for v3.0.0 using OWASP CRG, NIST SP 800-218, and CWE/SANS Top 25 standards. See `tasks/audit_report.md` for the full report.

## Testing & CI/CD

### How do I run the tests?
```bash
pip install pytest pytest-cov
make check  # Or: pytest tests/ -v
```

### What do the tests cover?
90 tests across 3 categories: 42 unit tests (pure functions, enums, dataclasses), 24 integration tests (mocked subprocess and I/O), and 24 security/host-safety tests (static analysis and runtime behavior).

### Is there a CI/CD pipeline?
Yes. GitHub Actions runs lint, test (Python 3.12 + 3.13), security scan (Bandit), and automated release on every push and PR.

## Troubleshooting

### Where do I report bugs?
[Open an issue on GitHub](https://github.com/Sandler73/Debian-Gaming-Setup-Project/issues/new) with your distro info, Python version, GPU type, and log file content.

### The script crashed — what do I do?
1. Check the log file: `ls -lt ~/gaming_setup_logs/*.log | head -1`
2. Look for the error: `grep -i error ~/gaming_setup_logs/gaming_setup_*.log | tail -5`
3. State is auto-saved on crash — you can resume or rollback safely

See [Troubleshooting Guide](Troubleshooting-Guide) for detailed solutions.

# Troubleshooting Guide

Comprehensive solutions for every known issue category: installation errors, GPU/driver problems, gaming platform issues, performance problems, and system-level failures.

## Table of Contents

- [Quick Diagnostics](#quick-diagnostics)
- [Installation Errors](#installation-errors)
- [GPU and Driver Issues](#gpu-and-driver-issues)
- [Steam Issues](#steam-issues)
- [Wine and Proton Issues](#wine-and-proton-issues)
- [Flatpak Issues](#flatpak-issues)
- [Performance Issues](#performance-issues)
- [Launcher Issues](#launcher-issues)
- [MangoHud Issues](#mangohud-issues)
- [Network and Repository Issues](#network-and-repository-issues)
- [Rollback and Recovery](#rollback-and-recovery)
- [Log Analysis](#log-analysis)
- [Reporting Bugs](#reporting-bugs)

---

## Quick Diagnostics

Run these commands to quickly assess your system state:

```bash
# Check what was installed
cat ~/gaming_setup_logs/installation_state.json | python3 -m json.tool

# View latest session log
ls -t ~/gaming_setup_logs/gaming_setup_*.log | head -1 | xargs tail -50

# Search for errors in all logs
grep -i "error\|failed\|warning" ~/gaming_setup_logs/gaming_setup_*.log | tail -20

# Check GPU driver status
glxinfo | grep "OpenGL renderer"
# Expected: your GPU model. BAD: "llvmpipe" (means no hardware acceleration)

# Check key binaries
for bin in steam lutris wine mangohud gamemoded; do
    which $bin 2>/dev/null && echo "✓ $bin found" || echo "✗ $bin not found"
done
```

---

## Installation Errors

### "dpkg lock" or "Could not get lock"

**Cause:** Another package manager (apt, Software Center, unattended-upgrades) is running.

**Fix:**
```bash
# Check what's running
ps aux | grep -E 'apt|dpkg'

# Wait for automatic updates to finish, then retry
# OR kill the process (use caution):
sudo killall apt-get 2>/dev/null
sudo rm /var/lib/dpkg/lock-frontend 2>/dev/null
sudo dpkg --configure -a
```

### "E: Unable to locate package"

**Cause:** Package not available for your distribution/version, or package lists are stale.

**Fix:**
```bash
sudo apt-get update
# Then retry. The script uses _check_package_available() to verify before installing
# and automatically skips unavailable packages.
```

### "Package has no installation candidate"

**Cause:** Package metadata exists but no installable version is available (common on ZorinOS and other derivatives).

**Fix:** The script (v3.3.0+) uses `apt-cache policy` to detect this condition and skips affected packages automatically. If you're on an older version, update the script.

### "Syntax error" or "Python version" errors

**Cause:** Running with Python < 3.12. The script requires StrEnum, slots, walrus operators, and PEP 585/604 type hints.

**Fix:**
```bash
python3 --version  # Must be 3.12+
# If older:
sudo add-apt-repository ppa:deadsnakes/ppa
sudo apt-get update && sudo apt-get install python3.12
sudo python3.12 debian_gaming_setup.py
```

### System upgrade hangs and never completes

**Cause:** Interactive dpkg configuration prompts blocking in the background (fixed in v3.2.0).

**Fix:** The script now uses `--force-confold` and `--force-confdef` dpkg options. If stuck on an older version, press `Ctrl+C` and re-run with `--skip-update`.

### "Hash Sum mismatch" during apt-get update

**Cause:** Corrupted package cache or CDN issue.

**Fix:**
```bash
sudo rm -rf /var/lib/apt/lists/*
sudo apt-get clean
sudo apt-get update
```

---

## GPU and Driver Issues

### NVIDIA driver not loading after install

**Possible causes and fixes:**

1. **Secure Boot enabled** — NVIDIA proprietary drivers aren't signed by default
   ```bash
   # Check: 
   mokutil --sb-state
   # Fix: Disable Secure Boot in BIOS/UEFI settings
   ```

2. **Kernel module not built** — DKMS may have failed
   ```bash
   sudo dkms status
   sudo dkms autoinstall
   sudo update-initramfs -u
   sudo reboot
   ```

3. **Wrong driver version** — Incompatible with your GPU
   ```bash
   # Check which driver is installed
   dpkg -l | grep nvidia-driver
   # Reinstall with auto-detection
   sudo apt purge nvidia-* libnvidia-*
   sudo python3 debian_gaming_setup.py --nvidia
   ```

### "glxinfo shows llvmpipe" (no hardware acceleration)

**Cause:** GPU driver not loaded or not installed.

```bash
# Check loaded kernel modules
lsmod | grep -E 'nvidia|amdgpu|i915'

# If empty, the driver isn't loaded. Check dmesg:
dmesg | grep -iE 'nvidia|amdgpu|drm'

# Reinstall driver
sudo python3 debian_gaming_setup.py --nvidia  # or --amd or --intel
sudo reboot
```

### AMD GPU: "amdgpu module not loaded"

```bash
# Check if module exists
modinfo amdgpu

# Force load
sudo modprobe amdgpu

# If it fails, check for firmware issues
dmesg | grep -i firmware
# You may need: sudo apt install linux-firmware
```

### Intel GPU: no Vulkan support

```bash
# Install Vulkan loader for Intel
sudo apt install mesa-vulkan-drivers vulkan-tools

# Verify
vulkaninfo --summary
```

---

## Steam Issues

### Steam won't launch

```bash
# Run from terminal to see errors
steam

# Clear cache
rm -rf ~/.steam/steam/appcache/

# Reinstall Steam runtime
steam --reset

# Nuclear option: full reinstall
sudo apt purge steam-installer
rm -rf ~/.steam ~/.local/share/Steam
sudo apt install steam-installer
```

### Steam games crash immediately

1. **Verify game files:** Right-click game → Properties → Installed Files → Verify
2. **Try different Proton:** Right-click → Properties → Compatibility → Force Proton version
3. **Check ProtonDB:** [protondb.com](https://www.protondb.com/) for game-specific fixes
4. **Install 32-bit libraries:**
   ```bash
   sudo apt install libgl1-mesa-dri:i386 mesa-vulkan-drivers:i386
   ```

### Steam "content servers unreachable"

```bash
# Check DNS
nslookup steamcommunity.com

# Try different DNS
echo "nameserver 8.8.8.8" | sudo tee /etc/resolv.conf

# Clear Steam download cache
steam → Settings → Downloads → Clear Download Cache
```

---

## Wine and Proton Issues

### Wine programs show black screen

1. **Try GE-Proton** instead of default Proton
2. **Force OpenGL:** Add to Steam Launch Options: `PROTON_USE_WINED3D=1 %command%`
3. **Check Vulkan:** `vulkaninfo --summary` — ensure it shows your GPU
4. **Install DXVK:** `sudo python3 debian_gaming_setup.py --dxvk`

### "WineHQ repository: codename not found"

**Cause:** Your distribution's codename isn't recognized by WineHQ.

**Fix:** The script's 7-step codename resolution chain handles this automatically. If it still fails, check:
```bash
# What codename was resolved
grep "wine\|codename" ~/gaming_setup_logs/gaming_setup_*.log | tail -5
```

### GE-Proton checksum verification failed

**In dry-run mode:** This was a known bug (fixed in v3.4.2). The checksum tried to read a file that wasn't downloaded in dry-run mode.

**In normal mode:** The download may be corrupted. Delete and retry:
```bash
rm -rf ~/.steam/root/compatibilitytools.d/GE-Proton*
sudo python3 debian_gaming_setup.py --ge-proton
```

---

## Flatpak Issues

### "Flatpak not installed"

```bash
sudo apt install flatpak
flatpak remote-add --if-not-exists flathub https://dl.flathub.org/repo/flathub.flatpakrepo
```

### Flatpak apps can't access files

```bash
# Grant filesystem access
flatpak override --user --filesystem=home com.example.App

# Or use Flatseal for GUI permission management
flatpak install flathub com.github.tchx84.Flatseal
```

### Flatpak apps have no sound

```bash
# Check PulseAudio/PipeWire permission
flatpak permission-list | grep pulse

# Grant if missing
flatpak override --user --socket=pulseaudio com.example.App
```

---

## Performance Issues

### Games run but FPS is low

Diagnostic checklist:

```bash
# 1. GPU driver loaded?
glxinfo | grep "OpenGL renderer"
# Must show your GPU, NOT "llvmpipe"

# 2. Vulkan working?
vulkaninfo --summary

# 3. GameMode active?
gamemoded --status

# 4. CPU governor?
cat /sys/devices/system/cpu/cpu0/cpufreq/scaling_governor
# Should be "performance" when using the launcher

# 5. Compositor disabled?
# KDE: System Settings → Display → Compositor → disable
# GNOME: usually auto-disables for fullscreen

# 6. Use the performance launcher
~/launch-game.sh steam
```

### MangoHud shows 0 FPS

**Cause:** Game uses OpenGL, not Vulkan. MangoHud's Vulkan layer can't intercept OpenGL.

**Fix:** Use `MANGOHUD_DLSYM=1` for OpenGL games:
```
MANGOHUD_DLSYM=1 mangohud %command%
```

### GameMode reports "not active"

```bash
# Check if the daemon is running
systemctl --user status gamemoded

# Start it
systemctl --user start gamemoded

# Install 32-bit library (needed for Steam)
sudo apt install libgamemode0:i386
```

---

## Launcher Issues

### "Permission denied" running launch-game.sh

```bash
chmod +x ~/launch-game.sh
```

### CPU governor doesn't change

```bash
# Check if cpupower is installed
which cpupower

# Check kernel support
ls /sys/devices/system/cpu/cpu0/cpufreq/
# Must contain scaling_governor

# Some VMs don't expose CPU frequency controls
```

### "Wrong ELF class: ELFCLASS64" errors

**Cause:** 32-bit Steam subprocess loading 64-bit MangoHud library via LD_PRELOAD.

**Fix:** The launcher uses `MANGOHUD=1` environment variable (not LD_PRELOAD) since v2.5.0. Regenerate the launcher:
```bash
sudo python3 debian_gaming_setup.py --launcher
```

See [Launcher Guide](Launcher-Guide) for complete documentation.

---

## MangoHud Issues

### Overlay doesn't appear

1. **Check toggle key:** Right Shift + F12 (default)
2. **Verify installation:** `mangohud --version`
3. **Check config:** `cat ~/.config/MangoHud/MangoHud.conf`
4. **For Steam:** Set Launch Options to `mangohud %command%`
5. **For non-Vulkan games:** Use `MANGOHUD_DLSYM=1 mangohud %command%`

### Overlay appears but shows wrong data

Edit `~/.config/MangoHud/MangoHud.conf`:
```ini
# Ensure these lines are present
gpu_stats
cpu_stats
fps
```

---

## Network and Repository Issues

### "Could not resolve host"

```bash
# Check DNS
nslookup archive.ubuntu.com

# Try Google DNS
echo "nameserver 8.8.8.8" | sudo tee /etc/resolv.conf
```

### "Certificate verification failed"

```bash
sudo apt install ca-certificates
sudo update-ca-certificates
```

### Third-party repository GPG key expired

```bash
# The script's clean_broken_repos() handles this automatically
# Manual fix:
sudo python3 debian_gaming_setup.py --cleanup
```

---

## Rollback and Recovery

### Undo the last installation session

```bash
# Preview what would be rolled back
sudo python3 debian_gaming_setup.py --rollback --dry-run

# Execute rollback
sudo python3 debian_gaming_setup.py --rollback
```

### Full removal of all gaming components

```bash
sudo python3 debian_gaming_setup.py --uninstall
```

### Rollback manifest is corrupted

```bash
# Check the manifest
cat ~/gaming_setup_logs/rollback_manifest.json | python3 -m json.tool

# If corrupted, delete it (you lose rollback capability for past sessions)
rm ~/gaming_setup_logs/rollback_manifest.json
```

### Script crashed mid-install

The rollback manifest is saved atomically after each action. Even after a crash, you can rollback:
```bash
sudo python3 debian_gaming_setup.py --rollback
```

---

## Log Analysis

### Log File Locations

| File | Path | Content |
|:---|:---|:---|
| Session log | `~/gaming_setup_logs/gaming_setup_YYYYMMDD_HHMMSS.log` | Full execution log |
| State file | `~/gaming_setup_logs/installation_state.json` | What was installed |
| Rollback manifest | `~/gaming_setup_logs/rollback_manifest.json` | Reversible actions |

### Useful Log Queries

```bash
# All errors
grep ERROR ~/gaming_setup_logs/gaming_setup_*.log

# All warnings
grep WARNING ~/gaming_setup_logs/gaming_setup_*.log

# Failed commands (with stderr)
grep "Command returned\|Command failed" ~/gaming_setup_logs/gaming_setup_*.log

# GPU detection details
grep "GPU detection\|lspci\|glxinfo" ~/gaming_setup_logs/gaming_setup_*.log

# Package availability results
grep "Pre-flight\|_check_package" ~/gaming_setup_logs/gaming_setup_*.log

# Codename resolution
grep "codename\|Distro resolver" ~/gaming_setup_logs/gaming_setup_*.log
```

---

## Reporting Bugs

If you can't resolve an issue, file a bug report:

1. **Use the template:** [Bug Report Form](https://github.com/Sandler73/Debian-Gaming-Setup-Project/issues/new?template=bug_report.yml)
2. **Include your log file:** `cat ~/gaming_setup_logs/gaming_setup_*.log | tail -100`
3. **Include system info:**
   ```bash
   cat /etc/os-release
   python3 --version
   uname -a
   lspci | grep VGA
   ```
4. **Describe:** What you did, what you expected, what happened instead

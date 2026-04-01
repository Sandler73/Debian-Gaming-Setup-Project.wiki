# Troubleshooting Guide

Common issues and their solutions when using the Debian Gaming Setup Script.

## Installation Issues

### "Python 3.12 or later required"

The script requires Python 3.12+. Check your version:

```bash
python3 --version
```

**Fix for Ubuntu 22.04 (ships with 3.10):**
```bash
sudo add-apt-repository ppa:deadsnakes/ppa
sudo apt update
sudo apt install python3.12
python3.12 debian_gaming_setup.py
```

### "dpkg lock" Error

Another package manager is running. Wait for it to finish or:

```bash
# Check what's holding the lock
sudo fuser /var/lib/dpkg/lock-frontend

# Wait for automatic updates to finish, then retry
sudo python3 debian_gaming_setup.py
```

### "Unable to locate package"

The package isn't available for your distribution. The script handles this automatically for most cases through `_check_package_available()` and `_resolve_package_name()`. If you still see this:

- Run `sudo apt update` first
- Check if your sources.list has the correct repositories
- Some packages are only available on Ubuntu, not Debian (the script falls back where possible)

## GPU Driver Issues

### NVIDIA Driver Not Detected

The script uses three detection methods (dpkg, ubuntu-drivers, apt-cache). If none work:

```bash
# Manual check
lspci | grep -i nvidia
nvidia-smi  # If driver is already installed
```

**Fix:** Install manually with `sudo apt install nvidia-driver-XXX` where XXX is the version number for your card.

### AMD GPU — Vulkan Not Working

```bash
# Verify Vulkan is installed
vulkaninfo | head -20

# If missing
sudo apt install mesa-vulkan-drivers mesa-vulkan-drivers:i386
```

### "wrong ELF class: ELFCLASS64"

A 64-bit library is being loaded into a 32-bit process (common with Steam). The performance launcher (v2.5.0+) fixes this by using `MANGOHUD=1` instead of LD_PRELOAD. Update to v3.4.1 or use Steam Launch Options instead.

## Performance Launcher Issues

### "command not found" when using launch-game.sh

The launcher may not be in your PATH or may not be executable:

```bash
chmod +x ~/launch-game.sh
~/launch-game.sh --help  # Verify it works
```

### Flatpak App "command not found"

The launcher includes a Flatpak resolver that maps app names to `flatpak run` commands. If it's not resolving:

```bash
# Check if the app is installed via Flatpak
flatpak list --app | grep -i lutris

# Launch directly
flatpak run net.lutris.Lutris
```

### MangoHud Overlay Not Showing

1. Verify MangoHud is installed: `mangohud --version`
2. Use `MANGOHUD=1` environment variable (not LD_PRELOAD)
3. For Steam games, add `MANGOHUD=1 %command%` to Launch Options
4. Check `~/.config/MangoHud/MangoHud.conf` exists

### GameMode Not Activating

```bash
# Check if GameMode daemon is running
gamemoded --status

# If not installed
sudo apt install gamemode

# Verify the library is findable
ldconfig -p | grep libgamemodeauto
```

## Rollback Issues

### Rollback Doesn't Undo Everything

The rollback engine only tracks actions performed by the script. Changes made manually or by other tools are not tracked. Check the manifest:

```bash
cat ~/gaming_setup_logs/rollback_manifest.json | python3 -m json.tool
```

### "No rollback manifest found"

The script hasn't been run yet, or the manifest was archived after a previous rollback.

```bash
# Check for archived manifests
ls ~/gaming_setup_logs/rollback_manifest*
```

## Network Issues

### "Could not reach GitHub"

GitHub API calls may fail due to rate limiting or network restrictions.

```bash
# Test connectivity
curl -s https://api.github.com/rate_limit

# If behind a proxy, set environment variables
export http_proxy=http://proxy:port
export https_proxy=http://proxy:port
```

### Self-Update Fails

```bash
# Manual update
wget https://raw.githubusercontent.com/Sandler73/Debian-Gaming-Setup-Project/main/debian_gaming_setup.py -O debian_gaming_setup.py.new
python3 -m py_compile debian_gaming_setup.py.new  # Verify syntax
mv debian_gaming_setup.py.new debian_gaming_setup.py
chmod +x debian_gaming_setup.py
```

## Waydroid Issues

### Waydroid Requires Wayland

Waydroid only works on Wayland sessions. Check your session type:

```bash
echo $XDG_SESSION_TYPE  # Should say "wayland"
```

If using X11, you'll need to switch to a Wayland session in your display manager.

### Waydroid Script Validation Failed

The downloaded setup script is validated before execution. If validation fails, the download may have returned an HTML error page. Check your internet connection and try again.

## Log Files

All operations are logged to `~/gaming_setup_logs/`:

```bash
# View the latest log
ls -lt ~/gaming_setup_logs/gaming_setup_*.log | head -1 | xargs cat

# Search for errors
grep -i "error\|fail\|warn" ~/gaming_setup_logs/gaming_setup_*.log | tail -20
```

## Still Stuck?

1. Check the [FAQ](Frequently-Asked-Questions) for more answers
2. Search [existing issues](https://github.com/Sandler73/Debian-Gaming-Setup-Project/issues)
3. [Open a new issue](https://github.com/Sandler73/Debian-Gaming-Setup-Project/issues/new) with your log file, distro info, and error output

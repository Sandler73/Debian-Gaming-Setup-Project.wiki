# Quick Start

Get gaming on Debian-based Linux in under 30 minutes.

## Prerequisites

- Debian-based distribution (Ubuntu 22.04+, Linux Mint, Pop!_OS, Kali, etc.)
- Python 3.12 or later
- Root/sudo access
- Active internet connection
- 5 GB free disk space (10+ GB recommended)

### Verify Prerequisites

```bash
python3 --version    # Must be 3.12+
sudo echo "ok"       # Must have sudo access
```

## Step 1: Download

```bash
wget https://raw.githubusercontent.com/Sandler73/Debian-Gaming-Setup-Project/main/debian_gaming_setup.py
```

## Step 2: Check System

```bash
sudo python3 debian_gaming_setup.py --check-requirements
```

This validates disk space, RAM, Python version, network connectivity, and dpkg lock status.

## Step 3: Choose Your Setup

### Option A: Interactive Mode (Recommended for First-Time)

```bash
sudo python3 debian_gaming_setup.py
```

The script will detect your system, GPU, and VM status, then ask you step-by-step what to install.

### Option B: Preset Mode (One Command)

```bash
# Minimal — Steam + drivers only
sudo python3 debian_gaming_setup.py --preset minimal -y

# Standard — Steam, Lutris, Wine, performance tools
sudo python3 debian_gaming_setup.py --preset standard -y

# Complete — Everything including Waydroid and all tools
sudo python3 debian_gaming_setup.py --preset complete -y

# Streaming — Optimized for game streaming
sudo python3 debian_gaming_setup.py --preset streaming -y
```

### Option C: Custom Selection

```bash
sudo python3 debian_gaming_setup.py -y \
    --nvidia --steam --lutris --heroic \
    --mangohud --gamemode --goverlay
```

## Step 4: Post-Install

After installation completes, the script shows a summary and creates a performance launcher at `~/launch-game.sh`.

### Launch a Game with Performance Optimizations

```bash
~/launch-game.sh steam
~/launch-game.sh lutris
~/launch-game.sh heroic
```

### Configure Steam Proton

1. Open Steam → Settings → Compatibility
2. Enable "Enable Steam Play for all titles"
3. Select Proton Experimental or the latest GE-Proton version

## Helpful Commands

```bash
# Check what's installed
sudo python3 debian_gaming_setup.py --check-requirements

# Update all gaming components
sudo python3 debian_gaming_setup.py --update

# Check for script updates
sudo python3 debian_gaming_setup.py --self-update

# Undo everything the script installed
sudo python3 debian_gaming_setup.py --rollback

# Preview what would happen without making changes
sudo python3 debian_gaming_setup.py --preset standard --dry-run
```

## Next Steps

- [Usage Guide](Usage-Guide) — Complete reference for all features
- [Configuration Reference](Configuration-Reference) — All CLI flags and presets
- [FAQ](Frequently-Asked-Questions) — Common questions answered
- [Troubleshooting](Troubleshooting-Guide) — Fix common issues

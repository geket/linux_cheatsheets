# Linux Root (`/`) Cleanup Cheatsheet

Practical commands for reclaiming space on a full root (`/`) partition: pruning old kernels, vacuuming `systemd` journals, clearing package caches, and finding large directories.

## 1. Removing Older, Unused Kernels

Linux stores several kernel versions in case something breaks. Removing old ones frees significant space on `/` and `/boot`.

```bash
# Check your running kernel (never remove this one)
uname -r

# Example output shapes:
# 6.*.*-*-amd64
# 5.*.*-*-amd64
# 4.*.*-*-amd64

# List installed kernel images and headers
dpkg --list | grep -E 'linux-image|linux-headers'

# Automatically remove kernels and dependencies the system deems unnecessary
sudo apt autoremove --purge

# Update GRUB so the remaining/latest kernels are detected
sudo update-grub

# Reboot to verify the remaining kernel boots cleanly
sudo reboot

```

## 2. Managing Logs & Temporary Files

```bash
# Check current systemd journal disk usage
journalctl --disk-usage

# Vacuum journal logs down to a target size
sudo journalctl --vacuum-size=500M

# Delete journal logs older than 7 days
sudo journalctl --vacuum-time=7d

# Rotate active journal files before vacuuming (optional)
sudo journalctl --rotate

# Clear old compressed rotated logs outside journald
sudo find /var/log -type f -name '*.gz' -delete
sudo find /var/log -type f -name '*.[0-9]' -delete

```

## 3. Package Manager Caches (APT)

```bash
# Check APT cache size
du -sh /var/cache/apt/archives

# Remove cached packages that can no longer be downloaded
sudo apt autoclean

# Wipe the entire APT package cache
sudo apt clean

```

## 4. Finding Space Hogs on `/`

```bash
# Filesystem usage summary (check Use% on /)
df -h /

# Top-level directories inside / sorted by size
sudo du -xhd1 / 2>/dev/null | sort -hr

# Largest files over 500 MB (excluding virtual filesystems)
sudo find / -xdev -type f -size +500M -exec du -h {} + 2>/dev/null | sort -hr | head -n 25

# Interactive TUI disk analyzer (if installed)
sudo ncdu -x /

```

## 5. Orphaned Files, Snap/Flatpak & Temp Directories

```bash
# Check /tmp and /var/tmp usage
du -sh /tmp /var/tmp

# Remove leftover crash dumps (if systemd-coredump is used)
sudo rm -rf /var/lib/systemd/coredump/*

# List old disabled Snap revisions (if using snapd)
snap list --all | awk '/disabled/{print $1, $3}'

# Prune unused Flatpak runtimes (if using flatpak)
flatpak uninstall --unused

```

## 6. Quick Safety Checks Before Deleting

* **Keep at least one fallback kernel:** Always leave your running kernel (`uname -r`) plus one known-good backup kernel installed.
* **Watch for mounted sub-filesystems:** Use `du -x` or `find -xdev` so `/mnt`, `/media`, or separate `/home` mounts do not skew root (`/`) measurements.
* **Verify free space after cleanup:** Re-run `df -h /` and `journalctl --disk-usage` to confirm space was actually released (open file descriptors can hold space until a service or reboot releases them).

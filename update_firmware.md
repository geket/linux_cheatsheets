# Linux Firmware Update Cheatsheet (`fwupd`)

Updating firmware with `fwupd` — are you tired of having to flash a bootable disk to a USB? Did the manufacturer give you a `.exe` to update your BIOS while you are on Linux? Here is the solution using `fwupd`'s `fwupdmgr` command.

## 1. Check & Install Updates (Standard Workflow)

```bash
# Force refresh metadata from LVFS (Linux Vendor Firmware Service)
fwupdmgr refresh --force

# Check for available firmware updates
fwupdmgr get-updates

# Update firmware (may prompt you to restart to apply)
fwupdmgr update

```

## 2. Inspect Devices & Firmware Status

```bash
# List all fwupd-supported devices and current firmware versions
fwupdmgr get-devices

# Show detailed history of previous firmware updates
fwupdmgr get-history

# View configured firmware remotes (e.g., lvfs, lvfs-testing)
fwupdmgr get-remotes

# Check UEFI Secure Boot and security attributes
fwupdmgr security

```

## 3. Install `fwupd` (If Not Installed)

```bash
# Debian / Ubuntu
sudo apt update && sudo apt install -y fwupd

# Fedora / RHEL
sudo dnf install -y fwupd

# Arch Linux
sudo pacman -S fwupd

```

## 4. Enable Testing / Extra Remotes (Optional)

Some vendors push updates to `lvfs-testing` before promoting them to stable `lvfs`:

```bash
# Enable testing remote
fwupdmgr enable-remote lvfs-testing
fwupdmgr refresh --force
fwupdmgr get-updates

# Disable it again when done
fwupdmgr disable-remote lvfs-testing

```

## 5. Manual `.cab` Firmware Installation

If your manufacturer provides a `.cab` archive directly instead of publishing to LVFS:

```bash
# Verify and install a local .cab firmware package
fwupdmgr install /path/to/firmware.cab

# Allow reinstalling or downgrading if explicitly needed
fwupdmgr install --allow-reinstall --allow-older /path/to/firmware.cab

```

## 6. Service & Troubleshooting

```bash
# Ensure the fwupd daemon is running
sudo systemctl status fwupd
sudo systemctl restart fwupd

# View fwupd logs for debugging failed updates
journalctl -u fwupd -b --no-pager

# Confirm UEFI Capsule updates are enabled (required for BIOS/UEFI updates)
ls /sys/firmware/efi/efivars/ | grep -i fwupd

```

## Quick Safety Notes

* Keep laptops plugged into **AC power** and ensure sufficient battery charge before running `fwupdmgr update`.
* Do not interrupt power during a reboot while UEFI/BIOS firmware is flashing.
* If your hardware is not listed in `fwupdmgr get-devices`, the vendor likely does not publish Linux/LVFS firmware packages for that device.

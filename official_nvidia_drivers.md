# Official NVIDIA Drivers on Linux Cheatsheet

Practical workflow for installing, keeping in sync, and troubleshooting NVIDIA drivers on Linux (focused on Debian/Ubuntu `apt` workflows, with notes for other distros).

## 1. Identify Hardware & Kernel

```bash
# Confirm NVIDIA GPU and PCI IDs
lspci -nnk | grep -iEA3 'vga|3d|display'

# Check running kernel and architecture
uname -r
dpkg --print-architecture

```

## 2. Install Headers First (Keep DKMS in Sync)

DKMS rebuilds the NVIDIA kernel modules whenever your kernel updates. Missing or mismatched headers are one of the most common reasons `nvidia` fails to load after an upgrade.

```bash
# Debian / Ubuntu (amd64)
sudo apt update
sudo apt install -y linux-headers-amd64

# Alternative if you want headers matching the exact running kernel
sudo apt install -y "linux-headers-$(uname -r)"

```

## 3. Install Official NVIDIA Drivers

### Debian / Ubuntu (APT / NVIDIA Repo)

```bash
# Enable contrib / non-free / non-free-firmware (Debian) as applicable
sudo apt install -y nvidia-driver firmware-misc-nonfree

# Optional: CUDA toolkit / compute stack if needed
sudo apt install -y nvidia-cuda-toolkit

```

### Fedora / Arch (Quick Reference)

```bash
# Fedora (RPM Fusion)
sudo dnf install -y akmod-nvidia xorg-x11-drv-nvidia-cuda

# Arch Linux
sudo pacman -S nvidia-dkms nvidia-utils lib32-nvidia-utils

```

## 4. Verify After Reboot

```bash
sudo reboot

# Primary health & driver check
nvidia-smi

# Verify kernel modules and DRM binding
lsmod | grep -iE 'nvidia|nouveau'
cat /sys/module/nvidia/version

```

## 5. Troubleshooting with `nvidia-smi`

| Symptom / Output | Likely Cause | First Check / Fix |
| --- | --- | --- |
| `NVIDIA-SMI has failed because it couldn't communicate with the NVIDIA driver` | Module not loaded, DKMS build failed, or `nouveau` still active | Check `dkms status`, `dmesg`, and Secure Boot |
| `No devices were found` | GPU disabled in BIOS/UEFI, MUX/dGPU off, or power/PCIe issue | Check `lspci` and firmware/BIOS dGPU settings |
| `Persistence mode` / high idle power or clocks | Driver running without daemon or display server | Check `nvidia-smi -q -d POWER,CLOCK` and `nvidia-persistenced` |
| Works before reboot, breaks after `apt upgrade` | Headers missing or kernel ahead of DKMS build | Reinstall `linux-headers-amd64` and rebuild DKMS |

```bash
# Check DKMS build/install status
dkms status

# Inspect kernel messages for NVIDIA, Nouveau, or ACPI/PCIe errors
sudo dmesg -T | grep -iE 'nvidia|nouveau|nvrm|firmware'

# Detailed telemetry & persistence check
nvidia-smi -q | head -n 60
systemctl status nvidia-persistenced 2>/dev/null

```

## 6. Things Most People Glaze Over

* **Secure Boot + unsigned out-of-tree modules:** If Secure Boot is enabled and your NVIDIA modules are not MOK-signed, the kernel will reject them. Either enroll a MOK key (`mokutil`) or temporarily test with Secure Boot disabled in UEFI.
* **`nouveau` / `nova` / open-kernel conflicts:** Stale blacklists, conflicting `nvidia-open` vs proprietary packages, or initramfs built before the driver was ready can leave the GPU wedged. Rebuild initramfs after changes:
```bash
sudo update-initramfs -u

```


* **Laptop MUX switches & hybrid graphics (PRIME / Optimus):** On laptops, a BIOS/EC GPU mode or `nvidia-powerd` / RTD3 power-management state can make `nvidia-smi` wake the card or report `ERR!` until power state resets.
* **Wayland vs. X11 & `nvidia-drm.modeset=1`:** Wayland compositors generally expect DRM KMS enabled; check `/sys/module/nvidia_drm/parameters/modeset` (`Y`).
* **Partial upgrades & held packages:** Mixing distro repos with NVIDIA's `.run` installer is a classic footgun—prefer one package path, and avoid `nvidia-smi` alone to judge CUDA readiness (`nvcc --version` if developing).
* **PCIe Gen / link width drops:** Thermal throttling or riser/slot issues can downshift link speed; verify `nvidia-smi -q` PCIe link generation/width against hardware specs.
* **Zombie processes holding VRAM:** Before unloading/reinstalling modules, check what owns GPU memory:
```bash
sudo fuser -v /dev/nvidia* 2>/dev/null

```

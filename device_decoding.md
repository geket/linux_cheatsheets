# Linux Hardware, Firmware, PCIe, USB & Device Decoding Cheatsheet

Use this cheatsheet to inspect motherboard/BIOS metadata, decode PCIe and USB topologies, check loaded drivers, and audit firmware versions.

## 1. System, Motherboard & Firmware (DMI / SMBIOS / UEFI)

```bash
# Motherboard / baseboard details (start here)
sudo dmidecode -t baseboard

# BIOS / UEFI vendor, version, release date, and supported features
sudo dmidecode -t bios

# Chassis, system model, serial, and UUID
sudo dmidecode -t system
sudo dmidecode -t chassis

# Processor, cache, and memory (DIMM) specs
sudo dmidecode -t processor
sudo dmidecode -t memory

# Dump all SMBIOS/DMI tables without filtering
sudo dmidecode

# Read sysfs DMI fields directly (no root needed for most)
head -n 50 /sys/class/dmi/id/* 2>/dev/null

# UEFI firmware variables, Secure Boot, and boot entries (if booted in EFI mode)
efibootmgr -v
mokutil --sb-state 2>/dev/null

# Check ACPI tables (DSDT/SSDT/BGRT) via acpidump (acpica-tools)
sudo acpidump -b && iasl -d dsdt.dat 2>/dev/null

```

## 2. PCIe Buses, Bridges, Chipsets & Devices

```bash
# List PCIe devices with bus IDs
lspci

# Verbose tree showing bridges, buses, and endpoint hierarchy
lspci -tv

# Numeric vendor:device IDs + kernel driver & module in use
lspci -nnk

# Detailed PCIe capabilities: link speed (GT/s), width (x1-x16), MSI/MSI-X, ACS, AER
sudo lspci -vvv | grep -E '^[0-9a-f]{2}:|LnkCap:|LnkSta:|Kernel driver'

# Filter a single device (e.g., GPU, NVMe, NIC)
sudo lspci -vvs 00:02.0

# Rescan PCIe bus after hotplug / firmware reload
echo 1 | sudo tee /sys/bus/pci/rescan

# Inspect PCIe AER (Advanced Error Reporting) & link status in kernel logs
sudo dmesg -T | grep -iE 'pcie|aer|link down|xhci'

```

## 3. USB Controllers, Hubs & Devices

```bash
# Concise list of USB devices with VID:PID
lsusb

# Tree view showing root hubs, speeds (480M, 5000M, 10000M), and device addresses
lsusb -t

# Full USB descriptors (bDeviceClass, bcdUSB, power, endpoints, strings)
sudo lsusb -v -d 1d6b:0002

# Live sysfs attributes for USB devices (manufacturer, product, speed, authorized)
for d in /sys/bus/usb/devices/*; do
  [ -f "$d/idVendor" ] && printf "%s  %s:%s  %sMbps  %s\n" \
    "$(basename "$d")" "$(cat "$d/idVendor")" "$(cat "$d/idProduct")" \
    "$(cat "$d/speed" 2>/dev/null)" "$(cat "$d/product" 2>/dev/null)"
done

# USB kernel events (connect/disconnect/reset/power errors)
sudo udevadm monitor --property --subsystem-match=usb

```

## 4. Storage, NVMe, SATA & Block Devices

```bash
# Block devices, partitions, mountpoints, and rotational vs SSD flag
lsblk -o NAME,TYPE,SIZE,FSTYPE,MOUNTPOINT,MODEL,SERIAL,ROTA

# Detailed hardware/transport info (WWN, vendor, transport)
lsblk -O

# NVMe controllers, namespaces, firmware revision, and PCIe health
sudo nvme list
sudo nvme smart-log /dev/nvme0

# SATA/SAS drives (SMART, firmware version, transfer mode)
sudo smartctl -i /dev/sda
sudo hdparm -I /dev/sda 2>/dev/null | grep -E 'Model|Firmware|Transport'

```

## 5. CPU, Chipset Topology, Memory & Sensors

```bash
# CPU architecture, cores, microcode revision, and flags
lscpu

# NUMA nodes, caches, and CPU-to-PCIe/device affinity
lscpu -e
numactl --hardware 2>/dev/null

# Hardware monitoring sensors (temps, fans, voltages)
sensors

# EDAC / ECC memory error counters (if EDAC modules are loaded)
grep -rn . /sys/devices/system/edac/mc/mc*/csrow*/ch*_ce_count 2>/dev/null

```

## 6. Graphics, Display, Audio, Network & Input

```bash
# GPU / DRM devices and kernel modesetting status
ls -la /dev/dri/
cat /sys/kernel/debug/dri/0/name 2>/dev/null

# Connected monitors and EDID summaries
for p in /sys/class/drm/card*-*/status; do
  echo "$p: $(cat "$p")"
done

# Audio cards and codecs
cat /proc/asound/cards
cat /proc/asound/card0/codec#* 2>/dev/null | grep -E 'Codec:|Address:|Vendor Id'

# Network interfaces, drivers, link speed, and NIC firmware version
ip -br link
for i in $(ls /sys/class/net/); do
  echo "=== $i ==="
  sudo ethtool -i "$i" 2>/dev/null | grep -E 'driver|version|firmware-version|bus-info'
done

# Input devices (keyboards, mice, touchpads, buttons)
cat /proc/bus/input/devices | grep -E 'N:|P:|H:|B: EV='

```

## 7. Firmware Blobs, Microcode & `fwupd`

```bash
# Check available firmware updates and current device firmware versions (LVFS)
fwupdmgr get-devices
fwupdmgr get-updates

# Loaded CPU microcode & early initramfs status
grep -i microcode /proc/cpuinfo | head -n 4
sudo dmesg | grep -iE 'microcode|firmware' | head -n 40

# List firmware files requested by drivers (from current boot logs)
sudo journalctl -b -k | grep -iE 'firmware.*(loading|request|failed|direct-firmware)'

```

## 8. All-in-One Summaries & Device-Tree / Sysfs Pivots

```bash
# Comprehensive hardware inventory (JSON/short/bus views)
sudo lshw -short
sudo dmidecode --type 0,1,2,3,4,17 | grep -E 'DMI type|Manufacturer:|Product Name:|Version:|Serial Number:|Speed:'

# Compact hardware summary (distro-dependent)
inxi -Fxz 2>/dev/null || hwinfo --short 2>/dev/null

# ARM / RISC-V / embedded Device Tree (when DMI/ACPI is absent)
ls /sys/firmware/devicetree/base/ 2>/dev/null
dtc -I fs -O dts /sys/firmware/devicetree/base 2>/dev/null | head -n 60

# Map a /dev node back to its sysfs path, PCI/USB parent, and udev properties
udevadm info -q all -n /dev/nvme0n1

```

## Quick Decoding Workflow

1. **Identify the bus** (`lspci -nnk`, `lsusb -t`, `lsblk`, `ip -br link`).
2. **Grab the `vendor:device` or `VID:PID` ID** (e.g., `8086:xxxx` or `046d:c52b`).
3. **Check driver binding & firmware** (`ethtool -i`, `dmesg -T`, `fwupdmgr get-devices`).
4. **Verify physical/link health** (PCIe `LnkSta`, USB speed, SMART/NVMe logs, `sensors`).

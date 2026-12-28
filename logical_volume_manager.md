
# LVM (Logical Volume Manager) Cheatsheet

Practical workflow for shrinking LVM volumes to clone/back up a Linux distro onto smaller drives, creating LVM structures from scratch, and avoiding destructive `dd` mistakes.

## Safety & Gotchas First

- **Order matters when shrinking:** Always shrink the **filesystem before** shrinking the **logical volume** (`resize2fs` first, then `lvreduce`), or you will corrupt data.
- **Unmounted / Live ISO recommended:** Run filesystem checks (`e2fsck`) and `dd` clones from a live USB/ISO whenever possible.
- **Size mismatch warning:** `lvreduce -L -50G` shrinks *by* 50G, whereas `resize2fs ... 150G` sets a *target* size of 150G. If your LV was 200G, those match; if not, compute exact sizes first (or use `lvreduce --resizefs` when safe/supported, though manual + `e2fsck` gives clearer visibility).
- **Triple-check `dd`:** `if=` is **INPUT** (source), `of=` is **OUTPUT** (destination). Swapping them wipes your source drive.

---

## 1. Install LVM Tools

```bash
sudo apt-get update && sudo apt-get install -y lvm2

```

---

## 2. Shrink an Existing LVM Logical Volume (For Smaller Target Drives)

```bash
# 1. Force a filesystem check (must be unmounted)
sudo e2fsck -f /dev/yourVG/yourLV

# 2. Shrink the ext4 filesystem to the target size (example: 150G)
sudo resize2fs /dev/yourVG/yourLV 150G

# 3. Shrink the logical volume (example: reduce BY 50G; verify total LV size first)
sudo lvreduce -L -50G /dev/yourVG/yourLV

# Optional: verify volume states after shrinking
sudo lvs
sudo vgs

```

---

## 3. Prepare Target Disk Partitions (Mirroring Layout)

You can prepare the destination drive using **GParted** (GUI) or CLI partitioning tools (`parted`/`gdisk`/LVM):

* **EFI System Partition (`/boot/efi`):** ~512 MiB (FAT32 / ESP)
* **Boot partition (`/boot`):** ~488 MiB–1 GiB (ext4)
* **LVM / OS partition:** Remaining space (or leave unallocated space for a second root or dual-booting Windows)

> Note: In the original notes, `dd`ing *into* a Volume Group directly is generally not what you want—target the specific block device/partition or logical volume, and ensure the destination is at least as large as the source data/filesystem.

---

## 4. Create an LVM Layout From Scratch (Skip If Already Created)

```bash
# Scan disks/devices for LVM metadata
sudo lvmdiskscan

# Create a Physical Volume (replace /dev/mapper/... or /dev/sdXY with your actual target)
sudo pvcreate /dev/mapper/yourTargetPV
sudo pvdisplay

# Create a Volume Group (example: gentoo)
sudo vgcreate gentoo /dev/mapper/yourTargetPV
sudo vgdisplay

# Create Logical Volumes (adjust sizes to your needs; swap/var/home are optional)
sudo lvcreate -C y -L 16G gentoo -n swap
sudo lvcreate -L 80G gentoo -n root
sudo lvcreate -L 80G gentoo -n var
sudo lvcreate -l +100%FREE gentoo -n home

# Inspect created LVs
sudo lvdisplay

```

---

## 5. Clone / Backup with `dd` (High Risk)

Remove any leading `&` (backgrounding) from your commands so you can monitor output and errors cleanly.

```bash
# Example template — replace SOURCE and DEST with exact partitions/LVs
sudo dd if=/dev/SOURCE_EFI  of=/dev/DEST_EFI  bs=64K conv=noerror,sync status=progress
sudo dd if=/dev/SOURCE_BOOT of=/dev/DEST_BOOT bs=64K conv=noerror,sync status=progress
sudo dd if=/dev/SOURCE_LV   of=/dev/DEST_LV   bs=64K conv=noerror,sync status=progress

```

### Safer Alternatives to Raw `dd` for Distro Backups

* **Filesystem-level copy:** `rsync -aAXHv --exclude={'/dev/*','/proc/*','/sys/*','/tmp/*','/run/*','/mnt/*','/media/*','/lost+found'}`
* **Partition/LV imaging:** `partclone.ext4` (skips free blocks, much faster than `dd`).

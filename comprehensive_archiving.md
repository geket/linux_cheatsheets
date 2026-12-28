# Linux Archiving & Compression Cheatsheet

A comprehensive reference for creating, inspecting, verifying, extracting, splitting, encrypting, and streaming archives on Linux.

---

## 0. Quick Start: Archiving with Live Progress (`pv` + `tar`)

```bash
# Install Pipe Viewer (pv) to monitor throughput, ETA, and progress
sudo apt install pv

# Ensure pipelines fail if ANY command in the pipe fails (not just the last one)
set -o pipefail

# Begin archiving with an accurate progress bar
tar -cf - -C /mnt/nvme0 Data | pv -s "$(du -sb /mnt/nvme0/Data | cut -f1)" > /mnt/nvme1/Backup.tar
```

> **Tip / Path Check:** Notice in the example above that `-C /mnt/nvme0 Data` and `du -sb /mnt/nvme0/Data` should point to the exact same path so `pv`'s byte total matches what `tar` reads. Using `-C /mnt/nvme0 Data` avoids storing the full absolute path (`mnt/nvme0/Data/...`) inside the archive.

### Useful `pv` Flags
| Flag | Purpose |
| :--- | :--- |
| `-s SIZE` | Set expected total size in bytes (enables percentage & ETA). |
| `-p` | Show progress bar. |
| `-t` | Show elapsed time. |
| `-e` | Show ETA. |
| `-r` | Show current transfer rate. |
| `-b` | Show total bytes transferred. |
| `-L RATE` | Rate-limit throughput (e.g., `-L 50m` for 50 MiB/s to avoid saturating I/O). |
| `-cN name` | Use named cursor output when chaining multiple `pv` stages in one pipeline. |

```bash
# Double progress monitor: show both uncompressed input AND compressed output
tar -cf - -C /mnt/nvme0 Data \
  | pv -cN tar -s "$(du -sb /mnt/nvme0/Data | cut -f1)" \
  | zstd -T0 -6 \
  | pv -cN zstd > /mnt/nvme1/Backup.tar.zst
```

---

## 1. Core `tar` Flag Reference

| Short | Long | Description |
| :--- | :--- | :--- |
| `-c` | `--create` | Create a new archive. |
| `-x` | `--extract` | Extract files from an archive. |
| `-t` | `--list` | List contents without extracting. |
| `-r` | `--append` | Append files to the end of an uncompressed archive. |
| `-u` | `--update` | Append only files newer than the copy in the archive. |
| `-d` | `--diff` | Compare archive contents against the filesystem. |
| `-f` | `--file=FILE` | Archive filename (`-` means stdin/stdout). |
| `-C` | `--directory=DIR` | Change to `DIR` before archiving or extracting. |
| `-v` | `--verbose` | Print processed filenames. |
| `-p` | `--preserve-permissions` | Preserve exact permissions (default for root). |
| `--acls` | `--acls` | Preserve POSIX ACLs. |
| `--xattrs` | `--xattrs` | Preserve extended attributes (SELinux labels, capabilities, etc.). |
| `--numeric-owner` | `--numeric-owner` | Store/restore numeric UIDs/GIDs instead of names (critical for full-system backups/chroot). |
| `--one-file-system` | `-l` | Stay on the local filesystem (skip `/proc`, `/sys`, `/mnt`, etc.). |
| `--exclude=PATTERN` | `--exclude` | Skip matching files/directories (supports globs). |
| `-I` | `--use-compress-program=CMD` | Use an external compressor (e.g., `zstd`, `pigz`, `pxz`). |
| `--checkpoint=.1000` | â | Print a dot every 1000 records (built-in lightweight progress). |

---

## 2. Compression Formats & Parallel Compressors

Standard `tar` compression flags (`-z`, `-j`, `-J`) are **single-threaded** by default. For large NVMe/SSD backups, use parallel compressors via `-I` or a pipe.

| Format | Extension | Single-Thread | Multi-Thread Tool | Speed | Ratio | Best For |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Uncompressed** | `.tar` | â | â | Fastest | 1:1 | Pre-compressed media, staging, max speed |
| **Zstandard** | `.tar.zst` | `zstd` | `zstd -T0` | Very fast | Excellent | **Best overall default** for Linux backups |
| **LZ4** | `.tar.lz4` | `lz4` | `lz4` (fast) | Ultra fast | LowâMed | Live streams, low-CPU systems, temp snapshots |
| **Gzip** | `.tar.gz` | `gzip` | `pigz` | Fast | Good | Maximum portability & compatibility |
| **Bzip2** | `.tar.bz2` | `bzip2` | `pbzip2` | Slow | Better | Legacy systems, text logs |
| **XZ / LZMA2** | `.tar.xz` | `xz` | `xz -T0` / `pixz` | Very slow | Highest | Cold archival, software releases |

### Install Common Parallel Tools (Debian/Ubuntu)
```bash
sudo apt install zstd pigz pbzip2 lz4 xz-utils pixz
```

### Creating Compressed Archives (Fastest & Recommended)
```bash
# Zstandard (all CPU cores, balanced level 3; use -19 --ultra -22 for max compression)
tar -I 'zstd -T0 -3' -cf Backup.tar.zst -C /mnt/nvme0 Data

# Zstandard with pv progress
tar -cf - -C /mnt/nvme0 Data | pv -s "$(du -sb /mnt/nvme0/Data | cut -f1)" | zstd -T0 -6 > Backup.tar.zst

# Parallel gzip (pigz)
tar -I 'pigz -p 8 -6' -cf Backup.tar.gz -C /mnt/nvme0 Data

# Parallel xz (best compression ratio, high RAM usage at -9)
tar -I 'xz -T0 -6' -cf Backup.tar.xz -C /mnt/nvme0 Data

# Ultra-fast LZ4
tar -I 'lz4 -1' -cf Backup.tar.lz4 -C /mnt/nvme0 Data

# Standard built-in tar flags (single-threaded)
tar -czf Backup.tar.gz  -C /mnt/nvme0 Data
tar -cjf Backup.tar.bz2 -C /mnt/nvme0 Data
tar -cJf Backup.tar.xz  -C /mnt/nvme0 Data
tar --zstd -cf Backup.tar.zst -C /mnt/nvme0 Data
```

---

## 3. Extracting & Inspecting Archives

Modern `tar` auto-detects compression format on extraction and listing (no need to remember `-z`, `-j`, `-J`, or `--zstd` in most cases).

```bash
# List contents without extracting
tar -tf Backup.tar.zst
tar -tvf Backup.tar.gz | less

# Search for a specific file inside an archive
tar -tf Backup.tar.zst | grep -i "config.yaml"

# Extract to current directory
tar -xf Backup.tar.zst

# Extract to a specific directory (must exist)
mkdir -p /mnt/restore && tar -xf Backup.tar.zst -C /mnt/restore

# Extract with progress bar via pv (works for any archive type)
pv Backup.tar.zst | tar --zstd -xf - -C /mnt/restore
pv Backup.tar.gz  | tar -xzf - -C /mnt/restore

# Extract only a single file or subdirectory
tar -xf Backup.tar.zst Data/projects/report.pdf
tar -xf Backup.tar.zst -C /tmp Data/configs/

# Strip leading path components when extracting (e.g., drop top-level "Data/")
tar -xf Backup.tar.zst --strip-components=1 -C /mnt/restore

# Extract while preserving full Linux metadata (run as root)
sudo tar --numeric-owner --acls --xattrs -xpf system_backup.tar.zst -C /mnt/restore
```

### Safe Extraction Checks (Avoid "Tarbombs")
```bash
# Always preview top-level structure before extracting an untrusted archive
tar -tf mystery.tar.gz | head -n 30

# Check for absolute paths or path traversal ("..")
tar -tf mystery.tar.gz | grep -E '^/|\.\./'
```

---

## 4. Exclusions, Filtering & Full-System Backups

```bash
# Exclude multiple patterns (globs)
tar --exclude='*.tmp' \
    --exclude='*.cache' \
    --exclude='node_modules' \
    --exclude='.git' \
    -I 'zstd -T0 -3' -cf project.tar.zst -C /home/user project

# Exclude using a file list (one pattern per line)
tar --exclude-from=/etc/backup-exclude.txt -I 'zstd -T0' -cf home.tar.zst -C /home user

# Archive only files matching a find query (handles spaces/newlines safely with -print0 / --null)
find /mnt/nvme0/Data -type f -name '*.log' -mtime -7 -print0 \
  | tar --null -T - -czf recent_logs.tar.gz

# Full Linux root backup (excluding virtual/temp filesystems)
sudo tar --one-file-system --numeric-owner --acls --xattrs -p \
  --exclude=/proc --exclude=/sys --exclude=/dev --exclude=/run \
  --exclude=/tmp --exclude=/mnt --exclude=/media --exclude=/lost+found \
  --exclude=/var/cache/apt/archives \
  -I 'zstd -T0 -3' -cf /mnt/nvme1/rootfs-$(date +%F).tar.zst /
```

---

## 5. Incremental Backups with `tar`

Use a snapshot metadata file (`-g` / `--listed-incremental`).

```bash
# Day 0: Full backup (creates snapshot.snar)
tar --listed-incremental=/mnt/nvme1/snapshot.snar -cf /mnt/nvme1/backup-full.tar -C /mnt/nvme0 Data

# Day 1: Incremental backup (updates snapshot.snar with new/changed/deleted entries)
tar --listed-incremental=/mnt/nvme1/snapshot.snar -cf /mnt/nvme1/backup-inc1.tar -C /mnt/nvme0 Data

# Day 2: Second incremental
tar --listed-incremental=/mnt/nvme1/snapshot.snar -cf /mnt/nvme1/backup-inc2.tar -C /mnt/nvme0 Data

# Restore (MUST apply in exact order: full -> inc1 -> inc2)
mkdir -p /mnt/restore
tar --listed-incremental=/dev/null -xf /mnt/nvme1/backup-full.tar -C /mnt/restore
tar --listed-incremental=/dev/null -xf /mnt/nvme1/backup-inc1.tar -C /mnt/restore
tar --listed-incremental=/dev/null -xf /mnt/nvme1/backup-inc2.tar -C /mnt/restore
```

---

## 6. Verification, Integrity Checking & Checksums

```bash
# Verify checksums of a compressed archive without extracting
zstd -t Backup.tar.zst
gzip -t Backup.tar.gz
xz -t Backup.tar.xz
bzip2 -t Backup.tar.bz2

# Compare archive contents directly against the live filesystem
tar -df Backup.tar -C /mnt/nvme0

# Generate and verify SHA-256 checksums for long-term storage
sha256sum Backup.tar.zst > Backup.tar.zst.sha256
sha256sum -c Backup.tar.zst.sha256

# Verify an uncompressed tar directly (built-in block verification)
tar -cWf Backup.tar -C /mnt/nvme0 Data
```

---

## 7. Splitting & Reassembling Large Archives

Useful for FAT32 drives (4 GiB limit), cloud uploads, or optical/tape media.

```bash
# Create a compressed archive split into 4 GiB chunks
tar -cf - -C /mnt/nvme0 Data \
  | zstd -T0 -3 \
  | split -b 4G -d -a 3 - /mnt/nvme1/Backup.tar.zst.part

# Reassemble and extract directly (no extra temporary disk space needed)
cat /mnt/nvme1/Backup.tar.zst.part* | zstd -d | tar -xf - -C /mnt/restore

# Split an existing archive
split -b 2G -d Backup.tar.zst Backup.tar.zst.part
```

---

## 8. Encryption (GPG & Age)

### Using `age` (Modern, simple, fast)
```bash
sudo apt install age

# Encrypt with a passphrase (-p)
tar -cf - -C /mnt/nvme0 Data | zstd -T0 -3 | age -p > Backup.tar.zst.age

# Decrypt and extract
age -d Backup.tar.zst.age | zstd -d | tar -xf - -C /mnt/restore
```

### Using `gpg` (Standard everywhere)
```bash
# Symmetric encryption (AES-256)
tar -cf - -C /mnt/nvme0 Data | zstd -T0 -3 \
  | gpg --symmetric --cipher-algo AES256 -o Backup.tar.zst.gpg

# Decrypt and extract
gpg -d Backup.tar.zst.gpg | zstd -d | tar -xf - -C /mnt/restore
```

---

## 9. Streaming Over SSH (Zero Local Staging Space)

```bash
# Archive local directory and save directly on a remote host
tar -cf - -C /mnt/nvme0 Data \
  | pv -s "$(du -sb /mnt/nvme0/Data | cut -f1)" \
  | zstd -T0 -3 \
  | ssh user@remote 'cat > /backups/Data.tar.zst'

# Clone a directory tree directly from local to remote without creating an archive file
tar -cf - -C /mnt/nvme0 Data | zstd -T0 -1 \
  | ssh user@remote 'zstd -d | tar -xf - -C /mnt/restore'

# Pull a remote directory into a local archive
ssh user@remote 'tar -cf - -C /var/www html | zstd -T0 -3' > html_backup.tar.zst
```

---

## 10. Alternative Archiving Tools (`zip`, `7z`, `cpio`, `dar`, `rar`)

### `zip` / `unzip` (Cross-platform Windows/macOS/Linux)
```bash
sudo apt install zip unzip

# Create recursive zip (level 6 default; -9 max, -0 store only)
zip -r -6 backup.zip /mnt/nvme0/Data

# Exclude patterns
zip -r backup.zip Data -x "*.tmp" "*/node_modules/*"

# Split into 2 GiB parts
zip -r -s 2g backup.zip Data

# Test integrity / list / extract
unzip -t backup.zip
unzip -l backup.zip
unzip backup.zip -d /mnt/restore
```

### `7z` (`p7zip` / `7zip`) â High ratio + AES-256 + Header Encryption
```bash
sudo apt install 7zip

# Create 7z archive (-mx=5 normal, -mx=9 ultra, -mmt=on multithreaded)
7z a -t7z -mx=5 -mmt=on backup.7z /mnt/nvme0/Data

# Create encrypted archive with encrypted filenames (-mhe=on)
7z a -t7z -p -mhe=on backup_secret.7z /mnt/nvme0/Data

# Split into 4 GiB volumes
7z a -v4g backup.7z /mnt/nvme0/Data

# List / test / extract (use 'x' to preserve paths, 'e' to flatten)
7z l backup.7z
7z t backup.7z
7z x backup.7z -o/mnt/restore
```

### `cpio` (Used for initramfs, RPM internals, exact pipelines)
```bash
# Create archive from find output
find Data -depth -print0 | cpio --null -ov -H newc > Data.cpio

# List / extract
cpio -it < Data.cpio
cpio -idmv < Data.cpio
```

### `ar` (Static libraries & `.deb` package inspection)
```bash
# List and extract a Debian .deb package without installing it
ar -t package.deb
ar -x package.deb
```

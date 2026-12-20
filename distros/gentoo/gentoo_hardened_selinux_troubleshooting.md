# Gentoo Hardened + SELinux Troubleshooting Cheatsheet

**Environment:** Gentoo Linux, amd64, 23.0 profile, Hardened, SELinux (MCS), OpenRC  
**Purpose:** Diagnose dependency conflicts, Perl ABI transitions, SELinux policy issues, and system configuration problems without destabilizing an existing installation.

---

## 1. Start with system identification

Before changing anything, establish the active profile, init system, USE flags, and SELinux configuration.

```bash
eselect profile show
readlink -f /etc/portage/make.profile
portageq envvar USE
portageq envvar ACCEPT_KEYWORDS
portageq envvar SELINUX_POLICY_TYPES
portageq envvar POLICY_TYPES
ps -p 1 -o comm=
```

Inspect SELinux configuration:

```bash
cat /etc/selinux/config
ls -la /etc/selinux/
```

The intended configuration for this setup:

- Gentoo Hardened, amd64, 23.0.
- OpenRC, not systemd.
- SELinux enabled, using MCS policy.
- `SELINUX=permissive` while diagnosing policy problems.

**Important:** Confirm that the active profile is actually the SELinux Hardened profile. A standard Hardened profile and a Hardened SELinux profile are not interchangeable.

---

## 2. Fixing the D-Bus / systemd USE flag conflict

### Symptom

D-Bus dependency resolution attempts to enable systemd even though the machine uses OpenRC and systemd is masked.

### Root cause

An override in:

```text
/etc/portage/package.use/snapd
```

contained:

```text
>=sys-apps/dbus-1.16.2 systemd
```

This forced the systemd USE flag on D-Bus.

### Fix

Remove the systemd override associated with Snapd:

```bash
grep -n systemd /etc/portage/package.use/snapd
```

Edit the file and remove the conflicting D-Bus `systemd` entry.

Keep D-Bus configured for OpenRC:

```text
sys-apps/dbus elogind -systemd
```

Test:

```bash
emerge -pv1 sys-apps/dbus
```

Expected result: D-Bus has `elogind` enabled and `systemd` disabled.

**Do not unmask systemd merely to satisfy an incorrect package USE override.**

---

## 3. Resolving the Perl 5.42 → 5.44 slot conflict

### Symptom

A world update reports a Perl slot conflict:

```text
dev-lang/perl:0

Installed:
dev-lang/perl-5.42.2:0/5.42

Scheduled:
dev-lang/perl-5.44.0:0/5.44
```

Installed Perl modules may still depend on the old Perl subslot:

```text
dev-lang/perl:0/5.42=
```

Meanwhile, newer virtual Perl packages require Perl 5.44.

### Step 1: Enumerate installed virtual Perl packages

```bash
qlist -IC virtual/perl
```

### Step 2: Inspect the complete migration transaction

```bash
emerge -pv1 --backtrack=30 --verbose-conflicts \
  $(qlist -IC virtual/perl)
```

A successful resolution should show:

- Perl 5.44 scheduled to replace Perl 5.42.
- Perl-dependent modules scheduled for rebuild.
- No unresolved Perl slot conflict.
- A complete dependency graph.

### Confirmed result from this system

The resolver successfully produced:

```text
dev-lang/perl-5.44.0:0/5.44
```

The transaction contained:

```text
Total: 107 packages
22 upgrades
4 new packages
81 reinstalls
66,333 KiB downloads
```

It also scheduled upgrades of Git and Samba.

### Why excluding packages was not a solution

An attempt to exclude SELinux policy packages reduced the transaction but brought back the Perl slot conflict.

The reduced transaction left installed Perl modules requiring `5.42`, while newer virtual packages required `5.44`.

**Lesson:** Do not assume that excluding apparently unrelated packages makes a Perl migration safer. The full dependency graph may be necessary to resolve the ABI transition.

### Step 3: Review the new SELinux policy dependencies

The full Perl transaction also pulled in:

```text
sec-policy/selinux-samba
sec-policy/selinux-kerberos
sec-policy/selinux-apache
sec-policy/selinux-git
```

Git and Samba were being upgraded with SELinux enabled.

Inspect dependencies:

```bash
equery depends sec-policy/selinux-samba
equery depends sec-policy/selinux-git
equery depends sec-policy/selinux-apache
equery depends sec-policy/selinux-kerberos
```

The observed dependencies included:

- `selinux-samba`: required by Samba with SELinux enabled.
- `selinux-git`: required by Git with SELinux enabled.
- Apache and Kerberos had no installed dependents identified by the dependency query.

Inspect the policy package candidates:

```bash
emerge -pv \
  sec-policy/selinux-samba \
  sec-policy/selinux-git \
  sec-policy/selinux-apache \
  sec-policy/selinux-kerberos
```

The candidates in this case used MCS:

```text
SELINUX_POLICY_TYPES="mcs -mls -strict -targeted"
```

### Step 4: Perform the migration

Only after reviewing the complete transaction:

```bash
emerge -1 $(qlist -IC virtual/perl)
```

Do not use `--nodeps`, `--exclude`, or arbitrary unmasking to force the migration.

Afterward:

```bash
perl -V:version
qlist -IC dev-lang/perl
emerge -pv @preserved-rebuild
```

Expected Perl version:

```text
5.44.0
```

Check preserved libraries before starting another major system update.

---

## 4. SELinux MCS policy troubleshooting

### Intended policy configuration

The target configuration is MCS only:

```text
SELINUX=permissive
SELINUXTYPE=mcs
```

Check:

```bash
cat /etc/selinux/config
portageq envvar SELINUX_POLICY_TYPES
portageq envvar POLICY_TYPES
qlist -IC sec-policy
```

### Installed policy packages

The observed installed packages were:

```text
sec-policy/selinux-base-2.20260922_p1
sec-policy/selinux-base-policy-2.20260922_p1
sec-policy/selinux-unconfined-2.20260922_p1
sec-policy/selinux-policykit-2.20260922_p1
sec-policy/selinux-dbus-2.20260922_p1
```

### Check policy types and package USE configuration

```bash
emerge -pv \
  sec-policy/selinux-base-policy \
  sec-policy/selinux-unconfined
```

The desired result is:

```text
SELINUX_POLICY_TYPES="mcs -mls -strict -targeted"
```

Do not re-enable MLS, strict, or targeted merely to resolve stale dependencies if the intended configuration is MCS only.

### Rebuild the policy

```bash
semodule -B -s mcs
```

Inspect installed modules:

```bash
semodule -l -s mcs
```

The policy rebuild succeeded in this installation, and modules including `unconfined`, `policykit`, and `dbus` were listed.

### Investigating CIL errors

An earlier policy installation reported an unresolved `booleanif` while loading the unconfined module.

Temporary module files were inspected under:

```text
/var/lib/selinux/mcs/tmp/modules/
```

However, the temporary files had disappeared by the time they were inspected.

Do not assume that a successful `semodule -B` proves every earlier module-loading problem has been resolved.

### Check file contexts without modifying anything

```bash
setfiles -n -v \
  /etc/selinux/mcs/contexts/files/file_contexts \
  /etc/passwd
```

The `-n` option performs a dry run.

An observed result showed a proposed transition from `unlabeled_t` to `etc_t`.

**Do not perform a whole-filesystem relabel or switch to enforcing mode until policy loading and filesystem labeling have been verified.**

---

## 5. Qt / KDE / Wayland dependency conflicts

### Symptom

Qt Base 6.12.1 and related Qt packages produce slot conflicts or USE flag conflicts during dependency resolution.

Installed Qt Base:

```text
dev-qt/qtbase-6.11.1:6/6.11.1
```

Candidate:

```text
dev-qt/qtbase-6.12.1-r2:6/6.12.1
```

### Inspect existing USE configuration

```bash
grep -nE 'qtbase|qtdeclarative|qt5compat|qtwayland' \
  /etc/portage/package.use/python
```

The existing configuration included:

```text
>=dev-qt/qtbase-6.9.1-r2 libproxy opengl wayland
```

Check effective global configuration:

```bash
portageq envvar USE
```

Inspect package-specific settings:

```bash
grep -RnsE 'qtbase|qtdeclarative|wayland' \
  /etc/portage/package.use \
  /etc/portage/package.use.mask \
  /etc/portage/package.use.force \
  /etc/portage/package.env
```

### Important diagnostic

```bash
emerge -pv --nodeps =dev-qt/qtbase-6.12.1-r2
```

This showed Wayland enabled in the candidate's effective USE configuration.

Therefore, an autounmask suggestion to disable Wayland should not be accepted without further investigation.

### Inspect the relevant KDE framework upgrades

```bash
emerge -pv --oneshot \
  kde-frameworks/kiconthemes \
  kde-frameworks/kirigami \
  kde-frameworks/kwindowsystem \
  kde-frameworks/kdbusaddons
```

Newer KDE Frameworks packages were available at 6.32.0 / 6.32.0-r1, while installed packages were still on older versions.

**Do not disable Qt Wayland simply to make the resolver succeed.** Determine the complete Qt/KDE upgrade path first.

---

## 6. libclc / Mesa conflict

### Symptom

A newer libclc version conflicts with Mesa's compiler dependency.

The installed Mesa compiler package requires:

```text
=llvm-runtimes/libclc-22*
```

The newer libclc candidate was:

```text
llvm-runtimes/libclc-23.1.6
```

### Diagnose

```bash
emerge -pv llvm-runtimes/libclc dev-util/mesa_clc
```

### Result

Portage selected libclc 22.1.8 and Mesa compiler 26.2.7.

It skipped the libclc 23 upgrade because of the explicit dependency.

**Do not force libclc 23 while the installed or selected Mesa compiler still requires libclc 22.**

---

## 7. ABI32 dependencies for Steam, VLC, and security libraries

### Background

The system uses a 64-bit global ABI configuration, with selected 32-bit dependencies required by Steam and VLC.

Inspect configuration:

```bash
grep -Rns 'abi_x86_32' /etc/portage/package.use/
portageq envvar ABI_X86
```

Existing VLC configuration included 32-bit PAM support:

```text
>=sys-libs/pam-1.7.1-r1 abi_x86_32
```

Audit also needed 32-bit support.

An entry was added:

```text
sys-process/audit abi_x86_32
```

### Inspect the security-library dependency graph

```bash
emerge -pv \
  sys-process/audit \
  sys-libs/pam \
  sys-libs/libselinux \
  sys-libs/libsepol \
  virtual/libpcre2-internals
```

The observed candidates included:

```text
sys-libs/pam-1.7.4 ABI_X86="32 (64)"
sys-process/audit-4.2.1 ABI_X86="32* (64)"
sys-libs/libselinux-3.11-r1 ABI_X86="32* (64)"
sys-libs/libsepol-3.11 ABI_X86="32* (64)"
virtual/libpcre2-internals-10.49 ABI_X86="32* (64)"
```

If required by the actual dependency graph, the proposed separate configuration file was:

`/etc/portage/package.use/abi32-security`

```text
>=sys-libs/libselinux-3.11-r1 abi_x86_32
>=sys-libs/libsepol-3.11 abi_x86_32
>=virtual/libpcre2-internals-10.49 abi_x86_32
```

Do not enable 32-bit ABI globally just to satisfy a handful of packages.

---

## 8. Kernel and EFI boot investigation

### Current observations

The running kernel was:

```text
6.12.31-gentoo-x86_64
```

Several kernel source directories existed under `/usr/src`, including 6.12 and 6.18 versions, but none had a `.config`.

`eselect kernel show` was unset.

The `/usr/src/linux` path was a directory rather than a symlink.

The `/boot` directory was empty, and the EFI partition was not mounted.

### Inspect disks and partition identities

```bash
lsblk -f
blkid
efibootmgr -v
cat /etc/fstab
```

The fstab entry referenced:

```text
/dev/nvme1n1p1 /boot vfat noatime 0 2
```

But the observed EFI partition was:

```text
/dev/nvme0n1p1
```

It had a FAT filesystem and UUID:

```text
2B95-52A7
```

The active Gentoo EFI boot entry referenced:

```text
PARTUUID=7da6b8fd-be94-4e3c-b938-aac986395945
```

### Verify the EFI partition before changing anything

```bash
blkid /dev/nvme0n1p1

lsblk -no PATH,PARTUUID,PARTTYPE,FSTYPE,SIZE,MOUNTPOINTS \
  /dev/nvme0n1p1
```

Mount read-only:

```bash
mkdir -p /mnt/efi-check

mount -o ro /dev/nvme0n1p1 /mnt/efi-check

find /mnt/efi-check -maxdepth 5 -type f \
  -printf '%p (%s bytes)\n' | sort

umount /mnt/efi-check
```

Confirm that the partition matches the Gentoo EFI boot entry before correcting fstab or installing a kernel.

### Recover the current kernel configuration

If available:

```bash
zcat /proc/config.gz > /root/kernel-config-running
```

This is preferable to starting a new kernel configuration from scratch.

**Do not reinstall GRUB, overwrite the EFI partition, or change fstab until the correct partition has been identified.**

---

## 9. Packages intentionally kept masked

These packages appeared in Portage's masked-package warnings:

```text
sys-libs/glibc-2.43-r2
net-libs/webkit-gtk-2.52.5-r410
net-libs/webkit-gtk-2.52.5-r600
sys-apps/systemd-utils-260.1-r1
```

The WebKit masks explicitly referenced vulnerable versions and the last versions supporting big-endian systems.

The systemd-utils package was incompatible with the intended OpenRC setup.

Do not unmask these packages just to silence warnings. Investigate each mask separately.

---

## 10. General Portage troubleshooting workflow

Use this sequence when encountering a dependency conflict:

### A. Inspect the candidate without merging

```bash
emerge -pv package/category
```

### B. Increase resolver backtracking

```bash
emerge -pv --backtrack=30 --verbose-conflicts package/category
```

### C. Inspect installed packages

```bash
qlist -IC category
```

### D. Inspect reverse dependencies

```bash
equery depends category/package
```

### E. Inspect USE flags and profile configuration

```bash
emerge -pv package/category
portageq envvar USE
portageq envvar ACCEPT_KEYWORDS
```

### F. Inspect package-specific overrides

```bash
grep -Rns 'package-name' /etc/portage/
```

### G. Only merge after reviewing the entire transaction

A clean dependency resolution is not automatically proof that every package in the transaction is desirable. Review new packages, USE changes, subslot transitions, and policy dependencies.

---

## 11. Current status and unresolved work

| Area | Status |
|---|---|
| D-Bus / OpenRC | Root cause identified; Snapd USE override removed |
| Perl 5.42 → 5.44 | Full 107-package dry run resolves successfully; migration not yet confirmed complete |
| SELinux MCS policy | Base policy and modules installed; earlier CIL `booleanif` issue needs verification |
| SELinux enforcing | Not enabled; remain permissive during diagnosis |
| Qt / KDE | Wayland and Qt slot conflicts still need a coordinated upgrade plan |
| libclc / Mesa | Keep libclc 22 while Mesa requires it |
| ABI32 security dependencies | Dependency flags identified; verify final configuration |
| EFI / kernel | Partition identity and fstab mismatch need verification |
| Masked packages | Keep intentional masks; investigate separately |

### Key lessons

1. Always inspect the complete dependency graph before merging.
2. Do not use `--nodeps` to bypass ABI or subslot conflicts.
3. Do not disable Wayland to satisfy an unexplained Qt resolver suggestion.
4. Do not switch SELinux to enforcing or relabel the filesystem before policy validation.
5. Keep OpenRC configuration consistent; remove accidental systemd USE requirements instead of unmasking systemd.
6. Do not change bootloader or EFI configuration until the actual EFI partition is confirmed.
7. Prefer targeted diagnostics and dry runs over broad configuration changes.

**The most important successful finding:** the Perl 5.44 migration resolves when Portage is allowed to construct the full dependency graph for the installed virtual Perl packages. The reduced transaction created a slot conflict and was not a valid workaround.

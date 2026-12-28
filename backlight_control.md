# Linux Backlight Brightness Control via sysfs

## Overview

Linux exposes hardware backlight controls through the **sysfs filesystem**, typically under:

```bash
/sys/class/backlight/
```

Each directory represents a backlight interface provided by a kernel driver. On the ThinkPad P50, the relevant interface is:

```bash
/sys/class/backlight/intel_backlight/
```

This interface exposes several attributes that allow you to inspect and control screen brightness directly, without relying on a desktop environment or graphical brightness utility.

## 1. Original method: Manually guessing brightness values

Originally, I adjusted the backlight by manually writing progressively larger values to the `brightness` attribute:

```bash
echo 100  > /sys/class/backlight/intel_backlight/brightness
echo 150  > /sys/class/backlight/intel_backlight/brightness
echo 250  > /sys/class/backlight/intel_backlight/brightness
echo 500  > /sys/class/backlight/intel_backlight/brightness
echo 750  > /sys/class/backlight/intel_backlight/brightness
echo 1000 > /sys/class/backlight/intel_backlight/brightness
echo 2000 > /sys/class/backlight/intel_backlight/brightness
```

This approach works for testing different brightness levels, but it is inefficient because the valid brightness range varies between hardware devices and kernel drivers.

For example, the ThinkPad P50's `intel_backlight` interface has a maximum brightness value of **852**. Writing progressively larger values without first checking the supported range is unnecessary.

Instead of guessing, Linux provides a dedicated attribute that reports the maximum supported brightness.

## 2. Understanding the backlight sysfs attributes

The backlight interface exposes several useful attributes:

| Attribute | Description |
|---|---|
| `brightness` | Requested brightness level. Writable. |
| `max_brightness` | Maximum supported brightness value. Read-only. |
| `actual_brightness` | Brightness level currently reported by the hardware/driver. Read-only. |
| `bl_power` | Backlight power state, where supported. |
| `type` | Identifies the backlight interface type. |

The valid brightness range is:

```text
0 <= brightness <= max_brightness
```

The exact numerical range depends on the hardware and driver. Do not assume that all backlight interfaces use the same maximum value.

### Inspect the maximum brightness

To retrieve the maximum supported brightness directly:

```bash
cat /sys/class/backlight/intel_backlight/max_brightness
```

On the ThinkPad P50, the output is:

```text
852
```

This establishes the maximum value without any trial-and-error adjustments.

### Inspect the current brightness

```bash
cat /sys/class/backlight/intel_backlight/brightness
```

This reports the currently requested brightness level.

### Inspect the actual brightness

```bash
cat /sys/class/backlight/intel_backlight/actual_brightness
```

When supported by the driver, this reports the actual brightness level detected by the hardware. It may differ from the requested value.

## 3. Inspect every available backlight interface

Some systems expose multiple backlight interfaces simultaneously. For example, a system may expose an Intel GPU backlight interface alongside another firmware or platform-specific interface.

To inspect every available backlight device and display its maximum, requested, and actual brightness values:

```bash
for b in /sys/class/backlight/*; do
    echo "=== $b ==="

    printf "Maximum: "
    cat "$b/max_brightness"

    printf "Current: "
    cat "$b/brightness"

    printf "Actual:  "
    cat "$b/actual_brightness" 2>/dev/null || echo "N/A"

    printf "Type:    "
    cat "$b/type" 2>/dev/null || echo "N/A"

    echo
done
```

Example output:

```text
=== /sys/class/backlight/intel_backlight ===
Maximum: 852
Current: 500
Actual:  500
Type:    raw
```

The actual output depends on the hardware, kernel, and driver.

This is particularly useful when troubleshooting systems with multiple graphics devices or competing backlight interfaces.

## 4. Set maximum brightness automatically

Rather than manually entering the maximum value, read it directly from `max_brightness` and write it to `brightness`.

### Method A: Command substitution

```bash
echo "$(cat /sys/class/backlight/intel_backlight/max_brightness)" \
  > /sys/class/backlight/intel_backlight/brightness
```

This retrieves the maximum brightness value and writes it to the brightness interface.

### Method B: Direct redirection

A shorter equivalent is:

```bash
cat /sys/class/backlight/intel_backlight/max_brightness \
  > /sys/class/backlight/intel_backlight/brightness
```

This works because `cat` reads the maximum value and outputs it directly into the brightness attribute.

Both methods avoid hardcoding a device-specific maximum.

### Running the command as root

Writing to sysfs generally requires elevated privileges.

For a root shell:

```bash
cat /sys/class/backlight/intel_backlight/max_brightness \
  > /sys/class/backlight/intel_backlight/brightness
```

If using `sudo` from an ordinary shell, remember that shell redirection happens before `sudo` executes. Use:

```bash
sudo sh -c 'cat /sys/class/backlight/intel_backlight/max_brightness > /sys/class/backlight/intel_backlight/brightness'
```

Alternatively:

```bash
sudo tee /sys/class/backlight/intel_backlight/brightness \
  < /sys/class/backlight/intel_backlight/max_brightness
```

## 5. ThinkPad P50: Maximum brightness

For the ThinkPad P50's Intel backlight interface, the maximum value identified was:

```text
852
```

To set it manually:

```bash
echo 852 > /sys/class/backlight/intel_backlight/brightness
```

Or, preferably, retrieve the maximum dynamically:

```bash
cat /sys/class/backlight/intel_backlight/max_brightness \
  > /sys/class/backlight/intel_backlight/brightness
```

The dynamic method is preferable because it reads the driver's reported maximum rather than relying on a hardcoded value.

## 6. Useful troubleshooting notes

- **Multiple interfaces:** If several directories exist under `/sys/class/backlight/`, inspect each one before deciding which interface to use.
- **Permission denied:** Writing to `brightness` normally requires root privileges.
- **Brightness does not change:** Verify that you are writing to the interface controlling the active display. Multiple backlight drivers can sometimes compete.
- **Requested and actual brightness differ:** Compare `brightness` and `actual_brightness` to determine whether the driver reports a different hardware level.
- **Maximum values vary:** Never assume that another laptop uses the same brightness range as the ThinkPad P50.
- **Desktop environment interference:** A graphical power-management service may overwrite manually requested brightness levels.

## Summary

The most important discovery is that Linux already exposes the maximum supported backlight brightness through:

```bash
/sys/class/backlight/<device>/max_brightness
```

There is no need to guess values by repeatedly writing larger numbers.

For the ThinkPad P50:

```bash
# Read maximum brightness
cat /sys/class/backlight/intel_backlight/max_brightness

# Set maximum brightness automatically
cat /sys/class/backlight/intel_backlight/max_brightness \
  > /sys/class/backlight/intel_backlight/brightness
```

**Key takeaway:** Use `max_brightness` to discover the supported range, `brightness` to request a brightness level, and `actual_brightness` to inspect the level reported by the hardware.

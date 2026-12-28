# Linux Display Management Cheatsheet

A practical reference for discovering, inspecting, configuring, and troubleshooting displays on Linux. Covers X11, Wayland, kernel interfaces, DRM/KMS, backlight control, color management, and monitor diagnostics.

---

## 1. Display Server and Environment

Before using display utilities, identify which display server is running.

### Identify the session

```sh
echo "$XDG_SESSION_TYPE"
echo "$DISPLAY"
echo "$WAYLAND_DISPLAY"
```

- `x11`: Xorg/X11 session.
- `wayland`: Wayland session.
- `DISPLAY`: X11 display connection, also commonly set for XWayland applications.
- `WAYLAND_DISPLAY`: Wayland compositor socket.

### Identify the desktop environment

```sh
echo "$XDG_CURRENT_DESKTOP"
echo "$XDG_SESSION_DESKTOP"
```

### Inspect running display servers

```sh
ps -ef | grep -E 'Xorg|Xwayland|wayland|kwin|gnome-shell|sway|hyprland'
```

**Important:** X11 and Wayland use different display-management interfaces. `xrandr` is intended for X11 and XWayland; it generally cannot configure physical outputs directly in a native Wayland session.

---

## 2. Display Discovery — X11

### List connected monitors

```sh
xrandr --listmonitors
```

### Show available outputs, resolutions, and refresh rates

```sh
xrandr --query
```

### Show detailed display information

```sh
xrandr --verbose
```

### Show the current screen configuration

```sh
xrandr --current
```

### Show connected and disconnected outputs

```sh
xrandr --query | grep -E ' connected| disconnected'
```

### Show available modes for each output

```sh
xrandr --query | awk '/ connected/{p=1; print; next} /^[^ ]/{p=0} p'
```

### Identify the primary monitor

```sh
xrandr --query | grep ' connected primary'
```

### Example output

```text
Screen 0: minimum 320 x 200, current 1920 x 1080, maximum 16384 x 16384

eDP-1 connected primary 1920x1080+0+0
   1920x1080     60.01*+
   1680x1050     59.95
   1280x720      60.00

HDMI-1 disconnected
```

- `eDP-1`: internal laptop display.
- `HDMI-1`: HDMI output.
- `*`: currently active mode.
- `+`: preferred mode.
- `1920x1080+0+0`: resolution and display position.

Output names vary by GPU, driver, and display server. Common names include `eDP-1`, `DP-1`, `HDMI-1`, and `DP-1-1`.

---

## 3. Display Configuration — X11

### Set resolution

```sh
xrandr --output <OUTPUT> --mode 1920x1080
```

### Set refresh rate

```sh
xrandr --output <OUTPUT> --mode 1920x1080 --rate 144
```

Use a refresh rate actually listed by `xrandr --query`.

### Set primary monitor

```sh
xrandr --output <OUTPUT> --primary
```

### Position monitors

Place a second monitor to the right:

```sh
xrandr --output DP-1 --right-of eDP-1
```

Place a monitor to the left:

```sh
xrandr --output DP-1 --left-of eDP-1
```

Place a monitor above:

```sh
xrandr --output DP-1 --above eDP-1
```

Place a monitor below:

```sh
xrandr --output DP-1 --below eDP-1
```

Set explicit coordinates:

```sh
xrandr --output eDP-1 --pos 0x0
xrandr --output DP-1 --pos 1920x0
```

### Disable a display

```sh
xrandr --output <OUTPUT> --off
```

### Enable a display

```sh
xrandr --output <OUTPUT> --auto
```

### Rotate a display

```sh
xrandr --output <OUTPUT> --rotate normal
xrandr --output <OUTPUT> --rotate left
xrandr --output <OUTPUT> --rotate right
xrandr --output <OUTPUT> --rotate inverted
```

### Reflect a display

```sh
xrandr --output <OUTPUT> --reflect normal
xrandr --output <OUTPUT> --reflect x
xrandr --output <OUTPUT> --reflect y
xrandr --output <OUTPUT> --reflect xy
```

### Scale a display

```sh
xrandr --output <OUTPUT> --scale 1x1
```

Example: render at twice the logical dimensions:

```sh
xrandr --output <OUTPUT> --scale 2x2
```

Scaling behavior depends on the X server and driver. For fractional scaling, compositor-level settings may be preferable.

---

## 4. Gamma and Color — X11

### Reset gamma

```sh
xrandr --output <OUTPUT> --gamma 1:1:1
```

### Set individual RGB gamma values

```sh
xrandr --output <OUTPUT> --gamma 1.0:1.0:1.0
```

Example:

```sh
xrandr --output <OUTPUT> --gamma 1.1:1.0:0.9
```

The three values represent red, green, and blue gamma adjustments.

### Adjust brightness

```sh
xrandr --output <OUTPUT> --brightness 1.0
```

Example:

```sh
xrandr --output <OUTPUT> --brightness 0.8
```

**Important:** `--brightness` is a software adjustment to the output image. It is not equivalent to changing the physical backlight level. Values above 1.0 can cause clipping and are not a substitute for hardware brightness control.

### Reset brightness and gamma

```sh
xrandr --output <OUTPUT> --brightness 1.0 --gamma 1:1:1
```

### Inspect gamma ramps

```sh
xrandr --verbose
```

Gamma and brightness adjustments may be reset when the display server restarts or another color-management service takes control.

---

## 5. Display Discovery — Wayland

Wayland display configuration is compositor-specific. These tools are not interchangeable.

### General Wayland information

```sh
wayland-info
```

Provides information about advertised Wayland interfaces and compositor capabilities. It does not universally provide a way to change monitor settings.

### wlroots compositors

For compositors such as Sway and compatible wlroots environments:

```sh
wlr-randr
```

List output information and supported modes.

Set a resolution and refresh rate:

```sh
wlr-randr --output <OUTPUT> --mode 1920x1080@144Hz
```

Disable an output:

```sh
wlr-randr --output <OUTPUT> --off
```

Enable an output:

```sh
wlr-randr --output <OUTPUT> --on
```

Exact syntax and supported options depend on the installed version.

### Sway

List outputs:

```sh
swaymsg -t get_outputs
```

Set a resolution:

```sh
swaymsg output <OUTPUT> mode 1920x1080@144Hz
```

Set position:

```sh
swaymsg output <OUTPUT> position 0 0
```

Disable an output:

```sh
swaymsg output <OUTPUT> disable
```

### KDE Plasma

Inspect display configuration:

```sh
kscreen-doctor -o
```

List available display settings and output identifiers.

Set a resolution:

```sh
kscreen-doctor output.<ID>.mode.1920x1080@144
```

Set a display position:

```sh
kscreen-doctor output.<ID>.position.0,0
```

Enable or disable an output:

```sh
kscreen-doctor output.<ID>.enable
kscreen-doctor output.<ID>.disable
```

Check `kscreen-doctor --help` for the syntax supported by your Plasma version.

### Graphical Wayland utilities

- `wdisplays`: graphical output configuration for wlroots compositors.
- `kcm_kscreen` / KDE System Settings: KDE display configuration.
- GNOME Settings: GNOME display configuration.

---

## 6. Kernel Display Interfaces

The Linux kernel exposes display hardware and graphics information through sysfs, device nodes, and debugfs.

These are interfaces, not necessarily standalone configuration utilities.

### Backlight interfaces

```sh
ls -l /sys/class/backlight/
```

Typical entries:

```text
/sys/class/backlight/intel_backlight/
/sys/class/backlight/amdgpu_bl0/
/sys/class/backlight/nvidia_wmi_ec_backlight/
```

Inspect every backlight device:

```sh
for b in /sys/class/backlight/*; do
    [ -e "$b" ] || continue

    echo "=== $b ==="
    for attr in type brightness actual_brightness max_brightness bl_power; do
        if [ -r "$b/$attr" ]; then
            printf "%-20s " "$attr:"
            cat "$b/$attr"
        fi
    done
done
```

Relevant attributes:

| Attribute | Meaning |
|---|---|
| `type` | Backlight device type |
| `brightness` | Requested brightness |
| `actual_brightness` | Reported hardware brightness |
| `max_brightness` | Maximum supported brightness value |
| `bl_power` | Backlight power state |

### DRM connectors

```sh
ls -l /sys/class/drm/
```

List connector status:

```sh
for s in /sys/class/drm/card*-*/status; do
    [ -e "$s" ] || continue
    printf "%-35s " "$s"
    cat "$s"
done
```

Inspect available modes:

```sh
for m in /sys/class/drm/card*-*/modes; do
    [ -r "$m" ] || continue
    echo "=== $m ==="
    cat "$m"
done
```

Inspect connector EDID data:

```sh
for e in /sys/class/drm/card*-*/edid; do
    [ -r "$e" ] || continue
    echo "=== $e ==="
    od -An -tx1 "$e"
done
```

### Graphics device nodes

```sh
ls -l /dev/dri/
```

Common devices:

- `card0`, `card1`: DRM/KMS devices.
- `renderD128`, `renderD129`: GPU rendering interfaces.

Identify available GPUs:

```sh
lspci -nnk | grep -A4 -E 'VGA|3D|Display'
```

### Framebuffer interfaces

```sh
ls -l /dev/fb*
ls -l /sys/class/graphics/
```

Inspect framebuffer information:

```sh
for f in /sys/class/graphics/fb*; do
    [ -d "$f" ] || continue
    echo "=== $f ==="
    for attr in name virtual_size bits_per_pixel stride; do
        [ -r "$f/$attr" ] && printf "%s: %s\n" "$attr" "$(cat "$f/$attr")"
    done
done
```

Framebuffer interfaces are distinct from DRM/KMS and may not represent the display configuration used by a modern desktop session.

---

## 7. Backlight Brightness Control

### Find the maximum brightness

```sh
cat /sys/class/backlight/<DEVICE>/max_brightness
```

### Find current brightness

```sh
cat /sys/class/backlight/<DEVICE>/brightness
```

### Find actual brightness

```sh
cat /sys/class/backlight/<DEVICE>/actual_brightness
```

### Set brightness manually

```sh
echo 500 > /sys/class/backlight/<DEVICE>/brightness
```

### Set maximum brightness

```sh
cat /sys/class/backlight/<DEVICE>/max_brightness \
    > /sys/class/backlight/<DEVICE>/brightness
```

### Set brightness using sudo

Shell redirection is performed by the shell, not by `sudo`. Use:

```sh
sudo tee /sys/class/backlight/<DEVICE>/brightness <<< 500
```

Or:

```sh
sudo sh -c 'echo 500 > /sys/class/backlight/<DEVICE>/brightness'
```

### Enumerate backlight devices and their maximum values

```sh
for b in /sys/class/backlight/*; do
    [ -e "$b" ] || continue

    echo "=== $b ==="
    printf "Current: "
    cat "$b/brightness"

    printf "Actual:  "
    cat "$b/actual_brightness" 2>/dev/null || echo "N/A"

    printf "Maximum: "
    cat "$b/max_brightness"
done
```

### Alternative utilities

```sh
brightnessctl
brightnessctl info
brightnessctl set 50%
brightnessctl set 100%
```

Another option:

```sh
light -G
light -S 50
light -A 5
light -U 5
```

`brightnessctl` and `light` are userspace tools that access supported backlight interfaces. They are not kernel utilities.

---

## 8. External Monitor Control — DDC/CI

DDC/CI allows compatible external monitors to expose hardware controls such as brightness, contrast, and input selection.

### Detect monitor capabilities

```sh
ddcutil detect
```

### Inspect monitor capabilities

```sh
ddcutil capabilities
```

### Get brightness

```sh
ddcutil getvcp 10
```

### Set brightness

```sh
ddcutil setvcp 10 50
```

### Get contrast

```sh
ddcutil getvcp 12
```

### Set contrast

```sh
ddcutil setvcp 12 75
```

### Common VCP codes

| VCP code | Function |
|---|---|
| `10` | Brightness |
| `12` | Contrast |
| `14` | Select color preset |
| `16` | Red gain |
| `18` | Green gain |
| `1A` | Blue gain |
| `60` | Input source |

Not every monitor supports every VCP feature. Check the monitor's capabilities before attempting to change a setting.

DDC/CI is generally for external monitors. Laptop internal panels typically use their backlight interface instead.

---

## 9. EDID and Monitor Identification

EDID describes a monitor's identity, supported modes, timing information, and other capabilities.

### Find EDID files

```sh
find /sys/class/drm/ -name edid -type f
```

### Read raw EDID

```sh
cat /sys/class/drm/card0-DP-1/edid | od -An -tx1
```

### Decode EDID

```sh
edid-decode /sys/class/drm/card0-DP-1/edid
```

### Save EDID to a file

```sh
cat /sys/class/drm/card0-DP-1/edid > monitor.edid
```

### Inspect EDID from X11

```sh
xrandr --prop
```

Some X11 drivers expose EDID-related properties through `xrandr --prop`.

### Why EDID matters

EDID can help diagnose:

- Missing or incorrect resolutions.
- Unexpected refresh-rate limitations.
- Monitor identification problems.
- Display detection failures.
- Incorrect display timing information.
- Docking station or adapter compatibility problems.

---

## 10. DRM/KMS Diagnostics

DRM (Direct Rendering Manager) is the Linux kernel graphics subsystem. KMS (Kernel Mode Setting) handles display modes and connectors.

### List DRM devices

```sh
ls -l /dev/dri/
```

### Inspect DRM information

```sh
drm_info
```

### Inspect DRM modes and connectors

```sh
modetest -c
```

List available planes:

```sh
modetest -p
```

List available CRTCs:

```sh
modetest -e
```

### Inspect kernel messages

```sh
dmesg | grep -iE 'drm|edid|display|hdmi|displayport|backlight'
```

With systemd:

```sh
journalctl -k | grep -iE 'drm|edid|display|hdmi|displayport|backlight'
```

### Inspect loaded graphics modules

```sh
lsmod | grep -E 'drm|i915|amdgpu|nouveau|nvidia'
```

### Inspect kernel driver binding

```sh
lspci -nnk | grep -A4 -E 'VGA|3D|Display'
```

**Warning:** `modetest` can do more than inspect hardware. Its mode-setting options can change active display configuration. Use inspection options unless you intentionally want to test a DRM/KMS configuration.

---

## 11. Color Management and Calibration

### Inspect color-management devices

```sh
colormgr get-devices
```

### List color profiles

```sh
colormgr get-profiles
```

### Inspect X11 gamma and color settings

```sh
xrandr --verbose
```

### Gamma adjustment utilities

```sh
xgamma -gamma 1.0
```

Set individual channel values:

```sh
xgamma -rgamma 1.0 -ggamma 1.0 -bgamma 1.0
```

Other tools:

- `dispwin`: load and manage display calibration profiles.
- `xcalib`: apply ICC calibration curves under X11.
- `redshift`: adjust color temperature.
- `gammastep`: adjust color temperature with X11 and supported Wayland integrations.

Gamma, color temperature, ICC profiles, and physical brightness are different controls. Avoid using them interchangeably.

---

## 12. Useful Display Utilities

| Utility | Purpose | Environment |
|---|---|---|
| `xrandr` | Resolution, refresh rate, rotation, gamma, output placement | X11 |
| `xgamma` | X11 gamma adjustment | X11 |
| `xinput` | Input-device configuration | X11 |
| `xset` | X11 server settings | X11 |
| `arandr` | Graphical frontend for xrandr | X11 |
| `wlr-randr` | Output configuration | wlroots |
| `swaymsg` | Sway compositor configuration | Sway |
| `kscreen-doctor` | KDE display configuration | KDE Plasma |
| `wdisplays` | Graphical display configuration | wlroots |
| `wayland-info` | Inspect Wayland protocols and capabilities | Wayland |
| `brightnessctl` | Backlight control | Linux |
| `light` | Backlight control | Linux |
| `ddcutil` | External monitor DDC/CI control | Linux |
| `edid-decode` | Decode monitor EDID | Linux |
| `drm_info` | Inspect DRM devices and capabilities | Linux |
| `modetest` | Inspect and test DRM/KMS | Linux |
| `fbset` | Inspect/configure framebuffer modes | Linux |
| `glxinfo` | OpenGL and GLX information | X11 |
| `vulkaninfo` | Vulkan device and driver information | Linux |
| `colormgr` | Color-management profile/device information | Linux |
| `dispwin` | Display calibration profile handling | Linux |
| `xcalib` | Apply calibration curves | X11 |

---

## 13. Quick Troubleshooting

### Monitor is not detected

```sh
xrandr --query
```

Then inspect kernel connectors:

```sh
for s in /sys/class/drm/card*-*/status; do
    [ -r "$s" ] && printf "%s: %s\n" "$s" "$(cat "$s")"
done
```

Inspect kernel logs:

```sh
dmesg | grep -iE 'drm|edid|hdmi|displayport'
```

### Resolution is unavailable

```sh
xrandr --verbose
```

Inspect the monitor's EDID:

```sh
edid-decode /sys/class/drm/<CONNECTOR>/edid
```

### Refresh rate is incorrect

```sh
xrandr --query
```

Check whether the desired mode and refresh rate are listed. Also check the monitor's EDID and the capabilities of the GPU, cable, adapter, and docking station.

### Brightness keys do nothing

```sh
ls -l /sys/class/backlight/
```

Inspect the available backlight devices and their attributes:

```sh
for b in /sys/class/backlight/*; do
    [ -e "$b" ] || continue
    echo "=== $b ==="
    cat "$b/brightness"
    cat "$b/max_brightness"
done
```

### Gamma changes do not persist

Check whether a desktop color-management service, display profile loader, or compositor is overriding the gamma ramp.

### xrandr does not control displays

Check the session type:

```sh
echo "$XDG_SESSION_TYPE"
```

If the session is Wayland, use the compositor's display-management utility instead.

---

## 14. Practical Command Reference

| Task | Command |
|---|---|
| List X11 monitors | `xrandr --listmonitors` |
| Show X11 outputs | `xrandr --query` |
| Show detailed X11 properties | `xrandr --verbose` |
| Set resolution | `xrandr --output <OUTPUT> --mode 1920x1080` |
| Set refresh rate | `xrandr --output <OUTPUT> --rate 144` |
| Set primary monitor | `xrandr --output <OUTPUT> --primary` |
| Disable monitor | `xrandr --output <OUTPUT> --off` |
| Enable monitor | `xrandr --output <OUTPUT> --auto` |
| Reset gamma | `xrandr --output <OUTPUT> --gamma 1:1:1` |
| Reset software brightness | `xrandr --output <OUTPUT> --brightness 1.0` |
| List Wayland information | `wayland-info` |
| List wlroots outputs | `wlr-randr` |
| List Sway outputs | `swaymsg -t get_outputs` |
| List KDE outputs | `kscreen-doctor -o` |
| List backlight devices | `ls -l /sys/class/backlight/` |
| Read maximum brightness | `cat /sys/class/backlight/<DEVICE>/max_brightness` |
| Set backlight brightness | `echo <VALUE> > /sys/class/backlight/<DEVICE>/brightness` |
| Detect DDC/CI monitors | `ddcutil detect` |
| Get external monitor brightness | `ddcutil getvcp 10` |
| Set external monitor brightness | `ddcutil setvcp 10 <VALUE>` |
| List DRM devices | `ls -l /dev/dri/` |
| Inspect DRM | `drm_info` |
| Inspect DRM connectors | `modetest -c` |
| Decode EDID | `edid-decode <EDID_FILE>` |
| Inspect GPU driver | `lspci -nnk` |
| Inspect graphics kernel logs | `dmesg | grep -iE 'drm|edid|display'` |

---

## 15. Important Distinctions

- **Kernel interfaces:** `/sys/class/drm/`, `/sys/class/backlight/`, `/dev/dri/`, and framebuffer interfaces expose hardware and driver functionality.
- **DRM/KMS utilities:** `drm_info` and `modetest` are userspace tools that inspect or interact with the kernel DRM subsystem.
- **X11 utilities:** `xrandr`, `xgamma`, `xinput`, and `xset` communicate with the X server.
- **Wayland utilities:** display configuration is compositor-specific. `wlr-randr`, `swaymsg`, and `kscreen-doctor` target different environments.
- **Backlight control:** sysfs, `brightnessctl`, and `light` control supported backlight devices.
- **External monitor control:** `ddcutil` communicates with compatible monitors using DDC/CI.
- **Color management:** gamma ramps, brightness, color temperature, and ICC profiles are separate mechanisms.

Not every utility is installed by default. Package names and availability depend on the distribution and selected desktop environment.

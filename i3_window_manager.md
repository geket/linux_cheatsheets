# i3 Window Manager Cheatsheet

Use this cheatsheet to install i3, configure it as your default X11 session, launch it, and navigate windows, workspaces, and layouts.

## 1. Install

```bash
sudo apt install i3 xorg-server xorg

```

## 2. Configure as Default

```bash
nano ~/.xinitrc

```

Enter this at the top of `~/.xinitrc` so that i3 boots on initialization of X11:

```bash
exec i3

```

Set AccountsService to use i3 as the default X11 session:

```bash
mkdir /var/lib/AccountsService
mkdir /var/lib/AccountsService/users
nano /var/lib/AccountsService/users/yourUsername

```

Enter these three lines into that file:

```ini
[User]
Language=
XSession=i3

```

## 3. Launch i3

1. Press `Ctrl + Alt + F3` to open an additional tty (`Ctrl + Alt + F1` returns to your original desktop environment/CLI).
2. Log in to the user you configured i3 for.
3. Run:

```bash
startx

```

## 4. Launching & Exiting

`$mod` is typically **Super (Windows key)** or **Alt** (chosen during the first-run wizard).

| Keybinding | Action |
| --- | --- |
| `$mod + Enter` | Open terminal |
| `$mod + d` | Open application launcher (`dmenu`) |
| `$mod + Shift + q` | Kill focused window |
| `$mod + Shift + c` | Reload i3 configuration file |
| `$mod + Shift + r` | Restart i3 in-place (preserves layout) |
| `$mod + Shift + e` | Exit i3 (logs you out of X session) |

## 5. Navigation & Moving Windows

| Keybinding | Action |
| --- | --- |
| `$mod + j` / `Left` | Focus window left |
| `$mod + k` / `Down` | Focus window down |
| `$mod + l` / `Up` | Focus window up |
| `$mod + ;` / `Right` | Focus window right |
| `$mod + a` | Focus parent container |
| `$mod + Space` | Toggle focus between tiling and floating |
| `$mod + Shift + j` / `Left` | Move focused window left |
| `$mod + Shift + k` / `Down` | Move focused window down |
| `$mod + Shift + l` / `Up` | Move focused window up |
| `$mod + Shift + ;` / `Right` | Move focused window right |
| `$mod + Drag (Left Click)` | Move floating window |
| `$mod + Drag (Right Click)` | Resize floating window |

## 6. Layouts, Splitting & Workspaces

| Keybinding | Action |
| --- | --- |
| `$mod + h` | Split next container horizontally |
| `$mod + v` | Split next container vertically |
| `$mod + f` | Toggle fullscreen for focused window |
| `$mod + s` | Stacking layout |
| `$mod + w` | Tabbed layout |
| `$mod + e` | Toggle split (horizontal/vertical) layout |
| `$mod + Shift + Space` | Toggle window between tiling and floating |
| `$mod + 1..9, 0` | Switch to workspace `1`–`10` |
| `$mod + Shift + 1..9, 0` | Move focused window to workspace `1`–`10` |

## 7. Resize Mode

| Keybinding | Action |
| --- | --- |
| `$mod + r` | Enter **resize** mode |
| `j` / `k` / `l` / `;` (or Arrow keys) | Shrink/grow width and height |
| `Enter` or `Esc` | Exit **resize** mode |

## 8. Configuration File & Useful Commands

```bash
nano ~/.config/i3/config
i3 -C -c ~/.config/i3/config
xprop | grep -E 'WM_CLASS|WM_NAME'
i3-msg reload
i3-msg restart
i3-msg 'workspace 2; exec firefox'
i3lock

```

## 9. Common `~/.config/i3/config` Snippets

```text
exec --no-startup-id nm-applet
exec --no-startup-id picom -b

assign [class="Firefox"] 2
for_window [class="Pavucontrol"] floating enable

gaps inner 8
gaps outer 4

```

## 10. Ricing & Visuals

Common packages for styling an i3 session:

```bash
sudo apt install picom feh rofi polybar lxappearance fonts-jetbrains-mono

```

Add startup entries to `~/.config/i3/config`:

```text
exec_always --no-startup-id feh --bg-scale ~/Pictures/wallpaper.jpg
exec_always --no-startup-id picom -b --config ~/.config/picom/picom.conf
exec_always --no-startup-id ~/.config/polybar/launch.sh

bindsym $mod+d exec --no-startup-id rofi -show drun

```

Window appearance, borders, and gaps in `~/.config/i3/config`:

```text
font pango:JetBrains Mono 10

default_border pixel 2
default_floating_border pixel 2
hide_edge_borders smart

gaps inner 10
gaps outer 5
smart_gaps on

client.focused          #89b4fa #1e1e2e #cdd6f4 #89b4fa #89b4fa
client.focused_inactive #45475a #1e1e2e #a6adc8 #45475a #45475a
client.unfocused        #313244 #181825 #7f849c #313244 #313244
client.urgent           #f38ba8 #1e1e2e #cdd6f4 #f38ba8 #f38ba8

```

Drop in the specific tools, theme, wallpaper path, or configs you actually set up and I'll update the full `.md` cheatsheet with them.

# Gentoo (`i3`, OpenRC, NetworkManager) — ProtonVPN Cheatsheet

Reference notes for running `protonvpn-app` (`linux-vpn-gui@7.0.0`, `proton-vpn-gtk-app==4.22.0`) with **OpenVPN (TCP)** on Gentoo Linux with `i3`, `OpenRC`, `NetworkManager`, `iwd`, `dnsmasq`, and `ufw`.

---

## 1. D-Bus Session Bus & Keyring Startup (`startx` + `i3`)

On OpenRC/elogind sessions without a `systemd --user` bus, `DBUS_SESSION_BUS_ADDRESS` can fail to propagate to `i3` and terminal windows even when `/etc/X11/xinit/xinitrc.d/80-dbus` spawns a session daemon.

### `~/.xinitrc`
```sh
#!/bin/sh
if [ -d /etc/X11/xinit/xinitrc.d ]; then
	for f in /etc/X11/xinit/xinitrc.d/?*.sh; do
		[ -x "$f" ] && . "$f"
	done
	unset f
fi

if [ -z "$DBUS_SESSION_BUS_ADDRESS" ] && command -v dbus-launch >/dev/null 2>&1; then
	eval "$(dbus-launch --sh-syntax --exit-with-session)"
fi

if [ -n "$DBUS_SESSION_BUS_ADDRESS" ] && [ -d "/run/user/$(id -u)" ]; then
	printf 'export DBUS_SESSION_BUS_ADDRESS=%s\n' "$DBUS_SESSION_BUS_ADDRESS" > "/run/user/$(id -u)/dbus-env"
	chmod 600 "/run/user/$(id -u)/dbus-env"
fi

if command -v gnome-keyring-daemon >/dev/null 2>&1; then
	eval "$(gnome-keyring-daemon --start --components=secrets,pkcs11,ssh)"
	export SSH_AUTH_SOCK GNOME_KEYRING_CONTROL
fi

exec i3

```

### Shell guard (`~/.bashrc` or `~/.zshrc`)

```sh
if [ -z "$DBUS_SESSION_BUS_ADDRESS" ] && [ -r "/run/user/$(id -u)/dbus-env" ]; then
	. "/run/user/$(id -u)/dbus-env"
fi

```

### Verification

```sh
echo "$DBUS_SESSION_BUS_ADDRESS"
ls -la /run/user/1000/keyring ~/.local/share/keyrings

```

---

## 2. Keeping `NetworkManager` Synced with `nmcli` (OpenRC)

After upgrading `NetworkManager` (e.g., `1.56.0` -> `1.58.1`), `supervise-daemon` or a stale PID file can leave the old daemon running and trigger D-Bus/route mismatches.

```sh
# Check daemon vs CLI versions and active profiles
nmcli general status
nmcli -f NAME,UUID,TYPE,DEVICE connection show

# Force-stop a stuck daemon if restart enters a respawn loop
rc-service NetworkManager zap
pkill -x NetworkManager 2>/dev/null || true
rm -f /run/NetworkManager/NetworkManager.pid
rc-service NetworkManager start

# Confirm routing and DNS before launching ProtonVPN
ip route
cat /etc/resolv.conf
getent hosts api.protonvpn.ch

```

---

## 3. Cleaning Stale Kill-Switch Profiles

Leftover `pvpn-killswitch` and `pvpn-killswitch-ipv6` (`ipv6leakintrf0`) dummy profiles can linger in NetworkManager and disrupt routing or DNS teardown.

```sh
# List Proton / dummy profiles
nmcli -f NAME,UUID,TYPE,DEVICE connection show | grep -E 'pvpn|ipv6leak|dummy'

# Delete by UUID
nmcli connection delete \
  this-is-string-1 \
  this-is-string-2 \
  this-is-string-3 \
  this-is-string-4

# Check for leftover system keyfiles
ls -la /etc/NetworkManager/system-connections/ | grep -i pvpn || true

```

---

## 4. Running `protonvpn-app` with OpenVPN (TCP)

1. Launch `protonvpn-app` and unlock `gnome-keyring-daemon` when prompted.
2. In app settings:
* Set **Protocol** to **OpenVPN (TCP)**.
* Disable **IPv6** inside the app (matches kernels without IPv6 support / `ipv6.method=disabled`).
* Set **Kill Switch** to **Off** if `pvpn-killswitch` causes route/DNS hangs.


3. Connect and verify `tun0` comes up while `wlan0` keeps its default route.

### Quick Log & Firewall Checks

```sh
ufw status verbose
grep -E 'dnsmasq|NetworkManager|pvpn' /var/log/messages | tail -n 30

```

---

## 5. Known Issue: WireGuard Still Does Not Work

**Current status:** WireGuard remains non-functional in `protonvpn-app`. The `wireguard` kernel module loads cleanly and `ufw` allows outgoing traffic (`Default: allow (outgoing)`), so the failure is not a missing kernel module or blocked egress; GUI attempts still hit route/kill-switch failures (`Error waiting for server route to be added` / `VPN server NOT reachable`), compounded by IPv6-disabled warnings on `pvpn-killswitch-ipv6` and stale `pvpn-killswitch` profiles.

### Future Steps to Test & Fix WireGuard

1. **Finish `wireguard-tools` check:** Confirm `command -v wg` works after `net-vpn/wireguard-tools` finishes emerging.
2. **Test native NetworkManager import (isolate GUI backend vs. transport):**
* Export a WireGuard `.conf` from Proton to a real path (e.g., `/home/autist/Downloads/proton.conf`).
* Import and bring it up outside `protonvpn-app`:
```sh
nmcli connection import type wireguard file /home/autist/Downloads/proton.conf
nmcli connection up proton
wg show

```


* If native `nmcli` handshakes while `protonvpn-app` fails, treat the issue as a bug/incompatibility in Proton's Python/NetworkManager WireGuard kill-switch backend (`wgkillswitch.py` / `killswitch_connection_handler.py`) on OpenRC/Gentoo.


3. **Retest GUI WireGuard from a clean state:** Disconnect `tun0`, verify zero `pvpn-killswitch*` UUIDs and no `ipv6leakintrf0` device exist, then run one isolated connection attempt while tailing `/var/log/messages`.
4. **Check IPv6 & `dnsmasq` interaction:** Compare behavior with `ipv6leakintrf0` removed and `NetworkManager` DNS handling (`dnsmasq` vs. direct `resolv.conf`) during WireGuard activation.
5. **Re-check Python/Portage dependencies:** Note the secondary `sentry_sdk.configure_scope` traceback in `proton/vpn/core/usage.py` during failures and verify `proton-vpn-api-core` / `proton-vpn-gtk-app` compatibility with Python 3.14 on Gentoo.

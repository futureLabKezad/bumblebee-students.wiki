# Wi-Fi Connection

The drone has **two Wi-Fi operating modes** managed by NetworkManager: it joins a saved Wi-Fi network (client mode) or, when none is in range, raises its own hotspot. The active mode determines the address you SSH to and the URL the web UI lives at.

Since SD image 1.0.1 every drone has its own name, taken from its wlan0 MAC: `Bumblebee-XXXX`, where XXXX is the last 4 hex digits of the MAC. The same XXXX is used for the hostname (`bumblebee-xxxx`, lowercase, reachable as `bumblebee-xxxx.local`) and for the hotspot SSID. Use the name, not an IP: the IP is whatever the router hands out.

## Operating Modes

| Mode | Drone address | Your workstation is on… | When it triggers |
|---|---|---|---|
| **Client** (primary) | `bumblebee-xxxx.local` (IP from the network's DHCP) | the same Wi-Fi as the drone | A saved network is in range |
| **Hotspot** (AP fallback) | `10.42.0.1` | SSID `Bumblebee-XXXX`, password `12345678` | No saved network in range, within seconds |

> **Before 1.0.1:** the lab setup used an iPhone Personal Hotspot with the drone at `172.20.10.3`, earlier versions of this page gave the hotspot as `192.168.11.1` after ≥ 60 s, and drones were named from their client IP (`bumblebee-4`, …) or kept the hostname `lb`. The IP-derived names and the hostname `lb` are retired: 1.0.1 removes them automatically. Every drone flashed from the V1.0.0-beta image called itself `Bumblebee-4`.

### Client mode (primary)

The drone joins any saved Wi-Fi network (a router, a lab access point or a phone hotspot) and gets its IP from that network's DHCP. **Your workstation must be on the same network**, otherwise there is no route to the drone. The drone announces its name over mDNS/Bonjour (avahi), so you do not need to know the IP:

```bash
ping bumblebee-xxxx.local      # sanity check from your workstation
ssh lb@bumblebee-xxxx.local    # password: lb
```

A freshly flashed 1.0.1 card has no saved networks (they are stripped from the image), so a new drone always starts on its hotspot. Give it your Wi-Fi with the GCS: see [Setting Up Wi-Fi with the GCS](#setting-up-wi-fi-with-the-gcs-add-drone).

### AP fallback (`bumblebee-hotspot`)

When wlan0 is not connected and no saved network is in range (or joining one fails), `wifi-watchdog.service` activates the `bumblebee-hotspot` NetworkManager profile within seconds. The NetworkManager dispatcher hook `99-hotspot-fallback` does the same when wlan0 drops. The drone then advertises the SSID `Bumblebee-XXXX` (the same XXXX as its name, stable across reboots), password `12345678`, and becomes the gateway at `10.42.0.1`. Your workstation gets an address from the drone.

```bash
ssh lb@10.42.0.1
```

While the drone is on its hotspot, the watchdog looks for a saved network every 60 s and switches back when one is in range. It does **not** switch back while a GCS or SSH session is connected over the hotspot, or after hotspot mode was chosen in the GCS. If a join fails (for example a wrong password), the hotspot comes straight back and that network is not retried for 10 minutes.

Code: `drone/ros2_ws/src/bumblebee/scripts/wifi_watchdog.sh`, `drone/system/networkmanager/dispatcher.d/99-hotspot-fallback`. See [System-Services › wifi-watchdog.service](System‐Services#wifi-watchdogservice) for the watchdog unit.

### Wi-Fi power saving is off

Since 1.0.1 Wi-Fi power saving is switched off by `/etc/NetworkManager/conf.d/zz-bumblebee-wifi-powersave.conf` (repo: `drone/system/networkmanager/conf.d/`). With power saving on, the Pi dropped mDNS multicast (so the GCS lost the drone) and video and telemetry stuttered. The setting takes effect after a reboot.

## Setting Up Wi-Fi with the GCS (Add drone)

The easiest way to put a drone on your Wi-Fi is the **Add drone** button in the [Ground Control Station](Ground‐Control‐Station) app (on Windows: **Add** on the new drone's row):

1. Power the drone. With no saved network in range it raises its hotspot `Bumblebee-XXXX` (the LED strips breathe cyan).
2. In the GCS, press **Add drone**, pick the drone and confirm your Wi-Fi password.
3. The GCS joins the drone's hotspot and sends it your Wi-Fi name and password (`/api/wifi/save`, then `/api/wifi/apply-now`). It then returns to your Wi-Fi and finds the drone there by name.
4. If the drone cannot join, it brings its hotspot back and records why: `wrong_password`, `not_found`, `no_ip` (no DHCP address), `timeout` or `failed`. The GCS reads the reason from `/api/wifi/status` and shows it.

Without the GCS, use `nmcli` over SSH (`ssh lb@10.42.0.1` while on the hotspot) or the [REST API](#wifi_managerpy-rest-api) on port 8765. The `wifi.html` page is not reachable on a standard image (see [From the Web UI](#from-the-web-ui)).

## Names, Bonjour and Several Drones on One Wi-Fi

Code: `drone/ros2_ws/src/bumblebee/scripts/set_identity.sh` (run by `bumblebee-identity.service` at boot, again when wlan0 joins a network, and every minute by `bumblebee-identity-recheck.timer`).

| Item | Value |
|---|---|
| Hostname | `bumblebee-xxxx` → `bumblebee-xxxx.local` |
| Display name (GCS list, hotspot SSID) | `Bumblebee-XXXX` |
| Custom name | Write it to `/home/lb/drone_name` (letters, digits, hyphens). It is bound to that drone's MAC (`/home/lb/drone_name.mac`), so a card cloned into another drone ignores it and uses that drone's own name |
| Bonjour service | `_bumblebee._tcp`, port 9090, TXT `name`, `id`, `ros_domain`, `rosbridge=9090`, `mjpeg=8080`, `metrics=8888`, `api=8765` |

Several drones can share one Wi-Fi. Each has its own name and hotspot, and its own **ROS 2 domain** (`ROS_DOMAIN_ID` 1–101), so drones never see each other's topics or services:

- The domain is derived from the MAC (`scripts/ros_domain.py`) and written to `/etc/bumblebee/ros.env` (read by all ROS services and login shells) and `/etc/environment`.
- If another drone already advertises the same domain, the drone that notices moves to a free one. This is checked again every minute. The flight stack is only restarted onto a new domain when PX4's own heartbeat says disarmed.
- **A laptop running rviz, rqt or the `ros2` CLI must use the drone's domain**: `export ROS_DOMAIN_ID=<n>`. `<n>` is in `/etc/bumblebee/ros.env` on the drone, in the Bonjour TXT `ros_domain`, and printed by `drone/tools/check_drone.sh`. Discovery range is the ROS default (`SUBNET`), so a laptop on the same Wi-Fi with the right domain sees the drone's topics.

## NetworkManager Profiles

Example from a drone on a client network:

```bash
$ nmcli connection show
NAME                  UUID                                  TYPE             DEVICE
netplan-wlan0-Y       b9bd90fa-f64c-32f8-8993-e0ff5d11de26  802-11-wireless  wlan0
bumblebee-hotspot     6a8e3170-5fd8-4122-8f6f-3477a4b919e2  802-11-wireless  --
netplan-eth0          626dd384-8b3d-3690-9511-192b2c79b3fd  802-3-ethernet   --
lo                    faec0b80-7ead-403d-92aa-b90afb7115ee  loopback         lo
```

| Profile | Role |
|---|---|
| `<SSID>` or `netplan-wlan0-*` | Saved client network, one per SSID. Networks added through the GCS or `wifi.html` are named after their SSID. The network added last gets the highest priority |
| `bumblebee-hotspot` | AP fallback profile (idle unless the watchdog activates it). It cannot be deleted through the API |
| `netplan-eth0` | Wired interface, comes up if a cable is plugged in |

The active profile is whichever shows `DEVICE=wlan0`.

## Switching Mode Manually

### Force AP mode

```bash
sudo nmcli connection up bumblebee-hotspot
```

The watchdog switches back to a saved network within about a minute if one is in range and nobody is connected over the hotspot. To keep the drone on its hotspot, use hotspot mode in the GCS, or the same API call:

```bash
curl -s -X POST -d '{"mode":"hotspot"}' http://bumblebee-xxxx.local:8765/api/wifi/mode
```

### Force client mode

```bash
sudo nmcli connection up <profile-name>   # name from `nmcli connection show`
# or, through the API (clears hotspot mode; the watchdog picks a saved network in range):
curl -s -X POST -d '{"mode":"client"}' http://10.42.0.1:8765/api/wifi/mode
```

### From the Web UI

Open `http://bumblebee-xxxx.local/wifi.html` (or `http://10.42.0.1/wifi.html` on the hotspot) in any browser. The page is served by nginx on port 80, which forwards `/api/` to `wifi-manager.service`. See below for the REST API.

> nginx and this site (repo: `drone/system/nginx/bumblebee`) are installed on the image, but nginx is not enabled there (as on the original V1.0.0-beta image), so port 80 is closed on a freshly flashed drone and `wifi.html` does not open. Use the GCS or the REST API on port 8765 instead.

## wifi_manager.py REST API

`wifi-manager.service` runs `wifi_manager.py` (Tornado) as user `lb` on TCP **`8765`**. Earlier versions of this page said `8000`, which was wrong. It is the back-end for `wifi.html` and for the GCS app (Wi-Fi, LED, sounds).

| Endpoint | Method | Purpose |
|---|---|---|
| `/api/wifi/status` | GET | Mode (`client` / `hotspot` / NM state), SSID, IP, signal, drone `id`, and `last_error` of a failed join |
| `/api/wifi/scan` | GET | Nearby networks (SSID, signal, security, frequency, band) |
| `/api/wifi/networks` | GET | Saved client profiles |
| `/api/wifi/save` | POST | Add or update a profile (body: `{ssid, password}`). Since 1.0.2 a new password waits in a pending profile until a join proves it works (see below) |
| `/api/wifi/apply-now` | POST | Switch to a saved profile now (body: `{ssid}`). The drone replies first, then switches. On failure it brings the hotspot back |
| `/api/wifi/apply-boot` | POST | Make a saved profile autoconnect (body: `{ssid}`) |
| `/api/wifi/network` | DELETE | Delete a saved profile (body: `{ssid}`). The network in use only with `"confirm_active": true` (since 1.0.2), and then after the reply |
| `/api/wifi/mode` | GET / POST | Read or set the mode (`{"mode": "hotspot"}` / `{"mode": "client"}`) |
| `/api/info` | GET | Who this drone is: `name`, `id`, software `version`, `ros_domain`, and `contract` (the API version). Since 1.0.2 |

`/api/led/*`, `/api/sounds/*` and `/api/fcu/status` on the same port are used by the GCS's LED and sound screen ([LED Strip](LED‐Strip), [Sound and Notifications](Sound‐and‐Notifications)).

### Safety rules of the API

Since drone software 1.0.2 the API refuses what could take a drone out of class or surprise
someone near it:

- **"Unknown = armed".** Wi-Fi changes (`save`, `apply-now`, `apply-boot`, `mode`, `DELETE
  network`) and sounds run only while the flight controller reports **disarmed** with fresh
  data. Armed: `409`, code `armed`. State unknown (no fresh data after boot, flight controller
  unpowered or unplugged, MAVROS down): `503`, code `fc_unknown`, since the drone might be
  flying. One exception keeps first-time setup on a bench working: `save`, `apply-now` and
  `apply-boot` are allowed with an unknown state while the drone is on its own hotspot.
- **A new password is tested first.** `save` puts new credentials in a pending profile. Only
  when a join with them succeeds do they replace the profile that worked, so a typo cannot cut
  the drone off its classroom network. A password must have 8 to 63 characters (or exactly 64
  hex digits), otherwise `400`, code `bad_password_length`.
- **Removing the network in use asks first.** Without `"confirm_active": true` the drone
  answers `409`, code `active_network`. With it, the profile is deleted after the reply; the
  drone then joins another saved network or shows its hotspot.
- **The setup hotspot is protected.** `bumblebee-hotspot` cannot be changed or deleted through
  the API under any name: `409`, code `protected_network`.
- **One switch at a time.** A double **Apply Now** or a slow join no longer raises the hotspot
  over a connection that works.
- **No passwords in replies or logs.**

Every error reply has the form `{"error": "<text>", "code": "<code>"}`. The `code` stays the
same between versions, so scripts and the GCS check it rather than the text. Codes include
`armed`, `fc_unknown`, `active_network`, `protected_network`, `bad_password_length`,
`unknown_network`, `nmcli_failed`, `nmcli_timeout`, `led_unavailable`, `drone_unavailable` and
`tts_unavailable`.

Quick check from your workstation:

```bash
curl -s http://bumblebee-xxxx.local:8765/api/wifi/status | jq .
```

Unit file: [System-Services › wifi-manager.service](System‐Services#wifi-managerservice).

## Diagnostics

```bash
# Device + profile state
nmcli device status
nmcli connection show --active

# Link details
iwconfig wlan0
ip addr show wlan0
ip route

# Signal level (RSSI)
nmcli -f IN-USE,SSID,SIGNAL device wifi list

# Why the drone switched networks / raised its hotspot
tail -n 50 /tmp/wifi-manager.log            # wifi_watchdog.sh and the hotspot fallback hook
tail -n 50 /var/log/wifi-manager-api.log    # REST API: GCS requests, failed joins

# Read-only health report (name, hotspot SSID, IP, Bonjour record, ports, ROS domain)
bash check_drone.sh                         # drone/tools/check_drone.sh, copied to the drone
```

A working client mode looks like this (example from a drone on an iPhone hotspot):

```text
$ nmcli device status
DEVICE         TYPE      STATE        CONNECTION
wlan0          wifi      connected    netplan-wlan0-Y
eth0           ethernet  unavailable  --

$ ip -4 a show wlan0
3: wlan0: 172.20.10.3/28 brd 172.20.10.15 (DHCP, valid_lft 3174 sec)
```

## Listening Ports (Reachable from your workstation)

| Port | Service | Notes |
|---|---|---|
| 22 | sshd | Login: `lb`/`lb`. See [SSH-Access](SSH‐Access) |
| 80 | nginx | Web UI and `wifi.html`; `/api/` is forwarded to port 8765. Installed but not enabled on the image: closed by default |
| 5353/udp | avahi-daemon | mDNS: `bumblebee-xxxx.local` and the `_bumblebee._tcp` record |
| 5760 | mavros (TCP) | MAVLink bridge for QGroundControl |
| 8080 | ros_mjpeg_server.py | MJPEG camera streams, see [Video-Stream](Video‐Stream) |
| 8765 | wifi_manager.py | Wi-Fi / LED / sounds REST API |
| 8888 | sys_metrics.py | CPU/RAM/temp JSON |
| 9090 | rosbridge_websocket | WebSocket for browser-side ROS 2 and the GCS |

## Common Errors

| Symptom | Cause | Fix |
|---|---|---|
| `ping bumblebee-xxxx.local` fails, but drone is powered | Your workstation is on a different Wi-Fi than the drone, or the drone is on its hotspot | Join the same network the drone uses, or join `Bumblebee-XXXX` and use `10.42.0.1` |
| Drone comes back to its hotspot after **Add drone** | The join failed (wrong password, network out of range, no DHCP address) | The GCS shows the reason (also in `last_error` of `/api/wifi/status`). Fix it and run **Add drone** again. A failed network is not retried for 10 min |
| GCS says "the drone is armed" or "flight controller state unknown" on a Wi-Fi change | The safety rules above (since 1.0.2) | Disarm; check that the flight controller is powered and its USB cable is in. For first-time setup, use **Add drone** over the drone's hotspot |
| Drone leaves its hotspot on its own | A saved network came into range and nobody was connected over the hotspot | Choose hotspot mode in the GCS (or `POST /api/wifi/mode {"mode":"hotspot"}`) |
| iPhone hotspot loses Internet after sleep | iOS disables sharing when idle | Re-toggle "Personal Hotspot" on the iPhone |
| Hotspot active but no IP on your workstation | DHCP race | Disconnect and reconnect to `Bumblebee-XXXX` |
| `nmcli` says wlan0 `unavailable` | NetworkManager not running | `sudo systemctl restart NetworkManager` |
| rviz / `ros2 topic list` on your laptop shows nothing | Laptop is on a different ROS domain than the drone | `export ROS_DOMAIN_ID=<n>` (see [Names, Bonjour and Several Drones](#names-bonjour-and-several-drones-on-one-wi-fi)) |

## When the Drone Is Truly Off the Network

If neither client nor hotspot mode brings the drone online, fall back to:

1. **Ethernet**: plug in a cable; `eth0` gets an address over DHCP.
2. **Serial console**: connect a USB-UART to the FCU debug header (advanced).
3. **Re-flash SD**: last resort, see [SD Card Image](SD‐Card‐Image).

Next: how to log in over SSH and deploy code → [SSH-Access](SSH‐Access).

**Related**: [SSH Access](SSH‐Access) · [Raspberry Pi Overview](Raspberry‐Pi‐Overview) · [Ground Control Station](Ground‐Control‐Station) · [System Self Check](System‐Self‐Check) · [Troubleshooting](Troubleshooting)

---

◀ **Previous**: [SD Card Image](SD‐Card‐Image) · **Up**: [Home](Home) · **Next**: [SSH Access](SSH‐Access) ▶

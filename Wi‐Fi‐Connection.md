# Wi-Fi Connection

The drone has **two Wi-Fi operating modes** managed by NetworkManager. The active mode determines the IP address you SSH to and the URL the web UI lives at.

## Operating Modes

| Mode | Drone IP | your workstation is on… | When it triggers |
|---|---|---|---|
| **Client** (primary) | `172.20.10.3/28` | iPhone Personal Hotspot | Known SSID in range |
| **AP fallback** | `192.168.11.1/24` | `bumblebee-<last4mac>` SSID | No known SSID for ≥ 60 s |

### Client mode (primary)

The drone joins the iPhone Personal Hotspot subnet `172.20.10.0/28`. Because the iPhone uses MAC-based DHCP reservation, the drone consistently receives `172.20.10.3`. **Your workstation must be on the same hotspot** — otherwise there is no route to the drone.

```bash
ping 172.20.10.3      # sanity check from your workstation
ssh lb@172.20.10.3    # password: lb
```

### AP fallback (`bumblebee-hotspot`)

If the watchdog sees no gateway for more than 60 s, it activates the `bumblebee-hotspot` NetworkManager profile. The drone then advertises an SSID of the form `bumblebee-<last4mac>` and becomes the gateway at `192.168.11.1`. The Wi-Fi password was set during install (ask the maintainer if unknown).

```bash
ssh lb@192.168.11.1
```

See [System-Services › wifi-watchdog.service](System-Services.md#wifi-watchdogservice) for the watchdog unit.

## NetworkManager Profiles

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
| `netplan-wlan0-*` | Active client connection (one per saved SSID) |
| `bumblebee-hotspot` | AP fallback profile (idle unless watchdog activates) |
| `netplan-eth0` | Wired interface, comes up if a cable is plugged in |

The exact `netplan-wlan0-*` name varies per SSID. The active one is whichever shows `DEVICE=wlan0`.

## Switching Mode Manually

### Force AP mode

```bash
sudo nmcli connection up bumblebee-hotspot
```

### Force client mode

```bash
sudo nmcli connection up netplan-wlan0-Y   # name from `nmcli connection show`
```

### From the Web UI

Open `http://172.20.10.3/wifi.html` (or `http://192.168.11.1/wifi.html` in AP mode) in any browser. The dashboard is served by nginx and talks to `wifi-manager.service`. See below for the REST API.

## wifi_manager.py REST API

`wifi-manager.service` runs `wifi_manager.py` as user `lb` on TCP `8000`. It is the back-end for `wifi.html`.

| Endpoint | Method | Purpose |
|---|---|---|
| `/api/wifi/scan` | GET | List nearby SSIDs (signal, security) |
| `/api/wifi/connect` | POST | Add or activate an SSID profile (body: `{ssid, password}`) |
| `/api/wifi/mode` | GET / POST | Read or set current mode (`client` / `ap`) |
| `/api/wifi/status` | GET | Active SSID, IP, signal strength, gateway |
| `/api/wifi/forget` | POST | Delete a saved profile |

Quick check from your workstation:

```bash
curl -s http://172.20.10.3:8000/api/wifi/status | jq .
```

Unit file: [System-Services › wifi-manager.service](System-Services.md#wifi-managerservice).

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
```

A working client mode looks like:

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
| 22 | sshd | Login: `lb`/`lb`. See [SSH-Access](SSH-Access.md) |
| 80 | nginx | Web UI and `wifi.html` |
| 5760 | mavros (TCP) | MAVLink bridge for QGroundControl |
| 8000 | wifi_manager.py | Wi-Fi REST API |
| 8080 | ros_mjpeg_server.py | MJPEG camera streams, see [Video-Stream](Video-Stream.md) |
| 8888 | sys_metrics.py | CPU/RAM/temp JSON |
| 9090 | rosbridge_websocket | WebSocket for browser-side ROS 2 |

## Common Errors

| Symptom | Cause | Fix |
|---|---|---|
| `ping 172.20.10.3` times out, but drone is powered | Your workstation is on a different Wi-Fi than the drone | Join the same network the drone uses |
| Drone keeps re-entering AP mode | Wrong password persisted in `netplan-wlan0-*` | Edit/forget the profile via `wifi.html` or `nmcli connection delete` |
| iPhone hotspot loses Internet after sleep | iOS disables sharing when idle | Re-toggle "Personal Hotspot" on the iPhone |
| AP mode active but no IP on your workstation | DHCP race | Disconnect+reconnect to `bumblebee-<last4mac>` |
| `nmcli` says wlan0 `unavailable` | NetworkManager not running | `sudo systemctl restart NetworkManager` |

## When the Drone Is Truly Off the Network

If neither client nor AP mode brings the drone online, fall back to:

1. **Ethernet** — plug a cable; `eth0` auto-DHCPs.
2. **Serial console** — connect a USB-UART to the FCU debug header (advanced).
3. **Re-flash SD** — last resort, see the install guide.

Next: how to log in over SSH and deploy code → [SSH-Access](SSH-Access.md).

**Related**: [SSH Access](SSH-Access.md) · [Raspberry Pi Overview](Raspberry-Pi-Overview.md) · [System Self Check](System-Self-Check.md) · [Troubleshooting](Troubleshooting.md)

---

◀ **Previous**: [Raspberry Pi Overview](Raspberry-Pi-Overview.md) · **Up**: [Home](Home.md) · **Next**: [SSH Access](SSH-Access.md) ▶

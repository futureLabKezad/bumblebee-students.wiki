# System Services

Every Bumblebee process that runs on boot is a systemd unit in `/etc/systemd/system/`. This page documents each one — its unit file, what it does, how to check it, and where its logs go.

## Boot Order at a Glance

```text
local-fs.target
  └── i2c-recover.service      (oneshot, before bumblebee)
        └── led-default.service
network.target
  ├── NetworkManager.service
  │     ├── wifi-watchdog.service
  │     └── wifi-manager.service
  ├── sys_metrics.service
  └── bumblebee.service        (15-s ExecStartPre sleep, then ros2 launch)
```

## Quick Status Check

```bash
systemctl is-active bumblebee led-default wifi-manager wifi-watchdog sys_metrics
systemctl status bumblebee --no-pager -l
```

For drilling into a single unit see the per-unit sections below or [System-Self-Check](System-Self-Check.md).

---

## bumblebee.service

The primary unit. Sources the ROS environment and starts `ros2 launch bumblebee bumblebee.launch.py`, which in turn spawns MAVROS, `simple_offboard`, both cameras, ArUco, the MJPEG server, and rosbridge.

`/etc/systemd/system/bumblebee.service`:

```ini
[Unit]
Description=Bumblebee ROS2 Launch
After=network.target

[Service]
Type=simple
User=lb
WorkingDirectory=/home/lb
ExecStartPre=+/usr/bin/chgrp dialout /dev/ttyAMA0
ExecStartPre=+/usr/bin/chmod 660 /dev/ttyAMA0
ExecStart=/home/lb/start_bumblebee.sh
Restart=on-failure
RestartSec=10
StandardOutput=append:/tmp/bumblebee.log
StandardError=append:/tmp/bumblebee.log

[Install]
WantedBy=multi-user.target
```

`/home/lb/start_bumblebee.sh`:

```bash
#!/bin/bash
source /opt/ros/jazzy/setup.bash
source /home/lb/ros2_ws/install/setup.bash
exec ros2 launch bumblebee bumblebee.launch.py
```

The `exec` matters — it lets systemd track the `ros2 launch` PID directly with no intermediate shell.

| Field | Value |
|---|---|
| Description | Bumblebee ROS2 Launch |
| Type | `simple` |
| User | `lb` |
| ExecStart | `/home/lb/start_bumblebee.sh` |
| Restart | `on-failure`, 10 s delay |
| Logs | `/tmp/bumblebee.log` (append-only, no rotation) |

```bash
systemctl status bumblebee
tail -f /tmp/bumblebee.log
journalctl -u bumblebee -n 200 --no-pager
sudo systemctl restart bumblebee
```

> The log never rotates — `truncate -s 0 /tmp/bumblebee.log` before a debug session if it has grown.

---

## bumblebee.service drop-in: delay.conf

`/etc/systemd/system/bumblebee.service.d/delay.conf`:

```ini
[Service]
ExecStartPre=/bin/sleep 15
```

Adds a 15-second pause before the launch. The delay gives MAVROS, NetworkManager, and udev time to settle — in particular, the camera `/dev/main_camera` and `/dev/second_camera` symlinks (see [Raspberry-Pi-Overview](Raspberry-Pi-Overview.md#video-devices)) sometimes appear a few seconds after `multi-user.target`.

To inspect the merged unit (base + drop-in):

```bash
systemctl cat bumblebee
```

---

## i2c-recover.service

Releases the ATtiny I2C state machine after a reboot. The ATtiny at `0x30` (RGB LED + servo + wheel controller) can wedge its slave logic if power-cycled mid-transaction; this oneshot toggles SCL/SDA over GPIO to force a STOP condition so subsequent users (`led-default`, `simple_offboard`) find a clean bus.

```ini
[Unit]
Description=I2C bus recovery (unstick ATtiny slave after reboot)
After=local-fs.target
Before=bumblebee.service

[Service]
Type=oneshot
ExecStart=/usr/local/sbin/i2c_recover.sh
RemainAfterExit=yes
```

| Field | Value |
|---|---|
| Description | I2C bus recovery |
| Type | `oneshot` (runs once, then `inactive (dead)`) |
| User | root (default) |
| ExecStart | `/usr/local/sbin/i2c_recover.sh` |
| Restart | — (oneshot) |

```bash
systemctl status i2c-recover    # expect: status=0/SUCCESS
journalctl -u i2c-recover --no-pager
```

After boot, `i2c-recover` will read as `inactive (dead)` — that is correct.

---

## led-default.service

Drives the rear/red + front/green + ring-rainbow pattern over I2C whenever no flight script holds `/tmp/led_busy`. Runs as `lb` and re-spawns on failure.

```ini
[Unit]
Description=Bumblebee default LED pattern (rainbow + rear red + front green)
After=i2c-recover.service
Wants=i2c-recover.service

[Service]
User=lb
ExecStart=/usr/bin/python3 -u /home/lb/ros2_ws/src/bumblebee/scripts/led_default.py
Restart=always
RestartSec=2
```

| Field | Value |
|---|---|
| Description | Default LED pattern |
| Type | `simple` |
| User | `lb` |
| ExecStart | `python3 -u .../scripts/led_default.py` |
| Restart | `always`, 2 s |

```bash
systemctl status led-default
journalctl -u led-default -n 50 --no-pager
```

If the LEDs go dark mid-flight, the script noticed a flight node grabbed the bus — that's normal. A persistent dark state with the service in `failed` usually means the I2C bus is wedged; restart `i2c-recover` followed by `led-default`.

---

## wifi-manager.service

REST API for the Wi-Fi web UI (`wifi.html`). Listens on TCP `8000` as user `lb`. Backs the `/api/wifi/*` endpoints described in [Wi-Fi-Connection](Wi-Fi-Connection.md#wifi_managerpy-rest-api).

```ini
[Unit]
Description=Bumblebee WiFi Manager API
After=network.target NetworkManager.service

[Service]
User=lb
ExecStartPre=/bin/bash -c "touch /tmp/wifi-manager.log && chown lb:lb /tmp/wifi-manager.log"
ExecStart=/usr/bin/python3 /home/lb/ros2_ws/src/bumblebee/scripts/wifi_manager.py
Restart=always
RestartSec=3
```

| Field | Value |
|---|---|
| Description | WiFi Manager API |
| Type | `simple` |
| User | `lb` |
| ExecStart | `python3 .../scripts/wifi_manager.py` |
| Restart | `always`, 3 s |
| Log file | `/tmp/wifi-manager.log` |

```bash
systemctl status wifi-manager
tail -f /tmp/wifi-manager.log
curl http://<drone-ip>:8000/api/wifi/status
```

---

## wifi-watchdog.service

Polls connectivity and falls back to the `bumblebee-hotspot` profile if no gateway is reachable for ~60 s. Runs as root because `nmcli connection up` needs network-config rights.

```ini
[Unit]
Description=Bumblebee WiFi Watchdog (hotspot fallback)
After=NetworkManager.service
Wants=NetworkManager.service

[Service]
User=root
ExecStart=/bin/bash /home/lb/ros2_ws/src/bumblebee/scripts/wifi_watchdog.sh
Restart=always
RestartSec=5
```

| Field | Value |
|---|---|
| Description | WiFi Watchdog |
| Type | `simple` |
| User | `root` |
| ExecStart | `/bin/bash .../scripts/wifi_watchdog.sh` |
| Restart | `always`, 5 s |

```bash
systemctl status wifi-watchdog
journalctl -u wifi-watchdog -n 100 --no-pager
```

See the AP fallback flow in [Wi-Fi-Connection](Wi-Fi-Connection.md#ap-fallback-bumblebee-hotspot).

---

## sys_metrics.service

Lightweight HTTP server on `0.0.0.0:8888` returning a JSON dict with CPU, RAM, disk, temperature, and uptime. Used by the web UI status bar and by external probes.

```ini
[Unit]
Description=Bumblebee System Metrics HTTP Server
After=network.target

[Service]
Type=simple
User=lb
ExecStart=/usr/bin/python3 /home/lb/ros2_ws/src/bumblebee/scripts/sys_metrics.py
Restart=always
RestartSec=5
```

| Field | Value |
|---|---|
| Description | System Metrics HTTP Server |
| Type | `simple` |
| User | `lb` |
| ExecStart | `python3 .../scripts/sys_metrics.py` |
| Restart | `always`, 5 s |

```bash
systemctl status sys_metrics
curl -s http://<drone-ip>:8888/ | jq .
journalctl -u sys_metrics -n 50 --no-pager
```

> **Note**: a duplicate copy of `sys_metrics.py` is also defined inside `bumblebee.launch.py`. It cannot bind `:8888` (this systemd unit owns it), so the launch copy crash-loops harmlessly. If you see `OSError: [Errno 98] Address already in use` in `/tmp/bumblebee.log`, that is why — the systemd unit is the canonical one.

---

## Editing and Reloading Units

After editing any unit file:

```bash
sudo systemctl daemon-reload
sudo systemctl restart <unit>
systemctl status <unit>
```

`daemon-reload` rereads `/etc/systemd/system/`. Skipping it means systemd keeps using the old definition until next boot.

## See Also

- [System-Self-Check](System-Self-Check.md) — pre-flight checklist that uses each of these units
- [SSH-Access](SSH-Access.md) — how to reach the drone in the first place
- [Raspberry-Pi-Overview](Raspberry-Pi-Overview.md) — host platform context

**Related**: [Launch Pipeline](Launch-Pipeline.md) · [Logs](Logs.md) · [SSH Access](SSH-Access.md) · [Troubleshooting](Troubleshooting.md)

---

◀ **Previous**: [Video Stream](Video-Stream.md) · **Up**: [Home](Home.md) · **Next**: [Programming Introduction](Programming-Introduction.md) ▶

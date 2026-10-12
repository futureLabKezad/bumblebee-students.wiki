# System Services

Every Bumblebee process that runs on boot is a systemd unit in `/etc/systemd/system/`. This page documents each one — its unit file, what it does, how to check it, and where its logs go. The repo copies of all units live in `drone/system/systemd/` (the list of what gets installed where is `drone/tools/MANIFEST`); this page describes SD image **1.0.1**.

## Boot Order at a Glance

```text
local-fs.target
  └── i2c-recover.service              (oneshot, before bumblebee)
        ├── notify-manager.service     (LED + buzzer state machine, also after bumblebee)
        └── led-default.service        (older LED pattern, replaced by notify-manager, disabled)
wlan0 appears
  └── bumblebee-identity.service       (oneshot: name from the MAC, ROS domain, Bonjour record)
        └── avahi-daemon.service       (announces bumblebee-xxxx.local + _bumblebee._tcp)
network.target
  ├── NetworkManager.service
  │     ├── wifi-watchdog.service
  │     └── wifi-manager.service
  ├── sys_metrics.service
  └── bumblebee.service                (15-s sleep, ≤20-s NTP wait, FCU baud detection, then ros2 launch)
        └── bumblebee-ros-watchdog.service
timers.target
  ├── bumblebee-identity-recheck.timer (90 s after boot, then every 60 s)
  └── bumblebee-clock-jump.timer       (fires when the system clock jumps)
```

`bumblebee-identity` is ordered before `avahi-daemon`, `bumblebee`, `wifi-manager` and `sys_metrics`, so every service already sees the drone's name and ROS domain when it starts.

## Quick Status Check

```bash
systemctl is-active bumblebee notify-manager wifi-manager wifi-watchdog sys_metrics \
    avahi-daemon bumblebee-identity bumblebee-ros-watchdog
systemctl list-timers 'bumblebee-*'
systemctl status bumblebee --no-pager -l
```

For a full read-only health report copy `drone/tools/check_drone.sh` from the repo to the drone and run `bash check_drone.sh` as `lb` (it changes nothing). For drilling into a single unit see the per-unit sections below or [System-Self-Check](System‐Self‐Check).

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

`/home/lb/start_bumblebee.sh` (repo: `drone/system/start_bumblebee.sh`; abridged):

```bash
#!/bin/bash
source /opt/ros/jazzy/setup.bash
source /home/lb/ros2_ws/install/setup.bash
# 1. wait up to 20 s for the first NTP sync (the Pi has no RTC; on a hotspot
#    or without internet nothing syncs, so it goes ahead after 20 s)
for _ in $(seq 1 20); do
    [ -e /run/systemd/timesync/synchronized ] && break
    sleep 1
done
# 2. find the flight controller's MAVLink baud (read-only probe)
BB_FCU_URL=$(python3 /home/lb/ros2_ws/src/bumblebee/scripts/fcu_detect.py) || true
export BB_FCU_URL
# 3. this drone's ROS 2 domain + Fast DDS transport, read at the last moment
#    (under set_identity.sh's lock; the domain is recorded in /run/bumblebee-stack/domain)
if [ -r /etc/bumblebee/ros.env ]; then
    set -a; . /etc/bumblebee/ros.env; set +a
fi
exec ros2 launch bumblebee bumblebee.launch.py
```

The `exec` matters — it lets systemd track the `ros2 launch` PID directly with no intermediate shell. Before 1.0.1 the script was only the two `source` lines and the `exec`.

- **Baud detection** — `fcu_detect.py` listens on `/dev/ttyAMA0` (never writes to it) for CRC-valid MAVLink frames at a few rates and exports the working URL as `BB_FCU_URL`; the launch file passes it to MAVROS as `fcu_url`. The last rate that worked is remembered in `/home/lb/.bumblebee/fcu_url` and tried first; if the flight controller is silent, that remembered rate (or the `fcu_url` in `mavros_params.yaml`) is used. See [MAVROS-Integration § fcu_url](MAVROS‐Integration#configuration).
- **ROS domain** — see [bumblebee-identity.service](#bumblebee-identityservice) below.

| Field | Value |
|---|---|
| Description | Bumblebee ROS2 Launch |
| Type | `simple` |
| User | `lb` |
| ExecStart | `/home/lb/start_bumblebee.sh` |
| Restart | `on-failure`, 10 s delay |
| Drop-ins | `delay.conf`, `ros-env.conf`, `stack-domain.conf` (below) |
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

Adds a 15-second pause before the launch. The delay gives MAVROS, NetworkManager, and udev time to settle — in particular, the camera `/dev/main_camera` and `/dev/second_camera` symlinks (see [Raspberry-Pi-Overview](Raspberry‐Pi‐Overview#video-devices)) sometimes appear a few seconds after `multi-user.target`. Together with the NTP wait in `start_bumblebee.sh`, `ros2 launch` starts 15–35 s after the unit, plus a few seconds for the baud probe.

## bumblebee.service drop-ins: ros-env.conf and stack-domain.conf (since 1.0.1)

`/etc/systemd/system/bumblebee.service.d/ros-env.conf` (repo: `drone/system/systemd/ros-env.conf`). The same file is installed as a drop-in for `wifi-manager`, `notify-manager` and `led-default` — every Bumblebee service that runs ROS nodes:

```ini
[Service]
Environment=FASTDDS_BUILTIN_TRANSPORTS=UDPv4
EnvironmentFile=-/etc/bumblebee/ros.env
```

- `FASTDDS_BUILTIN_TRANSPORTS=UDPv4` makes Fast DDS use UDP only. With the default shared-memory transport the drone's nodes stopped exchanging data 1–2 minutes after start (Fast-DDS issue #6569). Before 1.0.1 this variable was only in `/etc/environment`, which services do not read.
- `/etc/bumblebee/ros.env` is written per drone by `set_identity.sh` and holds `ROS_DOMAIN_ID=<n>` plus the same transport line. Login shells read it too (`/etc/profile.d/bumblebee-ros.sh`), and the domain is also written to `/etc/environment` for non-login sessions such as `ssh drone 'cmd'`.
- `/etc/sysctl.d/60-bumblebee-dds.conf` raises the socket buffers Fast DDS uses (4 MB default / 8 MB max receive): with the 208 KB default, DDS ports dropped packets.

`/etc/systemd/system/bumblebee.service.d/stack-domain.conf`:

```ini
[Service]
RuntimeDirectory=bumblebee-stack
```

`start_bumblebee.sh` writes the domain it launched the flight stack with to `/run/bumblebee-stack/domain`; `set_identity.sh` reads it to know which domain the running stack is really on. Being a runtime directory, the record disappears whenever the stack stops.

To inspect the merged unit (base + drop-ins):

```bash
systemctl cat bumblebee
```

---

## i2c-recover.service

Releases the ATtiny I2C state machine after a reboot. The ATtiny at `0x30` (RGB LED + servo + wheel controller) can wedge its slave logic if power-cycled mid-transaction; this oneshot toggles SCL/SDA over GPIO to force a STOP condition so subsequent users (`notify-manager`, `simple_offboard`) find a clean bus.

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
| Type | `oneshot` with `RemainAfterExit=yes` (runs once, then `active (exited)`) |
| User | root (default) |
| ExecStart | `/usr/local/sbin/i2c_recover.sh` |
| Restart | — (oneshot) |

```bash
systemctl status i2c-recover    # expect: status=0/SUCCESS
journalctl -u i2c-recover --no-pager
```

After boot, `i2c-recover` reads `active (exited)` — that is correct: the script has finished, and `RemainAfterExit=yes` keeps the unit marked as done.

---

## notify-manager.service

The single owner of the LED strips and the buzzer: a priority state machine (error, low battery, ArUco lock/search, hotspot, connecting, idle) picks an LED animation and, on entering a state, plays a tune through PX4 (`/mavros/play_tune`). Like the older `led-default`, it pauses while `/tmp/led_busy` exists. Details: [LED Strip](LED‐Strip), [Sound and Notifications](Sound‐and‐Notifications).

```ini
[Unit]
Description=Bumblebee state-driven LED + buzzer notifications
After=i2c-recover.service bumblebee.service NetworkManager.service
Wants=i2c-recover.service

[Service]
User=lb
ExecStart=/bin/bash -lc 'source /opt/ros/jazzy/setup.bash && source /home/lb/ros2_ws/install/setup.bash && exec /usr/bin/python3 -u /home/lb/ros2_ws/src/bumblebee/scripts/notify_manager.py'
Restart=always
RestartSec=2
```

| Field | Value |
|---|---|
| Type | `simple` |
| User | `lb` |
| Drop-in | `ros-env.conf` (this drone's ROS domain, Fast DDS over UDP) |
| Restart | `always`, 2 s |

```bash
systemctl status notify-manager
journalctl -u notify-manager -n 50 --no-pager
```

---

## led-default.service

> **Old.** Replaced by `notify-manager.service` and disabled on current images; the unit file is still shipped.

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

If the LEDs go dark mid-flight, the script noticed a flight node grabbed the bus — that's normal. A persistent dark state with the service in `failed` usually means the I2C bus is wedged; restart `i2c-recover` followed by the LED service (`notify-manager` on current images).

---

## wifi-manager.service

Tornado REST API on TCP `8765` (all interfaces), run as user `lb`. The Bumblebee GCS app talks to it directly (its "Add drone" button sends the home Wi-Fi to the drone over the hotspot through this API, and the drone reports back why a join failed); the web UI (`wifi.html`) would reach it through nginx on port 80 (`/api/` is proxied to `127.0.0.1:8765`), but nginx is installed and not enabled on the image, so port 80 is closed by default. Backs the `/api/wifi/*`, `/api/led/*`, `/api/sounds/*` and `/api/fcu/status` endpoints; the Wi-Fi ones are described in [Wi-Fi-Connection](Wi‐Fi‐Connection#wifi_managerpy-rest-api). It also plays the melodies of the LED/sound shows (silent while armed). `lb` may run `nmcli` through sudo (`/etc/sudoers.d/wifi-manager`).

```ini
[Unit]
Description=Bumblebee WiFi Manager API
After=network.target NetworkManager.service

[Service]
# Run as root so we can prepare the log file regardless of prior ownership.
ExecStartPre=+/bin/bash -c "install -m 0644 -o lb -g lb /dev/null /var/log/wifi-manager-api.log"
User=lb
ExecStart=/bin/bash -c "source /opt/ros/jazzy/setup.bash && source /home/lb/ros2_ws/install/setup.bash && exec /usr/bin/python3 /home/lb/ros2_ws/src/bumblebee/scripts/wifi_manager.py"
Restart=always
RestartSec=3
```

| Field | Value |
|---|---|
| Description | WiFi Manager API |
| Type | `simple` |
| User | `lb` |
| ExecStart | `python3 .../scripts/wifi_manager.py` (with ROS sourced) |
| Drop-in | `ros-env.conf` (this drone's ROS domain, Fast DDS over UDP) |
| Restart | `always`, 3 s |
| Log file | `/var/log/wifi-manager-api.log` (recreated empty at every start) |

```bash
systemctl status wifi-manager
tail -f /var/log/wifi-manager-api.log
curl http://<drone-ip>:8765/api/wifi/status
```

---

## wifi-watchdog.service

Keeps the drone reachable. When `wlan0` is not connected it tries the saved networks that are in range (two scans); if none is in range or none joins, it raises the `bumblebee-hotspot` profile right away — SSID `Bumblebee-XXXX` (last 4 hex digits of the wlan0 MAC, the same id as the drone's name), password `12345678`, drone at `10.42.0.1`. While on the hotspot it looks for a known network every 60 s and switches back, except while the GCS (or SSH) is using the hotspot or after "hotspot mode" was chosen in the GCS. A network whose join failed (e.g. wrong password) is not retried for 10 minutes. Runs as root because `nmcli connection up` needs network-config rights. Before 1.0.1 the hotspot came up only after ~60 s without a gateway and had a random SSID.

The NetworkManager hooks `/etc/NetworkManager/dispatcher.d/99-hotspot-fallback` (raises the hotspot when wlan0 goes down, unless a deliberate switch is in progress) and `90-bumblebee-identity` (re-runs `bumblebee-identity` when wlan0 joins a client network) work alongside it. Wi-Fi power saving is off (`/etc/NetworkManager/conf.d/zz-bumblebee-wifi-powersave.conf`, takes effect after a reboot): it dropped mDNS multicast and made video and telemetry stutter.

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
| Log file | `/tmp/wifi-manager.log` (shared with the `99-hotspot-fallback` hook) |

```bash
systemctl status wifi-watchdog
tail -f /tmp/wifi-manager.log
journalctl -u wifi-watchdog -n 100 --no-pager
```

See the AP fallback flow in [Wi-Fi-Connection](Wi‐Fi‐Connection#ap-fallback-bumblebee-hotspot).

---

## sys_metrics.service

Lightweight HTTP server on `0.0.0.0:8888` returning a JSON dict with CPU temperature, CPU load and usage, RAM, uptime, and the drone's hostname and display name (`name`, e.g. `Bumblebee-20EC`, so the GCS can label drones it found by subnet scan rather than Bonjour). Used by the web UI status bar, the GCS app and external probes.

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

> **Note (old images)**: earlier development images also started a copy of `sys_metrics.py` from `bumblebee.launch.py`; it could not bind `:8888` and crash-looped with `OSError: [Errno 98] Address already in use` in `/tmp/bumblebee.log`. The current launch file no longer starts it — this systemd unit is the only copy.

---

## bumblebee-identity.service

Gives every drone flashed from the same image its own identity (script: `scripts/set_identity.sh`; re-run every minute by `bumblebee-identity-recheck.timer`). It runs as soon as `wlan0` exists — no network needed — and before `avahi-daemon`, `bumblebee`, `wifi-manager` and `sys_metrics`.

```ini
[Unit]
Description=Bumblebee drone identity (hostname + Bonjour service record)
Documentation=file:/home/lb/ros2_ws/src/bumblebee/scripts/set_identity.sh
Wants=sys-subsystem-net-devices-wlan0.device
After=sys-subsystem-net-devices-wlan0.device
Before=avahi-daemon.service bumblebee.service wifi-manager.service sys_metrics.service

[Service]
Type=oneshot
RemainAfterExit=yes
ExecStart=/home/lb/ros2_ws/src/bumblebee/scripts/set_identity.sh

[Install]
WantedBy=multi-user.target
```

What `set_identity.sh` does:

1. **Name** from the wlan0 MAC: hostname `bumblebee-xxxx` (last 4 hex digits, lowercase), shown as `Bumblebee-XXXX`, reachable as `bumblebee-xxxx.local`. A custom name in `/home/lb/drone_name` wins; it is bound to that drone's MAC in `/home/lb/drone_name.mac`, so a card cloned from another drone ignores it. The old IP-derived names (`bumblebee-4` …) and the hostname `lb` are retired.
2. **ROS 2 domain** (`scripts/ros_domain.py`): each drone gets its own `ROS_DOMAIN_ID` in `1..101`, derived from the MAC and remembered in `/etc/bumblebee/ros_domain`. On a client Wi-Fi it checks the Bonjour records of the other drones; if one already advertises the same domain, the drone that notices moves to a free one. A running flight stack is restarted onto a new domain only when PX4's own heartbeat says **disarmed** — otherwise the move waits for the next pass. The result goes to `/etc/bumblebee/ros.env` and `/etc/environment`.
3. **Bonjour record** `/etc/avahi/services/bumblebee.service`: type `_bumblebee._tcp`, port 9090, TXT `name`, `id`, `ros_domain`, `rosbridge=9090`, `mjpeg=8080`, `metrics=8888`, `api=8765`. The GCS app lists drones by this record.

It runs again from the NetworkManager hook when wlan0 joins a client network, and every minute from `bumblebee-identity-recheck.timer` (first run 90 s after boot), so a domain clash missed once is found on the next pass.

```bash
systemctl status bumblebee-identity
journalctl -u bumblebee-identity -u bumblebee-identity-recheck -n 50 --no-pager
cat /etc/bumblebee/ros.env              # this drone's ROS_DOMAIN_ID
```

---

## bumblebee-ros-watchdog.service

Restarts the ROS services if the graph stops delivering data (script: `scripts/ros_watchdog.py`, runs as root). Every 10 s it subscribes to `/mavros/state` through the local rosbridge — the same path the GCS app uses. If nothing arrives for 30 s while PX4's own heartbeat is present on MAVROS's GCS port (`tcp 5760`), it restarts `bumblebee`, `notify-manager` and `wifi-manager` — **only when that heartbeat says disarmed**, never when armed or unknown; 60 s grace after every (re)start of the stack, at most once per 10 min, at most 3 restarts per boot.

```ini
[Unit]
Description=Bumblebee: restart the ROS stack if it stops delivering data (only when disarmed)
Documentation=file:/home/lb/ros2_ws/src/bumblebee/scripts/ros_watchdog.py
After=bumblebee.service

[Service]
ExecStart=/usr/bin/python3 -u /home/lb/ros2_ws/src/bumblebee/scripts/ros_watchdog.py
Restart=always
RestartSec=10

[Install]
WantedBy=multi-user.target
```

```bash
journalctl -u bumblebee-ros-watchdog -n 50 --no-pager   # lines start with "ros_watchdog:"
```

---

## bumblebee-clock-jump.timer

The Raspberry Pi has no RTC: it boots with the time it was switched off and steps to the real time at the first NTP sync. ROS 2 nodes running across such a jump stop delivering data to each other. `start_bumblebee.sh` therefore waits up to 20 s for the first sync; if the clock jumps later anyway (e.g. a drone set up over its hotspot later joins a Wi-Fi with internet), this timer (`OnClockChange=yes`) runs `bumblebee-clock-jump.service` → `scripts/clock_jump.sh`, which restarts `notify-manager` and `wifi-manager`, and the flight stack only if PX4's heartbeat says disarmed.

```bash
systemctl list-timers bumblebee-clock-jump.timer
journalctl -u bumblebee-clock-jump -n 20 --no-pager      # lines start with "clock_jump:"
```

---

## avahi-daemon.service

The standard mDNS daemon. It announces `bumblebee-xxxx.local` and the `_bumblebee._tcp` record written by `bumblebee-identity`; it is restarted or reloaded by `set_identity.sh` when the name or record changes.

---

## Other first-boot pieces

- `/etc/systemd/system/ssh.service.d/10-bumblebee-hostkeys.conf` — release images ship without SSH host keys; `ssh-keygen -A` creates this drone's own keys before `sshd` starts.
- `/etc/machine-id` is empty in the image and generated on first boot; the root partition grows to the card size on first boot.

---

## Editing and Reloading Units

After editing any unit file:

```bash
sudo systemctl daemon-reload
sudo systemctl restart <unit>
systemctl status <unit>
```

`daemon-reload` rereads `/etc/systemd/system/`. Skipping it means systemd keeps using the old definition until next boot.

To bring the units and scripts of a running drone up to the repo version without reflashing, build an update bundle on your computer with `drone/tools/make_bundle.sh` (→ `bumblebee-update.tgz`), copy it to the drone and run, as `lb`:

```bash
tar -xzf bumblebee-update.tgz && bash bb-update/install_on_drone.sh
```

It refuses while PX4 reports armed or its state is unknown (`--force` only on the ground), backs up every file it replaces, writes `~/.bumblebee-update/<timestamp>/rollback.sh`, and does not restart `bumblebee.service` itself. On a drone coming from V1.0.0-beta, the `bumblebee-identity` run it triggers may restart the flight stack once to move it onto the drone's own ROS domain — only while PX4 reports disarmed. Reboot afterwards — also after a rollback.

## See Also

- [System-Self-Check](System‐Self‐Check) — pre-flight checklist that uses each of these units
- [SSH-Access](SSH‐Access) — how to reach the drone in the first place
- [Raspberry-Pi-Overview](Raspberry‐Pi‐Overview) — host platform context

**Related**: [Launch Pipeline](Launch‐Pipeline) · [Logs](Logs) · [SSH Access](SSH‐Access) · [Troubleshooting](Troubleshooting)

---

◀ **Previous**: [Video Stream](Video‐Stream) · **Up**: [Home](Home) · **Next**: [Programming Introduction](Programming‐Introduction) ▶

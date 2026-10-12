# Logs

Every log surface on the Bumblebee drone and how to read it. The drone runs **ROS 2 Jazzy on a Raspberry Pi 5** at `<drone-ip>` (or `bumblebee-xxxx.local`). This page describes SD image 1.0.1; `cat /etc/bumblebee_version` on the drone shows which release image it runs.

This page is the first stop when something doesn't work. Pair it with [Troubleshooting](Troubleshooting) for actionable flows and [Known Issues](Known‐Issues) for things that look broken but are not.

---

## Quick reference

| Surface | Command (on drone) | What it covers |
|---|---|---|
| ROS 2 launch log | `tail -f /tmp/bumblebee.log` | stdout+stderr of every node started by `bumblebee.launch.py` |
| systemd journal | `journalctl -u bumblebee -n 200 --no-pager` | service supervisor events, restart reasons |
| ROS rosout topic | `ros2 topic echo /rosout` | `get_logger()` output, structured by node |
| PX4 flight log | QGroundControl → Log Download (over `tcp://<drone-ip>:5760`) | autopilot internals, EKF2, arming checks |
| Kernel log | `dmesg \| tail -100` | USB / camera / I2C driver issues |
| sys_metrics | `curl http://<drone-ip>:8888/` | CPU, temperature, load, RAM, uptime, name |
| Wi-Fi API | `tail -f /var/log/wifi-manager-api.log` | `wifi_manager.py` requests (GCS "Add drone", joins, LED/sound shows) |
| Wi-Fi watchdog / hotspot | `tail -f /tmp/wifi-manager.log` | joins, hotspot `Bumblebee-XXXX` up/down, failed networks |
| Drone identity, ROS domain | `journalctl -u bumblebee-identity -u bumblebee-identity-recheck` | name, domain picks and moves (`set_identity:` / `ros_domain:` lines) |
| ROS watchdog, clock jumps | `journalctl -u bumblebee-ros-watchdog -u bumblebee-clock-jump` | automatic stack restarts (only when disarmed) and why |
| Health report | `bash check_drone.sh` (copy `drone/tools/check_drone.sh` from the repo) | read-only summary of all of the above |

---

## /tmp/bumblebee.log — the main log

`bumblebee.service` redirects `StandardOutput` and `StandardError` to `/tmp/bumblebee.log` in **append-mode**. It contains stdout+stderr of every node launched by `ros2 launch bumblebee bumblebee.launch.py`.

```bash
ssh lb@<drone-ip>
tail -f /tmp/bumblebee.log          # follow
tail -n 200 /tmp/bumblebee.log      # last 200 lines
grep ERROR /tmp/bumblebee.log       # only errors
```

### Line format

Each line is prefixed with the launch process ID:

```
[mavros_node-1] [INFO] [...]: HEARTBEAT from APM (sysid 1, compid 1)
[simple_offboard-2] [INFO] [...]: simple_offboard ready
[python3-15] [INFO] [vpe_fix]: gate OPEN (OFFBOARD)
```

`start_bumblebee.sh` sets `RCUTILS_CONSOLE_OUTPUT_FORMAT='[{severity} {time}] [{name}]: {message}'` and `RCUTILS_LOGGING_BUFFERED_STREAM=0`, so after the process prefix each line carries the severity and a Unix timestamp, and lines are flushed immediately (the last lines before a freeze reach the file). Lines from the start script itself (e.g. `fcu_detect: …`) have no process prefix.

Filter by node:

```bash
grep "\[mavros_node-1\]" /tmp/bumblebee.log
grep "\[simple_offboard-2\]" /tmp/bumblebee.log
```

### Key startup markers to grep for

A healthy boot produces all of these within ~30 seconds of `systemctl restart bumblebee`:

| Marker | Meaning |
|---|---|
| `fcu_detect: flight controller found at /dev/ttyAMA0:<baud>` or `… talks at <baud> baud, not the configured 115200` | Baud detected before MAVROS starts (since 1.0.1); `no MAVLink … (flight controller off?)` means PX4 was silent and the remembered/configured rate is used |
| `simple_offboard ready` | C++ flight node up, services registered |
| `mavros.*HEARTBEAT` | PX4 talking over UART |
| `aruco_detect ready (dict=1, length=…)` | ArUco detector started, dictionary loaded |
| `aruco_detect: Loaded map` | Map file parsed, marker poses known |
| `vpe_fix ready: gate=DISARMED\|OFFBOARD, timeout=0.5s` | Vision-pose gate process up |
| `vpe_fix: published N \| z=… \| markers=[…]` | Vision pose flowing to PX4 EKF2 |
| `set_params: OK MPC_XY_P = 0.95` | PX4 params written successfully |

### Errors that matter

| Error | Likely cause |
|---|---|
| `Failed to load map file` | Wrong path to `map.txt` in `aruco.launch.py` |
| `Connection refused` | A node started before its dependency (rare with `TimerAction` delays) |
| `Service ... not available` | `simple_offboard` saw MAVROS service before MAVROS registered it; auto-retried |
| `OSError: [Errno 98] Address already in use` | On older images: `sys_metrics` crash loop (the launch file no longer starts a copy) — see [Known Issues #4](Known‐Issues) |
| `VER: autopilot version service timeout` | Harmless on a drone whose PX4 link runs at 115200 — see [Known Issues #8](Known‐Issues) and [MAVROS Integration](MAVROS‐Integration#fcu_url-devttyama0115200) |
| `camera_fix: No frames received, recreating subscription...` | `v4l2_camera` died and the watchdog is recovering |

### Rotation

There is **no log rotation**. The file grows forever. Truncate manually before a long debug session:

```bash
ssh lb@<drone-ip> "echo lb | sudo -S truncate -s 0 /tmp/bumblebee.log"
```

---

## systemd journal

Use the journal when the service **won't stay up** (so `/tmp/bumblebee.log` is empty or stale). The journal records the supervisor's view: start, exit code, restart attempts.

```bash
# main service
journalctl -u bumblebee -n 200 --no-pager
journalctl -u bumblebee -f                # follow

# helpers
journalctl -u notify-manager -n 50
journalctl -u wifi-manager -n 50
journalctl -u sys_metrics -n 50
journalctl -u i2c-recover -n 50

# since 1.0.1
journalctl -u bumblebee-identity -u bumblebee-identity-recheck -n 50   # name, ROS domain
journalctl -u bumblebee-ros-watchdog -n 50                             # "ros_watchdog: ..." restarts
journalctl -u bumblebee-clock-jump -n 20                               # "clock_jump: ..." after NTP steps the clock
```

`bumblebee-ros-watchdog` restarts `bumblebee`, `notify-manager` and `wifi-manager` when `/mavros/state` stops arriving through rosbridge — only when PX4 says disarmed, at most 3 times per boot. A line like `ROS graph stopped delivering data while ARMED: not restarting; land first` means it saw the fault but left the flight stack alone. A restart of `bumblebee.service` that you did not ask for usually has its reason in one of these three journals.

If you see `Active: activating (auto-restart)` in `systemctl status bumblebee`, the journal will show the traceback from the Python node that aborted before `ros2 launch` got to print anything to the log file.

Cross-references for service files: [System-Services.md](System‐Services).

---

## ROS 2 rosout topic

Every `get_logger().info(...)` from every running node ends up on `/rosout`. Useful when `/tmp/bumblebee.log` is mixed and you want output from one node only. Run it in an SSH shell on the drone (it already has the drone's `ROS_DOMAIN_ID`); from a laptop, `export ROS_DOMAIN_ID=<n>` first — see [Visualization-rviz-rqt](Visualization‐rviz‐rqt).

```bash
source /opt/ros/jazzy/setup.bash
ros2 topic echo /rosout                  # all nodes
ros2 topic echo /rosout --once           # one message
```

To filter to a node, pipe through `grep`:

```bash
ros2 topic echo /rosout | grep -A 1 "vpe_fix"
```

You can also use the standard ROS tools to introspect node state without touching the log:

```bash
ros2 node list
ros2 node info /simple_offboard
ros2 topic hz /main_camera/image_raw
ros2 service list | grep mavros
```

---

## PX4 log

The flight controller has its own SD card (or onboard flash) where it writes `.ulg` log files for every armed flight. These contain everything PX4 sees: IMU, EKF2 state, setpoints, sensor fusion residuals, battery — the stuff you need to debug a crash.

### Live view

PX4 streams MAVLink over the UART to MAVROS, which republishes it on `tcp://<drone-ip>:5760`. Connect QGroundControl to that TCP socket and you get the live console, parameter editor, and log downloader.

### Download a flight log

1. Open QGroundControl.
2. **Application Settings → Comm Links → Add** → TCP → `<drone-ip>:5760`.
3. Connect.
4. **Analyze Tools → Log Download** → refresh list, select log, download.
5. Open the `.ulg` in [PlotJuggler](https://plotjuggler.io/) or upload to [Flight Review](https://review.px4.io/).

If QGC can't connect, MAVROS itself probably isn't talking to PX4 — see Troubleshooting → MAVROS HEARTBEAT timeout.

---

## dmesg — kernel-level issues

When a peripheral disappears or never appears, the kernel log is where the driver complains.

```bash
ssh lb@<drone-ip>
dmesg | tail -100
dmesg | grep -i ov5647        # camera sensor
dmesg | grep -i i2c           # I2C bus
dmesg | grep -i usb           # USB / serial-to-USB
dmesg | grep -iE "error|fail|warn" | tail -30
```

Typical findings:

| dmesg line | Means |
|---|---|
| `ov5647: failed to start sensor` | Camera ribbon loose or sensor power issue |
| `i2c-bcm2835 i2c@.. : i2c transfer timed out` | I2C bus locked (run `i2c-recover.service`) |
| `usb 1-1: device descriptor read/64, error -71` | USB hub power, unrelated to MAVLink |
| `Under-voltage detected!` | Battery low or power supply marginal |

---

## camera_fix watchdog

`camera_fix.py` watches the rate of incoming frames from `v4l2_camera`. If it sees no frames for ~3 seconds it logs:

```
camera_fix: No frames received, recreating subscription...
```

and re-subscribes. This usually means `v4l2_camera` itself died (it auto-respawns via `respawn=True, respawn_delay=3.0` in the launch file). Once or twice during startup is normal; a steady stream of these messages means the camera ribbon or `libcamerify` shim is broken — check `dmesg`.

See [Camera](Camera) for the full pipeline.

---

## sys_metrics — system snapshot via HTTP

```bash
curl -s http://<drone-ip>:8888/ | jq
```

Returns JSON (values are an example):

```json
{
  "cpu_temp": 51.3,
  "cpu_pct": 28.5,
  "load1": 0.42,
  "load5": 0.50,
  "load15": 0.47,
  "cpu_count": 4,
  "mem_total": 8063,
  "mem_used": 1650,
  "mem_pct": 20.5,
  "uptime_s": 19427,
  "ts": 1760265600.0,
  "hostname": "bumblebee-20ec",
  "name": "Bumblebee-20EC"
}
```

| Field | Useful when |
|---|---|
| `cpu_temp` | °C. Anything above 80 °C means thermal throttle is imminent |
| `mem_used`, `mem_pct` | MB / % in use. Little memory left means swap thrashing is possible |
| `cpu_pct` | Pegged near 100 % during ArUco frames = `aruco_detect` is the hot path |
| `hostname`, `name` | Which drone answered (`bumblebee-xxxx` / `Bumblebee-XXXX`) |

Throttling is not in the JSON — check it on the drone with `vcgencmd get_throttled` (non-zero = the SoC has thermal/voltage throttled).

Note (older images): the same script was also started from the launch file, and that copy crashed. The current launch file no longer starts it. See [Known Issues #4](Known‐Issues).

---

## Capturing a full bug report

Tar everything that matters and pull it to your workstation:

```bash
ssh lb@<drone-ip> 'tar czf /tmp/diag.tgz \
    /tmp/bumblebee.log \
    $(journalctl -u bumblebee -n 500 > /tmp/jbb.txt && echo /tmp/jbb.txt) \
    ~/.ros/log/latest_log \
    /etc/bumblebee_version /tmp/wifi-manager.log /var/log/wifi-manager-api.log'

sshpass -p lb scp lb@<drone-ip>:/tmp/diag.tgz .
```

Contents:
- `/tmp/bumblebee.log` — the runtime log
- `/tmp/jbb.txt` — last 500 lines of the systemd journal
- `~/.ros/log/latest_log` — symlink to ROS 2's own per-launch log directory (rclcpp DDS diagnostics, rosout backup)
- `/etc/bumblebee_version` — which release image the drone runs
- `/tmp/wifi-manager.log`, `/var/log/wifi-manager-api.log` — Wi-Fi watchdog and Wi-Fi API logs

Attach `diag.tgz` to the bug report along with what you were doing when the issue appeared.

---

## Cheat sheet

```bash
# follow the main log
ssh lb@<drone-ip> 'tail -f /tmp/bumblebee.log'

# follow the supervisor
ssh lb@<drone-ip> 'journalctl -u bumblebee -f'

# is everything running?
ssh lb@<drone-ip> 'systemctl status bumblebee --no-pager -l'

# any errors recently?
ssh lb@<drone-ip> 'grep -iE "error|fail|traceback" /tmp/bumblebee.log | tail -50'

# clean log before a debug session
ssh lb@<drone-ip> 'echo lb | sudo -S truncate -s 0 /tmp/bumblebee.log'

# restart the whole stack
ssh lb@<drone-ip> 'echo lb | sudo -S systemctl restart bumblebee'

# automatic restarts / ROS domain changes (since 1.0.1)
ssh lb@<drone-ip> 'journalctl -u bumblebee-ros-watchdog -u bumblebee-clock-jump -u bumblebee-identity-recheck -n 50 --no-pager'
```

---

See also: [System-Services.md](System‐Services) · [Troubleshooting.md](Troubleshooting) · [Known-Issues.md](Known‐Issues)

**Related**: [System Services](System‐Services) · [Troubleshooting](Troubleshooting) · [Known Issues](Known‐Issues) · [Launch Pipeline](Launch‐Pipeline)

---

◀ **Previous**: [Vision Pose Pipeline](Vision‐Pose‐Pipeline) · **Up**: [Home](Home) · **Next**: [Known Issues](Known‐Issues) ▶

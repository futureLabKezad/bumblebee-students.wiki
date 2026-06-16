# Logs

Every log surface on the Bumblebee drone and how to read it. The drone runs **ROS 2 Jazzy on a Raspberry Pi 5** at `<drone-ip>`.

This page is the first stop when something doesn't work. Pair it with [Troubleshooting](Troubleshooting.md) for actionable flows and [Known Issues](Known-Issues.md) for things that look broken but are not.

---

## Quick reference

| Surface | Command (on drone) | What it covers |
|---|---|---|
| ROS 2 launch log | `tail -f /tmp/bumblebee.log` | stdout+stderr of every node started by `bumblebee.launch.py` |
| systemd journal | `journalctl -u bumblebee -n 200 --no-pager` | service supervisor events, restart reasons |
| ROS rosout topic | `ros2 topic echo /rosout` | `get_logger()` output, structured by node |
| PX4 flight log | QGroundControl → Log Download (over `tcp://<drone-ip>:5760`) | autopilot internals, EKF2, arming checks |
| Kernel log | `dmesg \| tail -100` | USB / camera / I2C driver issues |
| sys_metrics | `curl http://<drone-ip>:8888/` | CPU, temperature, throttle status, RAM |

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

Filter by node:

```bash
grep "\[mavros_node-1\]" /tmp/bumblebee.log
grep "\[simple_offboard-2\]" /tmp/bumblebee.log
```

### Key startup markers to grep for

A healthy boot produces all of these within ~30 seconds of `systemctl restart bumblebee`:

| Marker | Meaning |
|---|---|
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
| `OSError: [Errno 98] Address already in use` | `sys_metrics` crash loop — see [Known Issues #4](Known-Issues.md) |
| `VER: autopilot version service timeout` | Harmless, baud-115200 quirk — see [Known Issues #8](Known-Issues.md) |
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
journalctl -u led-default -n 50
journalctl -u wifi-manager -n 50
journalctl -u sys_metrics -n 50
journalctl -u i2c-recover -n 50
```

If you see `Active: activating (auto-restart)` in `systemctl status bumblebee`, the journal will show the traceback from the Python node that aborted before `ros2 launch` got to print anything to the log file.

Cross-references for service files: [System-Services.md](System-Services.md).

---

## ROS 2 rosout topic

Every `get_logger().info(...)` from every running node ends up on `/rosout`. Useful when `/tmp/bumblebee.log` is mixed and you want output from one node only.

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

See [Camera](Camera.md) for the full pipeline.

---

## sys_metrics — system snapshot via HTTP

```bash
curl -s http://<drone-ip>:8888/ | jq
```

Returns JSON:

```json
{
  "cpu_temp_c": 51.3,
  "throttled": "0x0",
  "free_mb": 2412,
  "load_1": 0.42,
  "load_5": 0.50,
  "cpu_pct_recent": 28.5,
  "uptime_s": 19427
}
```

| Field | Useful when |
|---|---|
| `cpu_temp_c` | Anything above 80 °C means thermal throttle is imminent |
| `throttled` | Non-zero = the SoC has thermal/voltage throttled (see `vcgencmd get_throttled`) |
| `free_mb` | Below ~200 MB means swap thrashing is possible |
| `cpu_pct_recent` | Pegged near 100 % during ArUco frames = `aruco_detect` is the hot path |

Note: the same script is started **twice** by mistake (systemd unit + launch file). One copy crashes. See [Known Issues #4](Known-Issues.md).

---

## Capturing a full bug report

Tar everything that matters and pull it to your workstation:

```bash
ssh lb@<drone-ip> 'tar czf /tmp/diag.tgz \
    /tmp/bumblebee.log \
    $(journalctl -u bumblebee -n 500 > /tmp/jbb.txt && echo /tmp/jbb.txt) \
    ~/.ros/log/latest_log'

sshpass -p lb scp lb@<drone-ip>:/tmp/diag.tgz .
```

Contents:
- `/tmp/bumblebee.log` — the runtime log
- `/tmp/jbb.txt` — last 500 lines of the systemd journal
- `~/.ros/log/latest_log` — symlink to ROS 2's own per-launch log directory (rclcpp DDS diagnostics, rosout backup)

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
```

---

See also: [System-Services.md](System-Services.md) · [Troubleshooting.md](Troubleshooting.md) · [Known-Issues.md](Known-Issues.md)

**Related**: [System Services](System-Services.md) · [Troubleshooting](Troubleshooting.md) · [Known Issues](Known-Issues.md) · [Launch Pipeline](Launch-Pipeline.md)

---

◀ **Previous**: [Vision Pose Pipeline](Vision-Pose-Pipeline.md) · **Up**: [Home](Home.md) · **Next**: [Known Issues](Known-Issues.md) ▶

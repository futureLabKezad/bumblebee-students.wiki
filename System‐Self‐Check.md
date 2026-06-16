# System Self-Check

Before every flight, run through this checklist to confirm the stack is healthy. Everything is observable over SSH — you do not need to power on the rotors to verify the ground state.

## One-Liner Overall Health

From your workstation:

```bash
ssh lb@<drone-ip> 'systemctl is-active bumblebee && ros2 topic list | wc -l'
```

Expected: `active` followed by a number ≥ 30 (typical: 50–60 topics once MAVROS is up).

If you want a single richer pulse:

```bash
ssh lb@<drone-ip> '
  systemctl is-active bumblebee led-default wifi-manager wifi-watchdog sys_metrics
  vcgencmd measure_temp
  ros2 topic echo /mavros/state -n 1 --once 2>/dev/null | grep -E "connected|armed|mode"
'
```

## Layer 1 — systemd

```bash
systemctl status bumblebee
systemctl status led-default wifi-manager wifi-watchdog sys_metrics
systemctl status i2c-recover
```

| Unit | Expected state | Note |
|---|---|---|
| `bumblebee.service` | `active (running)` | Main ROS launch |
| `led-default.service` | `active (running)` | LED rainbow when idle |
| `wifi-manager.service` | `active (running)` | REST API on :8000 |
| `wifi-watchdog.service` | `active (running)` | Hotspot fallback |
| `sys_metrics.service` | `active (running)` | HTTP :8888 |
| `i2c-recover.service` | `inactive (dead)` ✓ | Oneshot, ran successfully at boot |

`i2c-recover` reporting `inactive (dead)` after boot is **correct** — it is a `Type=oneshot` unit and exits as soon as it finishes. Check `systemctl status i2c-recover` for `status=0/SUCCESS`. Full unit details: [System-Services](System-Services.md).

## Layer 2 — Bumblebee Log

```bash
tail -f /tmp/bumblebee.log
```

Look for these "ready" lines within the first ~30 s after a restart:

| Line | Meaning |
|---|---|
| `simple_offboard ready` | C++ flight node up, services advertised |
| `aruco_detect ready` | ArUco marker detector subscribed |
| `aruco_map: built map of N markers` | Map loaded (default: 7 markers `[0,1,2,3,11,12,13]`) |
| `vpe_fix ready` | Vision-pose gate active |
| `set_params done` | PX4 parameter push completed |

### Harmless messages

| Message | Why it's OK |
|---|---|
| `VER: timeout` (MAVROS) | Expected at 115200 baud; MAVROS retries and connects |
| `Could not set parameter SYS_AUTOSTART` | Read-only PX4 param; vpe_fix skips it |
| `[component_container-N] ... PROCESS_EXITED` for `sys_metrics` | Duplicate in launch, see [systemd unit](System-Services.md#sys_metricsservice) |

### Bad messages

| Message | What to do |
|---|---|
| `FCU: DeviceError` repeating | Check `/dev/ttyAMA0` permissions, see [Raspberry-Pi-Overview](Raspberry-Pi-Overview.md#serial-ports) |
| `i2c write failed: Remote I/O error` | ATtiny bus wedged → `sudo systemctl restart i2c-recover bumblebee` |
| `camera not found` | udev symlinks missing → check `/dev/main_camera`, `/dev/second_camera` |
| Restart loop in `journalctl -u bumblebee` | See journal section below |

## Layer 3 — journalctl

When `bumblebee.service` keeps restarting, the per-launch log gets truncated. Use the journal:

```bash
journalctl -u bumblebee -n 200 --no-pager
journalctl -u bumblebee --since "5 min ago" --no-pager
```

For a specific helper service:

```bash
journalctl -u wifi-manager -n 50 --no-pager
journalctl -u led-default -n 50 --no-pager
```

## Layer 4 — ROS 2 Graph

A healthy stack publishes a known set of nodes. Source the env first:

```bash
source /opt/ros/jazzy/setup.bash
source ~/ros2_ws/install/setup.bash
ros2 node list
```

Expected nodes (subset):

| Node | Role |
|---|---|
| `/mavros` | MAVROS main (state, set_mode) |
| `/mavros/mavros` | MAVROS plugin container (sensors, services) |
| `/simple_offboard` | C++ flight control |
| `/main_camera` | Downward `v4l2_camera_node` |
| `/main_camera_fix` | `camera_fix.py` decimator |
| `/second_camera` | Forward camera |
| `/second_camera_fix` | Second camera decimator |
| `/aruco_detect` | Marker detection |
| `/aruco_map` | Map-based pose estimation |
| `/vpe_fix` | Vision-pose external estimator gate |
| `/rosbridge_websocket` | Browser bridge on :9090 |

If a node is missing, grep the log:

```bash
grep -i "<node_name>" /tmp/bumblebee.log
```

## Layer 5 — sys_metrics HTTP

```bash
curl -s http://<drone-ip>:8888/ | jq .
```

Returns JSON similar to:

```json
{
  "cpu_percent": 22.4,
  "ram_percent": 18.7,
  "disk_percent": 6.1,
  "cpu_temp_c": 52.3,
  "uptime_s": 305
}
```

A 200 OK from this endpoint also confirms `wlan0` connectivity end-to-end. Unit: [System-Services › sys_metrics.service](System-Services.md#sys_metricsservice).

## Layer 6 — PX4 Heartbeat

```bash
ros2 topic echo /mavros/state -n 1
```

Expected:

```yaml
connected: true
armed: false
mode: "MANUAL"      # or "POSCTL" / "OFFBOARD" depending on operator
```

`connected: false` means MAVROS lost link to the FCU — usually a `/dev/ttyAMA0` permission issue or a baud mismatch.

## Layer 7 — TF Tree

```bash
ros2 run tf2_tools view_frames
# or
ros2 run tf2_ros tf2_echo map base_link
```

Required frames: `map`, `base_link`, `body`, `main_camera_optical`, `navigate_target`. If `map → base_link` is missing, MAVROS `tf.send=true` was not applied — re-check `/home/lb/mavros_params.yaml`.

## Pre-Flight Checklist

| # | Check | Pass criteria |
|---|---|---|
| 1 | `systemctl is-active bumblebee` | `active` |
| 2 | `vcgencmd get_throttled` | `0x0` |
| 3 | `/mavros/state` | `connected: true` |
| 4 | `/mavros/battery` voltage | > 11.4 V (3S LiPo) |
| 5 | `ros2 topic hz /main_camera/image_raw` | ~ 10 Hz |
| 6 | `ros2 topic hz /aruco_detect/markers` | > 5 Hz with markers in view |
| 7 | TF `map → base_link` available | `tf2_echo` returns a transform |
| 8 | `curl http://<drone-ip>:8888/` | 200 OK |

If all eight pass, proceed to the flight scripts in `~/ros2_ws/src/bumblebee/examples/`. If any fail, drill into the matching layer above.

## Next

- View the camera feed: [Video-Stream](Video-Stream.md)
- Understand the individual units: [System-Services](System-Services.md)
- Network not reachable? [Wi-Fi-Connection](Wi-Fi-Connection.md)

**Related**: [SSH Access](SSH-Access.md) · [System Services](System-Services.md) · [Logs](Logs.md) · [Troubleshooting](Troubleshooting.md)

---

◀ **Previous**: [SSH Access](SSH-Access.md) · **Up**: [Home](Home.md) · **Next**: [Video Stream](Video-Stream.md) ▶

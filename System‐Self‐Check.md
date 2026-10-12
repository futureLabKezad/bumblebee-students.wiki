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
  systemctl is-active bumblebee notify-manager wifi-manager wifi-watchdog sys_metrics avahi-daemon
  vcgencmd measure_temp
  ros2 topic echo /mavros/state -n 1 --once 2>/dev/null | grep -E "connected|armed|mode"
'
```

### Health report script (since 1.0.1)

The repo ships a read-only report that checks all layers below at once: `drone/tools/check_drone.sh`. Copy it to the drone and run it as `lb` — it changes nothing:

```bash
scp drone/tools/check_drone.sh lb@<drone-ip>:~/
ssh lb@<drone-ip> 'bash check_drone.sh'
```

It prints the image version (`/etc/bumblebee_version`), hostname and custom name, whether the first boot grew the root partition and generated the machine-id and SSH host keys, the state of every service, Wi-Fi state and hotspot SSID, the Bonjour record, the listening ports (8765 Wi-Fi API, 9090 rosbridge, 8080 video, 8888 metrics, 22 SSH), the detected flight-controller link, **this drone's ROS 2 domain** (the `export ROS_DOMAIN_ID=<n>` a laptop needs), cameras, MAVROS ↔ PX4 connection, and the last errors in `/tmp/bumblebee.log`. Each check prints `[OK]` or `[FAIL]`.

## Layer 1 — systemd

```bash
systemctl status bumblebee
systemctl status notify-manager wifi-manager wifi-watchdog sys_metrics avahi-daemon bumblebee-ros-watchdog
systemctl status i2c-recover bumblebee-identity
systemctl list-timers 'bumblebee-*'
```

| Unit | Expected state | Note |
|---|---|---|
| `bumblebee.service` | `active (running)` | Main ROS launch |
| `notify-manager.service` | `active (running)` | LED + buzzer state machine (replaced `led-default`, which is disabled) |
| `wifi-manager.service` | `active (running)` | REST API on :8765 |
| `wifi-watchdog.service` | `active (running)` | Hotspot fallback (`Bumblebee-XXXX`) |
| `sys_metrics.service` | `active (running)` | HTTP :8888 |
| `avahi-daemon.service` | `active (running)` | Announces `bumblebee-xxxx.local` and `_bumblebee._tcp` |
| `bumblebee-ros-watchdog.service` | `active (running)` | Restarts the ROS services if data stops (disarmed only) |
| `bumblebee-identity.service` | `active (exited)` ✓ | Oneshot: name, ROS domain, Bonjour record |
| `i2c-recover.service` | `active (exited)` ✓ | Oneshot, ran successfully at boot |
| `bumblebee-identity-recheck.timer`, `bumblebee-clock-jump.timer` | listed by `list-timers` | Per-minute ROS domain re-check; reaction to clock jumps |

The two oneshot units have `RemainAfterExit=yes`, so after a successful run they read `active (exited)` — that is **correct**. Check `systemctl status i2c-recover` for `status=0/SUCCESS`. Full unit details: [System-Services](System‐Services).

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
| `VER: timeout` (MAVROS) | Expected when the PX4 link runs at 115200 baud; MAVROS retries and connects |
| `fcu_detect: flight controller talks at <baud> baud, not the configured 115200` | Normal since 1.0.1: the baud is detected at every start |
| `Could not set parameter SYS_AUTOSTART` | Read-only PX4 param; vpe_fix skips it |
| `[component_container-N] ... PROCESS_EXITED` for `sys_metrics` | Older images only (duplicate in launch), see [systemd unit](System‐Services#sys_metricsservice) |

### Bad messages

| Message | What to do |
|---|---|
| `FCU: DeviceError` repeating | Check `/dev/ttyAMA0` permissions, see [Raspberry-Pi-Overview](Raspberry‐Pi‐Overview#serial-ports) |
| `fcu_detect: no MAVLink on /dev/ttyAMA0 at any tested rate` | PX4 was off or still booting when the stack started; with PX4 powered and the drone on the ground, `sudo systemctl restart bumblebee` |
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
journalctl -u notify-manager -n 50 --no-pager
```

## Layer 4 — ROS 2 Graph

A healthy stack publishes a known set of nodes. The SSH shell already has this drone's `ROS_DOMAIN_ID` (every drone has its own since 1.0.1; from a laptop see [Visualization-rviz-rqt](Visualization‐rviz‐rqt)). Source the env first:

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
  "cpu_temp": 52.3,
  "cpu_pct": 22.4,
  "load1": 0.42, "load5": 0.50, "load15": 0.47,
  "cpu_count": 4,
  "mem_total": 8063, "mem_used": 1508, "mem_pct": 18.7,
  "uptime_s": 305,
  "ts": 1760265600.0,
  "hostname": "bumblebee-20ec",
  "name": "Bumblebee-20EC"
}
```

A 200 OK from this endpoint also confirms `wlan0` connectivity end-to-end. Unit: [System-Services › sys_metrics.service](System‐Services#sys_metricsservice).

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

`connected: false` means MAVROS lost link to the FCU — usually a `/dev/ttyAMA0` permission issue or a baud mismatch. Since 1.0.1 the baud is detected when the stack starts (`grep fcu_detect /tmp/bumblebee.log`, remembered in `~/.bumblebee/fcu_url`); if PX4 was off at that moment, restart `bumblebee` with PX4 powered and the drone on the ground.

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
| 4 | Battery voltage, measured on the pack with a LiPo checker | > 11.4 V (3S LiPo) — `/mavros/battery` and the GCS (`—`) show nothing: PX4 battery measurement is off (`BAT1_SOURCE = -1`) |
| 5 | `ros2 topic hz /main_camera/image_raw` | ~ 10 Hz |
| 6 | `ros2 topic hz /aruco_detect/markers` | > 5 Hz with markers in view — only once armed or in OFFBOARD; on the ground, disarmed, detection is idle by design (`gate_by_flight_state`) |
| 7 | TF `map → base_link` available | `tf2_echo` returns a transform |
| 8 | `curl http://<drone-ip>:8888/` | 200 OK |

If all eight pass, proceed to the flight scripts in `~/ros2_ws/src/bumblebee/examples/`. If any fail, drill into the matching layer above.

## Next

- View the camera feed: [Video-Stream](Video‐Stream)
- Understand the individual units: [System-Services](System‐Services)
- Network not reachable? [Wi-Fi-Connection](Wi‐Fi‐Connection)

**Related**: [SSH Access](SSH‐Access) · [System Services](System‐Services) · [Logs](Logs) · [Troubleshooting](Troubleshooting)

---

◀ **Previous**: [SSH Access](SSH‐Access) · **Up**: [Home](Home) · **Next**: [Video Stream](Video‐Stream) ▶

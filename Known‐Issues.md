# Known Issues

Confirmed discrepancies between the live state of a drone before release 1.0.1 (then at `172.20.10.3`; ROS 2 Jazzy on Raspberry Pi 5) and the documentation / agent memory (CLAUDE.md, `MEMORY/*.md`). Every entry below is **a fact captured from the running drone**, not a hypothesis.

**Status for SD image 1.0.1.** Each entry now says whether it is **FIXED**, not the case on current images, or still **OPEN**. Fixed entries are kept as history. More fixes that came with 1.0.1 are listed in [Also fixed in 1.0.1](#also-fixed-in-101), and the limitations that remain in [Known limitations (1.0.1)](#known-limitations-101). Full release notes: [Release v1.0.1](Release‐v1.0.1).

Items are ordered from most critical to cosmetic.

For the day-to-day "this doesn't work, what do I do" flow, see [Troubleshooting](Troubleshooting).

---

## #1 — CRITICAL — Path mismatch: `simple_offboard.cpp` location

**Status (1.0.1): OPEN** (documentation only). The file is still in `src/cpp/`, in the repository too (`drone/ros2_ws/src/bumblebee/src/cpp/simple_offboard.cpp`). [SSH Access](SSH‐Access) now uses the correct path.

**CLAUDE.md says:**

```
~/ros2_ws/src/bumblebee/src/simple_offboard.cpp
```

**Reality:**

```
~/ros2_ws/src/bumblebee/src/cpp/simple_offboard.cpp        ← 1138 lines
```

All Python nodes also live in `src/python/`, not in the root of `src/`:

```
src/cpp/        camera_markers.cpp, led.cpp, optical_flow.cpp, rc.cpp,
                shell.cpp, simple_offboard.cpp, vpe_publisher.cpp
src/python/     aruco_detect.py, camera_fix.py, selfcheck.py,
                set_params.py, vpe_fix.py
```

**Evidence:** `find ~/ros2_ws/src/bumblebee/src -name simple_offboard.cpp` on the drone returns only the `src/cpp/` path.

**Impact:** force-rebuild snippet from CLAUDE.md does not work — the file at the documented path doesn't exist:

```bash
# BROKEN — file path is wrong
touch build/bumblebee/CMakeFiles/simple_offboard.dir/src/simple_offboard.cpp.o

# CORRECT
touch build/bumblebee/CMakeFiles/simple_offboard.dir/src/cpp/simple_offboard.cpp.o
```

**Workaround:** use the correct path. Update CLAUDE.md and the `bumblebee-cpp-dev` agent instructions.

---

## #2 — FIXED in 1.0.1 — UART baud: 115200 vs 921600

**Status (1.0.1): FIXED.** The baud of the flight-controller link `/dev/ttyAMA0` is now **auto-detected at every start** of `bumblebee.service`. `drone/ros2_ws/src/bumblebee/scripts/fcu_detect.py` runs a read-only probe: it listens for CRC-valid MAVLink frames at several rates and never writes to the port. It remembers the result in `/home/lb/.bumblebee/fcu_url` and passes it to MAVROS. The typical PX4 setting is **921600**. The fixed `fcu_url: /dev/ttyAMA0:115200` in `/home/lb/mavros_params.yaml` is now only the default the detector falls back to when the flight controller is silent. The two parameter snapshots in `PX4_parameters/` really differ (`SER_TEL1_BAUD` 921600 in `px4_v0_0_1.params`, 115200 in `px4_v0_0_2.params`), so a fixed rate could never fit every drone. See [Troubleshooting › MAVROS HEARTBEAT timeout](Troubleshooting).

The entry as captured before 1.0.1:

**CLAUDE.md / agents say:**

```
MAVLink @ /dev/ttyAMA0:921600
```

**Reality** (`/home/lb/mavros_params.yaml`):

```yaml
fcu_url: /dev/ttyAMA0:115200
```

**Evidence:** `stty -F /dev/ttyAMA0 -a` confirms the port is configured at 115200. The PX4 side is also at 115200 — if there were a mismatch, MAVROS would never receive `HEARTBEAT`.

**Why:** the firmware was likely re-tuned to 115200 for compatibility with the second drone (`.6`) or for stability over a long cable. The change is not tracked in any local git history.

**Side effect:** PX4 cannot reply to `AUTOPILOT_VERSION` requests inside the MAVROS window, producing harmless `VER: timeout` warnings — see issue [#8](#8--harmless--ver-timeout-warnings).

**Workaround (before 1.0.1):** none needed on that drone. The baud in `mavros_params.yaml` had to match PX4's by hand. Since 1.0.1 there is nothing to match.

---

## #3 — CRITICAL — Vision pose topic is `pose_cov`, not `vision_pose/pose`

**Status (1.0.1): OPEN** (documentation only). The flight code is unchanged in 1.0.1, and `vpe_fix.py` still publishes `/mavros/mavros/pose_cov`.

**Documentation / CLAUDE.md says:**

```
/mavros/vision_pose/pose
```

**Reality** (`vpe_fix.py:53`):

```python
self.vpe_pub = self.create_publisher(
    PoseWithCovarianceStamped, '/mavros/mavros/pose_cov', 1)
```

**Evidence:** `ros2 topic list | grep vision_pose` returns nothing on the live drone.

**Why:** in MAVROS 2.x the `vision_pose` plugin subscribes to `~/pose_cov`, which resolves to `/mavros/mavros/pose_cov`. The message type is `PoseWithCovarianceStamped`, not `PoseStamped`. The name `/mavros/vision_pose/pose` is a leftover from MAVROS 1.

**Impact:** `vpe_fix.py` uses the correct topic, so vision pose actually reaches PX4. Older wiki text that mentions `/mavros/vision_pose/pose` is misleading and will produce confused troubleshooting steps.

**Workaround:** read and edit `vpe_fix.py` — that is the canonical publisher. 

---

## #4 — FIXED (already on V1.0.0-beta) — `sys_metrics` duplication causes infinite crash loop

**Status (1.0.1): not the case.** The launch file of the V1.0.0-beta image already no longer started `sys_metrics`, and the one 1.0.1 installs (`drone/ros2_ws/src/bumblebee/launch/bumblebee.launch.py`) keeps it that way. Port `8888` belongs to `sys_metrics.service` alone (workaround (a) below). The entry describes the older development drone this page was written from.

The entry as captured before 1.0.1. In `bumblebee.launch.py`:

```python
sys_metrics = ExecuteProcess(
    cmd=['python3', '/home/lb/sys_metrics.py'],
    respawn=True, respawn_delay=3.0,
)
```

And in parallel, a separate systemd unit:

```ini
# /etc/systemd/system/sys_metrics.service
ExecStart=/usr/bin/python3 /home/lb/ros2_ws/src/bumblebee/scripts/sys_metrics.py
Restart=always
```

Both try to bind `0.0.0.0:8888`. The systemd unit starts first (before `bumblebee.service`) and wins. The launch-side copy crashes:

```
File "/home/lb/sys_metrics.py", line 92, in <module>
    server = HTTPServer(('0.0.0.0', 8888), Handler)
OSError: [Errno 98] Address already in use
```

With `respawn=True, respawn_delay=3.0`, a stack trace + `process has died` appears in `/tmp/bumblebee.log` every ~3 s.

**Impact:** log grows several KB/min, low-grade CPU spent on respawn churn.

**Workaround (pick one, only on a drone that still has the old launch file):**

- (a) Remove the `sys_metrics` block from `bumblebee.launch.py` and keep only the systemd unit. **Preferred** — systemd starts earlier, so metrics are available immediately at boot. This is what 1.0.1 ships.
- (b) Disable the systemd unit and keep only the launch-side copy:
  ```bash
  ssh lb@<drone-ip> 'echo lb | sudo -S systemctl disable --now sys_metrics'
  ```

---

## #5 — LOW — `rc=false` launch argument is dead code

**Status (1.0.1): OPEN.** Still the case in the 1.0.1 launch file.

In `bumblebee.launch.py`:

```python
DeclareLaunchArgument('rc', default_value='false'),
...
servo_rc = Node(...)
wheel_rc = Node(...)
rc_delayed = TimerAction(period=25.0, actions=[servo_rc, wheel_rc])
```

`servo_rc` and `wheel_rc` start **unconditionally** via the `TimerAction`. The `rc` argument is never wired to an `IfCondition`.

**Impact:** setting `rc:=false` on the launch command line has no effect. Both RC nodes always start after the 25 s timer. No functional damage, but the argument creates a false expectation. Since 1.0.1 the two nodes are also harmless with the transmitter off: no RC signal means the wheel stops and the servo is left alone (see [Also fixed in 1.0.1](#also-fixed-in-101)).

**Workaround:** either

- remove `DeclareLaunchArgument('rc', ...)` from the launch file, or
- wrap `rc_delayed` in `condition=IfCondition(LaunchConfiguration('rc'))`.

---

## #6 — MEDIUM — Camera calibration is a default pinhole placeholder

**Status (1.0.1): not the case on the current images.** Cameras are unchanged in 1.0.1. The `main_camera_640x480.yaml` that the V1.0.0-beta image (and so 1.0.1) carries is a fisheye calibration, not the placeholder below. It uses `distortion_model: equidistant`, `fx ≈ 252`, `fy ≈ 315` and 4 non-zero distortion coefficients. The repository copy is `drone/system/camera/camera_info/main_camera_640x480.yaml`. How accurate that calibration is has not been re-measured. The placeholder below was seen on the drone this page was written from.

**File:** `/home/lb/.ros/camera_info/main_camera_640x480.yaml`

```yaml
camera_matrix:
  data: [560.0, 0, 320.0, 0, 560.0, 240.0, 0, 0, 1.0]
distortion_model: plumb_bob
distortion_coefficients:
  data: [0, 0, 0, 0, 0]
```

`fx = fy = 560`, distortion = 0 — this is the **default pinhole template** that the `camera_calibration` package ships, not a real calibration of the OV5647 fisheye optic.

**Reality** (from `MEMORY/project_camera_calibration.md`): the actual OV5647 fisheye has `fx ≈ 509, fy ≈ 631` with non-zero distortion coefficients.

**Impact:** `aruco_detect.py` estimates marker pose via `cv2.solvePnP` using this K matrix. A 10–20 % focal-length error gives roughly a 5–10 % range error, equivalent to 5–10 cm of position drift on a 19–29 cm marker. Tolerable for hovering above marker `0` (origin). Can accumulate along a trajectory across 7 markers.

**Workaround:** if `grep -A2 camera_matrix ~/.ros/camera_info/main_camera_640x480.yaml` shows `560.0`, run the `camera_calibration` package on the drone with a real chessboard and replace `main_camera_640x480.yaml`. The user noted in `MEMORY/project_camera_calibration.md` that fisheye calibration is not finished.

See [Sensor-Calibration.md](Sensor‐Calibration) for the procedure.

---

## #7 — COSMETIC — MAVROS plugin-loader duplicates in `ros2 node list`

**Status (1.0.1): OPEN** (by design).

`ros2 node list` shows:

- `/mavros/mavros` — **11 instances**
- `/mavros` — 3 instances
- `/aruco_detect` — 2 instances
- `/transform_listener_impl_*` — 3 instances

This is how MAVROS 2.x registers — one `rclcpp::Node` per plugin, all inside one process. For the other nodes, it's per-process `tf2_ros::TransformListener` helpers (rosbridge spawns one per WebSocket client).

**Impact:** `ros2 node info /mavros/mavros` prints `WARN: more than one node with the same name`. It still returns the info for the last-matched instance.

**Workaround:** none. Just remember this when diagnosing — duplicates here are not a bug.

---

## #8 — HARMLESS — `VER: timeout` warnings

**Status (1.0.1): OPEN.** Not re-checked on drones whose link is detected at 921600.

After every `Got HEARTBEAT` in `/tmp/bumblebee.log`:

```
[mavros.mavros]: VER: autopilot version service timeout
[mavros.mavros]: VER: command plugin service call failed
```

**Cause** (as observed on the drone whose link ran at 115200): at that baud PX4 cannot assemble and send the `AUTOPILOT_VERSION` message inside the MAVROS window (~5 s). MAVROS retries a few times, then falls back to default capabilities.

**Impact:** noise in the log on every connect/restart. No functional damage.

**Workaround:** ignore. This is the single most common harmless warning in the log. If you want them filtered out of follow-mode:

```bash
tail -f /tmp/bumblebee.log | grep -v "VER:"
```

---

## Also fixed in 1.0.1

| Issue before 1.0.1 | In 1.0.1 |
|---|---|
| Every drone flashed from the V1.0.0-beta image was named `Bumblebee-4`. Names came from the client IP (`bumblebee-4`, …) or the hostname stayed `lb` | One image for every drone. The name comes from the wlan0 MAC: hostname `bumblebee-xxxx` (last 4 hex digits), shown as `Bumblebee-XXXX`, reachable as `bumblebee-xxxx.local`. A custom name in `/home/lb/drone_name` is bound to that drone's MAC. IP-derived names are retired automatically (`scripts/set_identity.sh`) |
| The image carried the development drone's per-drone state (saved Wi-Fi networks, name, SSH host keys, machine-id) | Built reproducibly from the V1.0.0-beta base by `drone/image/make_release_image.sh`, with that state stripped, and checked by `drone/image/verify_release_image.sh`. First boot grows the root partition and generates the drone's own SSH host keys and machine-id |
| Hotspot SSID `Bumblebee-<random 4 digits>`, a new one each time, raised only after reconnect attempts | Stable SSID `Bumblebee-XXXX` (same XXXX as the name), password `12345678`, drone at `10.42.0.1`, raised within seconds when no saved network is in range ([Wi-Fi Connection](Wi‐Fi‐Connection)) |
| GCS Wi-Fi hand-off always reported failure (the drone switched networks before replying). The drone re-raised its hotspot 5 s into a join | The drone replies first, then switches. Deliberate switches are left alone. A failed join brings the hotspot straight back and the drone reports why (`wrong_password`, `not_found`, `no_ip`, …) to the GCS's **Add drone** |
| Wi-Fi power saving dropped mDNS (the GCS lost the drone) and made video/telemetry stutter | Power save off: `zz-bumblebee-wifi-powersave.conf` |
| All drones on one Wi-Fi shared ROS domain `0`: one ROS graph, an arming call meant for one drone could reach another | Each drone has its own `ROS_DOMAIN_ID` (1–101) from its MAC, in `/etc/bumblebee/ros.env`. Clashes are resolved automatically and re-checked every minute. The flight stack moves to a new domain only when PX4 says disarmed |
| The drone's ROS nodes stopped exchanging data 1–2 minutes after start (Fast DDS shared-memory transport, Fast-DDS #6569). The GCS telemetry froze until a restart | Fast DDS over UDP only (`FASTDDS_BUILTIN_TRANSPORTS=UDPv4`) and 4–8 MB socket buffers. The stack waits up to 20 s for the first NTP sync. `bumblebee-clock-jump.timer` and `bumblebee-ros-watchdog.service` restart the ROS services if needed, the flight stack only when PX4 says disarmed |
| RC transmitter off (PX4 reports 0 µs) meant "wheel full reverse" | `wheel_rc.py` / `servo_rc.py`: no signal (0 µs, or outside 800–2200 µs) means STOP / leave the servo alone. The wheel also stops if no RC frame arrives for 1 s |
| Updating a drone meant reflashing or copying files by hand | `drone/tools/make_bundle.sh` → `bumblebee-update.tgz`, installed on the drone with backup and `rollback.sh`. It refuses while PX4 reports armed or unknown. See [SSH Access](SSH‐Access) |

---

## Known limitations (1.0.1)

Things that look broken but are expected:

| Symptom | Why | What to do |
|---|---|---|
| Battery shows **"—"** in the GCS | PX4 battery measurement is off: `BAT1_SOURCE = -1` in `PX4_parameters/*.params` | Nothing to fix in the app; check the battery separately |
| ESCs **beep** after ~10 minutes with zero throttle | ESC beacon, an ESC firmware setting | Harmless |
| The **ArUco map picture** in the GCS (and `/aruco_detect/markers`) stays empty on the ground | `aruco_detect` only processes camera frames when the drone is armed or in OFFBOARD (`gate_by_flight_state`) | Expected; it appears once armed / in OFFBOARD |
| rviz / rqt / `ros2` CLI on a laptop sees none of the drone's topics | Each drone has its own ROS domain | `export ROS_DOMAIN_ID=<n>` of that drone. `<n>` is in `/etc/bumblebee/ros.env` on the drone, in the Bonjour TXT `ros_domain`, and printed by `drone/tools/check_drone.sh`. Look it up again after a clash: the drone that noticed it moved to a free domain |
| The ROS watchdogs did not restart a stalled stack | They restart the flight stack only when PX4's own heartbeat says disarmed. The ROS watchdog gives up after 3 restarts per boot | Land, disarm, then `sudo systemctl restart bumblebee` or reboot |
| `rc:=false` has no effect | Issue [#5](#5--low--rcfalse-launch-argument-is-dead-code) | — |

Flight code, cameras and PX4 parameters are unchanged in 1.0.1, so entries #1, #3 and #7 above still apply.

---

## What CLAUDE.md gets right

Not everything is misaligned. The following facts from CLAUDE.md were confirmed against the live drone:

| From CLAUDE.md | Confirmed |
|---|---|
| Raspberry Pi 5 + Ubuntu 24.04 + ROS 2 Jazzy | yes |
| `bumblebee.service` via systemd, `sleep 15` ExecStartPre, log `/tmp/bumblebee.log` | yes |
| `MultiThreadedExecutor(2 threads)` + 2 callback groups in `simple_offboard` | yes |
| `cb_grp_concurrent_` holds the arming + set_mode service **clients** (avoids deadlock) | yes |
| `tf.send=true` set only via `/home/lb/mavros_params.yaml` (CLI `ros2 param set` doesn't work) | yes |
| `lookupTransform` must use `rclcpp::Time(0, 0, RCL_ROS_TIME)` | yes |
| MAVROS 2.x runs two ROS nodes in one process (`/mavros`, `/mavros/mavros`) | yes |
| `/mavros/state` requires `RELIABLE + TRANSIENT_LOCAL` QoS | yes |
| Sensor topics (`/mavros/mavros/pose`, `/mavros/mavros/velocity_body`) are `BEST_EFFORT` | yes |
| Remappings in `simple_offboard` (local_position → mavros/mavros, arming → mavros/mavros/arming) | yes (plus 2 extra setpoint remappings — see `bumblebee.launch.py`) |
| Camera mapping `/dev/video8 = main`, `/dev/video0 = second` (via udev symlinks `/dev/main_camera`, `/dev/second_camera`) | yes |
| Camera pipeline `v4l2_camera` → `camera_fix` → `image_raw` | yes |
| `drone.navigate(..., auto_arm=True)` uses 15 s client timeout (arming takes ~9 s) | yes |
| TF chain `map` → `base_link` → `body` | yes |
| Static frames `main_camera_optical`, dynamic `navigate_target` published by `simple_offboard` | yes |
| Default ArUco map for drone `.3` — 7 markers `[0, 1, 2, 3, 11, 12, 13]` in two columns | yes |

---

See also: [Logs.md](Logs) · [Troubleshooting.md](Troubleshooting) · [System-Services.md](System‐Services)

**Related**: [Troubleshooting](Troubleshooting) · [Logs](Logs) · [Safety](Safety) · [Hardware Overview](Hardware‐Overview) · [Release v1.0.1](Release‐v1.0.1)

---

◀ **Previous**: [Logs](Logs) · **Up**: [Home](Home) · **Next**: [Troubleshooting](Troubleshooting) ▶

# Known Issues

Confirmed discrepancies between the live state of drone `172.20.10.3` (ROS 2 Jazzy on Raspberry Pi 5) and the documentation / agent memory (CLAUDE.md, `MEMORY/*.md`). Every entry below is **a fact captured from the running drone**, not a hypothesis.

Items are ordered from most critical to cosmetic.

For the day-to-day "this doesn't work, what do I do" flow, see [Troubleshooting](Troubleshooting.md).

---

## #1 — CRITICAL — Path mismatch: `simple_offboard.cpp` location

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

## #2 — CRITICAL — UART baud is 115200, not 921600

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

**Workaround:** none needed. Just don't change the baud back to 921600 without coordinating with the firmware side. Update CLAUDE.md.

---

## #3 — CRITICAL — Vision pose topic is `pose_cov`, not `vision_pose/pose`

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

## #4 — HIGH — `sys_metrics` duplication causes infinite crash loop

In `bumblebee.launch.py`:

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

**Workaround (pick one):**

- (a) Remove the `sys_metrics` block from `bumblebee.launch.py` and keep only the systemd unit. **Preferred** — systemd starts earlier, so metrics are available immediately at boot.
- (b) Disable the systemd unit and keep only the launch-side copy:
  ```bash
  ssh lb@172.20.10.3 'echo lb | sudo -S systemctl disable --now sys_metrics'
  ```

---

## #5 — LOW — `rc=false` launch argument is dead code

In `bumblebee.launch.py`:

```python
DeclareLaunchArgument('rc', default_value='false'),
...
servo_rc = Node(...)
wheel_rc = Node(...)
rc_delayed = TimerAction(period=25.0, actions=[servo_rc, wheel_rc])
```

`servo_rc` and `wheel_rc` start **unconditionally** via the `TimerAction`. The `rc` argument is never wired to an `IfCondition`.

**Impact:** setting `rc:=false` on the launch command line has no effect. Both RC nodes always start after the 25 s timer. No functional damage, but the argument creates a false expectation.

**Workaround:** either

- remove `DeclareLaunchArgument('rc', ...)` from the launch file, or
- wrap `rc_delayed` in `condition=IfCondition(LaunchConfiguration('rc'))`.

---

## #6 — MEDIUM — Camera calibration is a default pinhole placeholder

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

**Workaround:** run the `camera_calibration` package on the drone with a real chessboard and replace `main_camera_640x480.yaml`. The user noted in `MEMORY/project_camera_calibration.md` that fisheye calibration is not finished.

See [Sensor-Calibration.md](Sensor-Calibration.md) for the procedure.

---

## #7 — COSMETIC — MAVROS plugin-loader duplicates in `ros2 node list`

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

After every `Got HEARTBEAT` in `/tmp/bumblebee.log`:

```
[mavros.mavros]: VER: autopilot version service timeout
[mavros.mavros]: VER: command plugin service call failed
```

**Cause:** at baud 115200 PX4 cannot assemble and send the `AUTOPILOT_VERSION` message inside the MAVROS window (~5 s). MAVROS retries a few times, then falls back to default capabilities.

**Impact:** noise in the log on every connect/restart. No functional damage.

**Workaround:** ignore. This is the single most common harmless warning in the log. If you want them filtered out of follow-mode:

```bash
tail -f /tmp/bumblebee.log | grep -v "VER:"
```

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

See also: [Logs.md](Logs.md) · [Troubleshooting.md](Troubleshooting.md) · [System-Services.md](System-Services.md)

**Related**: [Troubleshooting](Troubleshooting.md) · [Logs](Logs.md) · [Safety](Safety.md) · [Hardware Overview](Hardware-Overview.md)

---

◀ **Previous**: [Logs](Logs.md) · **Up**: [Home](Home.md) · **Next**: [Troubleshooting](Troubleshooting.md) ▶

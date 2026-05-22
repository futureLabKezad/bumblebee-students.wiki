# ArUco Markers

Bumblebee does **not use GPS**. Indoor position is provided entirely by ArUco markers seen by the downward-facing camera. This page describes the full pipeline, the map file format, how to design your own marker field, and how the vision-pose fix-up node (`vpe_fix.py`) feeds PX4's EKF2 estimator.

See also: [Camera](Camera.md), [Vision Pose Pipeline](Vision-Pose-Pipeline.md), [TF Frames](TF-Frames.md), [PX4 Parameters](PX4-Parameters.md).

## Pipeline at a glance

```
main_camera/image_raw  ──▶  aruco_detect.py  ──▶  /aruco_detect/markers      (per-marker pose in camera frame)
                                    │
                                    ├─▶  /aruco_map/pose                     (drone pose in map frame, PoseWithCovarianceStamped)
                                    │              │
                                    │              ▼
                                    │         vpe_fix.py    ── 30 Hz ──▶  /mavros/mavros/pose_cov
                                    │         (gate logic)                            │
                                    │                                                 ▼
                                    │                                          MAVROS vision_pose plugin
                                    │                                                 │
                                    │                                                 ▼
                                    │                                          PX4 EKF2 (vision + IMU + baro)
                                    │
                                    └─▶  /tf  (aruco_map → marker_N for each visible marker)
```

| Step | Node | Output |
|---|---|---|
| 1. Capture | `v4l2_camera` + `camera_fix.py` | `/main_camera/image_raw` (RGB8, 10 Hz) |
| 2. Detect | `aruco_detect.py` | `/aruco_detect/markers`, `/aruco_map/pose`, `/tf` |
| 3. Republish at 30 Hz | `vpe_fix.py` | `/mavros/mavros/pose_cov` |
| 4. Fuse | MAVROS → PX4 EKF2 | `map → base_link` TF (via MAVROS `local_position`) |

Note: the C++ `aruco_pose/aruco_map` node from the upstream Clover project is present but **disabled** in `aruco.launch.py`. The active node is the Python re-implementation `aruco_detect.py` (~603 lines) inside the `bumblebee` package. It avoids `image_transport` QoS issues that occur with the C++ node under ROS 2.

## `aruco_detect.py` — what it does

High-level shape:

1. Subscribes to `main_camera/image_raw` and `main_camera/camera_info`.
2. Detects markers using `cv2.aruco.detectMarkers` with `DICT_4X4_100` and `APRILTAG` corner refinement.
3. For each marker present in the map, runs `cv2.solvePnP` with the marker's known `length` to get its pose **in the camera frame**.
4. Combines all visible map markers into a single estimate of the drone pose **in the `map` frame** and publishes it as `PoseWithCovarianceStamped` on `/aruco_map/pose`.
5. Publishes per-marker poses on `/aruco_detect/markers` (custom `aruco_pose/MarkerArray` message).
6. If `send_tf: true`, broadcasts `aruco_map → marker_N` transforms in `/tf`.
7. Publishes a debug image `/aruco_detect/debug` with detected corners drawn on top.

Launch parameters (`aruco.launch.py`):

```python
parameters=[{
    'dictionary': 1,                    # cv2.aruco.DICT_4X4_100
    'estimate_poses': True,
    'send_tf': True,
    'use_map_markers': True,
    'length': 0.15,                     # fallback marker size if not in map
    'corner_refinement_method': 3,      # APRILTAG (subpixel)
    'min_marker_perimeter_rate': 0.03,  # drop markers smaller than 3% of frame width
    'map_file': map_path,
}]
```

| Parameter | Meaning |
|---|---|
| `dictionary: 1` | `cv2.aruco.DICT_4X4_100` — 100 markers, 4×4 internal grid |
| `corner_refinement_method: 3` | APRILTAG style — best subpixel accuracy when the marker is tilted |
| `length: 0.15` | Default size (m) for markers detected but not listed in the map |
| `min_marker_perimeter_rate: 0.03` | Skip detections whose perimeter is < 3 % of the frame width (kills tiny false positives) |
| `send_tf: True` | Broadcast `aruco_map → marker_N` for every visible marker |
| `use_map_markers: True` | Use the map file to estimate the drone pose, not just the per-marker poses |

## The map file

Path on the drone:

```
~/ros2_ws/src/aruco_pose/map/map.txt
~/ros2_ws/install/aruco_pose/share/aruco_pose/map/map.txt      # the runtime copy
```

### Format

```
# id    length  x       y       z       rot_z   rot_y   rot_x
0       0.190   0.000   0.000   0.000   1.571   0.000   0.000
1       0.290   0.000   0.700   0.000   1.571   0.000   0.000
...
```

| Column | Unit | Meaning |
|---|---|---|
| `id` | int | Marker ID from `DICT_4X4_100` (0–99) |
| `length` | m | **Black square** edge length, **not** including the white border |
| `x`, `y`, `z` | m | Marker centre position in the `map` frame |
| `rot_z`, `rot_y`, `rot_x` | rad | Marker orientation. Applied Z → Y → X (yaw → pitch → roll) |

`rot_z = π/2 ≈ 1.5708` means the marker stands upright on a wall whose normal points along the positive X axis. For a marker lying flat on the floor face-up, set all three rotations to `0`.

### Default 7-marker map (drone .3)

The drone ships with this layout — two vertical columns 1 m apart, with rows at Y = 0, 0.7, 1.4, 2.1 m:

```
# id    length  x       y       z       rot_z   rot_y   rot_x
0       0.190   0.000   0.000   0.000   1.571   0.000   0.000
1       0.290   0.000   0.700   0.000   1.571   0.000   0.000
2       0.290   0.000   1.400   0.000   1.571   0.000   0.000
3       0.290   0.000   2.100   0.000   1.571   0.000   0.000
11      0.290  -1.000   0.700   0.000   1.571   0.000   0.000
12      0.290  -1.000   1.400   0.000   1.571   0.000   0.000
13      0.290  -1.000   2.100   0.000   1.571   0.000   0.000
```

| Marker | Size | Position | Notes |
|---|---|---|---|
| `0` | 19 cm | (0, 0, 0) | Origin — used as the "start / land" point in `flight_marker.py` |
| `1`, `2`, `3` | 29 cm | x=0, y=0.7 / 1.4 / 2.1 | Right column |
| `11`, `12`, `13` | 29 cm | x=-1.0, y=0.7 / 1.4 / 2.1 | Left column |

All markers are upright on a wall (`rot_z = π/2`).

**Do not change this map without explicit user consent** — it is the canonical reference for drone .3 and several flight scripts depend on it.

## Designing your own map — step by step

### Step 1 — measure your field

For every marker you intend to place, write down:

| What to measure | Tool | Tip |
|---|---|---|
| Marker ID | Visually from the printed marker | Use `DICT_4X4_100`, IDs 0–99 |
| Marker `length` | Ruler — black square only | Do **not** include the white border |
| `x`, `y` of the centre | Tape measure | Use a single origin marker (commonly id 0) and measure others relative to it |
| Orientation | — | Floor = all rots 0. Wall facing +X = `rot_z = π/2`. |

### Step 2 — write `map.txt`

Plain text file, one marker per line, columns separated by **tabs or spaces**. Comments start with `#`.

```
# id    length  x       y       z       rot_z   rot_y   rot_x
0       0.20    0.0     0.0     0.0     0       0       0
5       0.15    1.5     0.0     0.0     0       0       0
10      0.15    1.5     1.0     0.0     0       0       0
```

### Step 3 — push it to the drone

Option A — edit the package map and rebuild:

```bash
sshpass -p lb scp my_map.txt lb@<drone-ip>:~/ros2_ws/src/aruco_pose/map/map.txt
sshpass -p lb ssh lb@<drone-ip> 'cd ~/ros2_ws && colcon build --packages-select aruco_pose'
```

Option B — load from a custom path at runtime via the `drone` Python API:

```python
drone.set_aruco_map(map_file='/home/lb/maps/arena.txt')
```

Option C — pass the map inline from your script (no file needed):

```python
drone.set_aruco_map([
    {'id': 0, 'length': 0.19, 'x': 0,   'y': 0},
    {'id': 1, 'length': 0.29, 'x': 0,   'y': 1.88},
])
```

`set_aruco_map` accepts only `id`, `length`, `x`, `y` (z and rotations default to 0).

### Step 4 — restart the ArUco stack

```bash
sshpass -p lb ssh lb@<drone-ip> 'echo lb | sudo -S systemctl restart bumblebee'
```

`aruco_detect` has `respawn=True, respawn_delay=1.0`, so killing only that process works too:

```bash
sshpass -p lb ssh lb@<drone-ip> 'pkill -f aruco_detect.py'
```

### Step 5 — verify in the browser

| Stream | URL |
|---|---|
| Detection overlay | `http://<drone-ip>:8080/stream?topic=/aruco_detect/debug` |
| Camera with markers | `http://<drone-ip>:8080/stream?topic=/main_camera/camera_markers` |
| Raw camera | `http://<drone-ip>:8080/stream?topic=/main_camera/image_raw` |

Or from the command line:

```bash
ros2 topic echo /aruco_detect/markers --once
ros2 topic hz /aruco_map/pose
ros2 run tf2_ros tf2_echo aruco_map marker_0
```

## VPE gate logic — `vpe_fix.py`

`~/ros2_ws/src/bumblebee/src/python/vpe_fix.py` (~167 lines) bridges sparse ArUco detections to the steady stream PX4 EKF2 wants. It also manages PX4's `EKF2_EV_CTRL` parameter so that vision fusion only happens at safe times.

### Republish at 30 Hz

ArUco runs at ~10 Hz and skips frames if markers are occluded. PX4 EKF2 prefers a regular ~30 Hz vision feed. `vpe_fix` keeps the last `PoseWithCovarianceStamped` from `/aruco_map/pose` and publishes it three times for every detection, on a 30 Hz timer, to `/mavros/mavros/pose_cov`.

> Why `/mavros/mavros/pose_cov` and not `/mavros/vision_pose/pose`? In MAVROS 2.x the `vision_pose` plugin lives in the `mavros` plugin container node (`/mavros/mavros`), so the relative topic `~/pose_cov` resolves to `/mavros/mavros/pose_cov`. The old absolute topic does not exist.

### The gate — when VPE is on or off

| Drone state | Mode | VPE published? | `EKF2_EV_CTRL` |
|---|---|---|---|
| Disarmed (idle on the ground) | any | **Yes** (pre-arm warm-up) | **15** (XY + Z + vel + yaw fusion ON) |
| Armed | `OFFBOARD` | **Yes** | **15** |
| Armed | `POSCTL` / `STABILIZED` / `MANUAL` | **No** (blocked) | **0** (vision fusion OFF) |

Rationale: when the pilot flies manually with RC, ArUco should **not** override stick commands. When the drone is armed in `OFFBOARD` (autonomous), or when it is disarmed and warming up EKF before takeoff, vision pose must flow.

Implementation:

```python
in_offboard = (msg.mode == 'OFFBOARD')
pre_arm     = not msg.armed
self.vpe_active = in_offboard or pre_arm

if self.vpe_active != was_active:
    self._set_ev_ctrl(15 if self.vpe_active else 0)
```

`_set_ev_ctrl` calls the `ParamSetV2` service at `/mavros/mavros/set` asynchronously (does not block the 30 Hz timer).

### Stale pose handling

```python
_POSE_TIMEOUT = 0.5  # seconds
age = (now - last_pose_time).nanoseconds / 1e9
if age > _POSE_TIMEOUT:
    return  # do not publish stale data
```

If no fresh `/aruco_map/pose` arrived in the last 500 ms, `vpe_fix` **stops publishing** rather than freeze the EKF on an old pose. PX4 then falls back to baro + IMU dead reckoning until ArUco recovers.

### Covariances

If `/aruco_map/pose` carries a non-zero covariance, `vpe_fix` forwards it as-is. Otherwise it stamps fixed values tuned for indoor flight:

| Axis | Variance | σ |
|---|---|---|
| x | `0.30² = 0.09 m²` | 30 cm |
| y | `0.30² = 0.09 m²` | 30 cm |
| z | `2.00² = 4.0 m²` | 2 m (loose — baro is more trustworthy) |
| roll | `1e6` | effectively disabled |
| pitch | `1e6` | effectively disabled |
| yaw | `0.05² = 0.0025 rad²` | 2.9° |

The very loose Z covariance is intentional: ArUco range estimates suffer from the un-calibrated lens (see [Camera](Camera.md)). Letting baro dominate altitude is safer than chasing noisy vision Z.

## Topic table

| Topic | Type | Publisher | Subscriber |
|---|---|---|---|
| `/main_camera/image_raw` | `sensor_msgs/Image` | `camera_fix.py` | `aruco_detect.py`, `camera_markers` |
| `/main_camera/camera_info` | `sensor_msgs/CameraInfo` | `camera_fix.py` | `aruco_detect.py` |
| `/aruco_detect/markers` | `aruco_pose/MarkerArray` | `aruco_detect.py` | `vpe_fix.py`, `camera_markers` |
| `/aruco_detect/debug` | `sensor_msgs/Image` | `aruco_detect.py` | `ros_mjpeg_server` |
| `/aruco_map/pose` | `geometry_msgs/PoseWithCovarianceStamped` | `aruco_detect.py` | `vpe_fix.py` |
| `/aruco_map/map` | `aruco_pose/MarkerArray` | `aruco_detect.py` | debug |
| `/aruco_map/image` | `sensor_msgs/Image` | `aruco_detect.py` | debug |
| `/mavros/mavros/pose_cov` | `geometry_msgs/PoseWithCovarianceStamped` | `vpe_fix.py` | MAVROS vision_pose plugin |
| `/mavros/state` | `mavros_msgs/State` | MAVROS | `vpe_fix.py` (gate input) |

## Common Errors

| Symptom | Diagnosis | Fix |
|---|---|---|
| "No markers detected" — drone reports its position as 0,0,0 forever | `ros2 topic echo /aruco_detect/markers -n 1` returns an empty `MarkerArray` | Marker is in view but unreadable (too small, blurred, glare, dim light). Move the drone closer; add lighting; verify the printed marker is from `DICT_4X4_100`. |
| "No markers detected" — topic itself is silent | `ros2 node list \| grep aruco` returns nothing | `aruco_detect.py` is dead. Check `/tmp/bumblebee.log` for stack traces — often `cv_bridge` mismatch or missing `cv2.aruco`. Restart `bumblebee` service. |
| Markers detected, but the drone doesn't position itself | `EKF2_EV_CTRL` is `0` in QGC, or `/mavros/mavros/pose_cov` is silent | Check that the drone is either disarmed or in OFFBOARD — `vpe_fix` only publishes then. `ros2 topic hz /mavros/mavros/pose_cov` should be ~30 Hz when armed-OFFBOARD or disarmed. |
| Position drifts away from the true location | Either marker sizes in `map.txt` are off, or rotations are wrong | Re-measure the **black square** (not including the white border). Verify with `ros2 run tf2_ros tf2_echo aruco_map marker_<id>` — does it match what you put in `map.txt`? |
| Marker ID detected but the drone position jumps to the wrong place | A rotation field in `map.txt` is wrong — typically `rot_z` is `0` when the marker is on a wall, or vice versa | Compare `tf2_echo aruco_map marker_<id>` against the physical marker orientation. Floor-flat = all rots 0; wall facing +X = `rot_z = π/2`. |
| Z (altitude) is wildly off | The lens is uncalibrated — pose Z carries 5–10 % range error | This is expected. EKF2 uses baro for altitude (`POS_Z_VARIANCE = 4 m²`). For better Z, see [Sensor Calibration](Sensor-Calibration.md). |
| Pose updates only when armed-OFFBOARD, never on the ground | `vpe_fix` gate sees `armed=True` and `mode != OFFBOARD` | This is correct manual-flight behaviour. To pre-warm EKF, keep the drone disarmed first — VPE will publish during disarm. |
| `[vpe_publisher]: ParamSet failed` repeatedly | `/mavros/mavros/set` service unavailable | Wait — MAVROS takes ~5 s after launch to expose the param service. If permanent, check `ros2 node info /mavros/mavros`. |

## File locations on the drone

```
~/ros2_ws/src/bumblebee/src/python/aruco_detect.py     # main detector
~/ros2_ws/src/bumblebee/src/python/vpe_fix.py          # 30 Hz republisher + EKF gate
~/ros2_ws/src/bumblebee/launch/aruco.launch.py         # launches aruco_detect + vpe_fix
~/ros2_ws/src/aruco_pose/map/map.txt                   # default 7-marker map
```


---

**See also**: [Home](Home.md) · [Repository on GitHub](https://github.com/futureLabKezad/bumblebee-students)

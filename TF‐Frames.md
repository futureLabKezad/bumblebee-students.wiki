# TF Frames

This page describes every coordinate frame on the running drone, who publishes each edge, and the small set of rules you must follow to use them without surprises.

Related:
- [System-Architecture](System-Architecture.md)
- [Launch-Pipeline § static TF](Launch-Pipeline.md#static-tf-cameras) — where the camera frames are declared
- [Simple-Offboard](Simple-Offboard.md) — publishes `base_link → body` and `map → navigate_target`
- [MAVROS-Integration § tf.send](MAVROS-Integration.md#tfsend-true-and-why-it-must-live-under-mavrosmavros) — the parameter that turns on `map → base_link`
- [Vision-Pose-Pipeline](Vision-Pose-Pipeline.md) — how `map → base_link` ends up reflecting ArUco

## The trees

```
                              map
                               │ (dynamic, MAVROS local_position plugin
                               │  when tf.send=true; reflects EKF2 fusion
                               │  of IMU + baro + vision_pose)
                               ▼
                          base_link
                ┌──────────────┼──────────────┐
                │              │              │  (static, from launch)
                │ (dynamic,    │              │
                │  simple_     │              │
                │  offboard,   │              │
                │  yaw-only)   │              │
                ▼              ▼              ▼
              body    main_camera_     second_camera_
                       optical          optical


                              map
                               │ (dynamic, simple_offboard, only while /navigate active)
                               ▼
                       navigate_target


                          aruco_map
                               │ (dynamic, aruco_detect.py with send_tf=true,
                               │  only when markers are visible)
                               ▼
                          marker_<id>      (one frame per visible marker)
```

These trees are independent. The ArUco subtree is *not* connected to the main `map → base_link` tree via TF — they are coupled instead through the vision-pose pipeline:

```
ArUco subtree  →  /aruco_map/pose  →  vpe_fix.py  →  /mavros/mavros/pose_cov
   →  MAVROS vision_pose plugin  →  PX4 EKF2  →  /mavros/mavros/pose  →  (loop closes)
        →  MAVROS publishes map → base_link
```

This is intentional: the EKF in PX4 is the only "official" fusion point. We do not bypass it with a TF chain.

## Who publishes what

| Edge | Publisher | Type | Source |
|---|---|---|---|
| `map → base_link` | `mavros` (local_position plugin) | dynamic, in `/tf` | PX4 EKF2 fusion of IMU + baro + vision_pose |
| `base_link → body` | `simple_offboard` (C++) | dynamic, in `/tf` | Yaw-only rotation of `base_link`, published in the 50 Hz setpoint timer |
| `base_link → main_camera_optical` | `tf2_ros static_transform_publisher` (`main_camera_frame`) | **static**, in `/tf_static` | Launch file argument: `0.05 0 -0.07 -1.5707963 0 3.1415926` |
| `base_link → second_camera_optical` | `tf2_ros static_transform_publisher` (`second_camera_frame`) | **static**, in `/tf_static` | Launch: `0.05 0 0.05 -1.5707963 0 0` |
| `map → navigate_target` | `simple_offboard` | dynamic, in `/tf`, only while `/navigate` is active | Current target of the active navigation |
| `aruco_map → marker_<id>` | `aruco_detect.py` (`send_tf=true`) | dynamic, in `/tf`, only when the marker is visible | Per-frame ArUco solve |

## Static TF specifics

`static_transform_publisher` arguments are in the order `x y z roll pitch yaw parent child`.

### `main_camera_frame`

```
x = 0.05            (5 cm forward of base_link)
y = 0
z = -0.07           (7 cm below base_link)
roll  = -π/2        (-1.5707963)
pitch = 0
yaw   = π           (3.1415926)
parent='base_link', child='main_camera_optical'
```

Interpretation: the main (downward) camera optical frame is oriented per the ROS optical-frame convention (Z forward out of the lens, X right, Y down) but **looking down** at the floor.

- `roll = -π/2` rotates the camera so its Z-axis points along the drone's −Z (toward the ground).
- `yaw = π` then rotates the image so image-X corresponds to the drone's −Y and image-Y to the drone's −X.

The 5 cm forward / 7 cm below offset reflects the physical mounting on the airframe.

### `second_camera_frame`

```
x = 0.05            (5 cm forward of base_link)
y = 0
z = 0.05            (5 cm above base_link)
roll  = -π/2
pitch = 0
yaw   = 0
parent='base_link', child='second_camera_optical'
```

The forward-facing camera differs from main in two ways:

- `z = +0.05` instead of `-0.07` (above base_link, not below).
- `yaw = 0` instead of `π` — the camera is looking forward, not down.

`roll = -π/2` is the same convention as main: it rotates the optical frame to point along the drone's body axis (in this case, +X = forward).

## Why `Time(0,0,RCL_ROS_TIME)` for lookups

This is the single most important runtime rule when working with TF on this system.

```cpp
// C++ — simple_offboard, aruco_detect (C++ variant), etc.
auto tf = tf_buffer_.lookupTransform(
    target_frame, source_frame,
    rclcpp::Time(0, 0, RCL_ROS_TIME),   // ← time=0 means "use the most recent"
    std::chrono::milliseconds(50));     // ← buffer-wait timeout
```

```python
# Python — vpe_fix, drone.py, classroom scripts
from rclpy.time import Time
tf_buffer.lookup_transform('map', 'base_link', Time())   # Time() with no args == time 0
```

### Why not `now()`?

`tf2_ros::Buffer::lookupTransform(target, source, t)` interpolates the chain at `t`. If `t` is later than the most recent transform's stamp, TF2 has to extrapolate, and **TF2 refuses to extrapolate into the future**:

```
tf2::ExtrapolationException:
    Lookup would require extrapolation into the future. Requested time
    2026-05-22T08:30:12.345 but the latest data is at time 2026-05-22T08:30:12.342.
```

MAVROS publishes pose ~3–5 ms after it samples it. So `lookup(now())` is essentially guaranteed to fail in steady state.

`Time(0, 0, RCL_ROS_TIME)` says "use the latest available transform". This always succeeds (as long as the chain has at least one sample).

Use it everywhere. If you see `extrapolation into the future` in a log, the offending code is using `now()` somewhere.

## Inspecting at runtime

### List the static TFs

```bash
ros2 topic echo /tf_static --qos-durability transient_local --once
```

Sample output (one of the two frames captured):

```yaml
transforms:
- header:
    stamp: { sec: 12345, nanosec: 67890 }
    frame_id: base_link
  child_frame_id: second_camera_optical
  transform:
    translation: { x: 0.05, y: 0.0, z: 0.05 }
    rotation:    { x: 0.0,  y: 0.0, z: -0.7071068, w: 0.7071068 }   # yaw=-π/2
```

### Watch a specific edge live

```bash
ros2 run tf2_ros tf2_echo map base_link
ros2 run tf2_ros tf2_echo base_link body
ros2 run tf2_ros tf2_echo aruco_map marker_0      # only when marker 0 is visible
```

`tf2_echo` prints at 1 Hz by default. It uses `Time(0)` internally so it works on whatever the chain has.

### Render the whole tree to a PDF

```bash
ros2 run tf2_tools view_frames -o /tmp/frames
# produces /tmp/frames.pdf
sshpass -p lb scp lb@<drone-ip>:/tmp/frames.pdf .
```

Useful when bringing up a new drone or diagnosing a missing edge.

### Dynamic edges only

```bash
ros2 topic echo /tf
```

In the live snapshot (drone hovering with vpe active, no `/navigate`):

```
frame_id=map          child=base_link        # MAVROS, ~50 Hz
frame_id=base_link    child=body             # simple_offboard, 50 Hz
frame_id=aruco_map    child=0                # only while ArUco marker 0 visible
```

## The `body` frame: yaw-only rotation

`body` is the drone's frame *without* roll and pitch. Its translation matches `base_link`, but its orientation is just the yaw of `base_link`. It is published by `simple_offboard` inside the 50 Hz setpoint timer.

Why this exists: pilots and instructors think in "forward / left / up" relative to where the drone is *pointing*, not relative to the tilted airframe. When you ask the drone to "fly 1 m forward", you almost always mean "1 m forward in horizontal plane, ignoring the current pitch". The `body` frame gives you that:

```python
import drone
# Fly 1 m forward, current heading
drone.navigate_wait(x=1, y=0, z=1.2, frame_id='body')
```

If you used `frame_id='base_link'` instead and the drone happened to be pitched 10° forward, the request would have a +Z component because base_link's X-axis is tilted up. `body` removes that.

`body` is yaw-only and instantaneous — it tracks the *current* yaw at the moment the setpoint is published. It is **not** a heading-stabilised frame; if the drone yaws during the maneuver, the meaning of "forward" follows.

## The `navigate_target` frame

While `/navigate` is active, `simple_offboard` publishes `map → navigate_target` with the *current* setpoint along the trajectory. This is the same point that gets sent to PX4 in the `PositionTarget` message.

Useful for:

- Visualisation in RViz or the web UI (the cyan crosshair you see is `navigate_target`).
- Telemetry overlays that want to show "current target" vs. "current pose".
- Debugging — if `navigate_target` jumps or sits still while the drone reaches it, the trajectory generator is doing the right thing; if it sits still and the drone *doesn't* move, the setpoint is not getting through to PX4.

It disappears (stops being published) when `/navigate` completes or `/release` is called.

## ArUco TF subtree

When `aruco_detect.py` is running with `send_tf: True` (the default in `aruco.launch.py`), it publishes one TF per visible marker:

```
aruco_map → 0      (id 0 — the origin marker, 19 cm)
aruco_map → 1      (id 1, 29 cm)
...
```

`aruco_map` itself is a free-floating anchor frame for the ArUco map — it is **not** linked to `map` via a static TF. The coupling between the two trees happens through the vision-pose pipeline:

1. `aruco_detect` computes the drone's pose in `aruco_map` from the visible markers.
2. It publishes that as `/aruco_map/pose` (PoseWithCovarianceStamped).
3. `vpe_fix` forwards to `/mavros/mavros/pose_cov`.
4. MAVROS vision_pose feeds PX4.
5. PX4 EKF2 fuses; MAVROS publishes the result as `map → base_link`.

So `map` and `aruco_map` track each other in steady state, but only through EKF2 — not via TF.

If you need the drone's pose "in ArUco coordinates" directly (e.g. for a classroom exercise about coordinate frames), the simplest way is:

```python
# In a Python node with a tf2 buffer
tf = tf_buffer.lookup_transform('aruco_map', 'base_link', Time())
# Note: this only works while a marker is visible AND vpe_fix is active.
```

## Common issues

| Symptom | Cause | Fix |
|---|---|---|
| `lookup would require extrapolation into the future` | Used `now()` for lookup | Use `Time(0, 0, RCL_ROS_TIME)` |
| `lookup would require extrapolation into the past` | TF buffer too small or data flow stopped | Increase buffer (`Buffer(cache_time=Duration(seconds=5))`) or check publisher |
| `frame X does not exist` | A static publisher is dead — `bumblebee.service` not started, or one of the two camera_frame nodes crashed | `ros2 node list \| grep frame` to check |
| `map → base_link` not published | MAVROS `tf.send: true` not effective | See [MAVROS-Integration § tf.send](MAVROS-Integration.md#tfsend-true-and-why-it-must-live-under-mavrosmavros) |
| `body` orientation looks wrong | Expected: `body` is yaw-only — pitch and roll are *only* in `base_link`. Use `base_link` if you need full attitude. |
| ArUco TFs flicker | Marker is at the edge of detection; the publisher only emits when the marker is visible — flicker reflects detection, not a bug |
| `/navigate_target` not published | `/navigate` is not currently active or has completed |

## Quick reference

```bash
# Visualise the full tree
ros2 run tf2_tools view_frames -o /tmp/frames

# Watch one edge
ros2 run tf2_ros tf2_echo <parent> <child>

# Echo dynamic edges
ros2 topic echo /tf

# Echo static edges
ros2 topic echo /tf_static --qos-durability transient_local --once
```


---

**See also**: [Home](Home.md) · [Repository on GitHub](https://github.com/futureLabKezad/bumblebee-students)

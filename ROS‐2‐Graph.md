# ROS 2 Graph

This is a live snapshot of the ROS 2 graph that runs on drone .3 (`<drone-ip>`) once `bumblebee.service` has been up for 30 s or more. It corresponds to what you see from `ros2 node list`, `ros2 topic list`, and `ros2 service list`.

**One graph per drone (since SD image 1.0.1).** Every drone runs the same node and topic names, so each drone gets its own `ROS_DOMAIN_ID` (1–101, derived from its wlan0 MAC by `scripts/ros_domain.py`; if another drone on the Wi-Fi already advertises the same domain, the drone that notices moves to a free one). Drones on one Wi-Fi therefore never see — or call — each other's topics and services. The domain is in `/etc/bumblebee/ros.env` on the drone, in the Bonjour TXT field `ros_domain`, and printed by `drone/tools/check_drone.sh`. The drone's SSH shell already has it; on a laptop, `export ROS_DOMAIN_ID=<n>` first — see [Visualization-rviz-rqt](Visualization‐rviz‐rqt). All drone services use Fast DDS over UDP (`FASTDDS_BUILTIN_TRANSPORTS=UDPv4`), with the ROS default discovery range.

Related:
- [System-Architecture](System‐Architecture) — high-level picture
- [Launch-Pipeline](Launch‐Pipeline) — what starts everything
- [MAVROS-Integration](MAVROS‐Integration) — why some topics live under `/mavros/mavros/`
- [Vision-Pose-Pipeline](Vision‐Pose‐Pipeline) — the ArUco → VPE flow

## Node inventory (22 unique nodes)

```
/mavros                              MAVROS main node (state, battery, set_mode)
/mavros/mavros                       MAVROS plugin container (pose, arming, set, ...)
/simple_offboard                     C++ flight core
/main_camera                         v4l2_camera (downward)
/main_camera/main_camera_fix         camera_fix.py (YUYV → RGB, 10 Hz)
/main_camera/main_camera_markers     C++ marker overlay on video
/second_camera                       v4l2_camera (forward)
/second_camera/second_camera_fix     camera_fix.py
/aruco_detect                        Python ArUco detector + 7-marker map
/aruco_map                           virtual; lives inside aruco_detect (publishes /aruco_map/* topics)
/vpe_fix                             vpe_fix.py — vision-pose publisher (logical name vpe_publisher)
/set_params                          set_params.py — PX4 parameter loader (exits after ~30 s)
/qos_relay                           BEST_EFFORT → RELIABLE bridge for rosbridge
/bumblebee_unified_controller        from bumblebee_bridge — manual-mode controller
/rosbridge_websocket                 rosbridge :9090
/rosapi                              rosbridge helper
/tf2_web_republisher                 TF → WebSocket for the web UI
/servo_rc                            RC CH9 → I2C 0x30 (gripper servo)
/wheel_rc                            RC CH7 → I2C 0x30 (wheel motor)
/ros_mjpeg_server                    HTTP MJPEG :8080
/main_camera_frame                   static TF base_link → main_camera_optical
/second_camera_frame                 static TF base_link → second_camera_optical
```

**Plugin-loader duplicates** are normal artefacts of MAVROS 2.x — `ros2 node list` shows `/mavros/mavros` 11 times (one per plugin in the allowlist) and `/mavros` 3 times. The actual count of unique processes is 22 nodes from ~18 executables.

`ros2 node info /mavros/mavros` may print `WARN: more than one node with the same name found` — this is a cosmetic plugin-loader glitch, not a bug. The information returned is correct.

Outside the launch file, `notify-manager` and `wifi-manager` also join this graph through `drone.py` (node name `/flight`, the same name every `drone.py` script uses) — they need it for buzzer tunes and telemetry.

## Key topics

The truncated list — there are ~140 topics total, the table covers the ones that matter for understanding control flow and writing scripts.

| Topic | Type | Hz (measured) | QoS |
|---|---|---|---|
| `/mavros/state` | `mavros_msgs/State` | 1 Hz | **RELIABLE + TRANSIENT_LOCAL** depth 1 |
| `/mavros/mavros/pose` | `geometry_msgs/PoseStamped` | 50 Hz | **BEST_EFFORT** (`SensorDataQoS()`) |
| `/mavros/mavros/velocity_body` | `geometry_msgs/TwistStamped` | 50 Hz | BEST_EFFORT |
| `/mavros/mavros/data` | `sensor_msgs/Imu` | 50 Hz | BEST_EFFORT |
| `/mavros/mavros/data_raw` | `sensor_msgs/Imu` | 50 Hz | BEST_EFFORT |
| `/mavros/mavros/odom` | `nav_msgs/Odometry` | 30 Hz | BEST_EFFORT |
| `/mavros/mavros/pose_cov` | `geometry_msgs/PoseWithCovarianceStamped` | **30 Hz** (set by vpe_fix) | RELIABLE depth 1 |
| `/mavros/battery` | `sensor_msgs/BatteryState` | 1 Hz (no real data: PX4 battery measurement is off, `BAT1_SOURCE = -1`) | BEST_EFFORT |
| `/mavros/extended_state` | `mavros_msgs/ExtendedState` | 1 Hz | BEST_EFFORT |
| `/mavros/setpoint_raw/local` | `mavros_msgs/PositionTarget` | 50 Hz | RELIABLE (pub by `simple_offboard`) |
| `/mavros/setpoint_raw/attitude` | `mavros_msgs/AttitudeTarget` | 50 Hz when in attitude mode | RELIABLE |
| `/main_camera/image_raw_yuv` | `sensor_msgs/Image` | 50 Hz (raw) | BEST_EFFORT |
| `/main_camera/image_raw` | `sensor_msgs/Image` | **10 Hz** (after camera_fix) | RELIABLE |
| `/main_camera/camera_info` | `sensor_msgs/CameraInfo` | 10 Hz | RELIABLE |
| `/main_camera/camera_markers` | `sensor_msgs/Image` | 10 Hz (debug overlay) | RELIABLE |
| `/second_camera/image_raw` | `sensor_msgs/Image` | 10 Hz | RELIABLE |
| `/aruco_detect/markers` | `aruco_pose/MarkerArray` | ~10 Hz when markers visible, only while armed or in OFFBOARD¹ | RELIABLE |
| `/aruco_detect/debug` | `sensor_msgs/Image` | 10 Hz when active | RELIABLE |
| `/aruco_map/pose` | `geometry_msgs/PoseWithCovarianceStamped` | ~10 Hz (armed or OFFBOARD¹) | RELIABLE |
| `/aruco_map/map` | `aruco_pose/MarkerArray` | once (static) | RELIABLE |
| `/state` | `bumblebee/State` | 50 Hz | RELIABLE (pub by `simple_offboard`) |
| `/tf` | `tf2_msgs/TFMessage` | variable | RELIABLE volatile |
| `/tf_static` | `tf2_msgs/TFMessage` | set-and-hold | RELIABLE **TRANSIENT_LOCAL** |
| `/diagnostics` | `diagnostic_msgs/DiagnosticArray` | 1 Hz | RELIABLE |

¹ `aruco_detect` only subscribes to the camera while the drone is armed or in OFFBOARD (`gate_by_flight_state`, default on), to save CPU. On the ground, disarmed, the ArUco topics and the ArUco map picture stay silent — that is expected.

### QoS rules you cannot ignore

These three QoS quirks are the most common cause of "I subscribed but nothing came in":

1. **`/mavros/state` requires `TRANSIENT_LOCAL`**. State publishes at 1 Hz — late joiners need the durable last message. If you subscribe with default RELIABLE-only QoS, you will see *one* message after the next state change (at most) and otherwise nothing.
2. **Sensor topics under `/mavros/mavros/...` are BEST_EFFORT**. Subscribe with `rclcpp::SensorDataQoS()` in C++ or `QoSPresetProfiles.SENSOR_DATA.value` in Python. A default RELIABLE subscription gets zero messages.
3. **`/tf_static` must be subscribed with TRANSIENT_LOCAL**. The default `tf2_ros` listener does this for you; if you manually echo it, use `ros2 topic echo /tf_static --qos-durability transient_local --once`.

See [MAVROS-Integration § QoS](MAVROS‐Integration#qos-rules-you-cannot-ignore) for the why.

## Services

### Flight services (from `simple_offboard`)

All defined in `bumblebee/srv/*.srv` (or `std_srvs` where noted).

| Service | Type | Purpose |
|---|---|---|
| `/get_telemetry` | `bumblebee/srv/GetTelemetry` | One-shot telemetry snapshot in a given frame |
| `/navigate` | `bumblebee/srv/Navigate` | Fly to target (x,y,z,yaw,speed) in `frame_id` |
| `/navigate_global` | `bumblebee/srv/NavigateGlobal` | Same, but using lat/lon (GeographicLib) |
| `/land` | `std_srvs/Trigger` | Switch PX4 to `AUTO.LAND` |
| `/release` | `std_srvs/Trigger` | Stop publishing setpoints (PX4 will drop OFFBOARD) |
| `/set_position` | `bumblebee/srv/SetPosition` | One-shot setpoint, no trajectory |
| `/set_velocity` | `bumblebee/srv/SetVelocity` | Velocity setpoint |
| `/set_attitude` | `bumblebee/srv/SetAttitude` | Attitude (roll/pitch/yaw) setpoint |
| `/set_rates` | `bumblebee/srv/SetRates` | Angular-rate setpoint |
| `/set_yaw` | `bumblebee/srv/SetYaw` | Yaw-only |
| `/set_yaw_rate` | `bumblebee/srv/SetYawRate` | Yaw-rate-only |
| `/set_altitude` | `bumblebee/srv/SetAltitude` | Altitude-hold mode |

### MAVROS services (the ones you actually call)

| Service | Type | Purpose |
|---|---|---|
| `/mavros/set_mode` | `mavros_msgs/SetMode` | Change PX4 flight mode (`"OFFBOARD"`, `"AUTO.LAND"`, …) |
| `/mavros/mavros/arming` | `mavros_msgs/CommandBool` | Arm/disarm |
| `/mavros/mavros/set` | `mavros_msgs/ParamSetV2` | **The** way to write PX4 parameters in MAVROS 2.x |
| `/mavros/mavros/command` | `mavros_msgs/CommandLong` | Send any MAV_CMD (e.g. `SET_MESSAGE_INTERVAL`) |
| `/mavros/mavros/command_int` | `mavros_msgs/CommandInt` | Same as above with INT semantics |
| `/mavros/mavros/land` | `mavros_msgs/CommandTOL` | Wraps MAV_CMD_NAV_LAND |
| `/mavros/add_endpoint`, `/mavros/del_endpoint` | `mavros_msgs/EndpointAdd/Del` | Dynamic MAVLink endpoints |

`/mavros/param/set` does **not** exist in MAVROS 2 — that's the ROS 1 name. The current name is `/mavros/mavros/set`. See [MAVROS-Integration § PX4 parameters](MAVROS‐Integration#px4-parameter-writes).

## Topics with non-default QoS — the cheat table

| Topic | Publisher | Why non-default |
|---|---|---|
| `/mavros/state` | `/mavros` | TRANSIENT_LOCAL so late subscribers get the current armed/mode/connection without waiting up to 1 s |
| `/mavros/mavros/pose` | `/mavros/mavros` (`local_position` plugin) | BEST_EFFORT — sensor data, dropped frames are fine |
| `/mavros/mavros/velocity_body` | same | BEST_EFFORT |
| `/mavros/mavros/data` | same (`imu` plugin) | BEST_EFFORT — 50 Hz IMU |
| `/mavros/mavros/pose_cov` | `vpe_fix.py` | RELIABLE — we want PX4 to actually receive each VPE sample |
| `/main_camera/image_raw_yuv` | `/main_camera` | BEST_EFFORT — `v4l2_camera` default for sensor frames |
| `/main_camera/image_raw` | `camera_fix.py` | RELIABLE — `image_transport` sync requires this |
| `/aruco_detect/markers` | `aruco_detect.py` | RELIABLE — control plane, not video |
| `/aruco_map/pose` | `aruco_detect.py` | RELIABLE — VPE input must not drop |
| `/tf` | various | RELIABLE volatile |
| `/tf_static` | `static_transform_publisher` × 2 | RELIABLE **TRANSIENT_LOCAL** |
| `/state` | `simple_offboard` | RELIABLE |

The whole reason `/qos_relay` exists is that rosbridge cannot bridge BEST_EFFORT topics to its WebSocket clients. `qos_relay.py` subscribes to selected BEST_EFFORT topics and republishes them as RELIABLE, e.g. for the web UI to read `/mavros/mavros/pose`.

## Closed-loop quirk: `/mavros/local_position/pose`

You will see both `/mavros/local_position/pose` *and* `/mavros/mavros/pose` in `ros2 topic list`. They carry the same data — the MAVROS local_position plugin publishes its real output to `/mavros/mavros/pose` (BEST_EFFORT, the canonical topic in MAVROS 2), and then re-publishes a RELIABLE copy under the legacy ROS-1 name `/mavros/local_position/pose` for backward compatibility.

For new code, subscribe to `/mavros/mavros/pose` with `SensorDataQoS()`. The legacy alias is only there to make old code work without remappings — which is exactly what `simple_offboard` uses (see [Simple-Offboard § subscriptions](Simple‐Offboard#subscriptions-with-custom-qos)).

## How to inspect at runtime

```bash
ssh lb@<drone-ip>                   # or ssh lb@bumblebee-xxxx.local
                                    # the shell already has this drone's ROS_DOMAIN_ID
# What is alive?
ros2 node list

# Per-node detail (publishers, subscriptions, services)
ros2 node info /simple_offboard

# Topic discovery
ros2 topic list -t                  # with types
ros2 topic info /mavros/state -v    # QoS info

# Measure publish rate
ros2 topic hz /mavros/mavros/pose

# Measure inter-process bandwidth
ros2 topic bw /main_camera/image_raw

# Echo with explicit QoS (for transient_local topics)
ros2 topic echo /mavros/state --qos-durability transient_local --once
ros2 topic echo /tf_static     --qos-durability transient_local --once

# Service list / type
ros2 service list
ros2 service type /navigate

# Call a service from the shell
ros2 service call /get_telemetry bumblebee/srv/GetTelemetry "{frame_id: 'map'}"

# Watch params for a node
ros2 param list /mavros
ros2 param list /mavros/mavros      # different node!
```

### Common gotcha: `ros2 topic hz` on TRANSIENT_LOCAL

`ros2 topic hz /mavros/state` may print `No new messages received` for 5 s and then start counting. The default rclcpp listener used by `ros2 topic hz` uses `BEST_EFFORT` if not told otherwise, which mismatches `RELIABLE + TRANSIENT_LOCAL`. Workaround:

```bash
ros2 topic hz /mavros/state --qos-reliability reliable --qos-durability transient_local
```

For BEST_EFFORT sensor topics:

```bash
ros2 topic hz /mavros/mavros/pose --qos-reliability best_effort
```

## TF subgraph (for completeness)

See [TF-Frames](TF‐Frames) for the full coverage. Quick recap of the live tree:

<img width="1860" height="846" alt="Image Jun 1, 2026 at 11_46_34 AM" src="https://github.com/user-attachments/assets/619c2334-af28-46eb-b288-70f41ec1a114" />


`map → base_link` is published by MAVROS when `tf.send: true` in `mavros_params.yaml`. Without that, the rest of the tree is orphaned.

**Related**: [System Architecture](System‐Architecture) · [Launch Pipeline](Launch‐Pipeline) · [MAVROS Integration](MAVROS‐Integration) · [Visualization rviz rqt](Visualization‐rviz‐rqt)

---

◀ **Previous**: [Launch Pipeline](Launch‐Pipeline) · **Up**: [Home](Home) · **Next**: [Simple Offboard](Simple‐Offboard) ▶

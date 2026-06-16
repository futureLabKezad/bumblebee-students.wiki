# Visualization (rviz, rqt)

You can inspect the live ROS 2 graph, TF tree, and camera streams in three ways:

| Method | Where it runs | Requires |
|---|---|---|
| Command-line `ros2` tools | On the drone via SSH | Nothing extra |
| `rviz2` / `rqt` GUIs | On your workstation | ROS 2 Jazzy installed locally and on the same Wi-Fi |
| Browser via `rosbridge` + MJPEG | Any browser | Drone is reachable at `<drone-ip>` |

See also: [Video Stream](Video-Stream.md) for the simplest browser path, [TF Frames](TF-Frames.md) for the frame tree explained.

## Method 1 — command line on the drone

SSH in: `ssh lb@<drone-ip>` (password `lb`).

### Topic inventory

```bash
ros2 topic list                                          # every topic on the bus
ros2 topic list | grep camera                            # only camera topics
ros2 topic hz /main_camera/image_raw                     # publish rate (~10 Hz)
ros2 topic hz /mavros/mavros/pose_cov                    # VPE rate (~30 Hz when disarmed or OFFBOARD)
ros2 topic info /aruco_detect/markers                    # publisher count, QoS, type
ros2 topic echo /aruco_detect/markers --once             # one snapshot
ros2 topic echo /mavros/state --once                     # mode, armed, connected
```

### Nodes and parameters

```bash
ros2 node list
ros2 node info /mavros/mavros                            # plugin container
ros2 node info /simple_offboard
ros2 param list /mavros/mavros | grep -i ekf2            # EKF2_* parameters
ros2 param get /mavros/mavros EKF2_EV_CTRL               # is vision fusion on?
```

### Services

```bash
ros2 service list
ros2 service call /get_telemetry bumblebee/srv/GetTelemetry "{frame_id: 'map'}"
ros2 service call /land std_srvs/srv/Trigger
```

### TF tree

```bash
ros2 run tf2_ros tf2_echo map base_link                  # is the drone localised?
ros2 run tf2_ros tf2_echo base_link main_camera_optical  # static camera mount
ros2 run tf2_ros tf2_echo aruco_map marker_0             # one visible marker

ros2 topic echo /tf --once                                # one /tf message
ros2 topic echo /tf_static --once                         # static transforms

ros2 run tf2_tools view_frames                            # writes frames.pdf to cwd
```

Expected frames when the drone is localised and looking at marker 0:

| Parent | Child | Source |
|---|---|---|
| `map` | `base_link` | MAVROS `local_position` plugin (requires `tf.send: true`) |
| `base_link` | `body` | `simple_offboard` (yaw-only) |
| `base_link` | `main_camera_optical` | `tf2_ros static_transform_publisher` |
| `base_link` | `second_camera_optical` | `tf2_ros static_transform_publisher` |
| `aruco_map` | `marker_0` | `aruco_detect.py` (`send_tf: True`) |
| `map` | `navigate_target` | `simple_offboard` while `/navigate` is active |

## Method 2 — rviz2 / rqt from your workstation

You need ROS 2 Jazzy installed locally and your workstation on the **same Wi-Fi network** as the drone (lab default: iPhone hotspot in the `172.20.10.0/28` subnet).

### Environment

The drone uses CycloneDDS as its RMW. Match it on your workstation:

```bash
export ROS_DOMAIN_ID=0                                   # default — matches the drone
export RMW_IMPLEMENTATION=rmw_cyclonedds_cpp
```

To make it permanent, add those two lines to `~/.zshrc`.

Verify discovery works:

```bash
ros2 node list
ros2 topic list
```

You should see `/mavros/mavros`, `/main_camera/image_raw`, `/aruco_detect/markers`, etc. If the lists are empty, see Common Errors below.

### rviz2

```bash
rviz2
```

Configure once:

| Display | Settings |
|---|---|
| Global Options → Fixed Frame | `map` |
| Add → TF | check this — shows the entire frame tree as axes |
| Add → Image | Topic: `/main_camera/image_raw` |
| Add → Image | Topic: `/aruco_detect/debug` (corners drawn) |
| Add → MarkerArray | Topic: `/aruco_detect/markers` (per-marker poses) |
| Add → Pose | Topic: `/aruco_map/pose` |
| Add → Pose | Topic: `/mavros/local_position/pose` (drone position) |

Save the configuration via **File → Save Config** so you don't reconfigure every session.

### rqt suite

```bash
rqt_graph                                                # interactive node/topic graph
ros2 run rqt_image_view rqt_image_view                   # cycle through camera topics
ros2 run rqt_plot rqt_plot                                # plot any scalar over time
ros2 run rqt_topic rqt_topic                              # browse topic contents
```

`rqt_graph` is the fastest way to see "is `aruco_detect.py` actually connected to `camera_fix.py`?".

## Method 3 — browser via rosbridge

Rosbridge runs as part of `bumblebee.launch.py` on port `9090` and accepts WebSocket connections from any modern browser:

```
ws://<drone-ip>:9090
```

Pair it with `roslibjs` to build dashboards — that is exactly what the drone's web GCS does.

For "I just want to see the camera", the MJPEG server on port `8080` is simpler — no JavaScript needed:

| Stream | URL |
|---|---|
| Main camera | `http://<drone-ip>:8080/stream?topic=/main_camera/image_raw` |
| ArUco overlay | `http://<drone-ip>:8080/stream?topic=/aruco_detect/debug` |
| Second camera | `http://<drone-ip>:8080/stream?topic=/second_camera/image_raw` |

See [Video Stream](Video-Stream.md) for the full list of endpoints.

## Common Errors

| Symptom | Diagnosis | Fix |
|---|---|---|
| `rviz2` shows "No TF data" | Workstation and drone are not discovering each other | Confirm both have `ROS_DOMAIN_ID=0` and `RMW_IMPLEMENTATION=rmw_cyclonedds_cpp`. Confirm both can ping each other. |
| `ros2 node list` is empty on your workstation | Wi-Fi mismatch — your workstation is on a different network from the drone | `ifconfig` on your workstation, confirm your workstation IP is on the same subnet as the drone |
| `ros2 node list` is empty on your workstation, IPs are fine | macOS firewall is blocking UDP discovery | System Settings → Network → Firewall → allow `python3` and `ros2` |
| `ros2 topic hz /main_camera/image_raw` reports 0 Hz | `camera_fix.py` is dead, or you're on the wrong network | On the drone: `ros2 node list \| grep camera_fix`. On your workstation: confirm domain + RMW. |
| `ros2 run tf2_ros tf2_echo map base_link` says "Could not find a transform" | EKF2 has not yet converged on a position, or `tf.send` is off | Make sure `vpe_fix` is publishing — `ros2 topic hz /mavros/mavros/pose_cov`. See [MAVROS Integration](MAVROS-Integration.md) for `tf.send: true`. |
| `view_frames` writes an empty PDF | Same as above — no TF data flowing | Wait until the drone is localised on at least one marker |
| `rqt_graph` shows duplicate `/mavros` nodes | MAVROS 2.x runs as two ROS nodes inside one process (`/mavros` + `/mavros/mavros`) | Expected — see [MAVROS Integration](MAVROS-Integration.md) |
| Image displays in rviz are extremely slow | rviz is decoding 10 Hz RGB over Wi-Fi — fine | Use the MJPEG browser stream for low-latency visual; rviz for TF + 3D plot |
| `ros2 daemon stop` doesn't help | macOS sometimes keeps an old domain. Stale router cache. | `ros2 daemon stop && ros2 daemon start && ros2 node list` |

## Quick reference — every visualisation command

```bash
# On the drone
ros2 topic list
ros2 topic hz /main_camera/image_raw
ros2 topic echo /aruco_detect/markers --once
ros2 run tf2_ros tf2_echo map base_link
ros2 run tf2_tools view_frames -o /tmp/frames

# On your workstation (with ROS 2 Jazzy installed, matching domain + RMW)
rviz2
rqt_graph
ros2 run rqt_image_view rqt_image_view

# Browser
http://<drone-ip>:8080/stream?topic=/main_camera/image_raw
http://<drone-ip>:8080/stream?topic=/aruco_detect/debug
ws://<drone-ip>:9090                                    # rosbridge
```

**Related**: [ROS 2 Graph](ROS-2-Graph.md) · [TF Frames](TF-Frames.md) · [Logs](Logs.md) · [Camera](Camera.md)

---

◀ **Previous**: [Code Examples](Code-Examples.md) · **Up**: [Home](Home.md) · **Next**: [Simulator](Simulator.md) ▶

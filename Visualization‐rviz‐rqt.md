# Visualization (rviz, rqt)

You can inspect the live ROS 2 graph, TF tree, and camera streams in three ways:

| Method | Where it runs | Requires |
|---|---|---|
| Command-line `ros2` tools | On the drone via SSH | Nothing extra |
| `rviz2` / `rqt` GUIs | On your workstation | ROS 2 Jazzy installed locally, on the same Wi-Fi, **and `ROS_DOMAIN_ID` set to the drone's domain** |
| Browser via `rosbridge` + MJPEG | Any browser | Drone is reachable at `<drone-ip>` (no ROS settings needed) |

See also: [Video Stream](Video‐Stream) for the simplest browser path, [TF Frames](TF‐Frames) for the frame tree explained.

## Method 1 — command line on the drone

SSH in: `ssh lb@<drone-ip>` or `ssh lb@bumblebee-xxxx.local` (password `lb`; `xxxx` = last 4 hex digits of the drone's wlan0 MAC, as in its name `Bumblebee-XXXX`). The SSH shell already has this drone's `ROS_DOMAIN_ID`, so `ros2` commands see this drone's nodes only.

> ArUco detection runs only while the drone is **armed or in OFFBOARD** (`aruco_detect` parameter `gate_by_flight_state`). On the ground, disarmed, `/aruco_detect/*`, `/aruco_map/pose`, the ArUco map picture and the `marker_*` TF frames stay silent — `--once` commands on them just wait. That is expected.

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

You need ROS 2 Jazzy installed locally and your workstation on the **same Wi-Fi network** as the drone (lab default: iPhone hotspot in the `172.20.10.0/28` subnet; the drone's own hotspot `Bumblebee-XXXX`, drone at `10.42.0.1`, works too).

### Environment

Since SD image 1.0.1 **every drone has its own ROS 2 domain** (`ROS_DOMAIN_ID` 1–101, derived from its MAC), so several drones on one Wi-Fi never see each other's topics. Your workstation must use the domain of the drone you want to look at:

```bash
export ROS_DOMAIN_ID=<n>                                 # this drone's domain — NOT the default 0
unset RMW_IMPLEMENTATION                                 # the drone uses Jazzy's default RMW, Fast DDS (rmw_fastrtps_cpp)
```

Where to find `<n>`:

| Where | How |
|---|---|
| On the drone | `cat /etc/bumblebee/ros.env` (the line `ROS_DOMAIN_ID=<n>`; the file even says `rviz/rqt on a laptop: export ROS_DOMAIN_ID=<n>`), or `echo $ROS_DOMAIN_ID` in an SSH shell |
| Bonjour | TXT field `ros_domain` of the drone's `_bumblebee._tcp` record — macOS: `dns-sd -L bumblebee-xxxx _bumblebee._tcp`; Linux: `avahi-browse -rt _bumblebee._tcp` |
| Health report | `drone/tools/check_drone.sh` prints `ROS 2 domain: <n>  (laptop rviz: export ROS_DOMAIN_ID=<n>)` |

The domain is remembered from boot to boot. It changes only if another drone on the same Wi-Fi already used it — then the drone that notices the clash moves to a free one (checked every minute) — so if your workstation suddenly sees nothing, look it up again. Set it per terminal rather than in `~/.zshrc` when you work with several drones.

Discovery uses the ROS default range (`SUBNET`). Do not set `ROS_AUTOMATIC_DISCOVERY_RANGE=LOCALHOST` (or the older `ROS_LOCALHOST_ONLY=1`) on the workstation, or it will only see itself. If your shell is set up for the [Simulator](Simulator), it probably exports `RMW_IMPLEMENTATION=rmw_cyclonedds_cpp` — use a fresh terminal for the real drone.

> *Before 1.0.1* this page said the drone used CycloneDDS on domain `0`. Drones on 1.0.1 use Fast DDS (over UDP) and their own domain; `ROS_DOMAIN_ID=0` sees nothing.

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

Rosbridge runs as part of `bumblebee.launch.py` on port `9090` and accepts WebSocket connections from any modern browser (it runs on the drone, inside the drone's domain, so no `ROS_DOMAIN_ID` is needed on your side):

```
ws://<drone-ip>:9090
```

Pair it with `roslibjs` to build dashboards — that is exactly what the drone's web GCS does.

For "I just want to see the camera", the MJPEG server on port `8080` is simpler — no JavaScript needed:

| Stream | URL |
|---|---|
| Main camera | `http://<drone-ip>:8080/stream?topic=/main_camera/image_raw` |
| ArUco overlay (only while armed or in OFFBOARD) | `http://<drone-ip>:8080/stream?topic=/aruco_detect/debug` |
| Second camera | `http://<drone-ip>:8080/stream?topic=/second_camera/image_raw` |

See [Video Stream](Video‐Stream) for the full list of endpoints.

## Common Errors

| Symptom | Diagnosis | Fix |
|---|---|---|
| `rviz2` shows "No TF data" | Workstation and drone are not discovering each other | Confirm your `ROS_DOMAIN_ID` is the drone's (`cat /etc/bumblebee/ros.env` on the drone) and `RMW_IMPLEMENTATION` is unset (Fast DDS). Confirm both can ping each other. |
| `ros2 node list` is empty on your workstation, Wi-Fi is fine | Wrong `ROS_DOMAIN_ID` — still `0`, or the drone moved to another domain after a clash | Look the domain up again (table above) and `export ROS_DOMAIN_ID=<n>`; then `ros2 daemon stop` |
| You see another drone's nodes | Your `ROS_DOMAIN_ID` belongs to a different drone | Use the domain of the drone you mean — each drone has its own |
| `ros2 node list` is empty on your workstation | Wi-Fi mismatch — your workstation is on a different network from the drone | `ifconfig` on your workstation, confirm your workstation IP is on the same subnet as the drone |
| `ros2 node list` is empty on your workstation, IPs are fine | macOS firewall is blocking UDP discovery | System Settings → Network → Firewall → allow `python3` and `ros2` |
| `ros2 topic hz /main_camera/image_raw` reports 0 Hz | `camera_fix.py` is dead, or you're on the wrong network | On the drone: `ros2 node list \| grep camera_fix`. On your workstation: confirm domain + RMW. |
| `/aruco_detect/markers` or the ArUco overlay is silent, camera is fine | Drone is disarmed and not in OFFBOARD — ArUco detection is idle by design | Expected on the ground; it starts when the drone arms or enters OFFBOARD |
| `ros2 run tf2_ros tf2_echo map base_link` says "Could not find a transform" | EKF2 has not yet converged on a position, or `tf.send` is off | Make sure `vpe_fix` is publishing — `ros2 topic hz /mavros/mavros/pose_cov`. See [MAVROS Integration](MAVROS‐Integration) for `tf.send: true`. |
| `view_frames` writes an empty PDF | Same as above — no TF data flowing | Wait until the drone is localised on at least one marker |
| `rqt_graph` shows duplicate `/mavros` nodes | MAVROS 2.x runs as two ROS nodes inside one process (`/mavros` + `/mavros/mavros`) | Expected — see [MAVROS Integration](MAVROS‐Integration) |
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

# On your workstation (with ROS 2 Jazzy installed)
export ROS_DOMAIN_ID=<n>        # the drone's domain, from /etc/bumblebee/ros.env
rviz2
rqt_graph
ros2 run rqt_image_view rqt_image_view

# Browser
http://<drone-ip>:8080/stream?topic=/main_camera/image_raw
http://<drone-ip>:8080/stream?topic=/aruco_detect/debug
ws://<drone-ip>:9090                                    # rosbridge
```

**Related**: [ROS 2 Graph](ROS‐2‐Graph) · [TF Frames](TF‐Frames) · [Logs](Logs) · [Camera](Camera)

---

◀ **Previous**: [Code Examples](Code‐Examples) · **Up**: [Home](Home) · **Next**: [Simulator](Simulator) ▶

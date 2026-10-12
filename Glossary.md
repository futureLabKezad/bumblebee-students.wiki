# Glossary

Alphabetical reference of terms used in this wiki. Each entry is 1–2 sentences. If you want depth, follow the link to the relevant chapter.

| Term | Definition |
|---|---|
| **ArUco marker** | A square fiducial marker with a black border and a binary pattern that encodes an integer ID. Bumblebee uses the `DICT_4X4_100` dictionary and a printed map of 7 markers ([0, 1, 2, 3, 11, 12, 13]). |
| **base_link** | The TF frame attached to the FCU body, axes aligned with the airframe (X forward, Y left, Z up). Published by MAVROS when `tf.send=true`. |
| **body** | A yaw-only rotation of `base_link`, published by `simple_offboard`. Used as `frame_id='body'` for "move forward 1 m" commands without tilting the target by the current pitch/roll. |
| **callback group** | An rclcpp/rclpy mechanism that controls which callbacks may run concurrently. Bumblebee uses two groups so that a blocking service handler does not deadlock its own service-client futures. See [simple_offboard](Simple‐Offboard). |
| **colcon** | The ROS 2 build tool (replaces `catkin_make`). Invoked as `colcon build --packages-select bumblebee --cmake-args -DCMAKE_BUILD_TYPE=Release` on the drone. |
| **EKF2** | PX4's Extended Kalman Filter (variant 2), running on the FCU. Fuses IMU + magnetometer + barometer + (in our case) vision pose to produce a single best estimate of position and attitude. |
| **FCU** | Flight Control Unit — the autopilot hardware (Pixhawk-class) running PX4 firmware. Connected to the Pi 5 over UART. |
| **frame_id** | A string label inside a ROS message header that identifies which TF frame the data lives in. Common values: `map`, `base_link`, `body`, `main_camera_optical`, `aruco_map`. |
| **GCS** | Ground Control Station — a desktop app for watching and commanding the drone. For Bumblebee, the **Bumblebee GCS** app (Mac / Windows, see [Ground Control Station](Ground‐Control‐Station)) lists drones on the network by name and sets new ones up with "Add drone"; QGroundControl over TCP at `tcp://<drone-ip>:5760` talks MAVLink to the FCU directly (PX4 setup and calibration). |
| **launch file** | A Python file (in ROS 2; XML in ROS 1) that describes which nodes to start and with what parameters. Bumblebee's main launch file is `~/ros2_ws/src/bumblebee/launch/bumblebee.launch.py`. |
| **map** | The global fixed TF frame. The drone's position in `map` is what `drone.get_telemetry()` returns by default. |
| **MAVLink** | The wire protocol spoken between the FCU and any companion (MAVROS, QGroundControl). Bumblebee runs it over UART (`/dev/ttyAMA0`) at the baud set in PX4 (typically 921600), detected automatically at every start; before 1.0.1 it was fixed at 115200. |
| **MAVROS** | The ROS 2 node that translates between MAVLink and ROS 2 topics/services. Bumblebee uses MAVROS 2.14.0. It runs as two ROS nodes in one process: `/mavros` (main) and `/mavros/mavros` (plugin container). |
| **MultiThreadedExecutor** | An rclcpp/rclpy executor that runs callbacks on multiple threads. `simple_offboard` uses one with 2 threads to avoid deadlocks between blocking service handlers and their internal service clients. |
| **node** | A single ROS 2 process (or "ROS node within a process"). `ros2 node list` shows all currently running nodes. |
| **OFFBOARD** | A PX4 flight mode in which setpoints come from an external companion (Bumblebee → `simple_offboard` → MAVROS → PX4). The drone must be receiving setpoints at ≥ 2 Hz to stay in OFFBOARD. |
| **PX4** | The open-source autopilot firmware running on the FCU. Bumblebee uses a stable PX4 build that supports `vision_pose` fusion via EKF2. |
| **QoS** | Quality-of-Service settings for ROS 2 pub/sub. The most common levels: **RELIABLE** (every message must arrive — good for events) and **BEST_EFFORT** (loss is acceptable — good for high-rate sensors). |
| **QoS TRANSIENT_LOCAL** | A "durability" setting where the publisher caches its latest message and replays it to any late subscriber. `/mavros/state` uses RELIABLE + TRANSIENT_LOCAL — subscribers must match or they see nothing. |
| **rclpy** | The Python client library for ROS 2 (rclcpp is the C++ equivalent). Every Python script that talks to ROS 2 starts with `import rclpy; rclpy.init()`. |
| **ROS 2** | Robot Operating System v2 — a middleware for distributed robotics software. Bumblebee runs ROS 2 **Jazzy** on Ubuntu 24.04. ROS 1 ("Noetic") is the legacy stack and is not used on the current drones. |
| **service** | A request/response RPC pattern in ROS 2. Bumblebee's flight API (`/navigate`, `/land`, `/get_telemetry`) is built on services so the client knows whether the command was accepted. |
| **setpoint** | A target value (position, velocity, attitude, or rates) sent to the FCU. `simple_offboard` continuously publishes setpoints at ~30 Hz to keep PX4 in OFFBOARD. |
| **TF / TF2** | The ROS transform library. Maintains a tree of coordinate frames (`map` → `base_link` → `body` → `main_camera_optical`) and lets any node ask "what is the transform from A to B at time T". |
| **topic** | A named one-to-many pub/sub channel in ROS 2 (e.g. `/main_camera/image_raw`, `/mavros/state`). Use `ros2 topic list` to enumerate. |
| **UAS** | Unmanned Aerial System — the formal term for the whole vehicle including ground equipment. Used in MAVLink/PX4 documentation. |
| **VPE** | Vision Pose Estimate — the pose published by `vpe_fix.py` from the ArUco map into MAVROS at `/mavros/mavros/vision_pose/pose_cov` at 30 Hz. EKF2 fuses this as the primary position source indoors. |

## Related reading

- [Introduction](Introduction) — the stack diagram showing how these terms connect
- [Drone Py API](Drone‐Py‐API) — the Python entry points (`navigate`, `takeoff`, `safe_land`)
- [Simple Offboard](Simple‐Offboard) — how the C++ node uses callback groups and TF2 internally

**Related**: [ROS 2 and Python](ROS‐2‐and‐Python) · [MAVROS Integration](MAVROS‐Integration) · [TF Frames](TF‐Frames) · [System Architecture](System‐Architecture)

---

◀ **Previous**: [Quick Start](Quick‐Start) · **Up**: [Home](Home) · **Next**: [Safety](Safety) ▶

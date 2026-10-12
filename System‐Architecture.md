# System Architecture

This chapter is the big-picture map of the Bumblebee software stack on the Raspberry Pi 5 that lives at `<drone-ip>` (or `bumblebee-xxxx.local`). Everything is ROS 2 Jazzy, MAVROS 2.14.0, and a PX4 autopilot, on Ubuntu 24.04 — SD image 1.0.1 ([release v1.0.1](https://github.com/futureLabKezad/bumblebee-students/releases/tag/v1.0.1)). Use this page as the index for the rest of the [Internals](Home) section.

Related deep dives:
- [Launch-Pipeline](Launch‐Pipeline) — every node started by `bumblebee.launch.py`
- [ROS-2-Graph](ROS‐2‐Graph) — the running topic/service/node graph
- [Simple-Offboard](Simple‐Offboard) — the C++ flight core
- [MAVROS-Integration](MAVROS‐Integration) — quirks of MAVROS 2.14.0
- [TF-Frames](TF‐Frames) — coordinate frames
- [Vision-Pose-Pipeline](Vision‐Pose‐Pipeline) — ArUco → EKF2

## One diagram of the whole stack

<img width="1024" height="1536" alt="Image Jun 1, 2026 at 11_51_17 AM" src="https://github.com/user-attachments/assets/e985c675-9d0b-4c28-ac95-70205590ad48" />


## The five layers

The stack is intentionally layered. Each layer has one job and one set of constraints.

| Layer | Lives in | Language | Restart cost | Who edits it |
|---|---|---|---|---|
| **1. User script** | `examples/*.py`, classroom uploads | Python | seconds (just re-run) | students, instructors |
| **2. drone.py** | `~/ros2_ws/src/bumblebee/examples/drone.py` | Python | seconds (no rebuild) | platform maintainers |
| **3. simple_offboard** | `~/ros2_ws/src/bumblebee/src/cpp/simple_offboard.cpp` | C++ | ~10 min build on RPi 5 | platform maintainers |
| **4. MAVROS** | apt package `ros-jazzy-mavros 2.14.0-1noble.20260125` | C++ | systemd restart | configured via `mavros_params.yaml` only (the UART baud is auto-detected at start) |
| **5. PX4** | FCU firmware (separate flash) | C/C++ | reflash via QGroundControl | rarely touched |

Important property: **a change in layer N can only affect layers ≥ N**. A student writing a flight script in layer 1 cannot break MAVROS in layer 4 — the worst they can do is hit a service-call timeout. This is the whole reason a C++ flight core sits between Python and MAVROS.

## Why a C++ flight core

The control loop has three hard real-time constraints that are difficult to satisfy in Python on a Pi 5:

1. **PX4 requires a 50 Hz setpoint stream**. If the stream drops below ~2 Hz for more than 0.5 s, PX4 leaves OFFBOARD and falls into `HOLD` or `LAND`. A Python timer can hit 50 Hz on a Pi 5, but a single garbage-collection pause can break the cadence.
2. **Blocking-safe service handlers**. `/navigate` with `auto_arm=true` calls `set_mode("OFFBOARD")` and `arming(true)` — both are async MAVROS service calls that need their response callbacks to land on a *different* thread than the one waiting on `future.wait_for()`. The C++ executor with two callback groups (`cb_grp_srvs_` + `cb_grp_concurrent_`) makes this trivial; rclpy does not have an equivalent today. See [Simple-Offboard § Threading](Simple‐Offboard#threading-model).
3. **TF lookups at high rate** with sub-millisecond latency budgets. The setpoint timer needs current pose-from-MAVROS every tick (20 ms). C++ tf2 is ~3× faster than rclpy tf2_ros in our measurements.

The C++ node is a port of Copter Express's `simple_offboard` from the `clover` project, originally written for ROS 1 Noetic and re-targeted at ROS 2 Jazzy. It is single-purpose: receive a target, publish setpoints, manage OFFBOARD/arming, and broadcast two TF edges (`base_link → body`, `map → navigate_target`).

## Why Python on top

The user-facing API (`drone.py` and the scripts students write) is Python for the opposite reason: **rapid iteration**. A student tweaking a flight script needs:

```bash
sshpass -p lb scp my_flight.py lb@<drone-ip>:~/
ssh lb@<drone-ip> python3 my_flight.py
```

No rebuild, no restart, no systemd. Python scripts that talk to the C++ core through ROS 2 services get the safety of the C++ flight loop *and* the iteration speed of an interpreted language.

`drone.py` is a thin wrapper around ROS 2 service clients. It exposes a flat API:

```python
import drone
drone.takeoff(height=1.2, speed=0.5)
drone.navigate_wait(x=1.0, y=0.0, z=1.2, frame_id='map')
drone.safe_land()
```

Each call corresponds to one or two ROS 2 service requests. The Python script is *not* in the flight-control loop — it is the choreographer.

## Where the ATtiny lives in this picture

The drone has a **second MCU**, an ATtiny on **I2C bus 1 at address 0x30**, which drives:

- A gripper servo (logically attached to RC channel 9)
- A drive-wheel ESC (logically attached to RC channel 7)

The ATtiny is **a sibling of PX4, not a child**. It does *not* talk to PX4 over MAVLink. It sits on I2C instead of UART. It is owned by the Python layer directly:

```python
import drone
drone.set_servo_speed(128)   # neutral (no rotation / mid-servo)
drone.set_servo_speed(0)     # one extreme
drone.set_servo_speed(255)   # the other extreme
```

There is also a `wheel_init` one-shot in the launch file that sends `set_servo_speed(128)` at boot so the ESC arms in neutral.

<img width="1679" height="937" alt="Image Jun 1, 2026 at 11_53_03 AM" src="https://github.com/user-attachments/assets/c66ad8d3-ca3b-4e6b-b1fc-2c335fa9514d" />


This split is deliberate. PX4 is a flight-critical autopilot; the gripper and wheel are payload, and have no business causing MAVLink congestion or contending for the same bus. RC channels 7 and 9 are also routed *via* MAVROS for manual override (`servo_rc.py`, `wheel_rc.py`), but the actuator endpoint is always the ATtiny on I2C. Since 1.0.1 "no RC signal" (0 µs, or outside 800–2200 µs) means **stop** for the wheel and **leave the servo alone**; the wheel also stops if no RC frame arrives for 1 s. (Before, RC off read as "knob fully reversed" — wheel full reverse.)

A useful corollary: **a frozen I2C bus does not crash flight**. The opposite is also true — a PX4 fault does not freeze the gripper. The two domains are independent.

> **Rule:** never write to I2C from a flight timer or failsafe. A blocked bus requires a hardware reset, which is unacceptable mid-flight.

## Sensor flow (parallel path)

The main flight-control flow above is one half of the architecture. In parallel, vision data flows *into* PX4 via MAVROS as the external position estimate:

```
main_camera (10 Hz RGB after camera_fix)
    → aruco_detect (DICT_4X4_100, 7-marker map)
    → /aruco_map/pose          (PoseWithCovarianceStamped)
    → vpe_fix.py
    → /mavros/mavros/pose_cov  (30 Hz, gated by armed/mode)
    → MAVROS vision_pose plugin
    → PX4 EKF2  ←  fuses with IMU + baro
```

`vpe_fix` is the lynchpin — it gates vision fusion on/off based on flight mode and patches the 10 Hz ArUco rate up to the 30 Hz that PX4 EKF2 expects to see. Full details in [Vision-Pose-Pipeline](Vision‐Pose‐Pipeline).

The key consequence: **the same pose that simple_offboard reads from `/mavros/mavros/pose` is already fused with vision**. The flight core does not see the ArUco pipeline directly; it sees PX4's best estimate, post-EKF2.

## Around the stack: identity, networking, supervision (since 1.0.1)

The ROS stack above is the same on every drone. Around it, a few system services make one SD image work on any number of drones — see [System-Services](System‐Services) for each unit:

| Concern | How |
|---|---|
| One image for every drone | First boot grows the root partition and generates the drone's own SSH host keys and machine-id. |
| Name | From the wlan0 MAC: hostname `bumblebee-xxxx`, shown as `Bumblebee-XXXX`, reachable as `bumblebee-xxxx.local`; custom name in `/home/lb/drone_name` (`set_identity.sh`). |
| Discovery | Bonjour `_bumblebee._tcp` with TXT `name`, `id`, `ros_domain`, `rosbridge=9090`, `mjpeg=8080`, `metrics=8888`, `api=8765` — the GCS app lists drones by it. |
| Wi-Fi | No known network in range → hotspot `Bumblebee-XXXX` (password `12345678`, drone at `10.42.0.1`) within seconds; the GCS "Add drone" button sends the home Wi-Fi over it (`wifi_manager.py`, `wifi_watchdog.sh`). |
| Several drones on one Wi-Fi | Each drone has its own `ROS_DOMAIN_ID` (1–101, from the MAC; moves to a free one on a clash), so drones never see each other's topics or services. A laptop must `export ROS_DOMAIN_ID=<n>` of its drone — see [Visualization-rviz-rqt](Visualization‐rviz‐rqt). |
| DDS | Fast DDS over UDP only (`FASTDDS_BUILTIN_TRANSPORTS=UDPv4`) with 4–8 MB socket buffers: the default shared-memory transport made the nodes stop exchanging data 1–2 minutes after start (Fast-DDS #6569). |
| Flight-controller link | `/dev/ttyAMA0`; baud detected at every start by a read-only probe (`fcu_detect.py`). |
| Supervision | `start_bumblebee.sh` waits up to 20 s for the first NTP sync; `bumblebee-clock-jump.timer` and `bumblebee-ros-watchdog` restart the ROS services when the clock jumps or data stops — the flight stack **only when PX4's own heartbeat says disarmed**. |

## Why we did *not* use Clover/COEX as-is

The natural question is: Copter Express ships an entire educational drone stack called `clover` for ROS 1 Noetic. Why not just install that?

| Reason | Detail |
|---|---|
| **ROS 1 is dead** | ROS 1 Noetic is the last ROS 1 release. End-of-life is May 2025. Building a curriculum on it now is buying technical debt. |
| **PX4 / MAVROS migration** | MAVROS 2.x changed topic names, node names, and QoS defaults. The original `simple_offboard.cpp` literally does not compile against MAVROS 2. We had to port it. |
| **Pi 5 / libcamera** | Clover targeted Pi 3/4 with the legacy `bcm2835-v4l2` camera driver. The Pi 5 has a new PiSP ISP and only works through libcamera; the v4l2-compat shim from the RPi libcamera fork 0.7.0 is required (see [Launch-Pipeline § libcamera shim](Launch‐Pipeline#libcamera-shim)). |
| **Two cameras** | Stock clover has one downward-facing camera. We have a downward (ArUco) *and* a forward (FPV) camera, with namespaced topics and TF frames. |
| **I2C servo + wheel** | Not in stock clover. Local addition for the gripper and drive wheel. |
| **Vision-pose gate** | Stock clover sends VPE unconditionally. We need it gated by `armed` and `mode` so manual flight (POSCTL) is not corrupted by ArUco. This is `vpe_fix.py`. |

What we kept from Clover: the *interface* of `simple_offboard` (the service definitions in `bumblebee/srv/`), the structure of `drone.py`, and the convention of the `body` frame as a yaw-only rotation of `base_link`. The implementation is ours.

## Entry points cheat sheet

| Concern | Entry point |
|---|---|
| Boot | `systemctl start bumblebee` → `start_bumblebee.sh` (NTP wait, FCU baud detection, ROS domain) → `ros2 launch bumblebee bumblebee.launch.py` |
| Restart whole stack | `sudo systemctl restart bumblebee` |
| Tail logs | `tail -F /tmp/bumblebee.log` |
| MJPEG video | `http://<drone-ip>:8080/stream?topic=/main_camera/image_raw` |
| rosbridge | `ws://<drone-ip>:9090` |
| GCS / QGroundControl | TCP `<drone-ip>:5760` |
| System metrics | `http://<drone-ip>:8888/` |
| Wi-Fi / LED / sound API (GCS app) | `http://<drone-ip>:8765/api/...` |
| SSH | `ssh lb@<drone-ip>` or `ssh lb@bumblebee-xxxx.local` (password `lb`) |
| This drone's ROS domain | `cat /etc/bumblebee/ros.env` on the drone |
| Health report | `drone/tools/check_drone.sh` (copy to the drone, run as `lb`; read-only) |
| Update without reflashing | `drone/tools/make_bundle.sh` → `bumblebee-update.tgz`; on the drone: `tar -xzf bumblebee-update.tgz && bash bb-update/install_on_drone.sh`, then reboot |

For the full node inventory and topic table, jump to [ROS-2-Graph](ROS‐2‐Graph).

**Related**: [Launch Pipeline](Launch‐Pipeline) · [ROS 2 Graph](ROS‐2‐Graph) · [MAVROS Integration](MAVROS‐Integration) · [Simple Offboard](Simple‐Offboard) · [Vision Pose Pipeline](Vision‐Pose‐Pipeline)

---

◀ **Previous**: [Gazebo Setup (macOS)](Bumblebee‐Gazeba‐Setup‐(macOS)) · **Up**: [Home](Home) · **Next**: [Launch Pipeline](Launch‐Pipeline) ▶

# Introduction

**Bumblebee** is an educational quadcopter platform built around a Raspberry Pi 5 companion computer and a PX4 flight controller. It is designed for students who want to learn:

- ROS 2 (Jazzy) — services, topics, TF frames, QoS profiles
- PX4 + MAVROS — how a real autopilot talks to a Linux companion
- Computer vision — ArUco marker detection feeding a vision pose estimator (VPE)
- Indoor autonomous flight without GPS, using vision as the primary position source

The platform is the active, currently-deployed firmware that runs on the lab drones. Every drone gets its own IP from your Wi-Fi network — this wiki uses `<drone-ip>` as a placeholder throughout (see [Wiki conventions](Home.md#wiki-conventions)). All examples target ROS 2 Jazzy — if you find a tutorial that mentions `catkin_ws`, `roslaunch`, or `rostopic`, it is the old ROS 1 wiki and is no longer maintained.

## Target audience

- Students with basic Python knowledge
- No prior ROS experience required, but you should be comfortable in a Linux shell
- You should know what a virtualenv / a package manager / SSH are; we do not re-teach those

## Stack diagram

```
┌──────────────────────────────────────────────────────────────────────┐
│                    Your flight script (Python)                       │
│      ~/ros2_ws/src/bumblebee/examples/flight_*.py                    │
│      uses: import drone   (high-level client library)                │
└──────┬───────────────────────────────────────────────────────────────┘
       │  ROS 2 services: /navigate, /land, /get_telemetry, /set_position
       ▼
┌───────────────────────┐                      ┌─────────────────────────┐
│   simple_offboard     │  ──PositionTarget──▶ │       MAVROS 2.14.0     │
│   (C++ node)          │  ──/arming, /set_mode▶│  /mavros + /mavros/mavros│
│   MultiThreadedExec×2 │  ◀──/pose, /state ───│  fcu_url=ttyAMA0:115200 │
└─────────┬─────────────┘                      └────────────┬────────────┘
          │                                                  │ MAVLink
          │ TF: base_link→body, map→navigate_target          ▼
          ▼                                          PX4 Autopilot (FCU)
       /tf, /tf_static                                       ▲
                                                             │ vision_pose
                                                             │
┌──────────────┐   YUYV   ┌──────────────┐   RGB    ┌────────┴───────────┐
│ v4l2_camera  │─────────▶│ camera_fix   │─────────▶│   aruco_detect     │
│ /dev/main_*  │  50 Hz   │ (PiSP fix)   │  10 Hz   │ DICT_4X4_100 + map │
└──────────────┘          └──────────────┘          └─────────┬──────────┘
                                                              │ /aruco_map/pose
                                                              ▼
                                                       ┌─────────────┐
                                                       │  vpe_fix    │ 30 Hz
                                                       │  gate logic │
                                                       └─────────────┘
```

## Key components

| Component | Role | Connection |
|---|---|---|
| Raspberry Pi 5 (4 GB / 8 GB) | Companion computer running ROS 2 | Powered from BEC; runs Ubuntu 24.04 LTS |
| PX4 FCU (Pixhawk-class) | Flight controller — motor mixing, IMU fusion, attitude control | UART `/dev/ttyAMA0` @ **115200** baud |
| Main camera (downward CSI) | ArUco marker detection → vision pose | RPi 5 CAM0 (CSI), symlink `/dev/main_camera` |
| Second camera (forward CSI) | Monitoring / FPV stream | RPi 5 CAM1 (CSI), symlink `/dev/second_camera` |
| ATtiny microcontroller | RGB LED strip, servo, wheel motor | I2C-1 bus, address `0x30` |
| RC receiver | Manual override + arming kill | Plugged into FCU (not RPi) |
| 4S LiPo battery | Power (typically 4S, 14.8 V nominal) | Feeds ESCs + BEC + FCU + RPi 5 |

## ROS 2 stack versions

```
ros-jazzy-mavros            2.14.0
ros-jazzy-mavros-extras     2.14.0
ros-jazzy-rosbridge-suite   2.4.2
ros-jazzy-camera-ros        0.5.2     (v4l2_camera)
RPi libcamera fork          0.7.0     (locally built, LD_PRELOAD)
```

## Where to start

Pick a path based on what you want to do first:

1. **I just want to make the drone fly.** → [Quick-Start](Quick-Start.md) — 10 minutes from power-on to a flown ArUco mission.
2. **I am setting up Wi-Fi for the first time.** → [Wi-Fi Connection](Wi-Fi-Connection.md)
3. **I need to log into the drone.** → [SSH Access](SSH-Access.md)
4. **I want to write Python that controls the drone.** → [Drone Py API](Drone-Py-API.md)
5. **I am new to ROS 2 vocabulary.** → [Glossary](Glossary.md)
6. **Something is wrong / I broke it.** → [Safety](Safety.md) first, then ask an instructor.

## A note about the hardware

Bumblebee is built on a **Raspberry Pi 5**, not Pi 4 or Pi 6. The Pi 5 uses a new ISP (PiSP) which produces a 5-row tile artifact in YUYV mode — that is why you see the `camera_fix.py` node in the pipeline. If you ever read documentation that refers to "the Pi 4 camera stack" or libcamera 0.5.x, it does not apply.


---

**See also**: [Home](Home.md) · [Repository on GitHub](https://github.com/futureLabKezad/bumblebee-students)

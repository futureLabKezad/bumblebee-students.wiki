# Introduction

**Bumblebee** is an educational quadcopter platform built around a Raspberry Pi 5 companion computer and a PX4 flight controller. It is designed for students who want to learn:

- ROS 2 (Jazzy) — services, topics, TF frames, QoS profiles
- PX4 + MAVROS — how a real autopilot talks to a Linux companion
- Computer vision — ArUco marker detection feeding a vision pose estimator (VPE)
- Indoor autonomous flight without GPS, using vision as the primary position source

The platform is the active, currently-deployed firmware that runs on the lab drones — drone SD image **1.0.1** with the drone update 1.0.2 and the Bumblebee GCS 1.2.0 app ([Release v1.0.2](Release‐v1.0.2), [Release v1.0.1](Release‐v1.0.1)). Every drone flashed from that one image names itself after its wlan0 MAC (`bumblebee-xxxx`, reachable as `bumblebee-xxxx.local`, shown as `Bumblebee-XXXX` in the GCS) and gets its own IP from your Wi-Fi network — this wiki uses `<drone-ip>` as a placeholder throughout (see [Wiki conventions](Home#wiki-conventions)). All examples target ROS 2 Jazzy — if you find a tutorial that mentions `catkin_ws`, `roslaunch`, or `rostopic`, it is the old ROS 1 wiki and is no longer maintained.

## Target audience

- Students with basic Python knowledge
- No prior ROS experience required, but you should be comfortable in a Linux shell
- You should know what a virtualenv / a package manager / SSH are; we do not re-teach those

## Stack diagram

<img width="1536" height="1024" alt="Image Jun 1, 2026 at 10_33_16 AM" src="https://github.com/user-attachments/assets/dd2f5255-5c11-4f1b-850c-0084d68b1a5d" />


## Key components

| Component | Role | Connection |
|---|---|---|
| Raspberry Pi 5 (4 GB / 8 GB) | Companion computer running ROS 2 | Powered from BEC; runs Ubuntu 24.04 LTS |
| PX4 FCU (Pixhawk-class) | Flight controller — motor mixing, IMU fusion, attitude control | UART `/dev/ttyAMA0`, baud auto-detected at every start (before 1.0.1 fixed at **115200**) |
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

1. **I just want to make the drone fly.** → [Quick-Start](Quick‐Start) — 10 minutes from power-on to a flown ArUco mission.
2. **I am setting up Wi-Fi for the first time.** → **Add drone** in the [Ground Control Station](Ground‐Control‐Station) app; details in [Wi-Fi Connection](Wi‐Fi‐Connection)
3. **I need to log into the drone.** → [SSH Access](SSH‐Access)
4. **I want to write Python that controls the drone.** → [Drone Py API](Drone‐Py‐API)
5. **I am new to ROS 2 vocabulary.** → [Glossary](Glossary)
6. **Something is wrong / I broke it.** → [Safety](Safety) first, then ask an instructor.

## A note about the hardware

Bumblebee is built on a **Raspberry Pi 5**, not Pi 4 or Pi 6. The Pi 5 uses a new ISP (PiSP) which produces a 5-row tile artifact in YUYV mode — that is why you see the `camera_fix.py` node in the pipeline. If you ever read documentation that refers to "the Pi 4 camera stack" or libcamera 0.5.x, it does not apply.

**Related**: [Quick Start](Quick‐Start) · [Hardware Overview](Hardware‐Overview) · [Glossary](Glossary) · [Safety](Safety)

---

**Up**: [Home](Home) · **Next**: [Quick Start](Quick‐Start) ▶

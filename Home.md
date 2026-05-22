# Bumblebee UAS Wiki

Programming and operations guide for the Bumblebee educational drone.

**Source code**: [`futureLabKezad/bumblebee-students`](https://github.com/futureLabKezad/bumblebee-students)

Bumblebee is an indoor research/teaching UAV built around a **Raspberry Pi 5** companion computer running **Ubuntu 24.04** and **ROS 2 Jazzy**, paired with a PX4 flight controller over UART. Position is held with a downward-facing camera that reads ArUco markers laid out on the floor — no GPS is used. Students connect over Wi-Fi by SSH or VS Code and control the drone with a Python library called `drone`.

## Current stack

| Component | Version / Value |
|---|---|
| Companion board | Raspberry Pi 5 Model B Rev 1.1 (16 GB) |
| Companion OS | Ubuntu 24.04.4 LTS (kernel `6.8.0-1051-raspi`) |
| Middleware | ROS 2 Jazzy |
| Flight controller | FMU-v6C (PX4 board target `px4_fmu-v6c_default`) |
| PX4 firmware | **PX4 Pro 1.16.1** (git `94cb201279000000`) |
| Airframe | Generic Quadrotor X (`SYS_AUTOSTART=4001`) |
| Companion link | MAVLink 2 @ 115200 baud over `/dev/ttyAMA0` |
| MAVROS | 2.14.0 |
| libcamera | 0.7.0+rpt20260205 (Raspberry Pi fork) |
| Battery | 6S LiPo (`BAT1_N_CELLS=6`) |
| Default IP | DHCP-assigned on your Wi-Fi (lab default: `172.20.10.3` on iPhone hotspot) |
| AP fallback | `192.168.11.1` (`bumblebee-hotspot`, hard-coded on every Bumblebee) |
| Login | `lb` / `lb` |
| Workspace | `~/ros2_ws/src/bumblebee/` |
| Active ArUco map | 7 markers (IDs 0, 1, 2, 3, 11, 12, 13) |
| Param snapshot | `bumblebee.params` (originally exported from QGC as `имб.params`) |
| Firmware binary | `px4_fmu-v6c_default.bin` (download from PX4 releases or build from source) |

## Wiki conventions

This wiki uses placeholders for values that vary between lab setups:

| Placeholder | What to substitute |
|---|---|
| `<drone-ip>` | The IP your drone has on your Wi-Fi network. Lab default on the iPhone hotspot is `172.20.10.3`. AP fallback (`bumblebee-hotspot`) is always `192.168.11.1`. |
| `<your-mac>` | The workstation you SSH from. Only mentioned when a workstation-side path matters; usually `~/` is enough. |
| `bumblebee.params` | The exported PX4 parameter snapshot — see [PX4 Params Backup](PX4-Params-Backup.md). Keep it under `~/Documents/` or wherever you like. If you have the original lab copy named `имб.params`, just `cp имб.params bumblebee.params` once. |

**Optional but recommended** — add an SSH alias on your workstation so every `lb@<drone-ip>` command becomes `lb@bumblebee`:

```bash
# in ~/.ssh/config
Host bumblebee
  HostName 172.20.10.3   # replace with your drone's IP
  User lb
```

After this, every `ssh lb@<drone-ip> …` example in the wiki also works as `ssh bumblebee …`.

### Lab defaults (for reference)

| Setting | Default |
|---|---|
| Wi-Fi client mode | iPhone hotspot, DHCP-assigned `172.20.10.3/28` |
| Wi-Fi AP fallback | SSID `bumblebee-XXXX`, drone at `192.168.11.1` |
| SSH | `lb` / `lb` |
| ROS_DOMAIN_ID | `0` (default) |
| Companion serial | `/dev/ttyAMA0` @ 115200 baud |

## How to use this wiki

- **Brand new?** Start with [Introduction](Introduction.md) → [Quick Start](Quick-Start.md) → [Wi-Fi Connection](Wi-Fi-Connection.md) → [SSH Access](SSH-Access.md).
- **Writing a flight script?** Read [Drone Py API](Drone-Py-API.md) and [Code Examples](Code-Examples.md).
- **Something is broken?** Jump to [Troubleshooting](Troubleshooting.md) and [Logs](Logs.md).
- **Curious how it works inside?** The **Internals** group ([System Architecture](System-Architecture.md), [Simple Offboard](Simple-Offboard.md), [MAVROS Integration](MAVROS-Integration.md)) explains the C++ flight core and the MAVROS/PX4 plumbing.

## Sections

### Getting Started
- [Introduction](Introduction.md)
- [Quick Start](Quick-Start.md)
- [Glossary](Glossary.md)
- [Safety](Safety.md)

### Hardware
- [Hardware Overview](Hardware-Overview.md)
- [Assembly](Assembly.md)
- [Power Setup](Power-Setup.md)
- [Sensor Calibration](Sensor-Calibration.md)

### Configuration
- [PX4 Firmware](PX4-Firmware.md)
- [PX4 Parameters](PX4-Parameters.md)
- [PX4 Params Backup](PX4-Params-Backup.md)
- [Operating Modes](Operating-Modes.md)
- [RC Setup](RC-Setup.md)

### Raspberry Pi
- [Raspberry Pi Overview](Raspberry-Pi-Overview.md)
- [Wi-Fi Connection](Wi-Fi-Connection.md)
- [SSH Access](SSH-Access.md)
- [System Self-Check](System-Self-Check.md)
- [Video Stream](Video-Stream.md)
- [System Services](System-Services.md)

### Programming
- [Programming Introduction](Programming-Introduction.md)
- [ROS 2 and Python](ROS-2-and-Python.md)
- [Drone Py API](Drone-Py-API.md)
- [Motion Control](Motion-Control.md)
- [LED Strip](LED-Strip.md)
- [GPIO and I2C](GPIO-and-I2C.md)
- [Camera](Camera.md)
- [ArUco Markers](ArUco-Markers.md)
- [Optical Flow](Optical-Flow.md)
- [Code Examples](Code-Examples.md)
- [Visualization (rviz, rqt)](Visualization-rviz-rqt.md)
- [Simulator](Simulator.md)

### Internals
- [System Architecture](System-Architecture.md)
- [Launch Pipeline](Launch-Pipeline.md)
- [ROS 2 Graph](ROS-2-Graph.md)
- [Simple Offboard](Simple-Offboard.md)
- [MAVROS Integration](MAVROS-Integration.md)
- [TF Frames](TF-Frames.md)
- [Vision Pose Pipeline](Vision-Pose-Pipeline.md)

### Additional
- [Logs](Logs.md)
- [Known Issues](Known-Issues.md)
- [Troubleshooting](Troubleshooting.md)
- [Quiz](Quiz.md)

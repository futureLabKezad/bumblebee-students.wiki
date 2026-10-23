# Bumblebee UAS Wiki

Programming and operations guide for the Bumblebee educational drone.

**Source code**: [`futureLabKezad/bumblebee-students`](https://github.com/futureLabKezad/bumblebee-students)

Bumblebee is an indoor research/teaching UAV built around a **Raspberry Pi 5** companion computer running **Ubuntu 24.04** and **ROS 2 Jazzy**, paired with a PX4 flight controller over UART. Position is held with a downward-facing camera that reads ArUco markers laid out on the floor. Students connect over Wi-Fi by SSH or VS Code and control the drone with a Python library called `drone.py`.

## Current stack

| Component | Version / Value |
|---|---|
| Drone SD image | **1.0.1** (`bumblebee-1.0.1-rpi5.img.xz`) — see [Release v1.0.1](Release‐v1.0.1) |
| Drone software update | **1.0.2** (installed over 1.0.1, no reflashing) — see [Release v1.0.2](Release‐v1.0.2) |
| Ground station | **Bumblebee GCS 1.2.0** (macOS, Windows) — see [Ground Control Station](Ground‐Control‐Station) |
| Companion board | Raspberry Pi 5 Model B Rev 1.1 (16 GB) |
| Companion OS | Ubuntu 24.04.4 LTS (kernel `6.8.0-1051-raspi`) |
| Middleware | ROS 2 Jazzy |
| Flight controller | FMU-v6C (PX4 board target `px4_fmu-v6c_default`) |
| PX4 firmware | **PX4 Pro 1.16.1** (git `94cb201279000000`) |
| Airframe | Generic Quadrotor X (`SYS_AUTOSTART=4001`) |
| Companion link | MAVLink 2 over `/dev/ttyAMA0`, baud auto-detected at every start (`fcu_detect.py`, e.g. 921600 or 115200 depending on PX4 `SER_TEL1_BAUD`; 115200 is only the fallback) |
| MAVROS | 2.14.0 |
| libcamera | 0.7.0+rpt20260205 (Raspberry Pi fork) |
| Battery | 6S LiPo (`BAT1_N_CELLS=6`); PX4 battery measurement is off (`BAT1_SOURCE=-1`), so the GCS shows "Not measured" |
| Drone name | `bumblebee-xxxx` from the wlan0 MAC (last 4 hex digits), shown as `Bumblebee-XXXX`, reachable as `bumblebee-xxxx.local` |
| Default IP | DHCP-assigned on your Wi-Fi |
| Hotspot fallback | SSID `Bumblebee-XXXX` (same XXXX), password `12345678`, drone at `10.42.0.1` |
| ROS_DOMAIN_ID | Per drone, 1–101, derived from the MAC (`/etc/bumblebee/ros.env` on the drone) |
| Login | `lb` / `lb` |
| Workspace | `~/ros2_ws/src/bumblebee/` |
| Active ArUco map | 7 markers (IDs 0, 1, 2, 3, 11, 12, 13) |
| Param snapshot | `bumblebee.params` |
| Firmware binary | `px4_fmu-v6c_default.bin` (download from PX4 releases or build from source) |

## Downloads

Ready-made bundles for classroom setups. Current release: **[v1.0.2](Release‐v1.0.2)** — drone update 1.0.2 and Bumblebee GCS 1.2.0, on top of drone image 1.0.1 ([v1.0.1](Release‐v1.0.1)). SHA-256 checksums are on the release pages.

| What | Download | Size | Setup guide |
|---|---|---|---|
| Drone SD card image 1.0.1 (`bumblebee-1.0.1-rpi5.img.xz`, any card ≥ 16 GB) | [GitHub release v1.0.1](https://github.com/futureLabKezad/bumblebee-students/releases/tag/v1.0.1) | 2.0 GB (8.4 GB unpacked) | [SD Card Image](SD‐Card‐Image) |
| Drone update 1.0.2 (`bumblebee-update-1.0.2.tgz`, over image 1.0.1) | [GitHub release v1.0.2](https://github.com/futureLabKezad/bumblebee-students/releases/tag/v1.0.2) | 115 KB | [Release v1.0.2](Release‐v1.0.2#install-the-drone-update) |
| Bumblebee GCS 1.2.0 for macOS (`BumblebeeGCS-1.2.0-mac.dmg`, Apple Silicon + Intel, macOS 14+) | [GitHub release gcs-v1.2.0](https://github.com/futureLabKezad/bumblebee-students/releases/tag/gcs-v1.2.0) | 6.3 MB | [Ground Control Station](Ground‐Control‐Station) |
| Bumblebee GCS 1.2.0 for Windows (`BumblebeeGCS-1.2.0-windows-x64.zip`, Windows 10/11 x64) | [GitHub release gcs-v1.2.0](https://github.com/futureLabKezad/bumblebee-students/releases/tag/gcs-v1.2.0) | 73 MB | [Ground Control Station](Ground‐Control‐Station) |
| Gazebo simulator for Windows (WSL2, pre-built image) | [futurelab-uae.technology](https://futurelab-uae.technology/s/fz3gBzbM4ENPH59) | ~3.7 GB | [Gazebo Setup (Windows)](Gazebo‐Setup‐(Windows)) |

Older V1.0.0-beta builds (drone image `V1.0.0-beta.img.gz`, GCS for Windows/macOS) stay available for rollback on [Release v1.0.0](Release‐v1.0.0).

## Wiki conventions

This wiki uses placeholders for values that vary between lab setups:

| Placeholder | What to substitute |
|---|---|
| `<drone-ip>` | Your drone's address on your Wi-Fi network: its name `bumblebee-xxxx.local` (last 4 hex digits of its wlan0 MAC, also shown in the GCS) or its DHCP IP. On the drone's own hotspot `Bumblebee-XXXX` it is always `10.42.0.1`. Some examples still show `172.20.10.3` — the lab drone's DHCP address on an iPhone hotspot in older setups. |
| `<n>` (ROS domain) | The drone's own `ROS_DOMAIN_ID` (1–101): in `/etc/bumblebee/ros.env` on the drone, in its Bonjour TXT record `ros_domain`, and printed by `drone/tools/check_drone.sh`. Needed on a laptop for rviz / rqt / `ros2` CLI: `export ROS_DOMAIN_ID=<n>`. |
| `<your-mac>` | The workstation you SSH from. Only mentioned when a workstation-side path matters; usually `~/` is enough. |
| `bumblebee.params` | The exported PX4 parameter snapshot — see [PX4 Params Backup](PX4‐Params‐Backup). Keep it under `~/Documents/` or wherever you like. If you have the original lab copy named `имб.params`, just `cp имб.params bumblebee.params` once. |

**Optional but recommended** — add an SSH alias on your workstation so every `lb@<drone-ip>` command becomes `lb@bumblebee`:

```bash
# in ~/.ssh/config
Host bumblebee
  HostName bumblebee-xxxx.local   # replace with your drone's name (or IP)
  User lb
```

After this, every `ssh lb@<drone-ip> …` example in the wiki also works as `ssh bumblebee …`.

### Lab defaults (for reference)

| Setting | Default |
|---|---|
| Wi-Fi client mode | Any Wi-Fi added with **Add drone** in the GCS (a freshly flashed card has none saved); DHCP-assigned IP |
| Wi-Fi hotspot fallback | SSID `Bumblebee-XXXX`, password `12345678`, drone at `10.42.0.1` — raised within seconds when no known network is in range |
| SSH | `lb` / `lb` |
| ROS_DOMAIN_ID | Per drone, 1–101 (see `<n>` above); before 1.0.1 every drone used `0` |
| Companion serial | `/dev/ttyAMA0`, baud auto-detected (before 1.0.1 fixed at 115200) |

## How to use this wiki

- **Brand new?** Start with [Introduction](Introduction) → [Quick Start](Quick‐Start) → [Wi-Fi Connection](Wi‐Fi‐Connection) → [SSH Access](SSH‐Access).
- **Updating from V1.0.0-beta?** Read [Release v1.0.1](Release‐v1.0.1): what changed, downloads, how to flash.
- **Writing a flight script?** Read [Drone Py API](Drone‐Py‐API) and [Code Examples](Code‐Examples).
- **Something is broken?** Jump to [Troubleshooting](Troubleshooting) and [Logs](Logs).
- **Curious how it works inside?** The **Internals** group ([System Architecture](System‐Architecture), [Simple Offboard](Simple‐Offboard), [MAVROS Integration](MAVROS‐Integration)) explains the C++ flight core and the MAVROS/PX4 plumbing.

## Sections

### Getting Started
- [Introduction](Introduction)
- [Quick Start](Quick‐Start)
- [Glossary](Glossary)
- [Safety](Safety)
- [Ground Control Station](Ground‐Control‐Station)

### Hardware
- [Hardware Overview](Hardware‐Overview)
- [Assembly](Assembly)
- [Power Setup](Power‐Setup)
- [Sensor Calibration](Sensor‐Calibration)

### Configuration
- [PX4 Firmware](PX4‐Firmware)
- [PX4 Parameters](PX4‐Parameters)
- [PX4 Params Backup](PX4‐Params‐Backup)
- [Operating Modes](Operating‐Modes)
- [RC Setup](RC‐Setup)

### Raspberry Pi
- [Raspberry Pi Overview](Raspberry‐Pi‐Overview)
- [SD Card Image](SD‐Card‐Image)
- [Wi-Fi Connection](Wi‐Fi‐Connection)
- [SSH Access](SSH‐Access)
- [System Self-Check](System‐Self‐Check)
- [Video Stream](Video‐Stream)
- [System Services](System‐Services)

### Programming
- [Programming Introduction](Programming‐Introduction)
- [ROS 2 and Python](ROS‐2‐and‐Python)
- [Drone Py API](Drone‐Py‐API)
- [Motion Control](Motion‐Control)
- [LED Strip](LED‐Strip)
- [Sound and Notifications](Sound‐and‐Notifications)
- [GPIO and I2C](GPIO‐and‐I2C)
- [Camera](Camera)
- [ArUco Markers](ArUco‐Markers)
- [Optical Flow](Optical‐Flow)
- [Code Examples](Code‐Examples)
- [Visualization (rviz, rqt)](Visualization‐rviz‐rqt)
- [Simulator](Simulator)
- [Gazebo Setup (Windows)](Gazebo‐Setup‐(Windows))
- [Gazebo Setup (macOS)](Bumblebee‐Gazeba‐Setup‐(macOS))

### Internals
- [System Architecture](System‐Architecture)
- [Launch Pipeline](Launch‐Pipeline)
- [ROS 2 Graph](ROS‐2‐Graph)
- [Simple Offboard](Simple‐Offboard)
- [MAVROS Integration](MAVROS‐Integration)
- [TF Frames](TF‐Frames)
- [Vision Pose Pipeline](Vision‐Pose‐Pipeline)

### Additional
- [Release v1.0.2 (current)](Release‐v1.0.2)
- [Release v1.0.1](Release‐v1.0.1)
- [Release v1.0.0](Release‐v1.0.0)
- [Logs](Logs)
- [Known Issues](Known‐Issues)
- [Troubleshooting](Troubleshooting)
- [Quiz](Quiz)

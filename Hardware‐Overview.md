# Hardware Overview

A complete inventory of what is bolted to the Bumblebee airframe and how the parts talk to each other.

## Component table

| Component | Role | Bus / Interface | Notes |
|---|---|---|---|
| **Raspberry Pi 5 Model B Rev 1.1** (4 GB or 8 GB) | Companion computer running ROS 2 Jazzy on Ubuntu 24.04 LTS | — (this is the host) | Powered from BEC via USB-C (5 V / 5 A). Boots from microSD. |
| **PX4 FCU** (Pixhawk-class) | Flight controller. Runs PX4 firmware, EKF2, motor mixing. | UART `/dev/ttyAMA0` (MAVLink); baud **auto-detected** at every start (typical PX4 setting 921600; fixed 115200 before 1.0.1) | Connected to RPi 5 GPIO 14/15 (UART) or via TELEM2 port. |
| **Main camera (downward CSI)** | OV5647 fisheye. Used by `aruco_detect` for vision pose. | CSI-2 → RPi 5 CAM0 (`1f00128000.csi`) | Symlink `/dev/main_camera` → `/dev/video8`. 640×480 YUYV @ 50 Hz. |
| **Second camera (forward CSI)** | OV5647. Monitoring / MJPEG web stream. | CSI-2 → RPi 5 CAM1 (`1f00110000.csi`) | Symlink `/dev/second_camera` → `/dev/video0`. |
| **ATtiny microcontroller** | Drives RGB LED strip, servo, wheel motor. | I2C-1 bus, address `0x30` (RPi 5 GPIO 2/3) | Boots before RPi 5; `i2c-recover.service` clears stuck bus state at startup. |
| **RC receiver** | Manual override + arming kill switch. | PPM / SBUS → FCU RC input | **Plugged into the FCU, not the RPi.** |
| **4S LiPo battery** | Power for everything. | XT60 → distribution board → ESCs + BEC | Typical 4S 2200–3000 mAh. Nominal 14.8 V / full 16.8 V. |
| **BEC (battery eliminator circuit)** | Steps battery down to 5 V for RPi 5 + FCU. | LiPo input → 5 V output | Must supply ≥ 5 A continuous, otherwise RPi 5 brown-outs mid-flight. |
| **ESCs (electronic speed controllers) × 4** | Drive the brushless motors. | PWM/DShot input from FCU | One per motor. |
| **Brushless motors × 4** | Lift. | 3-phase output from ESC | Typical 2204–2306 class. |

## Network and software interfaces

| Interface | Purpose | Endpoint |
|---|---|---|
| Wi-Fi `wlan0` | Primary data link — SSH, MAVLink-over-TCP, MJPEG, rosbridge | `<drone-ip>` (DHCP from your Wi-Fi router), or `bumblebee-xxxx.local` (name from the last 4 hex digits of the `wlan0` MAC) |
| Hotspot fallback | If no known Wi-Fi is in range, the drone raises its own hotspot `Bumblebee-XXXX` (password `12345678`) within seconds | `10.42.0.1` |
| SSH | Remote shell | `lb@bumblebee-xxxx.local` or `lb@<drone-ip>`, password `lb` |
| MJPEG video stream | Browser-friendly camera view | `http://<drone-ip>:8080` |
| rosbridge WebSocket | Web UI ↔ ROS 2 | `ws://<drone-ip>:9090` |
| MAVLink TCP (GCS) | QGroundControl can connect | `tcp://<drone-ip>:5760` |
| System metrics HTTP | CPU temp, etc. | `http://<drone-ip>:8888` |

## ASCII block diagram

```
                    ┌──────────────────┐
                    │   4S LiPo (XT60) │
                    │   14.8 V nom     │
                    └────────┬─────────┘
                             │ raw battery
                             ▼
                  ┌──────────────────────┐
                  │   Distribution PDB   │
                  └─┬───────┬────────┬───┘
                    │       │        │
              ┌─────▼──┐ ┌──▼───┐  ┌─▼──────┐
              │ ESC ×4 │ │ FCU  │  │  BEC   │
              │+motors │ │      │  │5 V/5 A │
              └────────┘ │      │  └───┬────┘
                         │ UART │      │ 5 V USB-C
                         │      │      ▼
                         │      │ ┌────────────────────┐
                         │      │ │   Raspberry Pi 5   │
                         │      ├─┤   (Ubuntu 24.04)   │
                         │      │ │                    │
                         │      │ │  /dev/ttyAMA0      │
                         │      └─┤  MAVROS (auto baud)│
                         │        │                    │
                         │        │  CAM0 ──┐  CAM1 ──┐│
                         │        │         │        │ │
                         │        │         │        │ │
                         │  RC    │         │        │ │
                         │  recv  │         │        │ │
                         └────────┘    main_cam    second_cam
                                       (down)     (forward)
                                       OV5647     OV5647

                       I2C-1 (GPIO 2/3)
                       ┌──────────────┐
              RPi 5 ──▶│   ATtiny     │── LED strip, servo, wheel
                       │   addr 0x30  │
                       └──────────────┘
```

## Boot order (what powers up in what sequence)

1. Battery is connected → ESCs initialise (audible chirp), FCU boots, BEC supplies 5 V.
2. ATtiny powers on immediately (sub-second). It is the first I2C device on the bus.
3. RPi 5 boots Ubuntu — ~30 seconds to login prompt.
4. `i2c-recover.service` runs (oneshot, `Before=bumblebee.service`) — clears any stuck I2C state from a previous session by toggling SDA/SCL.
5. `bumblebee.service` waits 15 seconds; `start_bumblebee.sh` then waits up to 20 s for the first NTP time sync, auto-detects the FCU baud (`fcu_detect.py`) and runs `ros2 launch bumblebee bumblebee.launch.py`.
6. ~10 seconds later all nodes are up: `/mavros`, `/simple_offboard`, cameras, `aruco_detect`, `vpe_publisher`.
7. LED strip animates — the visual signal that the stack is alive.

Total: ~55 seconds from battery connect to stack ready (up to ~20 s more when no time sync arrives, e.g. on the drone's own hotspot).

## What is on the RPi 5 GPIO header

| Pin | Function | Connects to |
|---|---|---|
| GPIO 2 (SDA) | I2C-1 data | ATtiny SDA |
| GPIO 3 (SCL) | I2C-1 clock | ATtiny SCL |
| GPIO 14 (TXD) | UART transmit | FCU TELEM2 RX |
| GPIO 15 (RXD) | UART receive | FCU TELEM2 TX |
| GND × several | Common ground | FCU, ATtiny, BEC return |
| 5 V (pin 4) | Optional — RPi 5 is normally powered via USB-C | (unused) |

> The UART can alternatively run through a USB-FTDI adapter (`/dev/ttyUSB0`) if the GPIO UART is unreliable. Current production drones use the GPIO UART directly — `/dev/ttyAMA0`.

## See also

- [Assembly](Assembly) — physical wiring guide (cable routes)
- [Power Setup](Power‐Setup) — power budget, BEC sizing, brownouts
- [Sensor Calibration](Sensor‐Calibration) — camera and IMU calibration procedures
- [Camera](Camera) — software side of the camera pipeline

**Related**: [Assembly](Assembly) · [Power Setup](Power‐Setup) · [Camera](Camera) · [Raspberry Pi Overview](Raspberry‐Pi‐Overview)

---

◀ **Previous**: [Ground Control Station](Ground‐Control‐Station) · **Up**: [Home](Home) · **Next**: [Assembly](Assembly) ▶

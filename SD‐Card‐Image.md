# SD Card Image

The whole drone-side software stack ships as a ready-made SD card image for the Raspberry Pi 5. Flash it, insert the card, power on — no manual setup on the Pi is required.

## What's on the image

| Component | Value |
|---|---|
| OS | Ubuntu 24.04 LTS (aarch64) |
| Middleware | ROS 2 Jazzy + MAVROS |
| Bumblebee stack | `~/ros2_ws` pre-built: `simple_offboard`, `aruco_pose`, camera pipeline, `drone.py` examples |
| Services | `bumblebee.service`, Wi-Fi manager/watchdog, MJPEG server, rosbridge, sys_metrics — all autostart ([System Services](System‐Services)) |
| Login | `lb` / `lb` |
| Network | Wi-Fi client mode with AP fallback at `192.168.11.1` ([Wi-Fi Connection](Wi‐Fi‐Connection)) |

The PX4 firmware on the flight controller is **not** part of this image — it lives on the FMU and is flashed separately, see [PX4 Firmware](PX4‐Firmware).

## Download

**[Download the Bumblebee SD card image](https://futurelab-uae.technology/s/wXSZisHxTZE6zHg)** — `030726.img.gz`, ~3.4 GB (image dated 03.07.2026)

Use a good-quality microSD card, 16 GB or larger (A1/A2 class recommended).

## Flash the card

> **Warning:** double-check the target disk before writing. `dd` overwrites the device you give it without asking — picking the wrong disk destroys its data.

### Any OS — Raspberry Pi Imager (easiest)

1. Install [Raspberry Pi Imager](https://www.raspberrypi.com/software/).
2. *Choose OS → Use custom* → select `030726.img.gz` (no need to unpack).
3. *Choose storage* → your SD card → **Write**.

### macOS — command line

```bash
diskutil list                          # find the SD card, e.g. /dev/disk4
diskutil unmountDisk /dev/disk4
gunzip -c 030726.img.gz | sudo dd of=/dev/rdisk4 bs=4m
diskutil ejectDisk /dev/disk4
```

### Linux — command line

```bash
lsblk                                  # find the SD card, e.g. /dev/sdX
sudo umount /dev/sdX*
gunzip -c 030726.img.gz | sudo dd of=/dev/sdX bs=4M status=progress
sync
```

## First boot

1. Insert the flashed card into the Pi 5 and power the drone from the battery.
2. Wait ~45 seconds: the Pi boots, then `bumblebee.service` starts the ROS 2 stack.
3. The LED strip plays its startup animation — that's the "stack is up" signal.
4. Connect over Wi-Fi and SSH in:

```bash
ssh lb@<drone-ip>          # password: lb
```

If the drone can't find a known Wi-Fi network, after ~60 s it raises its own access point (`bumblebee-XXXX`, drone at `192.168.11.1`) — see [Wi-Fi Connection](Wi‐Fi‐Connection).

5. Verify the stack: run the checks from [System Self-Check](System‐Self‐Check), or just:

```bash
ros2 node list             # expect mavros, simple_offboard, aruco_detect, ...
```

**Related**: [Raspberry Pi Overview](Raspberry‐Pi‐Overview) · [Wi-Fi Connection](Wi‐Fi‐Connection) · [SSH Access](SSH‐Access) · [System Services](System‐Services) · [PX4 Firmware](PX4‐Firmware)

---

◀ **Previous**: [Raspberry Pi Overview](Raspberry‐Pi‐Overview) · **Up**: [Home](Home) · **Next**: [Wi-Fi Connection](Wi‐Fi‐Connection) ▶

# SD Card Image

The whole drone-side software stack ships as a ready-made SD card image for the Raspberry Pi 5. Flash it, insert the card, power on — no manual setup on the Pi is required. Current image: **1.0.1** ([Release v1.0.1](Release‐v1.0.1)). One image serves every drone: each drone gives itself its own name, SSH host keys and ROS domain on first boot.

## What's on the image

| Component | Value |
|---|---|
| Version | 1.0.1 (`/etc/bumblebee_version` on the drone) |
| OS | Ubuntu 24.04 LTS (aarch64) |
| Middleware | ROS 2 Jazzy + MAVROS; Fast DDS over UDP (`FASTDDS_BUILTIN_TRANSPORTS=UDPv4`) |
| Bumblebee stack | `~/ros2_ws` pre-built: `simple_offboard`, `aruco_pose`, camera pipeline, `drone.py` examples |
| Services | `bumblebee`, `wifi-manager`, `wifi-watchdog`, `notify-manager`, `sys_metrics`, `bumblebee-identity`, `bumblebee-identity-recheck.timer`, `bumblebee-clock-jump.timer`, `bumblebee-ros-watchdog`, `avahi-daemon` — all autostart; MJPEG server and rosbridge run inside the ROS 2 stack. `led-default` is shipped but disabled: `notify-manager` drives the LEDs ([System Services](System‐Services)) |
| Login | `lb` / `lb` |
| Name | `bumblebee-xxxx` from the wlan0 MAC (last 4 hex digits), shown as `Bumblebee-XXXX`, reachable as `bumblebee-xxxx.local`; custom name in `/home/lb/drone_name` |
| Network | Wi-Fi client mode — no networks saved on a fresh card; hotspot fallback `Bumblebee-XXXX`, password `12345678`, drone at `10.42.0.1` ([Wi-Fi Connection](Wi‐Fi‐Connection)) |
| ROS 2 domain | Own `ROS_DOMAIN_ID` per drone (1–101), in `/etc/bumblebee/ros.env` |
| Flight controller link | `/dev/ttyAMA0`, baud auto-detected at every start |

The PX4 firmware on the flight controller is **not** part of this image — it lives on the FMU and is flashed separately, see [PX4 Firmware](PX4‐Firmware).

## Download

**[Download the Bumblebee SD card image 1.0.1](https://github.com/futureLabKezad/bumblebee-students/releases/tag/v1.0.1)** — `bumblebee-1.0.1-rpi5.img.xz`, 2.0 GB compressed (8.4 GB unpacked)

SHA-256: `0a3327e0ffed502d9fef194eb672114b251c20c5523ec0eb56639b7a6bd00c27`

```bash
shasum -a 256 bumblebee-1.0.1-rpi5.img.xz       # macOS/Linux; Windows: certutil -hashfile bumblebee-1.0.1-rpi5.img.xz SHA256
```

Use a good-quality microSD card, 16 GB or larger (A1/A2 class recommended). The first boot grows the root partition to fill the card.

The image is built reproducibly from the V1.0.0-beta base by `drone/image/make_release_image.sh` and checked by `drone/image/verify_release_image.sh`.

> **Older image (rollback):** V1.0.0-beta (`V1.0.0-beta.img.gz`, ~3.4 GB; the image `030726` dated 03.07.2026) — [Nextcloud download](https://futurelab-uae.technology/s/wXSZisHxTZE6zHg), checksum on [Release v1.0.0](Release‐v1.0.0). Drones flashed from it all came up with the same name (`bumblebee-4`); use 1.0.1 for new cards.

## Flash the card

> **Warning:** double-check the target disk before writing. `dd` overwrites the device you give it without asking — picking the wrong disk destroys its data.

### Any OS — Raspberry Pi Imager (easiest)

1. Install [Raspberry Pi Imager](https://www.raspberrypi.com/software/).
2. *Device* → **Raspberry Pi 5**.
3. *Operating System* → **Use custom** → select `bumblebee-1.0.1-rpi5.img.xz` (no need to unpack).
4. *Storage* → your SD card.
5. When Imager asks whether to apply OS customisation settings, answer **No** → **Write**.

### macOS — command line

Needs the `xz` tool (`brew install xz`).

```bash
diskutil list                          # find the SD card, e.g. /dev/disk4
diskutil unmountDisk /dev/disk4
xz -dc bumblebee-1.0.1-rpi5.img.xz | sudo dd of=/dev/rdisk4 bs=4m
diskutil ejectDisk /dev/disk4
```

### Linux — command line

```bash
lsblk                                  # find the SD card, e.g. /dev/sdX
sudo umount /dev/sdX*
xz -dc bumblebee-1.0.1-rpi5.img.xz | sudo dd of=/dev/sdX bs=4M status=progress
sync
```

## First boot

1. Insert the flashed card into the Pi 5 and power the drone from the battery.
2. On the first boot the drone grows the root partition to the card, generates its own SSH host keys and machine-id, and names itself from its wlan0 MAC: `bumblebee-xxxx` (shown as `Bumblebee-XXXX`).
3. Wait ~45 seconds or a little more: the Pi boots, then `bumblebee.service` starts the ROS 2 stack (it waits up to 20 s for the first NTP clock sync and detects the flight controller's baud rate first).
4. The LED strip plays its startup animation — that's the "stack is up" signal.
5. A fresh card has no Wi-Fi saved, so within seconds the drone raises its hotspot `Bumblebee-XXXX` (password `12345678`, drone at `10.42.0.1`). Put it on your Wi-Fi with **Add drone** in the [Ground Control Station](Ground‐Control‐Station) app: the app sends your Wi-Fi to the drone over the hotspot, the drone joins it, and reports why if the join failed (e.g. wrong password). See [Wi-Fi Connection](Wi‐Fi‐Connection).
6. SSH in:

```bash
ssh lb@bumblebee-xxxx.local    # on your Wi-Fi (or ssh lb@<drone-ip>); password: lb
ssh lb@10.42.0.1               # while connected to the drone's hotspot
```

If your workstation knew a drone at that address before, it may warn that the host key changed — `ssh-keygen -R <drone-ip>` once.

7. Verify the stack: run the checks from [System Self-Check](System‐Self‐Check), or just:

```bash
ros2 node list             # expect mavros, simple_offboard, aruco_detect, ...
```

For a read-only health report, copy `drone/tools/check_drone.sh` from the repository to the drone and run `bash check_drone.sh` as `lb`. It also prints the drone's ROS domain — on a laptop, `export ROS_DOMAIN_ID=<n>` before using rviz / rqt / `ros2` CLI.

**Custom name** (optional): `echo myname > /home/lb/drone_name` on the drone (lowercase letters, digits and hyphens) and reboot; the drone is then `myname.local`. The name is bound to that drone's MAC (`drone_name.mac`), so a card cloned to another drone falls back to that drone's own `bumblebee-xxxx`.

## Update a running drone without reflashing

On a workstation with the repository checked out:

```bash
drone/tools/make_bundle.sh                 # -> ./bumblebee-update.tgz
scp bumblebee-update.tgz lb@<drone-ip>:
```

On the drone, as `lb`:

```bash
tar -xzf bumblebee-update.tgz && bash bb-update/install_on_drone.sh
sudo reboot
```

The installer refuses if PX4 reports the drone armed or its state is unknown (`--force` only with the drone on the ground), backs up every file it replaces and writes `~/.bumblebee-update/<timestamp>/rollback.sh`. To undo: `bash ~/.bumblebee-update/<timestamp>/rollback.sh`, then `sudo reboot` again.

**Related**: [Raspberry Pi Overview](Raspberry‐Pi‐Overview) · [Wi-Fi Connection](Wi‐Fi‐Connection) · [SSH Access](SSH‐Access) · [System Services](System‐Services) · [PX4 Firmware](PX4‐Firmware)

---

◀ **Previous**: [Raspberry Pi Overview](Raspberry‐Pi‐Overview) · **Up**: [Home](Home) · **Next**: [Wi-Fi Connection](Wi‐Fi‐Connection) ▶

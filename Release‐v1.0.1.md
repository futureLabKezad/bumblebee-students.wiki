# Release v1.0.1

Drone SD image **1.0.1** and ground station **Bumblebee GCS 1.1.0**. Supersedes [Release v1.0.0](Release‐v1.0.0) (image V1.0.0-beta). Git tags: [`v1.0.1`](https://github.com/futureLabKezad/bumblebee-students/releases/tag/v1.0.1) (drone image) · [`gcs-v1.1.0`](https://github.com/futureLabKezad/bumblebee-students/releases/tag/gcs-v1.1.0) (GCS apps) · License: **Apache License 2.0**

## Summary

One SD image for every drone: flash it, and each drone names itself, raises its own setup hotspot and is added to your Wi-Fi from the GCS app with one button. Several drones can now share one Wi-Fi without seeing each other's ROS topics. It also fixes the drone's ROS 2 nodes stalling a minute or two after start, and adds watchdogs that restart the ROS services if they stop delivering data or the clock jumps (the flight stack only while PX4 reports disarmed). Flight code, cameras and PX4 parameters are unchanged.

## What's new compared to V1.0.0-beta

**One image for every drone**
- Built reproducibly from the V1.0.0-beta base by `drone/image/make_release_image.sh` and checked by `drone/image/verify_release_image.sh` (82 checks). No Wi-Fi passwords, names, SSH host keys or logs of the development drone are left on it.
- First boot grows the root partition to the card and generates the drone's own SSH host keys and machine-id.
- Name from the wlan0 MAC: hostname `bumblebee-xxxx` (last 4 hex digits, lowercase), shown as `Bumblebee-XXXX`, reachable as `bumblebee-xxxx.local`. A custom name goes in `/home/lb/drone_name` (bound to that drone's MAC in `drone_name.mac`, so a cloned card does not carry it over). The old IP-derived names (`bumblebee-4` etc.) and the hostname `lb` are retired. See `drone/ros2_ws/src/bumblebee/scripts/set_identity.sh`.

**Wi-Fi and setup**
- With no known network in range the drone raises its hotspot `Bumblebee-XXXX` (same XXXX as its name, password `12345678`, drone at `10.42.0.1`) within seconds.
- The GCS **Add drone** button sends your Wi-Fi to the drone over that hotspot; the drone joins it and, if the join fails (e.g. wrong password), reports why.
- Wi-Fi power save is off (`drone/system/networkmanager/conf.d/zz-bumblebee-wifi-powersave.conf`), so Bonjour discovery no longer drops out and video/telemetry no longer stutter.
- Bonjour service `_bumblebee._tcp` with TXT `name`, `id`, `ros_domain`, `rosbridge=9090`, `mjpeg=8080`, `metrics=8888`, `api=8765` — the GCS lists drones by name automatically.

**Several drones on one Wi-Fi**
- Each drone has its own `ROS_DOMAIN_ID` (1–101) derived from its MAC (`drone/ros2_ws/src/bumblebee/scripts/ros_domain.py`), written to `/etc/bumblebee/ros.env` (all ROS services and login shells) and `/etc/environment`.
- If another drone already advertises the same domain, the drone that notices moves to a free one; this is re-checked every minute (`bumblebee-identity-recheck.timer`). The flight stack is only restarted onto a new domain when PX4's own heartbeat says disarmed.
- rviz / rqt / `ros2` CLI on a laptop: `export ROS_DOMAIN_ID=<n>` of that drone first (see [Known limitations](#known-limitations)). Discovery range stays the ROS default (SUBNET).

**A more robust ROS 2 stack**
- Fast DDS over UDP for every service (`FASTDDS_BUILTIN_TRANSPORTS=UDPv4`) and larger socket buffers (`drone/system/sysctl.d/60-bumblebee-dds.conf`). With the default shared-memory transport the drone's nodes stopped exchanging data 1–2 minutes after start (Fast-DDS #6569).
- Flight controller link on `/dev/ttyAMA0`: the baud is auto-detected at every start (`drone/ros2_ws/src/bumblebee/scripts/fcu_detect.py`, a read-only probe for CRC-valid MAVLink frames, remembered in `/home/lb/.bumblebee/fcu_url`). The fixed 115200 in `mavros_params.yaml` is now only the default the detector falls back to.
- `start_bumblebee.sh` (`drone/system/start_bumblebee.sh`) waits up to 20 s for the first NTP sync; `bumblebee-clock-jump.timer` restarts the ROS services if the clock jumps later (flight stack only when PX4 says disarmed).
- `bumblebee-ros-watchdog.service`: if `/mavros/state` stops arriving through rosbridge, it restarts the ROS services — only when PX4 says disarmed, with a 60 s grace period after a stack start, at most 3 restarts per boot and a 10 min back-off.

**RC helpers, LED and sound**
- `wheel_rc.py` / `servo_rc.py`: no RC signal (0 µs, or outside 800–2200 µs) now means STOP / leave the servo alone, and the wheel stops if no RC frame arrives for 1 s. Before 1.0.1, RC off meant "wheel full reverse".
- New LED/sound shows Party, Siren, Alarm and Victory, and the Rainbow Theater LED animation (`drone/ros2_ws/src/bumblebee/examples/animations/`; in the macOS GCS).

**Updating without reflashing**
- `drone/tools/make_bundle.sh` builds `bumblebee-update.tgz`; on the drone, as `lb`: `tar -xzf bumblebee-update.tgz && bash bb-update/install_on_drone.sh`. It refuses if PX4 reports armed or unknown (`--force` only on the ground), backs up everything it replaces and writes `~/.bumblebee-update/<timestamp>/rollback.sh`. Reboot afterwards (also after a rollback).
- `drone/tools/check_drone.sh` — read-only health report (services, network, Bonjour record, ROS domain, flight controller link).

**Ground station: Bumblebee GCS 1.1.0**
- Ready to run, nothing to build: Mac (universal, Apple Silicon + Intel, macOS 14+) and Windows 10/11 x64 (self-contained).
- Drones are listed automatically by name; **Add drone** sets a new drone up.
- Built by `.github/workflows/ci.yml`, which also runs the drone unit tests on every push.

## Downloads

| Artifact | Download | Size | SHA-256 |
|---|---|---|---|
| Drone SD image (`bumblebee-1.0.1-rpi5.img.xz`) | [GitHub release v1.0.1](https://github.com/futureLabKezad/bumblebee-students/releases/tag/v1.0.1) | 2.0 GB (8.4 GB unpacked) | `0a3327e0ffed502d9fef194eb672114b251c20c5523ec0eb56639b7a6bd00c27` |
| GCS 1.1.0, macOS (`BumblebeeGCS-1.1.0-mac.dmg`) | [GitHub release gcs-v1.1.0](https://github.com/futureLabKezad/bumblebee-students/releases/tag/gcs-v1.1.0) | ~5.7 MB | `.sha256` file next to it on the release |
| GCS 1.1.0, Windows (`BumblebeeGCS-1.1.0-windows-x64.zip`) | [GitHub release gcs-v1.1.0](https://github.com/futureLabKezad/bumblebee-students/releases/tag/gcs-v1.1.0) | ~73 MB | `.sha256` file next to it on the release |
| Gazebo simulator, Windows | unchanged — see [Release v1.0.0](Release‐v1.0.0) | ~3.7 GB | on the v1.0.0 page |

Verify a download:

```bash
shasum -a 256 bumblebee-1.0.1-rpi5.img.xz                  # macOS/Linux
certutil -hashfile bumblebee-1.0.1-rpi5.img.xz SHA256       # Windows
```

## Flash the drone image

Any SD card of **16 GB or more**. Ubuntu 24.04, ROS 2 Jazzy, login `lb` / `lb`.

1. Install Raspberry Pi Imager (download link on [SD Card Image](SD‐Card‐Image#any-os--raspberry-pi-imager-easiest)).
2. *Device* → **Raspberry Pi 5**.
3. *Operating System* → **Use custom** → select `bumblebee-1.0.1-rpi5.img.xz` (no need to unpack).
4. *Storage* → your SD card.
5. When Imager asks whether to apply OS customisation settings, answer **No**.
6. Insert the card into the drone and power it on. With no known Wi-Fi in range it raises the hotspot `Bumblebee-XXXX` within seconds — add it to your Wi-Fi with **Add drone** in the GCS.

Command-line flashing and the first boot in detail: [SD Card Image](SD‐Card‐Image).

## Install the GCS

- **Mac**: open `BumblebeeGCS-1.1.0-mac.dmg` and drag the app to Applications. First launch: if macOS says it cannot verify the developer, System Settings → Privacy & Security → **Open Anyway**. Allow Location when asked — macOS only shows Wi-Fi names to apps that have it, and new drones are found by their hotspot name.
- **Windows**: unzip `BumblebeeGCS-1.1.0-windows-x64.zip` and run `BumblebeeGcs.exe` (nothing to install). If Windows shows "Windows protected your PC": More info → Run anyway. Allow Location (Settings → Privacy & security → Location) for Wi-Fi scanning.

More: [Ground Control Station](Ground‐Control‐Station).

## Upgrading from V1.0.0-beta

- **Reflash** with the 1.0.1 image (simplest). The card starts clean: no saved Wi-Fi networks and no custom name, so the drone comes up on its hotspot — add it with **Add drone**. PX4 firmware and parameters live on the flight controller and are not touched.
- **Or update in place** with the bundle from `drone/tools/make_bundle.sh` (see above): keeps the drone's Wi-Fi networks; reboot afterwards.
- After reflashing, your laptop may warn that the drone's SSH host key changed (each drone now generates its own). Remove the old key once: `ssh-keygen -R <drone-ip>`.

**Rollback**: the V1.0.0-beta image stays available on [Release v1.0.0](Release‐v1.0.0). An in-place update is undone with `bash ~/.bumblebee-update/<timestamp>/rollback.sh` on the drone, then `sudo reboot`.

## Known limitations

- **Battery is not shown**: PX4 battery measurement is off (`BAT1_SOURCE = -1` in `PX4_parameters/*.params`), so the app shows "—". Check the pack with a LiPo checker.
- **ESCs beep** after about 10 minutes at zero throttle (ESC beacon). Harmless — an ESC firmware setting.
- The **ArUco map picture** appears only when the drone is armed or in OFFBOARD (`aruco_detect` `gate_by_flight_state`).
- rviz / rqt / `ros2` CLI on a laptop see nothing until you `export ROS_DOMAIN_ID=<n>` of that drone. `<n>` is in `/etc/bumblebee/ros.env` on the drone, in the Bonjour TXT `ros_domain`, and printed by `drone/tools/check_drone.sh`. See [Visualization (rviz, rqt)](Visualization‐rviz‐rqt).
- Unchanged from v1.0.0: optical flow is disabled — positioning is ArUco-only ([Optical Flow](Optical‐Flow)).

## License

Apache License 2.0 — free to use, modify and redistribute; the FutureLab copyright and `NOTICE` file must be preserved. Components derived from the Clover project (Copter Express Technologies) keep their MIT license notices.

**Related**: [Home](Home) · [SD Card Image](SD‐Card‐Image) · [Ground Control Station](Ground‐Control‐Station) · [Wi-Fi Connection](Wi‐Fi‐Connection) · [Release v1.0.0](Release‐v1.0.0)

---

**Up**: [Home](Home)

# Quick Start — first flight in 10 minutes

This walkthrough takes you from a powered-off drone to a complete autonomous ArUco mission. You will not write any code in this chapter — the goal is to verify the drone is alive and to see it fly.

> Before you start, read [Safety](Safety). Keep a clear 3-metre radius around the drone, and have your RC transmitter in hand with the kill switch ready.

> Every `<drone-ip>` in this wiki means "your drone's address on your Wi-Fi network": its name `bumblebee-xxxx.local` (last 4 hex digits of its wlan0 MAC, shown as `Bumblebee-XXXX` in the GCS) or its IP. On the drone's own hotspot it is `10.42.0.1`. See [Wiki conventions](Home#wiki-conventions).

> This page describes drone image **1.0.1** ([Release v1.0.1](Release‐v1.0.1)). A freshly flashed card has no Wi-Fi saved: the drone starts on its own hotspot and you add it to your Wi-Fi in Step 2.

## What you need

| Item | Notes |
|---|---|
| Bumblebee drone | Battery charged — full 6S pack reads **25.2 V** (4.20 V/cell × 6); minimum to fly **23.0 V** |
| Workstation (macOS, Windows or Linux laptop) | With `ssh` installed |
| [Bumblebee GCS](Ground‐Control‐Station) app 1.2.0 | Mac or Windows; needed for **Add drone** (putting a new drone on your Wi-Fi) |
| A Wi-Fi network for the drone and the workstation | iPhone Personal Hotspot in the lab; could be any AP elsewhere |
| RC transmitter | Powered on, bound, kill switch armed |
| Printed ArUco map | Default markers: IDs 0, 1, 2, 3, 11, 12, 13 (two vertical columns) |

## Step 1 — Power on the drone

1. Place the drone on the floor, props clear of people and walls.
2. Plug in the 6S battery to the XT60 connector.
3. The drone beeps as the FCU boots. The Pi 5 takes ~30 seconds to come up, plus an extra 15 seconds before `bumblebee.service` runs; its start script then waits up to 20 s for the first NTP clock sync and detects the flight controller's baud rate before launching ROS 2.
4. Wait until you see the RGB LED strip animation — that signals the stack is launched.

## Step 2 — Connect your workstation to the same Wi-Fi as the drone

> The lab default is an iPhone hotspot. Whatever Wi-Fi the drone joins, your workstation needs to be on the same network. See [Wi-Fi Connection](Wi‐Fi‐Connection) for client-mode and hotspot details.

1. Turn on Personal Hotspot on your iPhone (or use any Wi-Fi) and join it on your workstation.
2. **New drone, or the drone does not know this Wi-Fi yet:** with no known network in range the drone raises its own hotspot `Bumblebee-XXXX` within seconds. Open the Bumblebee GCS app, press **Add drone**, pick the drone and enter your Wi-Fi password. The app sends your Wi-Fi to the drone over its hotspot; the drone joins it and appears in the app's list by name. If the join fails (e.g. wrong password), the app shows the reason the drone reports.
3. **Drone already set up:** it joins a known network automatically at boot and the GCS lists it by name.
4. Verify it is online:

```bash
ping -c 3 bumblebee-xxxx.local     # or: ping -c 3 <drone-ip>
```

If you get no replies, join the drone's hotspot `Bumblebee-XXXX` (password `12345678`) and use `10.42.0.1` — see [Wi-Fi Connection](Wi‐Fi‐Connection).

## Step 3 — SSH into the drone

```bash
ssh lb@<drone-ip>          # e.g. ssh lb@bumblebee-xxxx.local, or ssh lb@10.42.0.1 on the drone's hotspot
# password: lb
```

You should land in `/home/lb`. Every drone generates its own SSH host keys on first boot, so after reflashing a card your workstation may warn "REMOTE HOST IDENTIFICATION HAS CHANGED" — remove the old key once with `ssh-keygen -R <drone-ip>`. See [SSH Access](SSH‐Access) for SSH-key setup so you do not type the password every time.

## Step 4 — Check the stack is running

```bash
systemctl status bumblebee
```

Expected output (truncated):

```
● bumblebee.service - Bumblebee ROS2 Launch
     Loaded: loaded (/etc/systemd/system/bumblebee.service; enabled)
     Active: active (running) since ...
   Main PID: 1234 (ros2)
```

Now list ROS 2 nodes. Each drone has its own `ROS_DOMAIN_ID`; an SSH login shell on the drone already has it (from `/etc/bumblebee/ros.env`), so you see this drone's nodes only:

```bash
source /opt/ros/jazzy/setup.bash
ros2 node list
```

You should see at least:

```
/mavros
/mavros/mavros
/simple_offboard
/main_camera
/main_camera/main_camera_fix
/second_camera
/aruco_detect
/vpe_publisher
```

If `/mavros` is missing, see [Common Errors](#common-errors) below.

For a full read-only health report (services, Wi-Fi, Bonjour record, ROS domain, flight controller link), copy `drone/tools/check_drone.sh` from the repository to the drone and run `bash check_drone.sh` as `lb` — it changes nothing.

## Step 5 — Confirm ArUco detection

> `aruco_detect` only processes camera frames while the drone is **armed or in OFFBOARD** (parameter `gate_by_flight_state`, on by default) — that is also why the GCS shows the ArUco map picture only then. On the ground and disarmed, the two checks below stay silent; that is expected, not a fault.

Hold the drone above the printed ArUco map (or place the map under it) and check:

```bash
ros2 topic echo /aruco_detect/markers -n 1
```

Expected (sample):

```yaml
header:
  stamp: { sec: 1716383421, nanosec: 123456789 }
  frame_id: main_camera_optical
markers:
  - id: 11
    pose:
      position: { x: 0.05, y: -0.02, z: 0.68 }
      orientation: { x: 0.0, y: 0.0, z: 0.0, w: 1.0 }
  - id: 12
    pose:
      position: { x: 0.05, y: 0.18, z: 0.68 }
      ...
```

If `markers: []` is printed forever, the camera does not see the map. Move the drone over the map and try again.

You can also confirm `vpe` is publishing into MAVROS:

```bash
ros2 topic hz /mavros/mavros/vision_pose/pose_cov
```

Expected: ~30 Hz. If it is silent, the gate in `vpe_fix.py` is not open — see [Vision Pose Pipeline](Vision‐Pose‐Pipeline).

## Step 6 — Run a sample mission

The simplest mission is `flight_marker.py`: takeoff, navigate to the centre of the ArUco map, hover, land.

```bash
python3 ~/ros2_ws/src/bumblebee/examples/flight/flight_marker.py
```

Expected log output:

```
[INFO] enable_safe_interrupt: Ctrl+C will land
[INFO] takeoff: arming + OFFBOARD + climb to 1.5
[INFO] navigate_wait: x=0.0 y=0.0 z=1.5 frame=aruco_map tol=0.15
[INFO] hover 3.0s
[INFO] safe_land
```

The drone should arm, climb to about 1.5 m, hover briefly over the map, then descend.

**Always keep one hand on the RC kill switch.** If anything looks wrong — drift, oscillation, sudden climb — flip the kill switch.

## Common Errors

| Symptom | Likely cause | Fix |
|---|---|---|
| `ssh: connect to host <drone-ip> port 22: Operation timed out` | Drone not on your Wi-Fi | Add it with **Add drone** in the GCS, or join its hotspot `Bumblebee-XXXX` (password `12345678`) and use `10.42.0.1`. |
| `WARNING: REMOTE HOST IDENTIFICATION HAS CHANGED!` | Card was reflashed; the drone made new SSH host keys | `ssh-keygen -R <drone-ip>`, then connect again. |
| `systemctl status bumblebee` shows `failed` | Stack crashed at boot | `journalctl -u bumblebee -n 100` to see why. Most often: FCU not connected. |
| `ros2 node list` shows only `/mavros` (no `/mavros/mavros`) | MAVLink not connecting to FCU | Check the UART cable to PX4 TELEM2. Run `sudo dmesg \| grep ttyAMA0`. The baud is auto-detected at every start: `grep fcu_detect /tmp/bumblebee.log` shows what was found. |
| rviz / rqt / `ros2 topic list` **on your laptop** shows none of the drone's topics | Laptop is on a different ROS domain | `export ROS_DOMAIN_ID=<n>` of that drone (`<n>` is in `/etc/bumblebee/ros.env` on the drone, or printed by `check_drone.sh`). |
| `ros2 topic echo /aruco_detect/markers` always empty | Drone disarmed and not in OFFBOARD (detection is gated — expected), or camera not aimed at map, or wrong camera | The ArUco map must be under the **downward** camera (`/dev/main_camera`). |
| `navigate` times out at 15 sec with `auto_arm=True` | Arming failed | Check the battery with a LiPo checker — PX4 battery measurement is off on this build (`BAT1_SOURCE = -1`), so the drone does not report voltage (the GCS shows "—"). |
| Drone climbs, drifts immediately, then lands | EKF not fused vision pose | `ros2 topic hz /mavros/mavros/vision_pose/pose_cov` — must be ~30 Hz. If 0, see [Vision Pose Pipeline](Vision‐Pose‐Pipeline). |
| `flight_marker.py` errors `ModuleNotFoundError: drone` | `examples/` not on path | The script auto-inserts the path; if you copied the script elsewhere, add `sys.path.insert(0, '/home/lb/ros2_ws/src/bumblebee/examples')` at the top. |

## Next steps

- [Drone Py API](Drone‐Py‐API) — write your own flight script
- [Glossary](Glossary) — clear up the ROS 2 vocabulary
- [Hardware Overview](Hardware‐Overview) — what is physically on the airframe

**Related**: [Safety](Safety) · [Wi Fi Connection](Wi‐Fi‐Connection) · [SSH Access](SSH‐Access) · [Drone Py API](Drone‐Py‐API) · [Troubleshooting](Troubleshooting)

---

◀ **Previous**: [Introduction](Introduction) · **Up**: [Home](Home) · **Next**: [Glossary](Glossary) ▶

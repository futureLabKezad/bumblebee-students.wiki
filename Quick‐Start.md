# Quick Start — first flight in 10 minutes

This walkthrough takes you from a powered-off drone to a complete autonomous ArUco mission. You will not write any code in this chapter — the goal is to verify the drone is alive and to see it fly.

> Before you start, read [Safety](Safety.md). Keep a clear 3-metre radius around the drone, and have your RC transmitter in hand with the kill switch ready.

> Every `<drone-ip>` in this wiki means "the IP address your drone has on your Wi-Fi network". The lab default is `172.20.10.3` on an iPhone hotspot. See [Wiki conventions](Home.md#wiki-conventions).

## What you need

| Item | Notes |
|---|---|
| Bumblebee drone | Battery charged — full 6S pack reads **25.2 V** (4.20 V/cell × 6); minimum to fly **23.0 V** |
| Workstation (macOS or Linux laptop) | With `ssh` installed |
| Wi-Fi network the drone is provisioned for | iPhone Personal Hotspot in the lab; could be any AP elsewhere |
| RC transmitter | Powered on, bound, kill switch armed |
| Printed ArUco map | Default markers: IDs 0, 1, 2, 3, 11, 12, 13 (two vertical columns) |

## Step 1 — Power on the drone

1. Place the drone on the floor, props clear of people and walls.
2. Plug in the 6S battery to the XT60 connector.
3. The drone beeps as the FCU boots. The Pi 5 takes ~30 seconds to come up, plus an extra 15 seconds before `bumblebee.service` runs.
4. Wait until you see the RGB LED strip animation — that signals the stack is launched.

## Step 2 — Connect your workstation to the same Wi-Fi as the drone

> The lab default is an iPhone hotspot. Whatever Wi-Fi the drone is configured to join, your workstation needs to be on the same network. See [Wi-Fi Connection](Wi-Fi-Connection.md) for client-mode and AP-fallback details.

1. Turn on Personal Hotspot on your iPhone (same SSID as the drone is provisioned to).
2. Join the same hotspot on your workstation.
3. The drone joins this hotspot automatically at boot. Verify it is online:

```bash
ping -c 3 <drone-ip>
```

If you get no replies, fall back to the AP mode at `192.168.11.1` — see [Wi-Fi Connection](Wi-Fi-Connection.md).

## Step 3 — SSH into the drone

```bash
ssh lb@<drone-ip>
# password: lb
```

You should land in `/home/lb`. See [SSH Access](SSH-Access.md) for SSH-key setup so you do not type the password every time.

## Step 4 — Check the stack is running

```bash
systemctl status bumblebee
```

Expected output (truncated):

```
● bumblebee.service - Bumblebee ROS 2 stack
     Loaded: loaded (/etc/systemd/system/bumblebee.service; enabled)
     Active: active (running) since ...
   Main PID: 1234 (ros2)
```

Now list ROS 2 nodes:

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

## Step 5 — Confirm ArUco detection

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

Expected: ~30 Hz. If it is silent, the gate in `vpe_fix.py` is not open — see [Vision Pose Pipeline](Vision-Pose-Pipeline.md).

## Step 6 — Run a sample mission

The simplest mission is `flight_marker.py`: takeoff, navigate to the centre of the ArUco map, hover, land.

```bash
python3 ~/ros2_ws/src/bumblebee/examples/flight_marker.py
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
| `ssh: connect to host <drone-ip> port 22: Operation timed out` | Drone not on the hotspot | Check hotspot SSID matches. Fall back to AP mode `192.168.11.1`. |
| `systemctl status bumblebee` shows `failed` | Stack crashed at boot | `journalctl -u bumblebee -n 100` to see why. Most often: FCU not connected. |
| `ros2 node list` shows only `/mavros` (no `/mavros/mavros`) | MAVLink not connecting to FCU | Check the UART cable to PX4 TELEM2. Run `sudo dmesg \| grep ttyAMA0`. |
| `ros2 topic echo /aruco_detect/markers` always empty | Camera not aimed at map, or wrong camera | The ArUco map must be under the **downward** camera (`/dev/main_camera`). |
| `navigate` times out at 15 sec with `auto_arm=True` | Arming failed | Check battery voltage (`drone.get_telemetry().voltage`). Below 13.5 V PX4 refuses to arm. |
| Drone climbs, drifts immediately, then lands | EKF not fused vision pose | `ros2 topic hz /mavros/mavros/vision_pose/pose_cov` — must be ~30 Hz. If 0, see [Vision Pose Pipeline](Vision-Pose-Pipeline.md). |
| `flight_marker.py` errors `ModuleNotFoundError: drone` | `examples/` not on path | The script auto-inserts the path; if you copied the script elsewhere, add `sys.path.insert(0, '/home/lb/ros2_ws/src/bumblebee/examples')` at the top. |

## Next steps

- [Drone Py API](Drone-Py-API.md) — write your own flight script
- [Glossary](Glossary.md) — clear up the ROS 2 vocabulary
- [Hardware Overview](Hardware-Overview.md) — what is physically on the airframe

**Related**: [Safety](Safety.md) · [Wi Fi Connection](Wi-Fi-Connection.md) · [SSH Access](SSH-Access.md) · [Drone Py API](Drone-Py-API.md) · [Troubleshooting](Troubleshooting.md)

---

◀ **Previous**: [Introduction](Introduction.md) · **Up**: [Home](Home.md) · **Next**: [Glossary](Glossary.md) ▶

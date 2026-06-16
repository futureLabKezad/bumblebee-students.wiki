# Troubleshooting

Actionable flows for the most common failure modes on Bumblebee (ROS 2 Jazzy on Raspberry Pi 5, `<drone-ip>`). Each section is one symptom: try the checks top-to-bottom, the first hit wins.

For an inventory of confirmed quirks (things that look broken but are working as intended), see [Known Issues](Known-Issues.md). For where to read what, see [Logs](Logs.md).

---

## Drone unreachable over SSH

You ran `ssh lb@<drone-ip>` and got `No route to host`, `Operation timed out`, or `Connection refused`.

### 1. Are you on the right network?

The drone joins the **iPhone Personal Hotspot** (`172.20.10.0/28`). If your workstation is on home WiFi or office WiFi, that subnet doesn't exist.

```bash
ifconfig en0 | grep inet           # do you have an IP on the same subnet as the drone?
route -n get <drone-ip>           # is there a route?
```

If not — bring up the Wi-Fi network the drone is configured for (iPhone hotspot, your home router, lab access point, etc.) and let your workstation re-associate.

### 2. Did the drone fall back to AP mode?

If the drone can't see its configured Wi-Fi network, `wifi-watchdog.service` flips it to `bumblebee-hotspot` (the drone becomes an AP). In that mode the drone is at `192.168.11.1`.

```bash
ping <drone-ip>                   # primary
ping 192.168.11.1                  # fallback
sshpass -p lb ssh lb@192.168.11.1
```

Look for the SSID `bumblebee-xxxx` in your workstation's WiFi list.

### 3. Check the Wi-Fi LED on the drone

- **Solid green** — associated with a network
- **Blinking green** — searching / connecting
- **Off / red** — interface down (rare)

### 4. Hard reset

Long-press the power switch (5 s) to force-reboot. Wait ~30 s for the systemd boot sequence to complete and try SSH again.

### 5. Last resort — UART console

If you have a USB-UART adapter, you can attach to `/dev/ttyAMA0` directly. Power the drone, baud 115200. You'll see Ubuntu's tty login prompt.

See [Wi-Fi-Connection.md](Wi-Fi-Connection.md) for the full network model.

---

## `systemctl status bumblebee` shows "activating (auto-restart)"

The supervisor is trying to start the service but it dies fast enough to enter the restart backoff.

### 1. Read the journal — it has the traceback

```bash
ssh lb@<drone-ip> 'journalctl -u bumblebee -n 100 --no-pager'
```

Almost always it's a Python import error in one of the launched scripts, or a syntax error in `bumblebee.launch.py`. The traceback names the file and line.

### 2. Fix on your workstation, deploy, retry

```bash
# fix locally, then SCP to BOTH locations (per CLAUDE.md)
sshpass -p lb scp bumblebee.launch.py lb@<drone-ip>:~/ros2_ws/install/bumblebee/share/bumblebee/launch/bumblebee.launch.py
sshpass -p lb scp bumblebee.launch.py lb@<drone-ip>:~/ros2_ws/src/bumblebee/launch/bumblebee.launch.py

# restart
sshpass -p lb ssh lb@<drone-ip> 'echo lb | sudo -S systemctl restart bumblebee'
sshpass -p lb ssh lb@<drone-ip> 'systemctl status bumblebee --no-pager -l'
```

### 3. Check `/tmp/bumblebee.log` for the most recent attempt

`/tmp/bumblebee.log` may have output from the previous attempt that the journal doesn't capture (since the journal logs only what systemd sees during start, not what `ros2 launch` prints once running).

See [Logs.md](Logs.md) for log surfaces.

---

## `ros2 node list` is empty

You SSHed in, sourced ROS, ran `ros2 node list` — got nothing.

### 1. Did you source ROS?

```bash
source /opt/ros/jazzy/setup.bash
source /home/lb/ros2_ws/install/setup.bash
ros2 node list
```

### 2. Is the stack running?

```bash
systemctl status bumblebee --no-pager -l
```

If inactive — see "activating (auto-restart)" above.

### 3. `ROS_DOMAIN_ID` mismatch

The drone defaults to domain `0`. If you exported `ROS_DOMAIN_ID=42` in your shell, you'll see nothing.

```bash
echo $ROS_DOMAIN_ID                # should be empty or 0
unset ROS_DOMAIN_ID
```

### 4. DDS discovery sanity check

```bash
ros2 doctor --report | head -40
```

---

## MAVROS HEARTBEAT timeout / `connected: false`

`ros2 topic echo /mavros/state` shows `connected: false`, or `simple_offboard` logs `MAVROS not connected`.

### 1. Is the UART present?

```bash
ssh lb@<drone-ip> 'ls -la /dev/ttyAMA0'
```

If missing — kernel/dtoverlay issue, see `dmesg | grep -i ttyAMA`.

### 2. Is PX4 powered?

Look at the FCU board. It has its own LED (typically solid blue + blinking green). If dark — battery dead, connector loose, or board faulty.

### 3. Is the baud right?

It must be **115200** — see [Known Issues #2](Known-Issues.md). Verify:

```bash
ssh lb@<drone-ip> 'cat /home/lb/mavros_params.yaml | grep fcu_url'
# expected: fcu_url: /dev/ttyAMA0:115200

ssh lb@<drone-ip> 'stty -F /dev/ttyAMA0'
# expected: speed 115200 baud
```

If the file says 921600, fix it and restart `bumblebee.service`.

### 4. Is something else holding the port?

```bash
ssh lb@<drone-ip> 'sudo fuser /dev/ttyAMA0'
```

Should print only the MAVROS PID. If `getty` is on the port, disable it:

```bash
sudo systemctl disable --now serial-getty@ttyAMA0
```

---

## ArUco markers not detected

`drone.check_aruco(timeout=5)` returns `False`, or `vpe_fix` doesn't log any `markers=[...]`.

### 1. Is the camera publishing?

```bash
ros2 topic hz /main_camera/image_raw
# expected: ~10 Hz
```

If 0 Hz — camera issue (see "Camera image black or all-green" below).

### 2. Is the detector running and looking?

```bash
ros2 topic echo /aruco_detect/markers -n 1
```

If you get a `MarkerArray` with `markers: []` — the camera is fine but no marker is being **read**. Causes:
- Marker outside frame
- Too far / too small in pixels
- Out of focus (low light, motion blur)
- Wrong dictionary

Check the log:

```bash
grep aruco_detect /tmp/bumblebee.log | tail -20
```

Look for `aruco_detect ready (dict=1, length=…)` — `dict=1` is `DICT_4X4_100`. Your physical marker must come from the same dictionary.

### 3. Is the physical marker size correct?

In `map.txt`, each marker line is:

```
<id> <length_m> <x> <y> <z> <yaw>
```

`length_m` is the **side of the black square**, NOT including the white border. Measure with a ruler in meters. If you put `0.176` in `map.txt` but the black square is actually 0.20 m, the drone's range estimate will be off by ~14 %.

See [Sensor-Calibration.md](Sensor-Calibration.md) and the default ArUco map note in `MEMORY/project_aruco_map_default.md`.

### 4. Lighting

ArUco needs decent contrast. Direct sunlight on the marker washes it out; very low light makes the camera's auto-exposure raise gain → noise → unreadable.

---

## Drone arms then immediately disarms

You called `drone.takeoff()` or armed manually in QGC, the motors spin up for ~1 second, then stop.

### 1. PX4 preflight rejection

Connect QGC to `tcp://<drone-ip>:5760`. The error banner at the top names the rejecting check (GPS, EKF, magnetometer, baro, etc.). EKF-related rejections usually mean vision pose hasn't converged.

### 2. SD card full

PX4 logs to its SD card on every arm. A full card causes immediate disarm.

```bash
ssh lb@<drone-ip> 'df -h'
```

Anything at 100 % is a candidate. The drone's own SD (RPi) being full doesn't cause this — only the PX4 SD does. Pull the PX4 SD card to clean it.

### 3. EKF2 hasn't converged

PX4 needs ~5–10 s of vision pose / GPS before it'll accept arm. Wait, or in your script:

```python
drone.wait_position_stable()   # blocks until EKF2 is happy
drone.takeoff(height=1.0)
```

### 4. Vision pose gate not open

`vpe_fix.py` gates vision pose to PX4 by mode. If you arm while in MANUAL/STABILIZED, the gate is closed and PX4 sees no vision — EKF degrades, preflight may fail. Arm via OFFBOARD (which is what `drone.takeoff()` does).

---

## Drone takes off then drifts

It hovers for a moment, then translates sideways or rotates. Symptoms point at the position estimate.

### 1. Is the VPE gate open?

```bash
grep vpe_fix /tmp/bumblebee.log | tail -20
```

Look for `vpe_fix: gate OPEN (OFFBOARD)`. If you see only `gate CLOSED` — vision pose is being suppressed; the drone is on baro+IMU only and **will drift**.

### 2. Is PX4 actually fusing vision?

`EKF2_EV_CTRL` must be `15` (bitmask: horizontal pos + vertical pos + yaw + speeds). `vpe_fix.py` writes this, but it can revert if PX4 was rebooted independently. From the drone:

```bash
ros2 service call /mavros/mavros/param/get rcl_interfaces/srv/GetParameters '{names: [EKF2_EV_CTRL]}'
```

See `MEMORY/project_vpe_gate_params.md` for the full param set.

### 3. ArUco pose going stale

If the drone flies away from the markers, ArUco-derived pose stops. PX4 falls back to baro+IMU only and will drift slowly. Add more markers along the path or shorten the flight.

```bash
ros2 topic hz /aruco_detect/markers
# expected: 10 Hz while at least one marker is in view
```

### 4. Camera calibration is the default placeholder

See [Known Issues #6](Known-Issues.md). 5–10 cm of accumulated drift over a 7-marker trajectory can come from this alone.

---

## Camera image black or all-green

The MJPEG stream at `http://<drone-ip>:8080/stream?topic=/main_camera/image_raw` is black, green, or a tile pattern.

### 1. libcamera shim env not set

`v4l2_camera` needs `LD_PRELOAD` + `LD_LIBRARY_PATH` + `LIBCAMERA_IPA_MODULE_PATH` from `bumblebee.launch.py`. If you started `v4l2_camera` by hand without sourcing the env, you'll get green frames. Restart the service:

```bash
sshpass -p lb ssh lb@<drone-ip> 'echo lb | sudo -S systemctl restart bumblebee'
```

### 2. 5-row tile artifact visible

That's the raw PiSP ISP output. `camera_fix.py` is supposed to extract every 5th row and re-encode to RGB. If you see the tile pattern, `camera_fix` died:

```bash
ros2 node list | grep camera_fix
# expected: /main_camera/main_camera_fix and /second_camera/second_camera_fix
```

If missing — check `/tmp/bumblebee.log` for the Python traceback.

### 3. Camera ribbon loose

`dmesg | grep -i ov5647` — `failed to start sensor` means the CSI ribbon connector lifted. Power down, reseat, power up.

See [Camera.md](Camera.md) for the full pipeline.

---

## I2C peripheral (LED / servo / wheel) not responding

LEDs don't change color, servo doesn't move, drive wheel doesn't spin.

### 1. Is the slave on the bus?

```bash
ssh lb@<drone-ip> 'sudo i2cdetect -y 1'
```

Expected: address `30` visible. If it's not — slave is stuck or unpowered.

### 2. Bus stuck — run the recovery service

After a reboot the ATtiny slave at `0x30` sometimes hangs the I2C state machine. There's a service for exactly this:

```bash
sshpass -p lb ssh lb@<drone-ip> 'echo lb | sudo -S systemctl restart i2c-recover'
sshpass -p lb ssh lb@<drone-ip> 'echo lb | sudo -S systemctl restart bumblebee'
```

### 3. Don't write to I2C from timers

Per `MEMORY/feedback_i2c_safety.md`: never write to I2C from periodic timers or failsafe handlers — it can lock the bus and require a physical reset. The LED service writes once at startup and on explicit commands only.

### 4. Last resort — physical reset

Power-cycle the drone (full power off → wait 5 s → power on). The ATtiny will re-initialize cleanly.

---

## No video stream on `:8080`

`http://<drone-ip>:8080/stream?topic=/main_camera/image_raw` doesn't load.

### 1. Is `ros_mjpeg_server` running?

```bash
ssh lb@<drone-ip> 'ps -ef | grep ros_mjpeg'
```

Should show one `python3 ros_mjpeg_server.py` process. If missing — see `/tmp/bumblebee.log` for the traceback.

### 2. Is the stack up at all?

```bash
systemctl status bumblebee --no-pager -l
```

Inactive → start with the launch-args flow above.

### 3. Is the camera publishing?

```bash
ros2 topic hz /main_camera/image_raw
```

If 0 Hz — `:8080` is fine, the camera is the problem.

### 4. Is port `:8080` actually open?

```bash
nmap -p 8080 <drone-ip>
```

Should be `open`. If `closed` or `filtered`, the server isn't bound.

See [Video-Stream.md](Video-Stream.md) for the stream architecture.

---

## When in doubt

1. **Read the log** — `tail -f /tmp/bumblebee.log` ([Logs.md](Logs.md)).
2. **Restart the stack** — `sudo systemctl restart bumblebee`.
3. **Reboot the drone** — clears I2C / camera / UART issues.
4. **Capture a bug report** — see [Logs.md](Logs.md) "Capturing a full bug report".

If the behavior survives reboot **and** is documented in [Known Issues](Known-Issues.md), it's a known quirk; don't keep digging.

**Related**: [Logs](Logs.md) · [Known Issues](Known-Issues.md) · [System Self Check](System-Self-Check.md) · [Launch Pipeline](Launch-Pipeline.md)

---

◀ **Previous**: [Known Issues](Known-Issues.md) · **Up**: [Home](Home.md) · **Next**: [Quiz](Quiz.md) ▶

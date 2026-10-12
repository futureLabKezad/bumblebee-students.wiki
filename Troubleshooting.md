# Troubleshooting

Actionable flows for the most common failure modes on Bumblebee (ROS 2 Jazzy on Raspberry Pi 5, SD image 1.0.1). `<drone-ip>` below means `bumblebee-xxxx.local` (the drone's name, from the last 4 hex digits of its wlan0 MAC) or its IP. Each section is one symptom: try the checks top-to-bottom, the first hit wins.

For an inventory of confirmed quirks (things that look broken but are working as intended), see [Known Issues](Known‐Issues). For where to read what, see [Logs](Logs).

**First, a quick health report.** `drone/tools/check_drone.sh` is read-only (changes nothing). Copy it to the drone and run it as `lb`:

```bash
scp drone/tools/check_drone.sh lb@<drone-ip>:
ssh lb@<drone-ip> 'bash check_drone.sh'
```

It reports the name, the services, the Wi-Fi state and hotspot SSID, the Bonjour record, the listening ports, the flight-controller link (detected baud), the ROS 2 domain, the cameras, the MAVROS connection and recent errors.

---

## Drone unreachable over SSH

You ran `ssh lb@<drone-ip>` and got `No route to host`, `Operation timed out`, or `Connection refused`.

### 1. Are you on the right network?

The drone joins one of its saved Wi-Fi networks (a router, a lab access point or a phone hotspot). Your workstation must be on the **same** network.

```bash
ping bumblebee-xxxx.local          # does the name resolve and answer?
ifconfig en0 | grep inet           # do you have an IP on the same subnet as the drone?
route -n get <drone-ip>            # is there a route?
```

If not, bring up the Wi-Fi network the drone is configured for and let your workstation re-associate.

> Before 1.0.1 the lab drones joined an iPhone Personal Hotspot (`172.20.10.0/28`, drone at `172.20.10.3`). A freshly flashed 1.0.1 card has **no** saved networks: it starts on its hotspot until you add it with the GCS (**Add drone**).

### 2. Did the drone fall back to its hotspot?

If the drone can't see a saved Wi-Fi network, `wifi-watchdog.service` switches it to `bumblebee-hotspot` within seconds (the drone becomes an AP). Look for the SSID `Bumblebee-XXXX` (password `12345678`) in your workstation's Wi-Fi list, join it, and reach the drone at `10.42.0.1`:

```bash
ping 10.42.0.1
sshpass -p lb ssh lb@10.42.0.1
```

> Before 1.0.1 this page gave the fallback address as `192.168.11.1`.

If you used **Add drone** and the drone came back to its hotspot, the join failed. The GCS shows why (wrong password, network not found, no DHCP address). The same reason is in `last_error` of `curl -s http://10.42.0.1:8765/api/wifi/status`. See [Wi-Fi Connection](Wi‐Fi‐Connection).

### 3. Check the LED strips on the drone

With `notify-manager.service` running, the LED strips show the Wi-Fi state (`drone/ros2_ws/src/bumblebee/scripts/notify_manager.py`):

- **Cyan breathing**: the drone's own hotspot is up
- **Amber rotating ring**: not connected, searching / connecting
- **Rainbow**: connected to a Wi-Fi network
- **Red strobe**: the flight-controller link was up and dropped

If another script (an LED animation, the GCS's LED screen) holds the strips, they show that instead.

### 4. Hard reset

Long-press the power switch (5 s) to force-reboot. Wait ~30 s for the systemd boot sequence to complete and try SSH again.

### 5. Last resort: Ethernet cable

Plug in a network cable: `eth0` gets an address over DHCP from your router.

> Older versions of this page suggested a USB-UART console on `/dev/ttyAMA0` at 115200. On the Bumblebee, `/dev/ttyAMA0` is the **flight-controller link** (MAVLink to PX4, used by MAVROS), not a login console.

See [Wi-Fi-Connection.md](Wi‐Fi‐Connection) for the full network model.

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

See [Logs.md](Logs) for log surfaces.

---

## `ros2 node list` is empty

You SSHed in, sourced ROS, ran `ros2 node list` — got nothing.

### 1. Did you source ROS?

```bash
source /opt/ros/jazzy/setup.bash
source /home/lb/ros2_ws/install/setup.bash
ros2 node list
```

In a one-off `ssh lb@<drone-ip> 'cmd'`, cron job or other non-login shell, also `source /etc/profile.d/bumblebee-ros.sh` first: it sets this drone's `ROS_DOMAIN_ID` and `FASTDDS_BUILTIN_TRANSPORTS=UDPv4` from `/etc/bumblebee/ros.env`.

### 2. Is the stack running?

```bash
systemctl status bumblebee --no-pager -l
```

If inactive — see "activating (auto-restart)" above.

### 3. `ROS_DOMAIN_ID` mismatch

Since 1.0.1 each drone runs in its own ROS 2 domain (`ROS_DOMAIN_ID` 1–101, derived from its MAC by `scripts/ros_domain.py`), so several drones on one Wi-Fi never see each other's topics. All ROS services and login shells read it from `/etc/bumblebee/ros.env`. Your shell must use the **same** domain:

```bash
grep ROS_DOMAIN_ID /etc/bumblebee/ros.env   # the drone's domain
echo $ROS_DOMAIN_ID                          # must be the same number
```

If they differ (for example you exported another value, or the shell was not a login shell), run `source /etc/profile.d/bumblebee-ros.sh`.

**On a laptop** (rviz, rqt, `ros2` CLI): `export ROS_DOMAIN_ID=<n>` of that drone. `<n>` is in `ros.env` on the drone, in the drone's Bonjour TXT record `ros_domain`, and printed by `check_drone.sh`. If another drone on the Wi-Fi already used the same domain, one of them moved to a free one (re-checked every minute), so look the number up again rather than remembering it.

> Before 1.0.1 every drone used domain `0` (the ROS default), and all drones on one Wi-Fi shared one ROS graph.

### 4. DDS discovery sanity check

```bash
ros2 doctor --report | head -40
```

The drone's services use Fast DDS over UDP only (`FASTDDS_BUILTIN_TRANSPORTS=UDPv4`, set in the systemd drop-in `ros-env.conf` and in `ros.env`), with 4–8 MB socket buffers (`/etc/sysctl.d/60-bumblebee-dds.conf`). Discovery range is the ROS default (`SUBNET`).

---

## ROS nodes stop exchanging data (GCS telemetry freezes)

The GCS shows no new telemetry, rosapi calls time out or the camera stops, typically a minute or two after power-on, while MAVROS still talks to the flight controller.

**Before 1.0.1** this happened regularly: with Fast DDS's default shared-memory transport the drone's nodes stopped exchanging data 1–2 minutes after start (Fast-DDS #6569). It never recovered without a restart. 1.0.1 fixes it with the UDP transport and bigger socket buffers (see above), and adds three safety nets:

- `start_bumblebee.sh` waits up to 20 s for the first NTP sync before starting the stack (the Pi has no RTC, and nodes running across a clock jump stop exchanging data).
- `bumblebee-clock-jump.timer` restarts the ROS services if the clock jumps later. The flight stack is restarted only when PX4 says disarmed.
- `bumblebee-ros-watchdog.service`: if `/mavros/state` stops arriving through rosbridge, it restarts the ROS services. It only does so when PX4's own heartbeat says disarmed, after a 60 s grace period, at most 3 times per boot and with a 10 min back-off.

What did they do?

```bash
journalctl -u bumblebee-ros-watchdog -n 50 --no-pager
journalctl -u bumblebee-clock-jump -n 20 --no-pager
```

If the watchdog says it gave up, or the problem happened while armed, land, disarm, and restart the stack yourself (`sudo systemctl restart bumblebee`) or reboot.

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

### 3. Was the baud detected?

Since 1.0.1 the baud is **auto-detected at every start** of `bumblebee.service`: `scripts/fcu_detect.py` listens on `/dev/ttyAMA0` (read-only, it never sends anything) and picks the rate at which CRC-valid MAVLink frames arrive. The typical PX4 setting is **921600**. The result is remembered in `/home/lb/.bumblebee/fcu_url`. The fixed `fcu_url: /dev/ttyAMA0:115200` in `/home/lb/mavros_params.yaml` is now only the default the detector falls back to. Check what it found:

```bash
ssh lb@<drone-ip> 'cat /home/lb/.bumblebee/fcu_url'
# e.g. /dev/ttyAMA0:921600

ssh lb@<drone-ip> 'grep -a fcu_detect /tmp/bumblebee.log | tail -3'
# "flight controller found at ..." or "flight controller talks at N baud, not the configured M; using ..."
```

If the log says `no MAVLink on /dev/ttyAMA0 at any tested rate (flight controller off?)`, the flight controller was silent when the stack started (unpowered, still booting, or a loose cable). Fix that, then `sudo systemctl restart bumblebee` to detect again. There is no need to edit the baud in `mavros_params.yaml` any more.

> Before 1.0.1 the baud was fixed at 115200 and had to match PX4's `SER_TEL1_BAUD` by hand. The two parameter snapshots in `PX4_parameters/` differ (921600 vs 115200), see [Known Issues #2](Known‐Issues).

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

### 0. Is the drone armed or in OFFBOARD?

`aruco_detect` only processes camera frames while the drone is **armed or in OFFBOARD** (parameter `gate_by_flight_state`, default on). On the ground, disarmed, `/aruco_detect/markers` stays empty and the GCS's ArUco map picture does not appear. That is expected, not a fault.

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

See [Sensor-Calibration.md](Sensor‐Calibration) and the default ArUco map note in `MEMORY/project_aruco_map_default.md`.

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

`EKF2_EV_CTRL` must be `15` (bitmask: horizontal pos + vertical pos + yaw + speeds). It lives in PX4 flash — the current `vpe_fix.py` does not write it (older versions toggled it); if it is wrong, the maintainer fixes it in QGC. From the drone:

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

### 4. Is the camera calibration the default placeholder?

```bash
grep -A3 camera_matrix ~/.ros/camera_info/main_camera_640x480.yaml
```

If it shows `560.0, 0, 320.0, …` it is the placeholder, see [Known Issues #6](Known‐Issues). 5–10 cm of accumulated drift over a 7-marker trajectory can come from this alone. The V1.0.0-beta and 1.0.1 images carry a fisheye (`equidistant`) calibration instead (repository copy: `drone/system/camera/camera_info/main_camera_640x480.yaml`).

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

See [Camera.md](Camera) for the full pipeline.

---

## I2C peripheral (LED / servo / wheel) not responding

LEDs don't change color, servo doesn't move, drive wheel doesn't spin.

### 0. Wheel or servo on RC: is the transmitter on?

`wheel_rc.py` (CH7) and `servo_rc.py` (CH9) treat "no RC signal" (0 µs, or anything outside 800–2200 µs) as **stop** for the wheel and **leave it alone** for the servo. The wheel also stops if no RC frame arrives for 1 s. So with the transmitter off, a wheel that doesn't spin is expected. Before 1.0.1, RC off meant "wheel full reverse".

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

See [Video-Stream.md](Video‐Stream) for the stream architecture.

---

## When in doubt

1. **Run the health report**: `bash check_drone.sh` on the drone (`drone/tools/check_drone.sh`, read-only).
2. **Read the log**: `tail -f /tmp/bumblebee.log` ([Logs.md](Logs)).
3. **Restart the stack**: `sudo systemctl restart bumblebee` (only on the ground, disarmed).
4. **Reboot the drone**: clears I2C / camera / UART issues.
5. **Capture a bug report**: see [Logs.md](Logs) "Capturing a full bug report".

If the behavior survives reboot **and** is documented in [Known Issues](Known‐Issues), it's a known quirk; don't keep digging.

**Related**: [Logs](Logs) · [Known Issues](Known‐Issues) · [System Self Check](System‐Self‐Check) · [Launch Pipeline](Launch‐Pipeline)

---

◀ **Previous**: [Known Issues](Known‐Issues) · **Up**: [Home](Home) · **Next**: [Quiz](Quiz) ▶

# Quiz

A short self-check question bank for the Bumblebee educational drone (ROS 2 Jazzy on Raspberry Pi 5, `<drone-ip>`). Twenty questions organized by topic. Each has one correct answer; the answer key is at the bottom.

Pair this with the rest of the wiki — every question references a page you can read for the explanation.

---

## Hardware (Q1–Q4)

**Q1.** Which board runs the high-level ROS 2 stack on the drone?
- A) Raspberry Pi 4
- B) Raspberry Pi 5
- C) NVIDIA Jetson Nano
- D) PX4 flight controller directly

*(See [Hardware-Overview.md](Hardware‐Overview), [Raspberry-Pi-Overview.md](Raspberry‐Pi‐Overview).)*

**Q2.** Which serial device on the RPi 5 is wired to the PX4 flight controller?
- A) `/dev/ttyUSB0`
- B) `/dev/ttyACM0`
- C) `/dev/ttyAMA0`
- D) `/dev/ttyS0`

*(See [Known-Issues.md](Known‐Issues) #2.)*

**Q3.** Since image 1.0.1, how does the drone choose the baud rate MAVROS uses to talk to PX4?
- A) It is always fixed at 115200 in the launch file
- B) `fcu_detect.py` listens on the UART at every start, picks the rate where CRC-valid MAVLink frames arrive, and remembers it
- C) The Bumblebee GCS app sends it to the drone
- D) It is always 57600

Before 1.0.1 it was fixed at 115200; the typical PX4 setting is 921600. *(See [Raspberry-Pi-Overview.md](Raspberry‐Pi‐Overview#serial-ports).)*

**Q4.** Which video device is the **downward-facing** main camera?
- A) `/dev/video0`
- B) `/dev/video8`
- C) `/dev/video1`
- D) `/dev/video10`

Note: the udev symlinks `/dev/main_camera` and `/dev/second_camera` resolve to one of these. *(See [Camera.md](Camera).)*

---

## ROS 2 basics (Q5–Q8)

**Q5.** Which command lists all currently running ROS 2 nodes?
- A) `rosnode list`
- B) `ros2 node list`
- C) `ros2 nodes`
- D) `ros2 ps`

*(See [ROS-2-and-Python.md](ROS‐2‐and‐Python).)*

**Q6.** Which ROS 2 distribution does the drone run?
- A) Foxy
- B) Humble
- C) Iron
- D) Jazzy

**Q7.** Where does `bumblebee.service` redirect stdout and stderr?
- A) `/var/log/bumblebee.log`
- B) `/tmp/bumblebee.log`
- C) `journalctl` only
- D) `~/bumblebee.log`

*(See [Logs.md](Logs).)*

**Q8.** What QoS does `/mavros/state` require?
- A) RELIABLE only
- B) BEST_EFFORT
- C) RELIABLE + TRANSIENT_LOCAL
- D) Default (RELIABLE + VOLATILE)

*(See `CLAUDE.md` "MAVROS 2.x Quirks" and [Known-Issues.md](Known‐Issues) "What CLAUDE.md gets right".)*

---

## drone.py API (Q9–Q12)

**Q9.** Which call returns the current drone position in the map frame?
- A) `ros2 topic echo /tf`
- B) `drone.get_telemetry(frame_id='map')`
- C) `ros2 service call /position`
- D) `drone.position()`

*(See [Drone-Py-API.md](Drone‐Py‐API).)*

**Q10.** Which `drone.py` helper **blocks** until the drone is within tolerance of its target?
- A) `drone.navigate(...)`
- B) `drone.navigate_wait(...)`
- C) `drone.move_to(...)`
- D) `drone.goto(...)`

**Q11.** What does `drone.navigate(..., auto_arm=True)` do?
- A) Sets PX4 to AUTO mode and arms
- B) Switches to OFFBOARD, arms, and starts moving toward the target
- C) Arms only — you must call `set_mode` separately
- D) Sends a takeoff request to PX4's MAVLink command interface

The service client timeout is 15 s because arming itself takes ~9 s.

**Q12.** Why does `drone.safe_land()` set `MPC_LAND_SPEED` to 0.4 m/s before landing?
- A) To pass the PX4 preflight check
- B) To reduce hard touchdown — slower descent is safer for the indoor frame
- C) Required by MAVROS 2.x
- D) It's a no-op; the default is already 0.4

---

## ArUco map (Q13–Q15)

**Q13.** What does the `length` field in `map.txt` measure?
- A) The diagonal of the marker
- B) The side of the white border (outer square)
- C) The side of the black square (inner square)
- D) The marker ID encoded as a length

*(See [Sensor-Calibration.md](Sensor‐Calibration) and `MEMORY/project_aruco_map_default.md`.)*

**Q14.** The default ArUco map on drone `<drone-ip>` contains which markers?
- A) `[0]` only
- B) `[0, 1, 2, 3]`
- C) `[0, 1, 2, 3, 11, 12, 13]`
- D) All markers in `DICT_4X4_100`

**Q15.** Which ROS 2 topic does the **vision pose** end up on (for PX4 EKF2 fusion)?
- A) `/mavros/vision_pose/pose`
- B) `/mavros/mavros/pose_cov`
- C) `/aruco_detect/markers`
- D) `/mavros/local_position/pose`

The first is the MAVROS 1 name and doesn't exist on this drone. *(See [Known-Issues.md](Known‐Issues) #3.)*

---

## MAVROS / QoS (Q16–Q18)

**Q16.** MAVROS 2.x runs **how many** ROS nodes inside a single process?
- A) 1
- B) 2 (`/mavros` and `/mavros/mavros`)
- C) 3
- D) 1 per plugin

**Q17.** At what frequency does `simple_offboard`'s setpoint timer publish to PX4?
- A) 10 Hz
- B) 30 Hz
- C) 50 Hz
- D) 100 Hz

PX4 in OFFBOARD requires a setpoint at least every 0.5 s, so 50 Hz gives margin.

**Q18.** Why must `lookupTransform` use `rclcpp::Time(0, 0, RCL_ROS_TIME)` instead of `now()`?
- A) `now()` returns wall time, not ROS time
- B) TF2 cannot extrapolate; the latest transform is always a few ms behind the clock
- C) MAVROS rewrites the timestamp
- D) `now()` is not thread-safe

---

## Safety (Q19–Q20)

**Q19.** Why should you never write to I2C from a periodic timer or failsafe handler?
- A) It locks the I2C bus and can require a **physical reset** to recover
- B) It violates ROS 2 thread-safety rules
- C) It exceeds the I2C clock budget
- D) It corrupts the ATtiny firmware

*(See `MEMORY/feedback_i2c_safety.md`.)*

**Q20.** A `VER: autopilot version service timeout` warning in `/tmp/bumblebee.log` means:
- A) PX4 has crashed; restart the FCU
- B) The UART cable is broken
- C) Harmless — PX4 can't reply inside the MAVROS window (seen at 115200 baud); MAVROS falls back to default capabilities
- D) MAVROS is misconfigured

*(See [Known-Issues.md](Known‐Issues) #8.)*

---

## Answer key

| # | Answer | Topic |
|---|---|---|
| 1 | B | Hardware |
| 2 | C | Hardware |
| 3 | B | Hardware |
| 4 | B | Hardware |
| 5 | B | ROS 2 basics |
| 6 | D | ROS 2 basics |
| 7 | B | ROS 2 basics |
| 8 | C | ROS 2 basics |
| 9 | B | drone.py API |
| 10 | B | drone.py API |
| 11 | B | drone.py API |
| 12 | B | drone.py API |
| 13 | C | ArUco map |
| 14 | C | ArUco map |
| 15 | B | ArUco map |
| 16 | B | MAVROS / QoS |
| 17 | C | MAVROS / QoS |
| 18 | B | MAVROS / QoS |
| 19 | A | Safety |
| 20 | C | Safety |

---

## How to score yourself

| Score | What it means |
|---|---|
| **18–20 / 20** | Solid. You know the drone well enough to debug it. |
| **14–17 / 20** | Good base. Re-read the sections you missed — pay attention to MAVROS 2.x quirks. |
| **9–13 / 20** | You can fly scripts but you don't yet have a mental model of the system. Walk through [ROS-2-and-Python.md](ROS‐2‐and‐Python) and the [Drone-Py-API](Drone‐Py‐API) page. |
| **0–8 / 20** | Start with [Quick-Start.md](Quick‐Start), then [Hardware-Overview.md](Hardware‐Overview). Don't skip the [Safety](Safety) page. |

---

See also: [Quick-Start.md](Quick‐Start) · [Drone-Py-API.md](Drone‐Py‐API) · [Known-Issues.md](Known‐Issues) · [Safety.md](Safety)

**Related**: [Quick Start](Quick‐Start) · [Drone Py API](Drone‐Py‐API) · [Hardware Overview](Hardware‐Overview) · [Known Issues](Known‐Issues) · [Safety](Safety)

---

◀ **Previous**: [Troubleshooting](Troubleshooting) · **Up**: [Home](Home)

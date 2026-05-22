# Programming Introduction

This chapter explains how to write your very first Python script for Bumblebee, where it lives on the drone, and how to ship updates from your workstation. No previous ROS 2 experience is required — by the end you will own a working takeoff/hover/land script.

## Mental model

```
+-------------------+        +------------------+        +---------+
| Your workstation |  scp   | Raspberry Pi 5   |  UART  | PX4 FCU |
| (text editor)     | -----> | (<drone-ip>)    | -----> |         |
|                   |  ssh   |  Python script   | MAVLink|         |
+-------------------+ -----> +------------------+        +---------+
                                     |
                                     | import drone
                                     v
                              +------------------+
                              | drone.py library |
                              +------------------+
                                     |
                                     | ROS 2 service calls
                                     | /navigate, /land,
                                     | /get_telemetry
                                     v
                              +------------------+
                              | simple_offboard  |
                              | (C++ flight core)|
                              +------------------+
```

You write a Python file on your workstation. You copy it to the drone with `scp`. You `ssh` in and run it with `python3`. The script does `import drone` and calls things like `drone.takeoff(1.0)`. Internally `drone.py` is a thin Python wrapper that calls **ROS 2 services** on `simple_offboard`, the C++ flight core, which then sends **MAVLink** setpoints to PX4 over UART.

You never need to write C++. You almost never need to write low-level ROS 2 boilerplate either — the `drone` module hides it.

## Where scripts live

Scripts on the drone live in two parallel locations. **Both must be kept in sync.**

| Path | What it is | Used when |
|---|---|---|
| `~/ros2_ws/src/bumblebee/examples/` | Source tree (canonical) | `colcon build` reads from here |
| `~/ros2_ws/install/bumblebee/lib/bumblebee/` | Installed copies | `ros2 run bumblebee <script>.py` runs from here |

Most of the time you can just `scp` your script to the install path and run it directly — Python is not compiled, so the colcon step is optional. Just remember that the next `colcon build` will overwrite the install path with the source tree version. If you want a change to survive a rebuild, also copy it to `src/`.

## The `drone` module

The `drone` module is a single 717-line file at `~/ros2_ws/src/bumblebee/examples/drone.py`. It is not installed as a system Python package — you import it by inserting its folder onto `sys.path`:

```python
import sys
sys.path.insert(0, '/home/lb/ros2_ws/src/bumblebee/examples')
import drone
```

That two-line preamble is the entry point for every flight script. After it you have access to `drone.takeoff()`, `drone.fly_to()`, `drone.set_led()`, and everything else covered in [Drone Py API](Drone-Py-API.md).

The very first time you call any `drone.*` function, the module lazily initialises `rclpy`, creates a hidden ROS 2 node named `flight`, and connects to half a dozen service servers. This takes about one second. Subsequent calls are fast.

## Your first script

Save the following file on your workstation as `hello.py`:

```python
#!/usr/bin/env python3
"""Hello-world flight: arm, climb 1 m, hover 3 s, land."""
import sys
sys.path.insert(0, '/home/lb/ros2_ws/src/bumblebee/examples')
import drone

# Ctrl+C will trigger a safe landing instead of killing the process mid-air.
drone.enable_safe_interrupt()

# Refuse to fly if there is no ArUco marker in view -- EKF2 needs vision.
if not drone.check_aruco(timeout=10):
    print('No ArUco markers visible -- aborting.')
    sys.exit(1)

drone.takeoff(height=1.0, speed=0.5)
drone.hover(seconds=3.0)
drone.safe_land()
```

What it does, line by line:

| Line | Behaviour |
|---|---|
| `enable_safe_interrupt()` | Installs a SIGINT handler. `Ctrl+C` sets a flag instead of killing the process — the next `navigate_wait()` loop sees it and lands. |
| `check_aruco()` | Subscribes to `/aruco_detect/markers` and waits up to 10 s for at least one detection. Without vision, EKF2 has no global position and arming will fail. |
| `takeoff(1.0)` | Switches PX4 to `OFFBOARD`, arms, climbs to `current_z + 1.0 m`. Blocks until reached. |
| `hover(3.0)` | Holds current (x, y, z) for 3 seconds at 0.3 m/s setpoint. |
| `safe_land()` | Sets `MPC_LAND_SPEED=0.4` (slow descent), then triggers `/land`. Disarms at touchdown. |

## Deploy workflow

```bash
# From your workstation, in the folder that contains hello.py
sshpass -p lb scp hello.py lb@<drone-ip>:~/ros2_ws/install/bumblebee/lib/bumblebee/

# SSH in and run it
sshpass -p lb ssh lb@<drone-ip>
cd ~/ros2_ws
source /opt/ros/jazzy/setup.bash
python3 install/bumblebee/lib/bumblebee/hello.py
```

You do **not** need to restart `bumblebee.service` for a Python script — only `simple_offboard` (C++) requires a rebuild + service restart. Python is interpreted at run time.

For one-shot edits without leaving your workstation:

```bash
sshpass -p lb ssh lb@<drone-ip> \
  'python3 /home/lb/ros2_ws/install/bumblebee/lib/bumblebee/hello.py'
```

## Ready-made examples

`~/ros2_ws/src/bumblebee/examples/` already contains roughly 18 reference scripts. Read them in this order when you want to learn a new feature:

| File | Topic |
|---|---|
| `get_telemetry.py` | Position, velocity, battery readout |
| `navigate_wait.py` | Blocking go-to |
| `flight.py` | Bare takeoff/hover/land |
| `flight_marker.py` | Visit ArUco markers in sequence |
| `example_flight.py` | Full mission with logging |
| `led_strip.py`, `led_default.py` | LED patterns |
| `servo.py`, `wheel.py`, `motor_test.py` | I2C peripherals |
| `set_params.py` | PX4 parameter writes |
| `preflight.py` | Pre-arm checks |

## Common Errors

| Symptom | Cause | Fix |
|---|---|---|
| `ModuleNotFoundError: No module named 'drone'` | You forgot the `sys.path.insert` line, or you typed the path wrong. | Copy the two-line preamble verbatim. |
| `ModuleNotFoundError: No module named 'rclpy'` | You ran `python3 hello.py` without sourcing ROS 2. | `source /opt/ros/jazzy/setup.bash` first. |
| `Service /navigate not available` | `bumblebee.service` is down or `simple_offboard` crashed. | `systemctl status bumblebee` and `tail -f /tmp/bumblebee.log`. See [Troubleshooting](Troubleshooting.md). |
| `Service /navigate timed out` | Arming took longer than 5 s and you called `navigate()` instead of `navigate_wait()` with `auto_arm=True`. | Use `takeoff()` for the first climb (it has a 30 s timeout). |
| Script runs but drone does not move | Wrong frame, `auto_arm=False`, or PX4 not in `OFFBOARD`. Check `drone.print_pos()` between calls. | See [Motion Control](Motion-Control.md). |
| `Position did not stabilize` | EKF2 has not converged on a vision fix. | Make sure ArUco markers are visible. See [ArUco Markers](ArUco-Markers.md). |
| Edit you made to the script reverted | The next `colcon build` copied the old source tree version over your install. | Also copy your script into `~/ros2_ws/src/bumblebee/examples/`. |

## Next

- [ROS 2 and Python](ROS-2-and-Python.md) — the bits of ROS 2 you need to understand the stack.
- [Drone Py API](Drone-Py-API.md) — the complete `drone` module reference.
- [Motion Control](Motion-Control.md) — practical flight recipes.


---

**See also**: [Home](Home.md) · [Repository on GitHub](https://github.com/futureLabKezad/bumblebee-students)

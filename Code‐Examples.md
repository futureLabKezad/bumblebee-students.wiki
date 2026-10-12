# Code Examples

This page walks through the example flight scripts that ship with the drone, what each one is for, and the pattern you should follow when writing your own. All examples live in:

```
~/ros2_ws/src/bumblebee/examples/
```

They share one Python library — [`drone.py`](Drone‐Py‐API) — which wraps the underlying ROS 2 services so a 6-line script can take off, fly, and land.

## What ships in `examples/`

| File | Purpose | Highlights |
|---|---|---|
| `flight.py` | Hello-world: take off, hover 5 s, land | `enable_safe_interrupt`, `check_aruco`, `print_pos` |
| `example_flight.py` | Multi-waypoint demo using body-frame and map-frame moves | `move(x, y)` in body frame, `fly_to(x, y, z)` in map frame |
| `navigate_wait.py` | Low-level demo of the blocking navigator | `navigate_wait(...)` directly, full control over speed and frame |
| `flight_marker.py` | Visit one ArUco marker and return | `set_aruco_map([...])` inline, precise landing on marker 0 |
| `simple_flight.py` | Minimal flight without using `drone.py` (raw ROS 2 service calls) | Educational — shows what `drone.takeoff()` expands into |
| `preflight.py` | Pre-arm checklist — battery, telemetry, ArUco visible | Run before any mission, especially at the start of a class |
| `get_telemetry.py` | Print one telemetry snapshot and exit | Useful for "is the EKF up?" |
| `check_aruco.py` | Block until a marker is visible | Used as a guard at the start of every flight script |
| `set_params.py` | Tune PX4 parameters from Python | Calls the `ParamSetV2` service |
| `led.py` / `led_strip.py` | LED-strip demos | I2C to ATtiny at `0x30` |
| `animations/*.py` | Standalone LED animations: `breathing`, `fire`, `police`, `rainbow`, `strobe`, `theater`; since 1.0.1 also the LED/sound shows `party`, `siren`, `alarm`, `victory` and the `rainbow_theater` animation | Use `led_take_control()`; see [LED Strip](LED‐Strip) |
| `misc/play_tunes.py` | Play the buzzer tune presets in sequence | `play_tune` / `play_sound`; see [Sound and Notifications](Sound‐and‐Notifications) |
| `servo.py` | Servo angle commands over I2C | Standard hobby servo on VSG port |
| `wheel.py` | Wheel module speed commands over I2C | Continuous servo / ESC on VSG port |
| `motor_test.py` | Spin each motor at low PWM (one at a time) | Quick mechanical check **with props removed** |
| `red_circle.py` | Fly a circle of radius R | Polar trigonometry on `fly_to` |
| `gps.py` | Show MAVROS GPS telemetry | Indoor: nothing. Outdoor demos only. |
| `subscriber.py` | Minimal `rclpy` subscriber template | Boilerplate for your own listeners |

## The four canonical examples

These are the four files copied locally and worth reading in full.

### 1. `flight.py` — minimal hello-world

```python
"""
flight.py -- takeoff, hover 5 seconds, land.

Uses drone.py library. Run: python3 flight.py
"""

import sys
sys.path.insert(0, '/home/lb/ros2_ws/src/bumblebee/examples')
import drone

# Register Ctrl+C handler for graceful landing on interrupt
drone.enable_safe_interrupt()

# Abort if no ArUco marker visible -- drone won't know its position
if not drone.check_aruco(timeout=10):
    exit(1)

drone.print_pos('START')

# Step 1: take off 1 meter above the ground
drone.takeoff(height=1.0, speed=1.5)

# Step 2: hover in place for 5 seconds
drone.hover(seconds=5.0)

# Step 3: land and wait for full touchdown
drone.safe_land()
```

Key lines explained:

| Line | What it does |
|---|---|
| `sys.path.insert(0, '/home/lb/ros2_ws/src/bumblebee/examples')` | Points Python at the on-drone `drone.py` library so `import drone` works. Same path applies on both client mode (<drone-ip>) and hotspot-fallback mode (10.42.0.1). |
| `drone.enable_safe_interrupt()` | Installs a SIGINT handler so Ctrl+C lands the drone instead of leaving it mid-air. Always first. |
| `drone.check_aruco(timeout=10)` | Blocks up to 10 s waiting for at least one map marker to be detected. Returns `False` on timeout. **Aborts the script** if no marker is visible — the drone has no other way to know where it is. |
| `drone.print_pos('START')` | Prints `x, y, z, yaw, mode, armed` from `/get_telemetry`. Useful as a "I am here" stamp in the log. |
| `drone.takeoff(height=1.0, speed=1.5)` | Arms, switches to `OFFBOARD`, climbs to 1 m above the current position at 1.5 m/s. Blocks until the target Z is within tolerance. |
| `drone.hover(seconds=5.0)` | Stays at the last commanded setpoint. Implemented as a `navigate_wait` to the current `(x, y, z)`. |
| `drone.safe_land()` | Commands `AUTO.LAND` and verifies the descent (`armed=False`, low and slow) before disarming. The descent rate `MPC_LAND_SPEED` is owned by the vpe_fix gate, not this call. |

### 2. `example_flight.py` — body-frame and map-frame moves

```python
"""
example_flight.py -- multi-waypoint example using drone.py library.

Sequence:
    1. Take off to 1m
    2. Fly forward 2m (body frame)
    3. Fly right 1m  (body frame)
    4. Hover 3s
    5. Return to map origin (marker 0)
    6. Land
"""

import sys
sys.path.insert(0, '/home/lb/ros2_ws/src/bumblebee/examples')
import drone

print('=== Example flight starting ===')

# Step 1: take off to 1m
drone.takeoff(1.0)

# Step 2: move 2m forward relative to current heading
drone.move(x=2.0)

# Step 3: move 1m to the right (negative y = right in body frame)
drone.move(y=-1.0)

# Step 4: hover in place for 3 seconds
drone.hover(3.0)

# Step 5: return to map origin (marker 0)
drone.fly_to(x=0, y=0, z=1.0)

# Step 6: land
drone.safe_land()

print('=== Flight complete ===')
```

| Function | Frame | Effect |
|---|---|---|
| `drone.move(x=2.0)` | `body` | Fly 2 m forward **relative to current heading**. Roll/pitch are ignored — `body` is a yaw-only frame of `base_link`. |
| `drone.move(y=-1.0)` | `body` | Fly 1 m to the right. ROS convention: +Y is left, so right is negative. |
| `drone.hover(3.0)` | `map` (implicit) | Holds the current 3D position. |
| `drone.fly_to(x=0, y=0, z=1.0)` | `map` | Fly to the absolute origin of the map (marker 0). |

Use `move(...)` for "do something relative to where I am pointing", `fly_to(...)` for "go to this point in the room".

### 3. `navigate_wait.py` — the low-level navigator

```python
"""
navigate_wait.py -- minimal example using navigate_wait directly.
"""

import sys
sys.path.insert(0, '/home/lb/ros2_ws/src/bumblebee/examples')
import drone

# Take off 1 meter above the ground using body frame (relative)
drone.navigate_wait(z=1, frame_id='body', auto_arm=True, phase='TAKEOFF')

# Fly 1 meter forward relative to the drone current heading
drone.navigate_wait(x=1, frame_id='body', phase='FORWARD')

# Land
drone.safe_land()
```

`navigate_wait` is what `takeoff`, `move`, and `fly_to` all call under the hood. Useful when you need to override speed, tolerance, frame, or yaw:

```python
drone.navigate_wait(
    x=1.0, y=2.0, z=1.5,
    yaw=math.pi/2,         # face +Y
    speed=0.3,             # slow
    frame_id='map',
    auto_arm=False,        # already airborne
    tolerance=0.10,        # 10 cm
    timeout=30.0,
    phase='SLOW_APPROACH',
)
```

`auto_arm=True` instructs `simple_offboard` to arm and switch to `OFFBOARD` if the drone is currently disarmed. The arming path uses a 15-second client timeout because PX4 typically takes ~9 s to arm.

### 4. `flight_marker.py` — fly to a marker, return, land precisely

```python
"""
flight_marker.py -- fly from marker 0 to marker 1, return, land precisely.

The map is defined directly in this script.
Default map file (map.txt) is used as fallback when no map is set here.
"""

import sys
sys.path.insert(0, '/home/lb/ros2_ws/src/bumblebee/examples')
import drone

# Define the ArUco map for this mission
drone.set_aruco_map([
    {'id': 0, 'length': 0.19, 'x': 0,    'y': 0},      # start / landing point
    {'id': 1, 'length': 0.29, 'x': 0,    'y': 1.88},   # waypoint 1 (1.88m ahead)
])

drone.print_pos('START')

drone.takeoff(height=1.0, speed=0.5)
drone.hover(seconds=1.5)

drone.fly_to(x=0, y=1.88, z=1, speed=0.3)
drone.hover(seconds=2.0)

drone.fly_to(x=0, y=0, z=1, speed=0.3)

drone.safe_land(x=0, y=0)
```

Notable details:

| Line | Detail |
|---|---|
| `drone.set_aruco_map([...])` | Sends an inline marker list to `aruco_detect.py` via the `/aruco_detect/set_map` service. Replaces whatever was in `map.txt` until the node restarts. See [ArUco Markers](ArUco‐Markers). |
| `drone.fly_to(x=0, y=1.88, z=1, speed=0.3)` | Slow flight — 0.3 m/s. Useful when waypoints are close (sub-2 m) so the controller has time to settle. |
| `drone.safe_land(x=0, y=0)` | **Precision land**: first flies to `(0, 0)` at low speed, **then** lands. Without `(x, y)` it lands wherever it is. |

A useful alternative is `frame_id=f'aruco_{N}'`: with `send_tf: True`, `aruco_detect.py` publishes a TF per visible marker, so you can target the marker frame directly:

```python
drone.navigate_wait(x=0, y=0, z=0.3, frame_id='aruco_0',
                    auto_arm=False, phase='HOVER_OVER_0')
```

That hovers 30 cm directly above marker 0 regardless of where `map` thinks it is.

### 5. Lights and sound feedback

The LED strips and buzzer make a flight readable from across the room. The `drone.led_*`
animations and `drone.play_sound` calls auto-manage the `/tmp/led_busy` lock and the buzzer, so
you can drop them straight into a mission. See [LED Strip](LED‐Strip) and
[Sound and Notifications](Sound‐and‐Notifications) for the full APIs.

```python
import sys
sys.path.insert(0, '/home/lb/ros2_ws/src/bumblebee/examples')
import drone

drone.enable_safe_interrupt()
if not drone.check_aruco(timeout=10):
    sys.exit(1)

drone.play_sound('arming')                 # ready chirp
drone.led_blink(0, 255, 0, freq=2.0)       # green "armed" blink

drone.takeoff(1.0)
drone.led_solid(0, 0, 255)                 # hold blue while flying (duration=None keeps the lock)

try:
    drone.fly_to(0, 1.5, 1.0)
    drone.fly_to(0, 0, 1.0)
    drone.play_sound('victory')            # success
    drone.led_rainbow(duration=3.0)        # celebrate (releases the lock)
except Exception:
    drone.play_sound('fail')               # failure
    drone.led_strobe(255, 0, 0)            # red alarm strobe
    raise
finally:
    drone.play_sound('land')
    drone.safe_land(x=0, y=0)
    drone.led_off()
```

> `led_solid(...)` with the default `duration=None` holds the colour and keeps the lock, so
> `notify_manager` stays paused for the whole flight. The next animation (`led_rainbow`) takes over
> and releases the lock when it finishes; `led_off()` at the end is a belt-and-braces cleanup.

## How to add and run your own script

### On your workstation

```python
# my_mission.py
import sys
sys.path.insert(0, '/home/lb/ros2_ws/src/bumblebee/examples')
import drone

drone.enable_safe_interrupt()
if not drone.check_aruco(timeout=10):
    exit(1)

drone.takeoff(1.0)
drone.fly_to(x=0.5, y=0.5, z=1.0)
drone.safe_land()
```

### Push it to the drone

The Python file goes into the install tree only (no rebuild needed — Python scripts are installed as-is):

```bash
sshpass -p lb scp my_mission.py \
    lb@<drone-ip>:~/ros2_ws/install/bumblebee/lib/bumblebee/
sshpass -p lb scp my_mission.py \
    lb@<drone-ip>:~/ros2_ws/src/bumblebee/examples/        # also keep source in sync
```

### Run it

```bash
sshpass -p lb ssh lb@<drone-ip> 'ros2 run bumblebee my_mission.py'
```

Or simply `python3 my_mission.py` after `source /opt/ros/jazzy/setup.bash && source ~/ros2_ws/install/setup.bash`. Both work — the `ros2 run` form is preferred because it sets the package context correctly.

For a one-off, you can also run via SSH without copying:

```bash
sshpass -p lb ssh lb@<drone-ip> \
    'python3 ~/ros2_ws/src/bumblebee/examples/flight.py'
```

## Pattern checklist — every flight script should...

| Step | Function | Why |
|---|---|---|
| 1 | `drone.enable_safe_interrupt()` | Ctrl+C lands the drone instead of leaving it mid-air |
| 2 | `if not drone.check_aruco(timeout=10): exit(1)` | Abort if no positioning — the drone won't know where it is |
| 3 | *(optional)* `drone.wait_position_stable(...)` | Wait for EKF to converge on ArUco data before takeoff |
| 4 | *(optional)* `drone.set_aruco_map([...])` | Use a custom marker layout |
| 5 | `drone.takeoff(height, speed)` | Arm + OFFBOARD + climb |
| 6 | `drone.fly_to(...)` / `drone.move(...)` / `drone.navigate_wait(...)` | Mission body |
| 7 | *(optional)* `drone.play_sound(...)` / `drone.led_*(...)` | Audible/visible feedback — see [Sound and Notifications](Sound‐and‐Notifications) and [LED Strip](LED‐Strip) |
| 8 | `drone.safe_land(x=..., y=...)` | Always end with a controlled landing — never just `exit()` while airborne |

Following these 7 steps in order is the safest pattern for educational use. Skipping step 2 is the most common cause of "the drone took off and drifted into the wall" — without ArUco, the EKF has no horizontal reference.

## Where to read the source

| Want to know how... | Read |
|---|---|
| `takeoff` decides when to arm | `drone.py` — `takeoff()` calls `navigate_wait(auto_arm=True)`, which calls `/navigate` with `auto_arm=true`, handled in `src/simple_offboard.cpp` |
| `check_aruco` checks for markers | `drone.py` — `check_aruco()` subscribes to `/aruco_detect/markers` and waits for a non-empty `MarkerArray` |
| `safe_land` does precision land | `drone.py` — `safe_land()` first does `navigate_wait(x, y, z=current)` at low speed, then calls `/land` and verifies the descent before disarming |
| `set_aruco_map` updates the map at runtime | `drone.py` — calls `aruco_detect.py`'s map service. See [ArUco Markers](ArUco‐Markers). |

See the [drone.py API](Drone‐Py‐API) for the full function reference.

**Related**: [Drone Py API](Drone‐Py‐API) · [Motion Control](Motion‐Control) · [ArUco Markers](ArUco‐Markers) · [LED Strip](LED‐Strip) · [Sound and Notifications](Sound‐and‐Notifications) · [Programming Introduction](Programming‐Introduction)

---

◀ **Previous**: [Optical Flow](Optical‐Flow) · **Up**: [Home](Home) · **Next**: [Visualization (rviz, rqt)](Visualization‐rviz‐rqt) ▶

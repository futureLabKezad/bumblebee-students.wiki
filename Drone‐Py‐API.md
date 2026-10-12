# Drone Py API

Complete reference for the `drone` module that lives at `~/ros2_ws/src/bumblebee/examples/drone.py`. This is the only library you need for almost every flight script on Bumblebee. It covers flight, ArUco/vision pre-flight gates, the LED strip, and the buzzer.

> All functions in this chapter assume you have already imported the module:
>
> ```python
> import sys
> sys.path.insert(0, '/home/lb/ros2_ws/src/bumblebee/examples')
> import drone
> ```

## Setup

### `_init()` (automatic)

Internal. Called automatically on the first public call. Initialises `rclpy`, creates a hidden node named `flight`, builds service clients for `/get_telemetry`, `/navigate`, `/land`, `/mavros/cmd/arming`, `/mavros/set_mode`, `/vpe_fix/set_param`, subscribes to the ArUco quality topics `/aruco_detect/markers_used` and `/aruco_detect/yaw_locked`, and spins a `MultiThreadedExecutor` in a daemon thread. The `/mavros/play_tune` publisher (for the buzzer) is created lazily on the first `play_tune()` call.

First call adds ~1 second of latency while service servers are discovered. You never call `_init()` directly.

### `enable_safe_interrupt()`

Install a `SIGINT` (Ctrl+C) handler that sets the module-level flag `should_land = True` instead of killing the process immediately. `navigate_wait()` and `hover()` check this flag at the top of every loop and return early when it is set, so the next call (typically `safe_land()`) takes over.

```python
drone.enable_safe_interrupt()
```

> Without this, Ctrl+C drops you back to the shell with the drone still in OFFBOARD — PX4 then auto-lands or fails over to `HOLD` after 0.5 s of setpoint starvation, which is fine but unpredictable.

## Telemetry

### `get_telemetry(frame_id='map', **kwargs)`

Calls the `/get_telemetry` service. Returns a `GetTelemetry.Response` object with these fields:

| Field | Type | Notes |
|---|---|---|
| `x`, `y`, `z` | float | Position in `frame_id`. `NaN` if EKF2 not converged. |
| `lat`, `lon`, `alt` | float | Global (requires `frame_id='global'`). |
| `vx`, `vy`, `vz` | float | Velocity in `frame_id`. |
| `pitch`, `roll`, `yaw` | float | Radians. |
| `pitch_rate`, `roll_rate`, `yaw_rate` | float | rad/s. |
| `voltage` | float | Battery pack voltage. On the stock drone PX4 battery measurement is off (`BAT1_SOURCE = -1`), so this is no real reading — see [Power Setup](Power‐Setup#battery-measurement-is-off). |
| `cell_voltage` | float | Per-cell estimate (same caveat as `voltage`). |
| `armed` | bool | From `/mavros/state`. |
| `connected` | bool | MAVROS ↔ PX4 link. |
| `mode` | str | `OFFBOARD`, `AUTO.LAND`, `STABILIZED`, ... |

```python
t = drone.get_telemetry(frame_id='map')
print(t.x, t.y, t.z, t.armed, t.mode)
```

### `get_pos(frame_id='map')`

Convenience wrapper. Returns `(x, y, z)` tuple.

```python
x, y, z = drone.get_pos()
```

### `print_pos(phase='INFO')`

Prints `[<phase>] x=… y=… z=… | armed=… mode=…` and returns the telemetry object. Useful for instrumenting a script.

```python
drone.print_pos('AFTER_TAKEOFF')
```

## Movement — blocking

These functions return only when the drone has arrived (or timed out). They are what you want 95% of the time.

### `navigate_wait(x=0.0, y=0.0, z=0.0, yaw=NaN, speed=0.5, frame_id='body', tolerance=0.2, auto_arm=False, phase='FLIGHT', timeout=60.0, tolerance_adaptive=False, vision_timeout=6.0)`

Core navigation primitive. Sends `/navigate`, then polls `get_telemetry(frame_id='navigate_target')` and waits until the distance to the target is under `tolerance`.

| Arg | Default | Effect |
|---|---|---|
| `x, y, z` | `0, 0, 0` | Target in `frame_id`. |
| `yaw` | `NaN` | `NaN` keeps current heading; `0.0` faces +X of `frame_id`. |
| `speed` | `0.5 m/s` | Cruise speed for the linear ramp. |
| `frame_id` | `'body'` | `'body'` = relative to current pose, `'map'` = absolute, `'aruco_<id>'` = relative to one marker. |
| `tolerance` | `0.2 m` | Position error at which we consider the move done. |
| `auto_arm` | `False` | If `True`, switch to OFFBOARD + arm before sending setpoints. |
| `timeout` | `60.0 s` | Returns `False` if not reached in time. |
| `tolerance_adaptive` | `False` | If `True`, override `tolerance` from the ArUco marker count: ≥2 markers → 0.15 m, 1 marker → 0.25 m. |
| `vision_timeout` | `6.0 s` | If markers go unseen for this long, fail over to `AUTO.LAND` instead of flying blind. |

Returns `True` on success, `False` on timeout, unexpected disarm, or `should_land`.

```python
drone.navigate_wait(x=1.0, y=0.0, z=1.5, frame_id='map', tolerance=0.15)
```

> Internal behaviour: retries the initial `/navigate` up to 5 times if it returns "No local position" — this absorbs the brief EKF2 stutter that sometimes occurs right after a vision pose jump.

`navigate_wait` runs several safety watchdogs while it waits, each of which aborts to a safe
state rather than continuing a bad flight:

| Guard | Trigger | Action |
|---|---|---|
| Vision watchdog | no markers for `vision_timeout` s | switch to `AUTO.LAND` |
| Stale telemetry | position `NaN` > 5 s | switch to `AUTO.LAND` |
| EKF divergence | position jump > ~3 m/s (IPPE mirror flip) | switch to `AUTO.LAND` |
| Ground collision | `z < -0.5 m` | emergency `arming(False)` |

### `takeoff(height=1.0, speed=0.4, vision_timeout=25.0)`

Arms and climbs. Reads the current pose, then calls `navigate_wait(..., frame_id='map', auto_arm=True)` with X/Y locked to the current position.

```python
drone.takeoff(height=1.5)
```

Locking X/Y in **map** frame using the **current** position prevents the body→map transform race during the arming window (where a non-zero yaw could shift the horizontal target by a few centimetres). If PX4 is currently in `AUTO.LAND/RTL/LOITER/MISSION/TAKEOFF` mode, `takeoff()` first switches to `STABILIZED` for 0.5 s before arming.

> `vision_timeout` is deliberately large (25 s) here: the airframe vibrates on spin-up and the
> marker often leaves the downward camera's view as the drone leaves the ground, so the vision
> watchdog must not trip during the climb.

### `fly_to(x, y, z=1.0, speed=0.5, tolerance=0.2, tolerance_adaptive=False)`

Alias for `navigate_wait(..., frame_id='map')`. Absolute coordinates in the map frame. `tolerance_adaptive=True` tightens/relaxes the arrival tolerance from the live marker count.

```python
drone.fly_to(0, 1.88, 1.0)
```

### `move(x=0, y=0, z=0, speed=0.5)`

Alias for `navigate_wait(..., frame_id='body')`. Relative to the drone's current position and heading.

```python
drone.move(x=1.0)              # forward 1 m
drone.move(y=-0.5)             # right 0.5 m
drone.move(z=0.3)              # climb 0.3 m
```

### `hover(seconds=3.0)`

Sends a single `/navigate` to the current pose with `speed=0.3`, then sleeps `seconds` while checking `should_land`. Returns early if `should_land` is set.

```python
drone.hover(5.0)
```

### `land()`

Calls `/land` (a `std_srvs/Trigger`). The simple_offboard then commands PX4 into `AUTO.LAND`. Returns immediately — does **not** wait for touchdown.

```python
drone.land()
```

### `safe_land(x=None, y=None, precision_speed=0.2, precision_tolerance=0.07, timeout=25.0)`

The recommended way to land.

1. If `x, y` given, runs a slow precision approach to those coordinates at current `z`.
2. `hover(...)` to settle, then calls `/land`.
3. Polls telemetry and **verifies the descent** before disarming: it requires `armed=False`
   **and** `z < 0.20 m` **and** `|vz| < 0.10 m/s` held for 0.5 s.

```python
drone.safe_land()                # land where you are
drone.safe_land(x=0, y=0)        # precision land over (0, 0) in map frame
```

> The descent rate (`MPC_LAND_SPEED`) is **not** touched here — it is owned by the vpe_fix gate
> (set at boot). `safe_land()` must not write that PX4 param.

> Hard exits for safety: if `armed` flips `False` while `z > 0.50 m`, `safe_land` treats it as a
> fall and `sys.exit(2)`; on timeout it `sys.exit(3)`. If vision is lost (markers unseen > 3 s),
> the blind precision approach is skipped and it lands straight down instead of drifting.

## Movement — async

### `navigate(x=0.0, y=0.0, z=0.0, yaw=NaN, speed=0.5, frame_id='', auto_arm=False, update_frame=False)`

Raw `/navigate` service call. Returns immediately with `Navigate.Response(success, message)`. The setpoint stream keeps running on the C++ side until you send another `navigate` or `land`. Used internally by `navigate_wait`, `takeoff`, `hover`, `safe_land`.

| Arg | Notes |
|---|---|
| `auto_arm=True` | Client timeout is **30 s** (arming takes ~9 s on cold boot). |
| `auto_arm=False` | Client timeout is 5 s. |

```python
res = drone.navigate(x=1, y=0, z=1, speed=0.4, frame_id='map')
if not res.success:
    print('navigate refused:', res.message)
```

Use this when you want to manage the wait yourself — for example, watching a sensor while the drone moves.

## Low-level setpoints

These mirror `/set_position`, `/set_velocity`, `/set_attitude`, `/set_rates`, `/set_yaw`, `/set_yaw_rate` services on `simple_offboard`. They all return immediately. For blocking, use `wait_position_stable()` after them.

```python
drone.set_position(x=1, y=0, z=1, yaw=0, frame_id='map')
drone.set_velocity(vx=0.5, vy=0, vz=0, frame_id='body')
drone.set_attitude(pitch=0.1, roll=0, yaw=0, thrust=0.5)
drone.set_rates(pitch_rate=0, roll_rate=0, yaw_rate=0.5, thrust=0.5)
drone.set_yaw(yaw=1.57, frame_id='map')
drone.set_yaw_rate(yaw_rate=0.5)
```

Only use these if you know what you are doing — `navigate_wait` covers almost every real flight.

## Mode and arming

### `arming(value: bool)`

Calls `/mavros/cmd/arming` (remapped to `/mavros/mavros/arming`).

```python
drone.arming(True)      # arm
drone.arming(False)     # disarm
```

### `set_mode(custom_mode: str)`

Calls `/mavros/set_mode`. Valid PX4 modes include `OFFBOARD`, `STABILIZED`, `POSCTL`, `ALTCTL`, `AUTO.LAND`, `AUTO.RTL`, `AUTO.LOITER`, `AUTO.TAKEOFF`.

```python
drone.set_mode('OFFBOARD')
```

### `set_param(param_id, value, ttl_sec=0.0, persistent=False)`

Apply a PX4 parameter through the **vpe_fix gate** (`/vpe_fix/set_param`). The gate is the only
sanctioned PX4-param writer in the stack — flight scripts never write `/mavros/mavros/set`
directly. The gate:

- reads the current PX4 value and remembers it as the *original*,
- skips the write if PX4 already holds the requested value,
- writes via `ParamSetV2` (with one force-pull retry on first failure),
- **reverts** to the original on the `ARMED→DISARMED` edge, on shutdown, or when `ttl_sec` expires.

| Arg | Effect |
|---|---|
| `ttl_sec > 0` | Auto-revert after this many seconds (and on disarm). |
| `persistent=True` | Caller owns the value; the gate will not auto-revert (still reverts on a clean shutdown). |

Returns the `SetParam` response (`.success`, `.message`, `.original_value`).

```python
drone.set_param('MPC_XY_VEL_MAX', 0.6)             # reverts when the drone disarms
drone.set_param('MPC_TKO_SPEED', 0.5, ttl_sec=20)  # reverts after 20 s or on disarm
```

> Because the gate restores values automatically, you no longer hand-reset params after a flight.
> Manual PX4 config (QGC / EEPROM) stays authoritative — the gate only touches RAM for the flight.

### `apply_flight_profile(profile_name='INDOOR_ARUCO')`

Push every PX4 parameter from a named profile through the gate (each with `persistent=False`,
so the whole set reverts on the `ARMED→DISARMED` edge and on clean shutdown). Call it once at the
start of an auto-flight script — after `enable_safe_interrupt()`, before `takeoff()`. Returns the
number of params successfully applied (or already matching).

```python
drone.apply_flight_profile('INDOOR_ARUCO')         # before takeoff()
```

Built-in profiles: `'INDOOR_ARUCO'` (gentle indoor default) and `'INDOOR_ARUCO_SLOW'` (very slow,
for verification). See [PX4 Parameters](PX4‐Parameters) for the params each one touches.

## ArUco

### `check_aruco(timeout=10)`

Subscribes to `/aruco_detect/markers` and waits for the first message with non-empty `markers`. Returns `True` if a marker appeared within `timeout`, `False` otherwise.

```python
if not drone.check_aruco(timeout=10):
    sys.exit('No markers — refusing to fly.')
```

> Required before takeoff in every script. Without a marker in view, EKF2 has no position fix and arming will fail or the drone will drift.

### `set_aruco_map(markers=None, map_file=None)`

Reload the ArUco map at run time. Two forms:

**By file:**

```python
drone.set_aruco_map(map_file='/home/lb/maps/arena.txt')
```

**By list:**

```python
drone.set_aruco_map(markers=[
    {'id': 0, 'length': 0.19, 'x': 0,    'y': 0},
    {'id': 1, 'length': 0.29, 'x': 0,    'y': 1.88},
    {'id': 2, 'length': 0.19, 'x': 1.5,  'y': 0,    'rot_z': 0.0},
])
```

Optional per-marker keys: `z` (default 0), `rot_z` (default 1.571), `rot_y` (default 0), `rot_x` (default 0).

The function writes `~/ros2_ws/src/aruco_pose/map/map.txt` and then kills the `/aruco_map` node — systemd respawns it with the new map. Sleeps 3 s for the reload to complete.

### `require_aruco(min_markers=1, timeout=15.0)`

Pre-flight assertion: insist on at least `min_markers` visible markers. Wraps `check_aruco` and
**raises `RuntimeError`** if the condition is not met — use it as a hard gate at the top of a
script instead of branching on a return value.

```python
drone.require_aruco(min_markers=2, timeout=15.0)   # refuse to continue without 2 markers
```

> Single-marker geometry is ambiguous (IPPE mirror flip). `min_markers=1` only flies safely once
> yaw is locked — see `wait_yaw_lock` below.

### `wait_yaw_lock(timeout=15.0)`

Block until `aruco_detect` publishes `/aruco_detect/yaw_locked = True`. Yaw lock means ≥2 markers
were observed continuously for ≥1.5 s; once locked, single-marker frames become usable because the
locked heading disambiguates the mirror flip. Returns `True` on lock, `False` on timeout.

```python
drone.require_aruco(min_markers=2)
drone.wait_yaw_lock(timeout=15.0)
```

### `yaw_lock_age()`

Seconds since `/aruco_detect/yaw_locked` was last `True`; `math.inf` if never. Useful for deciding
whether single-marker navigation is currently trustworthy.

### `require_vpe_link(min_hz=8.0, window=2.0, timeout=15.0)`

Block until the vision-pose stream `/mavros/mavros/pose_cov` sustains at least `min_hz` over
`window` seconds. Detects a vpe_fix self-lock or upstream silence before you arm. Raises
`RuntimeError` on timeout.

```python
drone.require_vpe_link(min_hz=8.0, timeout=15.0)
```

## Position stability

### `wait_position_stable(stable_secs=3.0, tolerance=0.15, timeout=30.0, require_multi_markers=False, tolerance_adaptive=True)`

Blocks until EKF2 has reported non-`NaN` positions whose horizontal distance stays inside `tolerance` for `stable_secs` continuous seconds. Returns `True` on success, `False` on timeout.

| Arg | Effect |
|---|---|
| `require_multi_markers` | If `True`, also require ≥2 markers seen within the last 1 s for the whole window. |
| `tolerance_adaptive` | If `True` (default), relax to ~0.30 m with 1 marker (PnP Z noise) and tighten to 0.15 m with ≥2. |

```python
if not drone.wait_position_stable(stable_secs=3.0, tolerance=0.15):
    sys.exit('EKF2 did not converge — bad lighting or no markers.')
drone.takeoff(1.0)
```

> Transient `NaN` readings shorter than 2 s are tolerated (they are TF2 timing gaps, not true EKF loss).

## I2C peripherals

All of these go to the ATtiny at I2C address `0x30` on `/dev/i2c-1`. See [GPIO and I2C](GPIO‐and‐I2C) for the full register map.

### `set_servo_angle(angle: int)`

Writes register `0x01`. Argument is 0–255 (0 = full left, 128 = centre, 255 = full right). Inserts a 20 ms sleep after the write.

```python
drone.set_servo_angle(128)       # centre
```

### `set_servo_speed(speed: int)`

Writes register `0x02` (wheel motor). 0 = full reverse, 128 = stop, 255 = full forward.

```python
drone.set_servo_speed(128)       # stop
drone.set_servo_speed(180)       # forward
```

Despite the name, `set_servo_speed` writes to the **wheel motor** register. Legacy naming.

### `read_temperature()`

Reads two bytes from register `0x03`. Returns `(t_dc, t_main)` Celsius tuple, or `None` on error.

```python
t_dc, t_main = drone.read_temperature()
```

## LED strip

See [LED Strip](LED‐Strip) for hardware details.

### Constants

| Name | Value | Meaning |
|---|---|---|
| `drone.LED_1` | 0 | ATtiny PA0 |
| `drone.LED_2` | 5 | ATtiny PA5 |
| `drone.LED_3` | 1 | ATtiny PA1 |
| `drone.LED_4` | 3 | ATtiny PA3 |
| `drone.LED_5` | 2 | ATtiny PA2 |
| `drone.LED_6` | 4 | ATtiny PA4 |
| `drone.LED_ALL` | 255 | All pixels in a strip |
| `drone.STRIP_ALL` | 255 | All strips |
| `drone.LED_RING` | list | The six strips in physical ring order, for `led_rotate`/`led_wipe`. |
| `drone.MAP_FILE` | `'/home/lb/ros2_ws/src/aruco_pose/map/map.txt'` | Active ArUco map. |

### `set_led(strip, led, r, g, b)`

Writes a 5-byte block to register `0x04`. Values are 0-255 each. 10 ms sleep after each call.

```python
drone.set_led(drone.LED_1, 0, 255, 0, 0)        # strip 1, pixel 0, red
drone.set_led(drone.LED_3, drone.LED_ALL, 0, 0, 255)  # all of strip 3, blue
drone.set_led(drone.STRIP_ALL, drone.LED_ALL, 0, 0, 0)  # everything off
```

### `led_off()`

`set_led(STRIP_ALL, LED_ALL, 0, 0, 0)`.

### `led_take_control()` / `led_release_control()`

Creates / removes `/tmp/led_busy`. The `notify-manager.service` polls this file and pauses while it exists. Call `take_control` before custom patterns, `release_control` when finished.

```python
drone.led_take_control()
for i in range(11):
    drone.set_led(drone.LED_1, i, 0, 255, 0)
drone.led_release_control()
```

### High-level animations

One-call blocking effects that auto-manage the `/tmp/led_busy` lock (pause `notify_manager` on
entry, release in a `finally` on exit). Full signatures and examples are in
[LED Strip](LED‐Strip#high-level-animations-1).

```python
drone.led_solid(0, 255, 0, duration=2.0)       # solid green for 2 s
drone.led_blink(255, 0, 0, freq=2.0)
drone.led_strobe(255, 0, 0)                    # alarm strobe
drone.led_breathe(0, 0, 255, period=3.0, duration=6.0)
drone.led_pulse(255, 165, 0)
drone.led_rainbow(duration=4.0)
drone.led_rotate(0, 255, 0, duration=5.0, speed=3.0, trail=True)
drone.led_wipe(0, 0, 255, duration=3.0)
```

## Sound

Buzzer tunes played on the flight controller via MAVROS (`/mavros/play_tune`). Full notation,
the tune library, and the `notify_manager` state machine are documented in
[Sound and Notifications](Sound‐and‐Notifications).

### `play_tune(tune, format='QBASIC')`

Play a raw QBASIC/MML tune string (≤230 chars). The `/mavros/play_tune` publisher is created on
first use.

```python
drone.play_tune(drone.TUNE_OK)
```

### `play_sound(name, format='QBASIC')`

Play a named tune from the library (case-insensitive), or a raw tune string if the name is
unknown.

```python
drone.play_sound('victory')
drone.play_sound('mario')
```

### `beep(count=1, pitch='O5C', gap=True)`

Play `count` short beeps in one message.

```python
drone.beep(3)
```

### `list_sounds()`

Return the sorted list of names accepted by `play_sound()`.

Tune constants include `TUNE_BEEP`, `TUNE_OK`, `TUNE_ERROR`, `TUNE_NOTIFY`, `TUNE_ARMING`,
`TUNE_VICTORY`, `TUNE_FAIL`, `TUNE_TAKEOFF`, `TUNE_LAND`, `TUNE_WARN`, `TUNE_COUNTDOWN`,
`TUNE_STARTUP`, `TUNE_IMPERIAL_MARCH`, `TUNE_MARIO`, `TUNE_TETRIS`. See
[Sound and Notifications](Sound‐and‐Notifications#tune-library) for the full table.

## Quirks and footguns

| Quirk | Detail |
|---|---|
| `set_param` writes go through the vpe_fix gate | Params auto-revert on disarm / shutdown / `ttl_sec`. Use `persistent=True` to keep a value. No script writes `/mavros/mavros/set` directly. |
| `MPC_LAND_SPEED` is owned by the gate, not `safe_land` | `safe_land` must not write it; the descent rate is set globally at boot. |
| `navigate(auto_arm=True)` uses a 30 s client timeout | Arming + OFFBOARD switch can take ~9-15 s on cold boot. |
| First `drone.*` call is slow | `_init()` discovers services + subscriptions. Budget ~1 s. |
| `play_tune` publisher is created lazily | First buzzer call adds a small delay while the `/mavros/play_tune` publisher is set up. |
| `set_servo_speed` writes the **wheel** motor | Legacy naming. The actual servo is `set_servo_angle`. |
| Module-level `should_land` is global | If your script imports `drone` twice (through two paths), they share state. Only `import drone` once. |

## Tiny full example

```python
#!/usr/bin/env python3
import sys, time
sys.path.insert(0, '/home/lb/ros2_ws/src/bumblebee/examples')
import drone

drone.enable_safe_interrupt()

if not drone.check_aruco(timeout=10):
    sys.exit('No markers.')
if not drone.wait_position_stable(stable_secs=3, tolerance=0.15):
    sys.exit('EKF2 not converged.')

drone.takeoff(1.0)
drone.fly_to(0, 1.5, 1.0)
drone.hover(2.0)
drone.fly_to(0, 0, 1.0)
drone.safe_land(x=0, y=0)
```

## See also

- [Motion Control](Motion‐Control) — practical recipes built on these functions.
- [LED Strip](LED‐Strip), [GPIO and I2C](GPIO‐and‐I2C) — peripherals in depth.
- [Sound and Notifications](Sound‐and‐Notifications) — the buzzer and the `notify_manager` state machine.
- [Simple Offboard](Simple‐Offboard) — what `/navigate` and `/land` do server-side.
- [PX4 Parameters](PX4‐Parameters) — for `set_param` targets.

**Related**: [Motion Control](Motion‐Control) · [Code Examples](Code‐Examples) · [Simple Offboard](Simple‐Offboard) · [LED Strip](LED‐Strip) · [Sound and Notifications](Sound‐and‐Notifications) · [ArUco Markers](ArUco‐Markers)

---

◀ **Previous**: [ROS 2 and Python](ROS‐2‐and‐Python) · **Up**: [Home](Home) · **Next**: [Motion Control](Motion‐Control) ▶

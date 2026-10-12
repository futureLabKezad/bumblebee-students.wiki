# Motion Control

Practical movement recipes using `drone.py`. Read [Drone Py API](Drone‐Py‐API) first for the function reference — this chapter focuses on **how to combine them** to fly real missions.

## Coordinate frames you will use

Every `navigate*` call takes a `frame_id`. Pick the right one for the job.

| Frame | Origin | When to use |
|---|---|---|
| `map` | Set by EKF2 at the first valid vision fix. Roughly the first marker the drone sees. | Absolute waypoints, mission paths. |
| `body` | Centre of the drone, X = forward, Y = left, Z = up. **Yaw-aligned**. | Relative moves: "1 m forward", "0.5 m up". |
| `base_link` | Same origin as `body` but rotated with full pitch/roll. | Almost never useful in user code — `body` is what you want. |
| `aruco_<id>` | Centre of marker `<id>`, only published while that marker is visible. | "Position above marker 3". |
| `aruco_map` | Origin of the configured ArUco map (usually marker 0). | Same coords as the printed map layout. |
| `navigate_target` | The current target — written by `simple_offboard`. | Read with `get_telemetry(frame_id='navigate_target')` to find your distance to target. |

See [TF Frames](TF‐Frames) for the full TF tree.

## `navigate` vs `navigate_wait`

| Function | Returns | Use when |
|---|---|---|
| `navigate(...)` | Immediately, after PX4 accepts the setpoint. | You want to poll something while moving (sensor, time-of-day, …). |
| `navigate_wait(...)` | When `dist < tolerance` or on timeout. | Default. 95% of student code. |

Both go through the same `/navigate` service. `navigate_wait` simply layers a loop on top that polls `get_telemetry(frame_id='navigate_target')`.

## Recipes

### Take off, hover, land

```python
drone.takeoff(height=1.0)
drone.hover(5.0)
drone.safe_land()
```

`takeoff` arms the drone, switches to OFFBOARD, and climbs to `current_z + 1.0`. `safe_land` writes `MPC_LAND_SPEED=0.4`, lands, and disarms.

### Absolute waypoint

```python
drone.fly_to(x=1.0, y=2.0, z=1.5, speed=0.4)
```

Goes to map (1, 2, 1.5). `fly_to` is shorthand for `navigate_wait(..., frame_id='map')`.

### Relative move (forward, up, etc.)

```python
drone.move(x=1.0)               # forward 1 m
drone.move(y=0.5)               # left 0.5 m
drone.move(z=0.3)               # climb 0.3 m
drone.move(x=-1.0, y=0.0)       # backward 1 m
```

`move` is `navigate_wait(..., frame_id='body')`.

### Square pattern

```python
side = 1.0
drone.takeoff(1.0)
for _ in range(4):
    drone.move(x=side)
    drone.move(y=side)
drone.safe_land()
```

### Visit a list of ArUco markers

```python
marker_ids = [0, 1, 2, 3]

drone.takeoff(1.0)
for mid in marker_ids:
    print(f'Going to marker {mid}')
    drone.navigate_wait(x=0, y=0, z=1.0, frame_id=f'aruco_{mid}', tolerance=0.15)
    drone.hover(2.0)
drone.fly_to(0, 0, 1.0)
drone.safe_land(x=0, y=0)
```

Targeting `frame_id='aruco_<id>'` with `x=y=0, z=1.0` means "1 m above the centre of that marker". The frame only exists while the marker is visible — so the drone must be able to see the next marker from the current pose. For waypoints out of view, use `aruco_map` + known coordinates instead.

### Precision landing on a marker

```python
drone.fly_to(0, 0, 1.0)
drone.safe_land(x=0, y=0, precision_speed=0.15, precision_tolerance=0.05)
```

`safe_land(x, y)` runs a slow precision approach to the given (x, y) in `map` at the current `z`, hovers 1.5 s, then descends with `MPC_LAND_SPEED=0.4`.

### Wait for EKF2 before doing anything

```python
if not drone.wait_position_stable(stable_secs=3.0, tolerance=0.15, timeout=30.0):
    sys.exit('EKF2 not converged — abort.')
drone.takeoff(1.0)
```

Always run this on the **first** flight after power-on. EKF2 needs at least a few seconds of marker visibility before the position is trustworthy.

### Move while watching a sensor

```python
drone.navigate(x=2.0, y=0, z=1.0, speed=0.3, frame_id='map')
while True:
    t = drone.get_telemetry(frame_id='navigate_target')
    dist = (t.x**2 + t.y**2 + t.z**2) ** 0.5
    if dist < 0.2:
        break
    voltage = drone.get_telemetry().voltage
    if voltage < 14.0:
        print('Battery low — aborting!')
        drone.safe_land()
        return
    time.sleep(0.1)
```

This is what `navigate_wait` does internally; the example replaces the inner loop with a custom check.

> The voltage check (here and in the template below) works only if PX4 battery measurement is enabled — on the stock drone it is off (`BAT1_SOURCE = -1`), so `voltage` is no real reading. See [Power Setup](Power‐Setup#battery-measurement-is-off).

## Speed

| Setting | Default | Notes |
|---|---|---|
| `speed` arg of `navigate*` | `0.5 m/s` | Cruise speed for the linear ramp. |
| `MPC_XY_CRUISE` PX4 param | `5.0 m/s` | Hard cap. PX4 will never accelerate beyond this regardless of `speed`. |
| Safe indoor max | `1.2 m/s` | At higher speed the EKF2 vision update rate (10 Hz) starts to lag the inertial integration. |
| `takeoff` default | `0.8 m/s` | Fine indoors. |
| `safe_land` precision_speed | `0.2 m/s` | The slow approach above the touchdown point. |

```python
drone.fly_to(2, 0, 1.0, speed=1.0)           # quick traverse
drone.navigate_wait(x=0.5, y=0, z=0.3,
                    speed=0.2,
                    frame_id='aruco_3',
                    tolerance=0.05)           # slow precision approach
```

## Tolerance

| Tolerance | Use case |
|---|---|
| `0.05 m` | Precision landing approach, docking. |
| `0.10 m` | Tight indoor waypoints. |
| `0.15 m` | `takeoff` default. |
| `0.20 m` | `navigate_wait` default — general flight. |
| `0.50 m` | Long fast traverses where you want to "punch through" the waypoint. |

The tolerance only controls when `navigate_wait` returns. The drone keeps holding the target until you send the next `navigate`, so loose tolerance is safe.

## Yaw

`yaw` is a float in radians.

| Value | Meaning |
|---|---|
| `math.nan` (default) | Keep current heading. |
| `0.0` | Face +X of the frame. |
| `math.pi/2` ≈ `1.571` | Face +Y. |
| `math.pi` ≈ `3.142` | Face -X. |
| `-math.pi/2` ≈ `-1.571` | Face -Y. |

```python
import math
drone.navigate_wait(x=1, y=0, z=1, yaw=math.pi/2, frame_id='map')
```

In `aruco_<id>` frames, `yaw=0` faces the +X axis of the marker (the orientation printed on the map).

## Full mission template

```python
#!/usr/bin/env python3
"""Three-marker patrol with battery cutoff."""
import sys, math, time
sys.path.insert(0, '/home/lb/ros2_ws/src/bumblebee/examples')
import drone

LOW_BATT = 14.5

def safe_check_battery():
    t = drone.get_telemetry()
    if t.voltage < LOW_BATT:
        print(f'LOW BATTERY {t.voltage:.2f}V -- landing')
        drone.safe_land()
        sys.exit(1)

def main():
    drone.enable_safe_interrupt()

    if not drone.check_aruco(timeout=10):
        sys.exit('No markers.')
    if not drone.wait_position_stable(stable_secs=3.0, tolerance=0.15):
        sys.exit('EKF2 not converged.')

    drone.takeoff(1.0)
    drone.print_pos('TAKEOFF_OK')

    for mid in [1, 2, 3]:
        safe_check_battery()
        drone.navigate_wait(x=0, y=0, z=1.0,
                            frame_id=f'aruco_{mid}',
                            tolerance=0.15)
        drone.hover(2.0)

    drone.fly_to(0, 0, 1.0)
    drone.safe_land(x=0, y=0)

if __name__ == '__main__':
    main()
```

## Common Errors

| Symptom | Cause | Fix |
|---|---|---|
| Drone drifts during hover | EKF2 lost the marker. | Confirm with `ros2 topic echo /aruco_detect/markers`. Improve lighting or get more markers in view. |
| `Service /navigate timed out` after a takeoff command | `takeoff` uses a 30 s arm timeout; `navigate(auto_arm=False)` uses 5 s. | Use `takeoff()` first, then plain `navigate_wait`. |
| `Navigate failed: No local position` | `simple_offboard` does not yet see a valid `/mavros/mavros/pose`. | Wait for EKF2 with `wait_position_stable`. |
| Disarms in the middle of flight | RC kill switch toggled, or PX4 failsafe (battery, RC-loss). | Check `/mavros/state` and PX4 log. See [PX4 Parameters](PX4‐Parameters) for `COM_*` failsafes. |
| Reaches waypoint but does not stop | You called `navigate(...)` instead of `navigate_wait(...)`. | Switch to `navigate_wait`. |
| `aruco_<id>` frame "not available" | That marker is not in the current map, or is not currently visible. | Inspect with `ros2 run tf2_tools view_frames` or `ros2 topic echo /aruco_detect/markers`. |
| Drone moves the wrong direction with `move()` | You confused `body` and `map` axes. | `move(x=1)` is forward, **not** "east". `fly_to(x=1)` is "east on the map". |
| Takeoff aborts with `mode is AUTO.LAND` and tries to land | PX4 is still in the post-land state from a previous flight. | `takeoff()` already switches to `STABILIZED` first. If it still happens, send `drone.set_mode('STABILIZED')` then retry. |
| Drone climbs to wrong altitude | You called `fly_to(x, y)` without `z` — default is 1.0 m. | Always pass `z` explicitly when you care. |
| Hover ignores `Ctrl+C` | `enable_safe_interrupt()` not called. | Add it at the top of every script. |

## Next

- [Drone Py API](Drone‐Py‐API) — full reference.
- [ArUco Markers](ArUco‐Markers) — vision setup the motion depends on.
- [TF Frames](TF‐Frames) — what the frame strings mean.
- [Code Examples](Code‐Examples) — more recipes.

**Related**: [Drone Py API](Drone‐Py‐API) · [Simple Offboard](Simple‐Offboard) · [Code Examples](Code‐Examples) · [TF Frames](TF‐Frames)

---

◀ **Previous**: [Drone Py API](Drone‐Py‐API) · **Up**: [Home](Home) · **Next**: [LED Strip](LED‐Strip) ▶

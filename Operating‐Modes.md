# Operating Modes

PX4 exposes more than a dozen flight modes; Bumblebee only uses a small subset of them, and `drone.py` has opinions about which modes are safe to take off from. This page lists every mode you will see in `t.mode` telemetry, what it means on this drone, and how to switch into or out of it.

## Mode summary

| Mode | Bumblebee use | Position source | Stick passthrough | Triggered by |
|---|---|---|---|---|
| `OFFBOARD` | **Primary autonomous mode.** | ArUco vision (EKF2 fused) | RC sticks override on movement | `drone.takeoff()` / `drone.set_mode('OFFBOARD')` |
| `MANUAL` | Pre-flight checks, motor test on bench | none | full passthrough | RC switch or `set_mode('MANUAL')` |
| `STABILIZED` | Bench testing, mode fall-back | none | attitude stabilised + manual throttle | `set_mode('STABILIZED')` |
| `POSCTL` | **Not used** — needs GPS or external pos source the FCU controls itself | n/a | manual position | not used |
| `ALTCTL` | Not used | n/a | altitude hold | not used |
| `AUTO.LAND` | Final descent | EKF2 | none | `drone.land()` → `/land` service |
| `AUTO.TAKEOFF` | **Not used** — Bumblebee uses OFFBOARD setpoints instead | n/a | none | refused by `drone.takeoff()` |
| `AUTO.RTL` | **Not used** | n/a | none | refused by `drone.takeoff()` |
| `AUTO.LOITER` | **Not used** | n/a | none | refused by `drone.takeoff()` |
| `AUTO.MISSION` | **Not used** | n/a | none | refused by `drone.takeoff()` |

## OFFBOARD

`OFFBOARD` is the only mode Bumblebee uses for autonomous flight. The `simple_offboard` C++ node streams position or attitude setpoints to PX4 at **50 Hz**; PX4 closes the loop using the EKF2 position estimate (fed by ArUco markers via `/mavros/vision_pose/pose`).

Key facts:

| Property | Value |
|---|---|
| Setpoint rate | 50 Hz (`simple_offboard` setpoint timer) |
| Setpoint topic | `/mavros/mavros/setpoint_position/local`, `/mavros/mavros/setpoint_raw/attitude` |
| Setpoint timeout | ~0.5 s — if the stream drops, PX4 auto-switches to `AUTO.LAND` or `AUTO.LOITER` |
| RC override | Allowed (`COM_RC_IN_MODE=0`, `COM_RCL_EXCEPT=4`) |
| Required before entry | At least 1 second of valid setpoints + armed FCU |

Enter OFFBOARD from Python:

```python
import drone
drone.set_mode('OFFBOARD')
drone.arming(True)
```

But you almost never call those directly — `drone.takeoff()` does both for you with safety guards (see [Drone Py API](Drone-Py-API.md)).

Enter OFFBOARD from CLI:

```bash
ros2 service call /mavros/set_mode mavros_msgs/srv/SetMode \
  "{base_mode: 0, custom_mode: 'OFFBOARD'}"
```

## MANUAL

Pure stick passthrough — sticks command body-rate or attitude directly with no stabilisation beyond rate damping. Useful for bench tests with props off.

| Use case | Notes |
|---|---|
| ESC calibration | Throttle 0 → 100% via RC. |
| Motor direction check | Verify each motor spins the right way before mounting props. |
| Confirming RC channel mapping | Watch values in QGC or `/mavros/mavros/in`. |

Never take off in MANUAL.

## STABILIZED

Attitude is auto-stabilised (level when sticks centred) but horizontal position is manual. Acts as a soft fallback when `drone.takeoff()` finds the FCU in a blocked AUTO.* mode — it switches to `STABILIZED` first to clear the state.

```python
# drone.py: takeoff() snippet
blocking_modes = ('AUTO.LAND', 'AUTO.RTL', 'AUTO.LOITER',
                  'AUTO.MISSION', 'AUTO.TAKEOFF')
if t.mode in blocking_modes:
    print('Mode is %s -- switching to STABILIZED' % t.mode)
    set_mode('STABILIZED')
    time.sleep(0.5)
```

## POSCTL

Position-hold mode where PX4 itself does the lateral control. Bumblebee does **not** use it because PX4 needs either GPS or an FCU-internal position estimate it trusts as the primary source — our position comes from a vision pose stream that PX4 only accepts through EKF2 fusion. POSCTL would drop you into "no position" mode immediately.

## AUTO.LAND

The only AUTO mode Bumblebee actively uses. It is triggered by:

| Trigger | How |
|---|---|
| `drone.land()` | `/land` service → `simple_offboard` calls `set_mode('AUTO.LAND')` |
| Setpoint timeout | PX4 auto-falls into AUTO.LAND if OFFBOARD setpoints drop |
| QGC button | "Land" button in QGroundControl |

Descent rate is `MPC_LAND_SPEED` (default `1.5` m/s — see [PX4 Parameters](PX4-Parameters.md)). `drone.safe_land()` forces it to `0.4` before triggering land:

```python
def safe_land(...):
    set_param('MPC_LAND_SPEED', 0.4)
    land()
```

When the drone touches down, PX4 detects `landed` and auto-disarms after `COM_DISARM_PRFLT` (30 s).

## AUTO modes that drone.py refuses

`drone.takeoff()` will not arm in these modes; it forces `STABILIZED` first as a clean slate.

| Mode | Why blocked |
|---|---|
| `AUTO.TAKEOFF` | PX4 expects its own takeoff trajectory — fights with OFFBOARD setpoints. |
| `AUTO.RTL` | Return-to-launch needs a "home" position; Bumblebee does not arm one. |
| `AUTO.LOITER` | Holds wherever PX4 last knew it was — usually the wrong spot indoors. |
| `AUTO.MISSION` | We never upload missions. |

## Switching modes

### From Python

```python
import drone

drone.set_mode('OFFBOARD')      # autonomous
drone.set_mode('STABILIZED')    # safe fallback
drone.set_mode('AUTO.LAND')     # explicit land (also drone.land())
```

`set_mode` calls `/mavros/set_mode` (`mavros_msgs/srv/SetMode`) with `custom_mode = <string>`. Returns the service response — check `.mode_sent`.

### From the command line

```bash
# Enter OFFBOARD
ros2 service call /mavros/set_mode mavros_msgs/srv/SetMode \
  "{base_mode: 0, custom_mode: 'OFFBOARD'}"

# Land
ros2 service call /mavros/set_mode mavros_msgs/srv/SetMode \
  "{base_mode: 0, custom_mode: 'AUTO.LAND'}"

# Check current mode
ros2 topic echo /mavros/state --once
```

### From QGroundControl

Connect QGC to `tcp://<drone-ip>:5760` (the MAVROS `gcs_url`). The "Flight Mode" dropdown in the toolbar switches modes over MAVLink. Useful for emergency `AUTO.LAND` if a flight script hangs.

## State telemetry

```bash
# Live mode + arming state
ros2 topic echo /mavros/state
```

```text
header:
  ...
connected: true
armed: true
guided: true
manual_input: false
mode: OFFBOARD
system_status: 4
```

The `mode` field surfaces in `drone.get_telemetry().mode` for Python consumers.

## Common errors

| Symptom | Likely cause | Fix |
|---|---|---|
| `set_mode('OFFBOARD')` returns `mode_sent=False` | Less than 1 s of setpoints sent, or PX4 rejected the request. | Ensure `simple_offboard` is running and arming has just succeeded — `drone.takeoff()` does both. |
| Mode goes `OFFBOARD → AUTO.LAND` unexpectedly | OFFBOARD setpoint stream dropped > 0.5 s. | Check `simple_offboard` crash logs in `/tmp/bumblebee.log`; verify TF `map → base_link`. |
| Mode stuck on `AUTO.LOITER` after a previous flight | Previous script aborted before landing. | Call `drone.set_mode('STABILIZED')` then `drone.land()`, or use the QGC Land button. |
| `mode = MANUAL` when expected `OFFBOARD` | RC mode switch is in MANUAL position and PX4 honours the stick. | Move the RC mode switch back, then `drone.set_mode('OFFBOARD')`. |
| Drone refuses to arm even in OFFBOARD | `COM_PREARM_MODE` not yet applied (boot < 25 s ago). | Wait for `set_params` log line `10/10 int params set.`, then retry. |

## See also

- [PX4 Parameters](PX4-Parameters.md) — `COM_*`, `MPC_LAND_SPEED`, `COM_RCL_EXCEPT`.
- [RC Setup](RC-Setup.md) — how RC sticks can override OFFBOARD.
- [Simple Offboard](Simple-Offboard.md) — the 50 Hz setpoint loop.
- [Drone Py API](Drone-Py-API.md) — `takeoff`, `safe_land`, `set_mode`.
- [Vision Pose Pipeline](Vision-Pose-Pipeline.md) — gate logic that opens with OFFBOARD.

**Related**: [PX4 Parameters](PX4-Parameters.md) · [RC Setup](RC-Setup.md) · [Simple Offboard](Simple-Offboard.md) · [MAVROS Integration](MAVROS-Integration.md) · [Safety](Safety.md)

---

◀ **Previous**: [PX4 Params Backup](PX4-Params-Backup.md) · **Up**: [Home](Home.md) · **Next**: [RC Setup](RC-Setup.md) ▶

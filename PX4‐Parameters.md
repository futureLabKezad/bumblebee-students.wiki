# PX4 Parameters

PX4 stores hundreds of tuning, safety, and feature parameters in its flash. On the current stack (V1.0.0-beta and 1.0.1) **PX4 flash is the source of truth**: the companion computer writes no parameter at boot. A flight script can change parameters for one flight through the `vpe_fix` gate, which puts the original values back afterwards.

This page documents how parameters reach PX4, the values the indoor, GPS-less, ArUco-positioned flight profile relies on, and how to inspect or change them at runtime.

> The full flash snapshot of every persisted parameter on the lab drone is in `bumblebee.params` (PX4 Pro 1.16.1, FMU-v6C); the repo ships snapshots in `PX4_parameters/` — `px4_v0_0_1.params` (first) and `px4_v0_0_2.params` (current). See [PX4 Params Backup](PX4‐Params‐Backup) for the ground-truth table and [PX4 Firmware](PX4‐Firmware) for board/firmware identity.

## How parameters are applied

`bumblebee.launch.py` still starts a node called **`set_params`** (executable `set_params.py` in the `bumblebee` package), but it is a **read-only diagnostic**: it prints a warning and exits without talking to MAVROS. Its `params = {…}` dict is only a human-readable reference of typical indoor values — editing it has no effect.

The only process that writes PX4 parameters is **`vpe_fix.py`** (node `vpe_publisher`, started by `aruco.launch.py`), through its service `/vpe_fix/set_param`:

1. At startup it force-pulls the PX4 parameter table and fills a cache from `/parameter_events`.
2. A request is rejected while the cache is still warming up or when the name is not in it; a request equal to the current value is a no-op.
3. Otherwise it remembers the original value (first write wins) and calls `ParamSetV2`.
4. It restores the original on the ARMED → DISARMED edge, when `ttl_sec` expires, or on shutdown. `persistent=True` keeps the value past disarm (it is still restored on a clean shutdown).
5. It refuses `EKF2_EV_CTRL = 0` while armed.

| Step | Service / topic | Type |
|---|---|---|
| PX4 param (gate) | `/vpe_fix/set_param` | `bumblebee/srv/SetParam` |
| PX4 param (used by the gate) | `/mavros/mavros/set` | `mavros_msgs/ParamSetV2` |
| Parameter table refresh | `/mavros/mavros/pull` | `mavros_msgs/ParamPull` |

Source: `~/ros2_ws/src/bumblebee/src/python/vpe_fix.py`, `~/ros2_ws/src/bumblebee/src/python/set_params.py`.

> **Older stack versions** ran `set_params.py` for real: 25 s after boot it enabled TF on MAVROS, requested three MAVLink message rates (`MAV_CMD_SET_MESSAGE_INTERVAL`, cmd `511`) and forced the 11 DOUBLE and 10 INTEGER parameters below. The tables are kept because the current snapshot `px4_v0_0_2.params` holds the same values in PX4 flash (exception noted for `MPC_LAND_SPEED`).

## DOUBLE parameters

Formerly forced from `set_params.py`; today these are the values stored in PX4 flash (`PX4_parameters/px4_v0_0_2.params`).

| Parameter | Value | Purpose |
|---|---|---|
| `COM_SPOOLUP_TIME` | `0.0` | No motor spool-up delay between arm and takeoff. |
| `COM_DISARM_PRFLT` | `30.0` | Auto-disarm if armed on the ground for 30 s with no takeoff. |
| `MPC_XY_P` | `0.95` | Horizontal position controller P gain. |
| `MPC_XY_VEL_P_ACC` | `1.8` | Horizontal velocity controller P gain. |
| `MPC_XY_VEL_I_ACC` | `0.4` | Horizontal velocity I gain — kept low to avoid integral wind-up indoors. |
| `MPC_XY_VEL_D_ACC` | `0.2` | Horizontal velocity D gain. |
| `MPC_ACC_HOR` | `3.0` | Horizontal acceleration limit in m/s². |
| `MPC_JERK_MAX` | `8.0` | Maximum jerk in m/s³ — smooths trajectory transitions. |
| `MPC_XY_CRUISE` | `5.0` | Default cruise speed used by setpoint generator. |
| `MPC_XY_VEL_MAX` | `12.0` | Hard ceiling on horizontal speed. |
| `MPC_LAND_SPEED` | `0.4` | Descent rate during AUTO.LAND. The old boot-time set and `px4_v0_0_1.params` used `1.5`; `drone.safe_land()` does not write this parameter. |

## INTEGER parameters

Formerly forced from `INT_PARAMS = {…}`; today stored in PX4 flash (`px4_v0_0_2.params`). They disable safety chains that assume hardware Bumblebee does not have (GPS, USB power monitor, IO board safety switch) and reshape RC-loss behaviour around an indoor-only mission profile.

| Parameter | Value | Purpose |
|---|---|---|
| `COM_PREARM_MODE` | `0` | Disable pre-arm health checks (RC is not on the FCU directly). |
| `COM_RC_IN_MODE` | `0` | RC stick mode — physical sticks act as override in OFFBOARD. |
| `SYS_HAS_GPS` | `0` | Tell PX4 there is no GPS unit attached. |
| `COM_ARM_WO_GPS` | `1` | Allow arming when no GPS fix is reported. |
| `NAV_RCL_ACT` | `0` | On RC loss: do nothing (we have no RC failsafe procedure). |
| `NAV_DLL_ACT` | `0` | On data-link loss: do nothing. |
| `COM_RCL_EXCEPT` | `4` | RC loss exception bitmask — allow RC loss while in OFFBOARD. |
| `CBRK_SUPPLY_CHK` | `894281` | Circuit breaker: skip power-supply consistency check. |
| `CBRK_USB_CHK` | `197848` | Circuit breaker: skip USB-power lockout. |
| `CBRK_IO_SAFETY` | `22027` | Circuit breaker: skip IO safety switch (Bumblebee has no FMU-IO board). |

The integer values for the `CBRK_*` parameters are the upstream PX4 magic numbers — they unlock the matching check.

## MAVLink message rates

PX4 does **not** stream `LOCAL_POSITION_NED`, `HIGHRES_IMU`, or `GLOBAL_POSITION_INT` on the companion UART by default. Without these, `/mavros/mavros/pose` is silent and `simple_offboard` cannot read the FCU position estimate. Older stack versions requested them from `set_params.py` via `MAV_CMD_SET_MESSAGE_INTERVAL` (cmd id `511`); the current stack sends no such request (no code in `drone/` issues cmd `511`). The table is the old request, kept for reference.

| MAVLink msg id | MAVLink name | Rate | Lands on |
|---|---|---|---|
| `32` | `LOCAL_POSITION_NED` | 50 Hz | `/mavros/mavros/pose`, `/mavros/mavros/local` |
| `105` | `HIGHRES_IMU` | 50 Hz | `/mavros/mavros/data` |
| `33` | `GLOBAL_POSITION_INT` | 1 Hz | `/mavros/global_position/global` |

Each request was retried up to 3 times with a 2 s gap on failure.

## EKF2 settings

EKF2 sensor-fusion parameters (`EKF2_AID_MASK`, `EKF2_HGT_MODE`, `EKF2_EV_DELAY`, `EKF2_EV_NOISE_MD`, `EKF2_EV_POS_X/Y/Z`, …) are **not** written by the companion at boot. They are persisted in PX4 flash and stay across reboots.

`EKF2_EV_CTRL` is no longer toggled at runtime either. `vpe_fix.py` gates vision by **publishing or not publishing** `/mavros/mavros/pose_cov` (30 Hz from fresh ArUco poses; when armed, only in OFFBOARD with fresh markers — otherwise silent, so EKF2 coasts on baro + IMU), and refuses `EKF2_EV_CTRL = 0` while armed. `px4_v0_0_2.params` holds `EKF2_EV_CTRL = 15`. See [Vision Pose Pipeline](Vision‐Pose‐Pipeline) for the gating logic.

| EKF2 parameter | Owner | Value at flight time |
|---|---|---|
| `EKF2_AID_MASK` | PX4 flash | factory default for optical-flow mode |
| `EKF2_HGT_MODE` / `EKF2_HGT_REF` | PX4 flash | flash |
| `EKF2_EV_DELAY` | PX4 flash | flash |
| `EKF2_EV_NOISE_MD` | PX4 flash | flash |
| `EKF2_EV_POS_X/Y/Z` | PX4 flash | flash |
| `EKF2_EV_CTRL` | PX4 flash | flash (`15` in `px4_v0_0_2.params`); older stacks toggled it `0` ↔ `15` from `vpe_fix.py` |

Adding `EKF2_*` keys to `set_params.py` has no effect (it writes nothing); EKF2 parameters are changed on the ground in QGC, by the maintainer — see [Known Issues](Known‐Issues).

## Reading a PX4 parameter

`ros2 param get` does **not** work on PX4 parameters. MAVROS intercepts the standard ROS-parameter interface and only exposes its own internal ROS params — PX4 params live behind the MAVLink param protocol.

```bash
# Misleading: this returns "Parameter ... not set"
ros2 param get /mavros/mavros MPC_LAND_SPEED
```

| Method | How |
|---|---|
| **QGroundControl** | Connect QGC to `tcp://<drone-ip>:5760` (or `tcp://10.42.0.1:5760` when you are on the drone's own hotspot `Bumblebee-XXXX`) — full param tree under *Vehicle Setup → Parameters*. |
| **drone.set_param** | Writes, not reads: the response's `original_value` is the PX4 value before the change (see below). |
| **MAVProxy / pymavlink** | Connect to the same TCP endpoint and use `param show <NAME>`. |

## Writing a PX4 parameter at runtime

> **Lasting changes are for the maintainer.** Anything that stays in PX4 flash (QGC, loading a `.params` file, `persistent=True`) changes every later flight — do it only with the maintainer. A plain `drone.set_param` / `drone.apply_flight_profile` from a flight script is put back on disarm.

From any flight script on the drone:

```python
import sys
sys.path.insert(0, '/home/lb/ros2_ws/src/bumblebee/examples')
import drone

drone.set_param('MPC_LAND_SPEED', 0.3)                    # until the next disarm
drone.set_param('MPC_LAND_SPEED', 0.3, ttl_sec=60)        # ... or after 60 s
drone.set_param('EKF2_EV_CTRL', 15, persistent=True)      # keep past disarm
```

`drone.set_param` sends the request to the `vpe_fix` gate (`/vpe_fix/set_param`), not straight to MAVROS. An `int` value is sent as an INTEGER parameter, a `float` as DOUBLE. The gate restores the original value on disarm, after `ttl_sec`, or on shutdown, as described in [How parameters are applied](#how-parameters-are-applied).

```python
# Reference: drone.py
def set_param(param_id, value, ttl_sec=0.0, persistent=False):
    _init()
    req = srv.SetParam.Request()
    req.param_id = str(param_id)
    req.value = float(value)
    req.ptype = 0 if isinstance(value, bool) or isinstance(value, int) else 1
    req.ttl_sec = float(ttl_sec)
    req.persistent = bool(persistent)
    return _call(_gate_param_client, req)
```

For a whole set of values use `drone.apply_flight_profile('INDOOR_ARUCO')` (or `'INDOOR_ARUCO_SLOW'`): it pushes every parameter of that profile from `examples/flight_profile.py` through the gate, reverted on disarm. Call it once near the top of an auto-flight script, before `drone.takeoff()`.

Do not call `drone.set_param('MPC_*', …)` mid-flight unless you understand the controller. The stack itself changes no PX4 parameter in flight — `drone.safe_land()` does not write `MPC_LAND_SPEED`, and `vpe_fix.py` no longer toggles `EKF2_EV_CTRL`.

## Common errors

| Symptom | Likely cause | Fix |
|---|---|---|
| `/tmp/bumblebee.log` shows `WARNING: set_params.py is READ-ONLY.` | Expected — `set_params.py` is a diagnostic and exits at once. | Nothing to fix. Use `drone.set_param` (per flight), or ask the maintainer for a change in QGC. |
| `drone.set_param` fails with `cache warming up` or `not in PX4 cache` | MAVROS not connected to the FCU yet, or the gate has not received the whole parameter table. | Wait and retry (`drone.apply_flight_profile` retries with a forced pull). If MAVROS never connects: the companion auto-detects the FCU baud at every start — `grep fcu_detect /tmp/bumblebee.log`, then, on the ground, `sudo systemctl restart bumblebee` with the flight controller powered. |
| `drone.set_param` refused: `EKF2_EV_CTRL=0 while armed` | Safety rule of the gate. | Only the maintainer changes `EKF2_EV_CTRL`, on the ground (QGC). |
| `/mavros/mavros/pose` silent | PX4 is not streaming `LOCAL_POSITION_NED` (msg 32) on the companion link; the current stack does not request it. | Check in QGC (*MAVLink Inspector*) whether PX4 sends it; which messages PX4 streams on that link is set by its `MAV_0_*` parameters in flash. |
| `ros2 param get /mavros/mavros MPC_LAND_SPEED` returns "not set" | Expected — these are not ROS params. | Use QGC instead. |
| ParamSetV2 returns `success=false` for one name | Param doesn't exist on this PX4 build, or wrong type. | Check name in QGC; pass an `int` for INTEGER and a `float` for DOUBLE params to `drone.set_param`. |
| Drone descends very fast | `MPC_LAND_SPEED` in flash is `1.5` (e.g. `px4_v0_0_1.params` loaded). | Ask the maintainer to load `px4_v0_0_2.params` (`0.4`), or use `drone.set_param('MPC_LAND_SPEED', 0.4)` for one flight. |
| Pre-arm rejects the arm command | `COM_PREARM_MODE` changed in flash (factory reset or QGC sync). | The maintainer sets it back in QGC or reloads the snapshot — the companion does not re-apply it at boot. |
| GCS shows "—" for the battery; no low-battery warnings | Expected — PX4 battery measurement is off (`BAT1_SOURCE = -1` in both `PX4_parameters/*.params`). | Check the pack with a LiPo checker. See [Power Setup](Power‐Setup#battery-measurement-is-off). |

## See also

- [PX4 Firmware](PX4‐Firmware) — board target, flash procedure.
- [PX4 Params Backup](PX4‐Params‐Backup) — full snapshot of every persisted param.
- [Operating Modes](Operating‐Modes) — when each mode is active.
- [MAVROS Integration](MAVROS‐Integration) — how `/mavros/mavros/set` is plumbed.
- [Vision Pose Pipeline](Vision‐Pose‐Pipeline) — how `vpe_fix.py` gates vision.
- [Known Issues](Known‐Issues) — `EKF2_*` write attempts and other footguns.

**Related**: [PX4 Firmware](PX4‐Firmware) · [PX4 Params Backup](PX4‐Params‐Backup) · [Sensor Calibration](Sensor‐Calibration) · [MAVROS Integration](MAVROS‐Integration)

---

◀ **Previous**: [PX4 Firmware](PX4‐Firmware) · **Up**: [Home](Home) · **Next**: [PX4 Params Backup](PX4‐Params‐Backup) ▶

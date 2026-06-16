# PX4 Parameters

PX4 stores hundreds of tuning, safety, and feature parameters in its flash. Bumblebee pins a small subset of these to known-good values at every boot so the indoor, GPS-less, ArUco-positioned flight behaviour is reproducible.

This page documents which parameters are forced from the companion computer, which are left alone, and how to inspect or change them at runtime.

> The parameters on this page are **runtime overrides**. The full flash snapshot of every persisted parameter on the lab drone is in `bumblebee.params` (PX4 Pro 1.16.1, FMU-v6C). See [PX4 Params Backup](PX4-Params-Backup.md) for the ground-truth table and [PX4 Firmware](PX4-Firmware.md) for board/firmware identity.

## How parameters are applied

A ROS 2 node called **`set_params`** (executable `set_params.py` in the `bumblebee` package) is launched as part of `bumblebee.launch.py`. On the **Raspberry Pi 5**, it does the following on every boot:

1. Sleeps **25 s** so MAVROS has time to open `/dev/ttyAMA0` and complete the FCU handshake.
2. Toggles `tf.send=true` on the `/mavros/mavros` plugin container (best-effort).
3. Sends `MAV_CMD_SET_MESSAGE_INTERVAL` (command id `511`) for three MAVLink messages.
4. Calls `ParamSetV2` on `/mavros/mavros/set` for **11 DOUBLE** parameters.
5. Calls `ParamSetV2` on `/mavros/mavros/set` for **10 INTEGER** parameters.
6. Logs `OK` / `FAIL` per param and exits.

Each call uses `call_async` + `spin_until_future_complete(timeout_sec=5.0)`. A missing parameter (different firmware build) logs `FAIL <name> (not found on this firmware)` but does not abort the batch.

| Step | Service / topic | Type |
|---|---|---|
| TF enable | `/mavros/mavros/set_parameters` | `rcl_interfaces/SetParameters` |
| Message rate | `/mavros/mavros/command` | `mavros_msgs/CommandLong` (cmd 511) |
| PX4 param | `/mavros/mavros/set` | `mavros_msgs/ParamSetV2` |

Source: `~/ros2_ws/src/bumblebee/src/python/set_params.py`.

## DOUBLE parameters

These are forced from the `PARAMS = {…}` dict at the top of `set_params.py`.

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
| `MPC_LAND_SPEED` | `1.5` | Default descent rate during AUTO.LAND (overridden to `0.4` by `drone.safe_land()`). |

## INTEGER parameters

These are forced from `INT_PARAMS = {…}`. They disable safety chains that assume hardware Bumblebee does not have (GPS, USB power monitor, IO board safety switch) and reshape RC-loss behaviour around an indoor-only mission profile.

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

PX4 does **not** stream `LOCAL_POSITION_NED`, `HIGHRES_IMU`, or `GLOBAL_POSITION_INT` on the companion UART by default. Without these, `/mavros/mavros/pose` is silent and `simple_offboard` cannot read the FCU position estimate. `set_params.py` requests them explicitly via `MAV_CMD_SET_MESSAGE_INTERVAL` (cmd id `511`).

| MAVLink msg id | MAVLink name | Rate | Lands on |
|---|---|---|---|
| `32` | `LOCAL_POSITION_NED` | 50 Hz | `/mavros/mavros/pose`, `/mavros/mavros/local` |
| `105` | `HIGHRES_IMU` | 50 Hz | `/mavros/mavros/data` |
| `33` | `GLOBAL_POSITION_INT` | 1 Hz | `/mavros/global_position/global` |

Each request is retried up to 3 times with a 2 s gap on failure.

## EKF2 settings

EKF2 sensor-fusion parameters (`EKF2_AID_MASK`, `EKF2_HGT_MODE`, `EKF2_EV_DELAY`, `EKF2_EV_NOISE_MD`, `EKF2_EV_POS_X/Y/Z`, …) are deliberately **NOT** written by `set_params.py`. They are persisted in PX4 flash in "optical-flow mode" defaults and stay across reboots.

```python
# set_params.py header comment
# EKF2 sensor fusion parameters are intentionally NOT set here.
# PX4 uses its saved flash parameters (optical flow mode).
```

The single EKF2 parameter that does change at runtime is **`EKF2_EV_CTRL`**. It is toggled between `0` (vision off) and `15` (vision XY+Z+yaw on) by the `vpe_fix.py` gate node based on ArUco quorum and yaw-lock status. See [Vision Pose Pipeline](Vision-Pose-Pipeline.md) for the gating logic.

| EKF2 parameter | Owner | Value at flight time |
|---|---|---|
| `EKF2_AID_MASK` | PX4 flash | factory default for optical-flow mode |
| `EKF2_HGT_MODE` / `EKF2_HGT_REF` | PX4 flash | flash |
| `EKF2_EV_DELAY` | PX4 flash | flash |
| `EKF2_EV_NOISE_MD` | PX4 flash | flash |
| `EKF2_EV_POS_X/Y/Z` | PX4 flash | flash |
| `EKF2_EV_CTRL` | `vpe_fix.py` | `0` ↔ `15` |

Do **not** add `EKF2_*` keys to `set_params.py` — see [Known Issues](Known-Issues.md).

## Reading a PX4 parameter

`ros2 param get` does **not** work on PX4 parameters. MAVROS intercepts the standard ROS-parameter interface and only exposes its own internal ROS params — PX4 params live behind the MAVLink param protocol.

```bash
# Misleading: this returns "Parameter ... not set"
ros2 param get /mavros/mavros MPC_LAND_SPEED
```

| Method | How |
|---|---|
| **QGroundControl** | Connect QGC to `tcp://<drone-ip>:5760` (or `192.168.11.1:5760` on AP fallback) — full param tree under *Vehicle Setup → Parameters*. |
| **drone.set_param** | Easiest from Python on the drone — pushes a new value with `ParamSetV2` over `/mavros/mavros/set`. |
| **MAVProxy / pymavlink** | Connect to the same TCP endpoint and use `param show <NAME>`. |

## Writing a PX4 parameter at runtime

From any flight script on the drone:

```python
import sys
sys.path.insert(0, '/home/lb/ros2_ws/src/bumblebee/examples')
import drone

drone.set_param('MPC_LAND_SPEED', 0.4)   # slower descent
```

`drone.set_param` is a thin wrapper around `ParamSetV2` on `/mavros/mavros/set`. It always sends `PARAMETER_DOUBLE` — INTEGER params should still be set as floats and PX4 will accept the cast.

```python
# Reference: drone.py
def set_param(param_id, value):
    _init()
    pval = ParameterValue()
    pval.type = ParameterType.PARAMETER_DOUBLE
    pval.double_value = float(value)
    req = ParamSetV2.Request()
    req.param_id = param_id
    req.value = pval
    return _call(_set_param_client, req)
```

Do not call `drone.set_param('MPC_*', …)` mid-flight unless you understand the controller — the only param routinely changed in flight is `MPC_LAND_SPEED` (by `drone.safe_land`) and `EKF2_EV_CTRL` (by `vpe_fix.py`).

## Common errors

| Symptom | Likely cause | Fix |
|---|---|---|
| `set_params` logs all `FAIL ... (not found on this firmware)` | MAVROS not connected to FCU yet — UART config or `/dev/ttyAMA0` busy. | Check `dmesg`, `~/mavros_params.yaml` (`fcu_url: /dev/ttyAMA0:115200`), restart with `sudo systemctl restart bumblebee`. |
| `/mavros/mavros/pose` silent | `SET_MESSAGE_INTERVAL` for msg 32 did not get through. | Re-run `set_params` or call cmd 511 manually via `ros2 service call /mavros/mavros/command`. |
| `ros2 param get /mavros/mavros MPC_LAND_SPEED` returns "not set" | Expected — these are not ROS params. | Use QGC or `drone.set_param` instead. |
| ParamSetV2 returns `success=false` for one name | Param doesn't exist on this PX4 build, or wrong type. | Check name in QGC; try the DOUBLE variant via `drone.set_param`. |
| Drone descends very fast | `MPC_LAND_SPEED` left at `1.5`. | Call `drone.safe_land()` instead of `drone.land()` — it forces `0.4` first. |
| Pre-arm rejects the arm command | `COM_PREARM_MODE` reverted to 1 (factory reset or QGC sync). | Wait for `set_params` to finish (25 s after boot) or re-run it manually. |

## See also

- [PX4 Firmware](PX4-Firmware.md) — board target, flash procedure.
- [PX4 Params Backup](PX4-Params-Backup.md) — full snapshot of every persisted param.
- [Operating Modes](Operating-Modes.md) — when each mode is active.
- [MAVROS Integration](MAVROS-Integration.md) — how `/mavros/mavros/set` is plumbed.
- [Vision Pose Pipeline](Vision-Pose-Pipeline.md) — the only place `EKF2_EV_CTRL` changes.
- [Known Issues](Known-Issues.md) — `EKF2_*` write attempts and other footguns.

**Related**: [PX4 Firmware](PX4-Firmware.md) · [PX4 Params Backup](PX4-Params-Backup.md) · [Sensor Calibration](Sensor-Calibration.md) · [MAVROS Integration](MAVROS-Integration.md)

---

◀ **Previous**: [PX4 Firmware](PX4-Firmware.md) · **Up**: [Home](Home.md) · **Next**: [PX4 Params Backup](PX4-Params-Backup.md) ▶

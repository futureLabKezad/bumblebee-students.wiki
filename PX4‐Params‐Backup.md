# PX4 Params Backup

A parameter backup is the **single most valuable file** you can keep about a Bumblebee. It contains every persisted PX4 parameter on the drone — calibration values for the IMU, magnetometer, baro, EKF2 fusion settings, RC mapping, battery configuration, airframe selection. If the FCU is ever reflashed, lost, or replaced, this file is what makes recovery a 5-minute job instead of a half-day calibration session.

The lab keeps an authoritative snapshot at:

```
bumblebee.params
```

> Recommended: also commit a copy under `~/bumblebee/params/bumblebee.params` so it travels with the rest of the lab inventory.

## File format

QGroundControl writes parameters as a tab-separated text file:

```text
# Onboard parameters for Vehicle 1
#
# Stack: PX4 Pro
# Vehicle: Quadrotor
# Version: 1.16.1
# Git Revision: 94cb201279000000
#
# Vehicle-Id Component-Id Name Value Type
1   1   BAT1_N_CELLS    6                              6
1   1   EKF2_EV_CTRL    15                             6
1   1   MPC_XY_CRUISE   1.000000000000000000           9
...
```

| Column | Meaning |
|---|---|
| Vehicle-Id | Always `1` for a single-vehicle setup. |
| Component-Id | Always `1` for the FMU. |
| Name | PX4 parameter name. |
| Value | Current value (decimal). |
| Type | PX4 parameter type code: **`6 = INT32`**, **`9 = FLOAT`**. |

The file is **plain text** — diff it with `diff`, search with `grep`, edit with any text editor.

## Exporting a fresh backup

In QGroundControl, connect to the drone (USB or `tcp://<drone-ip>:5760`), then:

1. *Vehicle Setup → Parameters*.
2. *Tools (top-right) → Save to File*.
3. Save as `bumblebee-YYYY-MM-DD.params` so you can see at a glance when it was taken.

## Restoring after a reflash

1. Flash firmware first — see [PX4 Firmware](PX4-Firmware.md).
2. In QGC: *Parameters → Tools → Load from File*.
3. Select your `.params` file.
4. QGC writes each line back via the MAVLink param protocol — takes ~30 s for 1100 params.
5. **Reboot the FCU** (Tools → Reboot) so EKF2 and battery monitors pick up the new values.
6. Verify a few sentinel parameters:
   ```text
   SYS_AUTOSTART = 4001
   BAT1_N_CELLS  = 6
   EKF2_EV_CTRL  = 15
   SYS_HAS_GPS   = 0
   ```

## Key parameters from `bumblebee.params`

### Battery (6S)

| Parameter | Value | Meaning |
|---|---|---|
| `BAT1_N_CELLS` | `6` | Six cells in series — 6S LiPo. |
| `BAT1_V_CHARGED` | `4.20` | Per-cell fully-charged voltage. |
| `BAT1_V_EMPTY` | `3.60` | Per-cell empty voltage. |
| `BAT_LOW_THR` | `0.15` | 15 % SOC = "low battery" warning. |
| `BAT_CRIT_THR` | `0.07` | 7 % SOC = "critical battery". |
| `BAT_EMERGEN_THR` | `0.05` | 5 % SOC = emergency. |
| `BAT_AVRG_CURRENT` | `15.0` A | Assumed average current for SOC integration. |

### EKF2 — vision fusion (flash default)

| Parameter | Value | Meaning |
|---|---|---|
| `EKF2_EV_CTRL` | `15` | Vision fusion bitmask: horizontal + vertical + velocity + yaw. |
| `EKF2_EV_DELAY` | `150` ms | Time to back-date vision messages before fusion. |
| `EKF2_EVP_NOISE` | `0.15` m | Position noise sigma fed to EKF. |
| `EKF2_EVA_NOISE` | `0.05` rad | Angle noise sigma. |
| `EKF2_EVV_NOISE` | `0.10` m/s | Velocity noise sigma. |
| `EKF2_EV_NOISE_MD` | `0` | Use parameter-supplied noise (not message covariance). |
| `EKF2_EV_POS_X / Y / Z` | `0.00 / 0.00 / 0.00` | Vision sensor offset wrt body. |
| `EKF2_EV_QMIN` | `0` | Minimum vision quality required. |

`vpe_fix.py` toggles **only `EKF2_EV_CTRL`** between `15` (vision ON) and `0` (vision OFF) — every other EKF2_EV value lives in flash and never changes. See [Vision Pose Pipeline](Vision-Pose-Pipeline.md).

### EKF2 — GPS (disabled)

| Parameter | Value |
|---|---|
| `EKF2_GPS_CTRL` | `0` |
| `EKF2_GPS_CHECK` | `0` |
| `SYS_HAS_GPS` | `0` |
| `EKF2_GPS_POS_X / Y / Z` | `0.05 / 0.00 / 0.23` (would be used if a GPS were attached) |

### EKF2 — barometer (enabled)

| Parameter | Value |
|---|---|
| `EKF2_BARO_CTRL` | `1` |
| `EKF2_BARO_DELAY` | `0` |
| `EKF2_BARO_GATE` | `5.0` |
| `EKF2_BARO_NOISE` | `3.5` |

### RC mapping

| Parameter | Value | Meaning |
|---|---|---|
| `RC_MAP_ARM_SW` | `5` | Channel 5 — arm/disarm switch. |
| `RC_MAP_FLTMODE` | `6` | Channel 6 — flight-mode dial. |
| `RC_MAP_KILL_SW` | `8` | Channel 8 — **kill switch** (cuts motors instantly). |

The CH7 (wheel) and CH9 (servo) channels are not in this PX4 list because they are read by ROS 2 nodes on the Pi, not by PX4. See [RC Setup](RC-Setup.md).

### MAVLink primary stream

| Parameter | Value | Meaning |
|---|---|---|
| `MAV_0_CONFIG` | `101` | TELEM1 (the UART that goes to the companion). |
| `MAV_0_RATE` | `1200` B/s | Average bandwidth budget for stream-throttling. |
| `MAV_0_FORWARD` | `1` | Forward MAVLink between TELEM1 and other endpoints (USB / TELEM2). |
| `MAV_0_RADIO_CTL` | `1` | Honor SiK radio flow-control if present. |

### Airframe / system

| Parameter | Value |
|---|---|
| `SYS_AUTOSTART` | `4001` (Generic Quadrotor X) |
| `SYS_AUTOCONFIG` | `0` (don't auto-configure on next boot) |
| `SYS_HITL` | `0` (hardware-in-the-loop disabled) |

## Flash vs. runtime drift

`set_params.py` overrides a handful of these values **at every boot** so the indoor mission profile is consistent regardless of what flash currently has. The differences worth knowing:

| Parameter | Flash (`bumblebee.params`) | Runtime (`set_params.py`) | Reason |
|---|---|---|---|
| `MPC_XY_P` | `0.5` | `0.95` | Tighter position hold indoors. |
| `MPC_XY_CRUISE` | `1.0` m/s | `5.0` m/s | Faster waypoint-to-waypoint hops. |
| `MPC_XY_VEL_P_ACC` | flash default | `1.8` | Velocity loop gain. |
| `MPC_LAND_SPEED` | `1.5` m/s | `1.5` (then `0.4` via `drone.safe_land()`) | Gentle final descent. |
| `COM_DISARM_PRFLT` | flash default | `30.0` s | Auto-disarm after 30 s on the ground. |
| `COM_PREARM_MODE` | flash default | `0` | Skip preflight RC health check. |
| `MAVLink rates` (cmd 511) | not streamed | msg 32 @ 50 Hz, msg 105 @ 50 Hz, msg 33 @ 1 Hz | PX4 needs an explicit `SET_MESSAGE_INTERVAL`. |

A reboot of just the companion (`sudo systemctl restart bumblebee`) re-applies these overrides 25 s after MAVROS comes up. A reboot of just the FCU leaves the runtime overrides in place until `set_params.py` runs again.

## Diffing two backups

Compare last week's snapshot to today's:

```bash
diff <(grep -v '^#' bumblebee-2026-05-15.params) <(grep -v '^#' bumblebee-2026-05-22.params)
```

Lines that appear in both files but with different values flag tuning changes you (or another lab member) made via QGC.

## Common errors

| Symptom | Likely cause | Fix |
|---|---|---|
| `Tools → Load from File` skips some lines | Type mismatch (loading INT into FLOAT-typed param). | Edit the offending lines — fix the `Type` column. |
| Backup file is empty | QGC was not actually connected to the FCU when you saved. | Verify "MAVLink Connected" indicator first, then save again. |
| `EKF2_EV_CTRL` reverts to `0` after restore | `vpe_fix.py` gate closed (drone armed in non-OFFBOARD). | Expected — see [Vision Pose Pipeline](Vision-Pose-Pipeline.md). |
| Some calibration values don't restore | Sensor IDs (`CAL_ACC0_ID`) refer to a different IMU after a hardware swap. | Recalibrate via QGC; sensor IDs are tied to the physical chip. |

## See also

- [PX4 Firmware](PX4-Firmware.md) — flashing the FMU-v6C `.bin`.
- [PX4 Parameters](PX4-Parameters.md) — what `set_params.py` overrides at boot.
- [Vision Pose Pipeline](Vision-Pose-Pipeline.md) — the only param that flips at runtime.
- [Sensor Calibration](Sensor-Calibration.md) — IMU / mag / accel calibration values.

**Related**: [PX4 Parameters](PX4-Parameters.md) · [PX4 Firmware](PX4-Firmware.md) · [RC Setup](RC-Setup.md) · [Operating Modes](Operating-Modes.md)

---

◀ **Previous**: [PX4 Parameters](PX4-Parameters.md) · **Up**: [Home](Home.md) · **Next**: [Operating Modes](Operating-Modes.md) ▶

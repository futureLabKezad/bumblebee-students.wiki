# PX4 Params Backup

A parameter backup is the **single most valuable file** you can keep about a Bumblebee. It contains every persisted PX4 parameter on the drone — calibration values for the IMU, magnetometer, baro, EKF2 fusion settings, RC mapping, battery configuration, airframe selection. If the FCU is ever reflashed, lost, or replaced, this file is what makes recovery a 5-minute job instead of a half-day calibration session.

The lab keeps an authoritative snapshot at:

```
bumblebee.params
```

> Recommended: also commit a copy under `~/bumblebee/params/bumblebee.params` so it travels with the rest of the lab inventory.

The repository ships two snapshots, loadable in QGroundControl, in `PX4_parameters/`:

| File | Header | Notes |
|---|---|---|
| `px4_v0_0_1.params` | PX4 Pro 1.17.0 alpha | First snapshot. |
| `px4_v0_0_2.params` | PX4 Pro 1.16.1, Git `94cb201279000000` | **Current** snapshot. |

Both keep PX4 battery measurement **off** (`BAT1_SOURCE = -1`), and they differ in the companion-link baud `SER_TEL1_BAUD` (921600 in `px4_v0_0_1`, 115200 in `px4_v0_0_2`). Since 1.0.1 the drone detects that baud by itself at every start, so either works — see [MAVLink primary stream](#mavlink-primary-stream).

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

In QGroundControl, connect to the drone (USB, or `tcp://<drone-ip>:5760` — `tcp://10.42.0.1:5760` on the drone's own hotspot), then:

1. *Vehicle Setup → Parameters*.
2. *Tools (top-right) → Save to File*.
3. Save as `bumblebee-YYYY-MM-DD.params` so you can see at a glance when it was taken.

## Restoring after a reflash

1. Flash firmware first — see [PX4 Firmware](PX4‐Firmware).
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
| `BAT1_SOURCE` | `-1` (both repo snapshots) | **Battery measurement disabled.** PX4 does not read the pack voltage, so no real battery reading reaches the companion — the GCS shows "—" and the thresholds below never fire. See [Power Setup](Power‐Setup#battery-measurement-is-off). |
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

All EKF2_EV values, `EKF2_EV_CTRL` included, live in flash and are not changed by the stack. `vpe_fix.py` gates vision by publishing or withholding `/mavros/mavros/pose_cov`, and refuses `EKF2_EV_CTRL = 0` while armed (older stacks toggled `EKF2_EV_CTRL` between `15` and `0` instead). See [Vision Pose Pipeline](Vision‐Pose‐Pipeline).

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

The CH7 (wheel) and CH9 (servo) channels are not in this PX4 list because they are read by ROS 2 nodes on the Pi, not by PX4. See [RC Setup](RC‐Setup).

### MAVLink primary stream

| Parameter | Value | Meaning |
|---|---|---|
| `MAV_0_CONFIG` | `101` | TELEM1 (the UART that goes to the companion). |
| `MAV_0_RATE` | `1200` B/s | Average bandwidth budget for stream-throttling. |
| `MAV_0_FORWARD` | `1` | Forward MAVLink between TELEM1 and other endpoints (USB / TELEM2). |
| `MAV_0_RADIO_CTL` | `1` | Honor SiK radio flow-control if present. |
| `SER_TEL1_BAUD` | `115200` in `px4_v0_0_2`, `921600` in `px4_v0_0_1` | TELEM1 baud. Since 1.0.1 the drone finds it at every start (`fcu_detect.py`, read-only probe for CRC-valid MAVLink, remembered in `/home/lb/.bumblebee/fcu_url`); if the flight controller is silent it uses the last rate that worked, else the `115200` in `mavros_params.yaml`. Before 1.0.1 the companion was fixed at 115200. |

### Airframe / system

| Parameter | Value |
|---|---|
| `SYS_AUTOSTART` | `4001` (Generic Quadrotor X) |
| `SYS_AUTOCONFIG` | `0` (don't auto-configure on next boot) |
| `SYS_HITL` | `0` (hardware-in-the-loop disabled) |

## Flash vs. runtime drift

On the current stack (V1.0.0-beta and 1.0.1) there are **no boot-time overrides**: `set_params.py` is a read-only diagnostic, so what PX4 flash holds is what flies. The only runtime changes are the ones a flight script asks for with `drone.set_param` / `drone.apply_flight_profile`, and the `vpe_fix` gate puts those back on disarm (see [PX4 Parameters](PX4‐Parameters)). The current snapshot `px4_v0_0_2.params` already contains the former override values (`MPC_XY_P = 0.95`, `MPC_XY_CRUISE = 5.0`, `MPC_XY_VEL_P_ACC = 1.8`, `COM_DISARM_PRFLT = 30`, `COM_PREARM_MODE = 0`; `MPC_LAND_SPEED = 0.4`).

Older stack versions overrode a handful of values at every boot; kept for reference:

| Parameter | Flash (`bumblebee.params`) | Runtime (old `set_params.py`) | Reason |
|---|---|---|---|
| `MPC_XY_P` | `0.5` | `0.95` | Tighter position hold indoors. |
| `MPC_XY_CRUISE` | `1.0` m/s | `5.0` m/s | Faster waypoint-to-waypoint hops. |
| `MPC_XY_VEL_P_ACC` | flash default | `1.8` | Velocity loop gain. |
| `MPC_LAND_SPEED` | `1.5` m/s | `1.5` (then `0.4` via `drone.safe_land()`) | Gentle final descent. |
| `COM_DISARM_PRFLT` | flash default | `30.0` s | Auto-disarm after 30 s on the ground. |
| `COM_PREARM_MODE` | flash default | `0` | Skip preflight RC health check. |
| `MAVLink rates` (cmd 511) | not streamed | msg 32 @ 50 Hz, msg 105 @ 50 Hz, msg 33 @ 1 Hz | PX4 needs an explicit `SET_MESSAGE_INTERVAL`. |

With those old versions, a restart of the companion stack (`sudo systemctl restart bumblebee`) re-applied the overrides 25 s after MAVROS came up; a reboot of just the FCU did not re-run `set_params.py`. Today neither changes any parameter.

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
| `EKF2_EV_CTRL` reverts to `0` after restore | Not the stack — `vpe_fix.py` no longer writes `EKF2_EV_CTRL` (it refuses `0` while armed). On older stacks this was the vision gate closing. | Check the file you loaded; the maintainer sets it in QGC (`15` in `px4_v0_0_2.params`); see [Vision Pose Pipeline](Vision‐Pose‐Pipeline). |
| Battery shows "—" in the GCS after a restore | `BAT1_SOURCE = -1` — battery measurement is off in both repo snapshots. | Expected; see [Power Setup](Power‐Setup#battery-measurement-is-off). |
| Some calibration values don't restore | Sensor IDs (`CAL_ACC0_ID`) refer to a different IMU after a hardware swap. | Recalibrate via QGC; sensor IDs are tied to the physical chip. |

## See also

- [PX4 Firmware](PX4‐Firmware) — flashing the FMU-v6C `.bin`.
- [PX4 Parameters](PX4‐Parameters) — how parameters are written today (`vpe_fix` gate); `set_params.py` is read-only.
- [Vision Pose Pipeline](Vision‐Pose‐Pipeline) — how vision is gated at runtime.
- [Sensor Calibration](Sensor‐Calibration) — IMU / mag / accel calibration values.

**Related**: [PX4 Parameters](PX4‐Parameters) · [PX4 Firmware](PX4‐Firmware) · [RC Setup](RC‐Setup) · [Operating Modes](Operating‐Modes)

---

◀ **Previous**: [PX4 Parameters](PX4‐Parameters) · **Up**: [Home](Home) · **Next**: [Operating Modes](Operating‐Modes) ▶

# PX4 Firmware

The Bumblebee flight controller is a **Pixhawk-class FMU-v6C board** running **PX4 Pro 1.16.1**. This page documents the exact build, the airframe, where the firmware binary lives, and how to reflash safely.

## Build identity

| Field | Value |
|---|---|
| Board target | `px4_fmu-v6c_default` |
| Firmware version | **PX4 Pro 1.16.1** |
| Git revision | `94cb201279000000` |
| Airframe | `SYS_AUTOSTART = 4001` (Generic Quadrotor X) |
| GPS | `SYS_HAS_GPS = 0` (none — vision positioning only) |
| Companion link | MAVLink 2 over `/dev/ttyAMA0` (`MAV_0_CONFIG=101`, `MAV_0_RATE=1200`). Baud = PX4 `SER_TEL1_BAUD`, **auto-detected** by the drone at every start since 1.0.1 (`fcu_detect.py`); the repo snapshots use 115200 (`px4_v0_0_2.params`) and 921600 (`px4_v0_0_1.params`). Before 1.0.1 the companion was fixed at 115200. |

The header of the on-board parameter export confirms all of the above:

```text
# Onboard parameters for Vehicle 1
#
# Stack: PX4 Pro
# Vehicle: Quadrotor
# Version: 1.16.1
# Git Revision: 94cb201279000000
```

> **Note:** this page is about the PX4 firmware on the flight controller. The Raspberry Pi's software ships separately as a ready-made SD card image — see [SD Card Image](SD‐Card‐Image) and [Release v1.0.1](Release‐v1.0.1). Reflashing the SD card (or updating it in place) does not touch the PX4 firmware or its parameters.

## Why FMU-v6C

The FMU-v6C reference design carries an STM32H743 (480 MHz Cortex-M7, 2 MB flash, 1 MB RAM), which is the minimum that comfortably runs PX4 v1.16 with EKF2 at 250 Hz **and** services the MAVLink 2 companion link without dropping messages. Older v4 / v5 boards run EKF2 slower and start dropping `LOCAL_POSITION_NED` packets when the companion stream is busy.

## Where the binary lives

The repository ships this build as `PX4_bin/px4_v1_0_0.bin` (1.8 MB, board target `px4_fmu-v6c_default` per `PX4_bin/README`; the binary itself carries version `v1.16.1`, git `94cb2012…`). The lab workstation also keeps a copy of the exact `.bin` Bumblebee ships with:

```
~/Downloads/px4_fmu-v6c_default.bin   (1.8 MB)
```

If you build PX4 from source instead, the equivalent path inside a fresh PX4 tree is:

```
PX4-Autopilot/build/px4_fmu-v6c_default/px4_fmu-v6c_default.bin
```

## Flashing procedure

> Reflashing PX4 and loading parameters change the flight controller itself: a job for the maintainer.

> Always back up parameters first — see [PX4 Params Backup](PX4‐Params‐Backup).

1. **Power the FCU** over USB-C **or** through the normal battery + companion link.
2. **Open QGroundControl.**
3. Connect QGC to the drone — either over USB or, with the companion stack running, over TCP at `tcp://<drone-ip>:5760` (or `tcp://10.42.0.1:5760` on the drone's own hotspot `Bumblebee-XXXX`).
4. **Save parameters** first: *Vehicle Setup → Parameters → Tools → Save to File*. Pick a path on your workstation (e.g. `~/Documents/bumblebee-before-reflash.params`).
5. Open *Vehicle Setup → Firmware*.
6. Select **Advanced settings → Custom firmware file**.
7. Click **OK** and pick `PX4_bin/px4_v1_0_0.bin` from the repo (or `~/Downloads/px4_fmu-v6c_default.bin`).
8. QGC writes the bootloader, then the firmware. The board reboots ~30 s later.
9. **Reload parameters**: *Tools → Load from File* → pick the backup you just saved (or the lab snapshot `bumblebee.params`, or the repo's current snapshot `PX4_parameters/px4_v0_0_2.params`).
10. **Verify**: open *Parameters* and search for `SYS_AUTOSTART` — it should read `4001`. Then search `BAT1_N_CELLS` — should read `6`. (If both match, the params restored cleanly.)

## When to reflash

| Reason | Action |
|---|---|
| Upstream PX4 release brings a needed fix or feature | Rebuild from source, flash the new `.bin`. |
| Board appears bricked / boots into bootloader only | Reflash to recover. |
| Factory reset (`SYS_AUTOSTART=0`) happened by accident | Reflash + restore params from `bumblebee.params`. |
| Companion-MAVLink stream drops messages with no obvious cause | Last resort — reflash, then re-verify with the test plan. |

## What survives a reflash

- **Parameters do NOT survive** a "custom firmware" flash by default. QGC offers a "Save settings before flashing" toggle — leave it ON to auto-restore the live set, **but always have an external backup as well**.
- **Calibration values** (`CAL_ACC0_*`, `CAL_GYRO0_*`, `CAL_MAG0_*`, `CAL_BARO0_*`) are stored alongside other parameters, so the backup file covers them.
- The bootloader itself is not touched by a `.bin` flash; reflashing the bootloader requires the `px4_io-vN_bootloader.bin` and a separate procedure.

## DFU recovery (rare — bricked board)

If QGC can no longer see the board at all:

1. Hold the **DFU button** on the FCU while plugging USB in. The board enumerates as `STM32 BOOTLOADER` in DFU mode.
2. Use `dfu-util`:
   ```bash
   brew install dfu-util
   dfu-util -a 0 -s 0x08000000:leave -D ~/Downloads/px4_fmu-v6c_default.bin
   ```
3. Power-cycle and re-connect QGC.

## Common errors

| Symptom | Likely cause | Fix |
|---|---|---|
| QGC: "Failed to connect to bootloader" | USB cable is a charge-only cable. | Use a data cable; try another USB port. |
| Flash succeeded but params are all default | "Save settings before flashing" was OFF, no backup loaded. | Load from `bumblebee.params` (`Tools → Load from File`). |
| `SYS_AUTOSTART` resets to `0` after reboot | Wrong airframe loaded — `SDLOG_MODE` or `MAV_*` may also be off. | Set `SYS_AUTOSTART=4001`, reboot, restore params. |
| Companion never connects after flash | `MAV_0_CONFIG` is wrong for the new build. | Compare to `bumblebee.params`: should be `101` (TELEM1 default). |
| MAVLink fails: `VER: timeout` every few seconds | Baud changed (e.g. reverted to factory default). | Since 1.0.1 the drone re-detects the baud each time `bumblebee.service` starts: power the flight controller, then (on the ground) `sudo systemctl restart bumblebee` and check `grep fcu_detect /tmp/bumblebee.log`. Or the maintainer sets `SER_TEL1_BAUD` back in QGC (115200 in `px4_v0_0_2.params`). |

## See also

- [PX4 Params Backup](PX4‐Params‐Backup) — what `bumblebee.params` is and how to restore.
- [PX4 Parameters](PX4‐Parameters) — how parameters are applied (PX4 flash; per-flight changes through the `vpe_fix` gate). Older stacks overrode some from `set_params.py`, which is now read-only.
- [MAVROS Integration](MAVROS‐Integration) — the companion side of the MAVLink link.
- [Hardware Overview](Hardware‐Overview) — where the FCU sits in the stack.

**Related**: [PX4 Parameters](PX4‐Parameters) · [PX4 Params Backup](PX4‐Params‐Backup) · [Operating Modes](Operating‐Modes) · [Hardware Overview](Hardware‐Overview)

---

◀ **Previous**: [Sensor Calibration](Sensor‐Calibration) · **Up**: [Home](Home) · **Next**: [PX4 Parameters](PX4‐Parameters) ▶

# Power Setup

Bumblebee's electronics share a single battery. Sizing the BEC, understanding brownouts, and knowing the voltage thresholds are what separate a drone that flies for an hour from a drone that reboots mid-flight and craters.

## Battery chemistry

| Property | Value |
|---|---|
| Chemistry | Lithium-polymer (LiPo) |
| Cells | **6S** (six in series) — confirmed by `BAT1_N_CELLS = 6` in [PX4 Params Backup](PX4‐Params‐Backup) |
| Nominal voltage | 22.2 V (3.7 V/cell × 6) |
| Fully charged | 25.2 V (4.20 V/cell × 6) |
| Storage charge | ~22.8 V (3.80 V/cell × 6) |
| **Land threshold** | **19.8 V (3.30 V/cell × 6)** — hard floor |
| Practical land threshold | 21.0 V (3.50 V/cell × 6) — leaves margin |
| Typical capacity | 2200–3000 mAh |
| Typical discharge rate | 30C–60C |

PX4 thresholds (from `bumblebee.params`):

| Parameter | Value | Meaning |
|---|---|---|
| `BAT1_N_CELLS` | `6` | 6-cell pack |
| `BAT1_V_CHARGED` | `4.20` | Per-cell full |
| `BAT1_V_EMPTY` | `3.60` | Per-cell empty |
| `BAT_LOW_THR` | `0.15` | 15 % SOC → "low" warning |
| `BAT_CRIT_THR` | `0.07` | 7 % SOC → "critical" |
| `BAT_EMERGEN_THR` | `0.05` | 5 % SOC → emergency |

> Discharging below 3.3 V/cell will permanently degrade the pack and can trigger thermal runaway on the next charge.

### Battery measurement is off

On the stock setup PX4 does **not** measure the battery: `BAT1_SOURCE = -1` (disabled) in both snapshots in `PX4_parameters/` (`px4_v0_0_1.params`, `px4_v0_0_2.params`). The `BAT1_*` / `BAT_*_THR` values above are configured but unused while the source is off. What this means in practice:

| Where | What you see |
|---|---|
| GCS dashboard (*Battery* tile and bar) | "—" — no reading |
| `drone.get_telemetry().voltage` / `.cell_voltage`, `/mavros/battery` | no real measurement — do not use them for land decisions |
| `notify_manager` `LOW_BATTERY` state | never triggers (no cell voltage) — see [Sound and Notifications](Sound‐and‐Notifications) |
| PX4 low / critical / emergency battery failsafes | no battery reading to act on |

Measure the pack with a LiPo checker (or your charger) before and after every flight, and plan flights by time. If the maintainer enables PX4 battery measurement on a drone (`BAT1_SOURCE` and the power-module calibration in QGroundControl → *Vehicle Setup → Power* — a PX4 parameter change, so not something to do on your own), the monitoring examples below start to work.

Cell-level monitoring (only with battery measurement enabled):

```python
import drone
t = drone.get_telemetry()
print(f"pack={t.voltage:.2f} V  per-cell={t.cell_voltage:.2f} V")
```

If `cell_voltage` drops below 3.50 V at any point (whole-pack 21.0 V on the 6S pack), land **immediately**. Do not "finish the lap."

## Power flow

```
Battery (XT60)
   │
   ▼
Power Distribution Board (PDB)
   │
   ├──▶ ESC #1 ──▶ Motor #1
   ├──▶ ESC #2 ──▶ Motor #2
   ├──▶ ESC #3 ──▶ Motor #3
   ├──▶ ESC #4 ──▶ Motor #4
   │
   ├──▶ FCU (Pixhawk-class) ──▶ 5 V output ──▶ RC receiver
   │
   └──▶ BEC ──▶ 5 V / 5 A USB-C ──▶ Raspberry Pi 5
                                       │
                                       └──▶ 3.3 V / 5 V GPIO ──▶ ATtiny
                                                                  │
                                                                  └──▶ LED strip
                                                                  └──▶ Servo
                                                                  └──▶ Wheel motor
```

Three things to notice:

1. **ESCs draw directly from the raw battery** (they need ~10–20 A peak per motor). They are not on the BEC.
2. **The FCU has its own internal BEC** to power itself and the RC receiver. We do not feed the FCU from our BEC, and we do not feed the RPi from the FCU.
3. **The RPi 5 BEC must be sized for 5 A continuous**, not the 3 A you would use for a hobbyist project. The Pi 5's ISP, CSI cameras, and SD card can spike well above 3 A momentarily.

## BEC sizing

| Load | Continuous current | Spike |
|---|---|---|
| RPi 5 idle | ~0.6 A | — |
| RPi 5 + 2 CSI cameras streaming | ~1.5 A | — |
| RPi 5 + cameras + ArUco detection (CPU @ ~70%) | ~2.5 A | spikes to 4 A |
| RPi 5 + above + SD card write burst | — | spikes to **~4.5 A** |
| **Recommended BEC continuous rating** | **5 A** | **6 A peak** |

A 3 A BEC will brown out under load and the Pi will reboot. Symptoms: `vcgencmd get_throttled` returns a non-zero word (e.g. `0x50005` = current undervoltage + undervoltage in history), the Pi appears to drop the SSH session randomly, and `journalctl` shows unexpected reboots.

Verify the BEC is healthy:

```bash
ssh lb@bumblebee-xxxx.local      # or ssh lb@<drone-ip>
vcgencmd get_throttled
# expected: throttled=0x0
```

If you see anything other than `0x0`, the BEC is undersized or the cable is too thin. Replace the cable first (cheaper to test); if the issue persists, replace the BEC with a 5 A unit.

## Brownout symptoms

| Symptom | Root cause |
|---|---|
| RPi 5 reboots mid-flight | BEC undersized; current spike collapses the 5 V rail. |
| `vcgencmd get_throttled` returns non-zero | Past or current undervoltage event. |
| SD card filesystem errors after a flight | Power was cut while a write was in progress. Run `fsck` on the SD card. |
| `bumblebee.service` fails to start at boot | Worst case: SD card corrupted by a brownout. Re-flash. |
| ESCs chirp continuously after arm | Battery sagging under motor load — battery is depleted, BEC unrelated. |
| ESCs beep after ~10 min on the ground with zero throttle | ESC beacon — an ESC firmware setting, harmless. Not a power fault. |

To prevent brownouts:
- Use a 5 A BEC, ideally with a large output capacitor.
- Use a thick (≥ 20 AWG), short USB-C cable from BEC to RPi 5.
- Do not run high-bandwidth USB devices off the Pi during flight (no USB-FTDI, no USB sticks).
- Stop unnecessary ROS 2 nodes before missions (`/rosbridge_websocket` can be heavy if the web UI is open).

## ATtiny power-up timing

The ATtiny (I2C address `0x30`) powers up from the BEC (or LiPo, depending on the board revision) and is **always ready before the RPi 5 finishes booting**. This matters because:

1. If the previous session ended with the Pi mid-write to the I2C bus, the bus can be left in an undefined state (SDA stuck low).
2. On the next boot, the ATtiny may already be holding the bus, and the RPi's I2C driver will fail to initialise on `/dev/i2c-1`.

The fix is `i2c-recover.service` — a systemd oneshot that runs **before** `bumblebee.service`:

```
[Unit]
Before=bumblebee.service
[Service]
Type=oneshot
ExecStart=/usr/local/sbin/i2c_recover.sh
```

The script toggles SDA/SCL via GPIO to clock out any stuck transaction. After it runs, `i2cdetect -y 1` reliably finds the ATtiny at `0x30`.

If you ever see "I2C bus stuck" errors:

```bash
sudo systemctl restart i2c-recover
sudo systemctl restart bumblebee
```

See [feedback_i2c_safety](#) — the lab convention is to **never write to I2C from a high-frequency timer or a failsafe handler**, because a write at the wrong moment can lock the bus and require a physical reset.

## Checking voltage in flight

> Works only if PX4 battery measurement is enabled — on the stock setup (`BAT1_SOURCE = -1`) there is no real voltage, so this loop would never trigger a landing. See [Battery measurement is off](#battery-measurement-is-off).

```python
import drone

while True:
    t = drone.get_telemetry()
    if t.voltage < 21.0:                       # 3.50 V/cell × 6 — practical land threshold
        print(f"LOW VOLTAGE {t.voltage:.2f} V — landing")
        drone.safe_land()
        break
    print(f"{t.voltage:.2f} V")
    time.sleep(1.0)
```

You can also subscribe directly to `/mavros/battery` (a `sensor_msgs/msg/BatteryState`) for richer information including per-cell voltages and current draw.

## Charging — quick reference

| Task | Setting |
|---|---|
| Charge a flat pack to full | 1 C charge rate (e.g. 2.2 A for a 2200 mAh pack), balance mode, charge to 4.20 V/cell |
| Storage charge | Storage mode on the charger, target 3.80 V/cell |
| First charge of a new pack | Slow — 0.5 C — and watch for any swelling |
| Discharge for disposal | Storage-discharge mode; once below 3.0 V/cell submerge in salt water for 24 h before bin |

Always charge in a LiPo bag on a non-flammable surface. Never charge unattended.

## See also

- [Safety](Safety) — LiPo handling rules
- [Hardware Overview](Hardware‐Overview) — full component list
- [Assembly](Assembly) — physical wiring guide
- [PX4 Params Backup](PX4‐Params‐Backup) — full battery / EKF2 / RC config snapshot

**Related**: [Hardware Overview](Hardware‐Overview) · [Assembly](Assembly) · [Known Issues](Known‐Issues) · [Safety](Safety)

---

◀ **Previous**: [Assembly](Assembly) · **Up**: [Home](Home) · **Next**: [Sensor Calibration](Sensor‐Calibration) ▶

# RC Setup

Bumblebee uses a physical RC receiver wired straight into the **PX4 flight controller** (PPM or SBUS — not into the Raspberry Pi 5). PX4 forwards the channel values to the companion computer via MAVLink so on-board ROS nodes can read auxiliary channels for the servo gripper and ground-drive wheel.

This page documents the wiring path, channel allocation, PX4 mapping, and how to test the link from the ground.

## Signal path

┌───────────────────────────────┐
│        RC Transmitter         │
│ 2.4 GHz (FrSky / FlySky /     │
│ Spektrum – whatever the kit   │
│ ships with)                   │
└───────────────┬───────────────┘
                │
                ▼
┌───────────────────────────────┐
│         RC Receiver           │
│      (PPM / SBUS / DSM)       │
└───────────────┬───────────────┘
                │
                ▼
┌───────────────────────────────┐
│            PX4 FCU            │
│ Decodes channels and fills    │
│ RC_CHANNELS MAVLink message   │
│                               │
│ MAVLink via /dev/ttyAMA0      │
│ (baud auto-detected)          │
└───────────────┬───────────────┘
                │
                ▼
┌───────────────────────────────┐
│            MAVROS             │
│ Publishes                     │
│ /mavros/mavros/in             │
│ (mavros_msgs/RCIn)            │
└───────────────┬───────────────┘
                │
      ┌─────────┴─────────┐
      │                   │
      ▼                   ▼

┌───────────────────┐   ┌───────────────────┐
│    servo_rc.py    │   │    wheel_rc.py    │
│ Reads CH9 → I2C   │   │ Reads CH7 → I2C   │
│ servo register    │   │ wheel register    │
└───────────────────┘   └───────────────────┘

<img width="1024" height="1536" alt="ChatGPT Image Jun 1, 2026 at 11_42_06 AM" src="https://github.com/user-attachments/assets/1d297e5d-51f2-452f-a547-67ab1ccd3a6d" />



Important: the receiver does **not** connect to the Raspberry Pi 5. The Pi only sees channel values that already crossed the MAVLink link from PX4.

## Channel allocation

The Bumblebee package treats RC channels as follows:

| Channel | Role | Read by | Notes |
|---|---|---|---|
| **CH1** | Roll | PX4 | Standard 1000–2000 µs. |
| **CH2** | Pitch | PX4 | Standard. |
| **CH3** | Throttle | PX4 | Standard. |
| **CH4** | Yaw | PX4 | Standard. |
| **CH5** | Arm / disarm switch | PX4 | 2-position switch — `RC_MAP_ARM_SW = 5` in [PX4 Params Backup](PX4‐Params‐Backup). |
| **CH6** | **Flight-mode dial** | PX4 | `RC_MAP_FLTMODE = 6` — usually a 3-position switch selecting MANUAL / STABILIZED / OFFBOARD. |
| **CH7** | **Wheel speed** | `wheel_rc.py` | 1000 µs = full reverse, 1500 µs = stop, 2000 µs = full forward. No RC signal = stop (since 1.0.1, see [below](#no-rc-signal)). |
| **CH8** | **Kill switch** | PX4 | `RC_MAP_KILL_SW = 8` — cuts motors instantly. Use ONLY if the drone is uncontrollable, since the drone will drop. |
| **CH9** | **Servo angle (gripper)** | `servo_rc.py` | Two positions: above 1500 µs = servo up, below = servo down. No RC signal = servo stays where it is (since 1.0.1). |

Channels 1–6 are PX4-side mappings configured in QGroundControl. Channels 7 and 9 are read by ROS 2 nodes on the Pi and forwarded to the ATtiny at I2C `0x30`.

## PX4 RC mapping

Configured in QGroundControl → *Vehicle Setup → Radio*. Bumblebee uses:

| PX4 parameter | Value | Meaning |
|---|---|---|
| `RC_MAP_ROLL` | 1 | Roll on CH1. |
| `RC_MAP_PITCH` | 2 | Pitch on CH2. |
| `RC_MAP_THROTTLE` | 3 | Throttle on CH3. |
| `RC_MAP_YAW` | 4 | Yaw on CH4. |
| `RC_MAP_ARM_SW` | 5 | Arm/disarm switch on CH5. |
| `RC_MAP_FLTMODE` | 6 | Flight-mode dial on CH6. |
| `RC_MAP_KILL_SW` | 8 | Kill switch on CH8 — cuts motors instantly. |
| `COM_RC_IN_MODE` | 0 | RC sticks active (override allowed). |
| `COM_RCL_EXCEPT` | 4 | Allow RC loss while in OFFBOARD (bit 2 = offboard). |

All four `RC_MAP_*` values above are confirmed against the flash snapshot in `bumblebee.params` — see [PX4 Params Backup](PX4‐Params‐Backup).

`COM_RC_IN_MODE`, `COM_RCL_EXCEPT` and `NAV_RCL_ACT` live in PX4 flash — the current snapshot `PX4_parameters/px4_v0_0_2.params` holds `0`, `4` and `0`. The companion does not write them at boot (`set_params.py` is a read-only diagnostic) — see [PX4 Parameters](PX4‐Parameters).

## RC override in OFFBOARD

Because `COM_RC_IN_MODE = 0` and `COM_RCL_EXCEPT = 4`:

| Condition | Result |
|---|---|
| RC sticks centred while OFFBOARD | Companion setpoints win. |
| RC sticks moved past the deadband while OFFBOARD | PX4 switches mode away from OFFBOARD and honours the sticks. |
| RC link lost while OFFBOARD | PX4 stays in OFFBOARD (failsafe disabled by `COM_RCL_EXCEPT=4`). |
| RC link lost while MANUAL / STABILIZED | PX4 applies `NAV_RCL_ACT` — set to `0` (disabled) on Bumblebee. |

This makes the RC a hands-off safety device: if a flight script misbehaves, grabbing the sticks instantly hands control back to the pilot.

## servo_rc and wheel_rc

These two ROS 2 nodes live in `~/ros2_ws/src/bumblebee/scripts/`. The launch file starts them inside a 25-second `TimerAction` so MAVROS has time to begin publishing `/mavros/mavros/in`:

```python
# ~/ros2_ws/src/bumblebee/launch/bumblebee.launch.py
servo_rc = Node(
    package='bumblebee', executable='servo_rc.py', name='servo_rc',
    output='screen', respawn=True, respawn_delay=5.0,
)
wheel_rc = Node(
    package='bumblebee', executable='wheel_rc.py', name='wheel_rc',
    output='screen', respawn=True, respawn_delay=5.0,
)
rc_delayed = TimerAction(period=25.0, actions=[servo_rc, wheel_rc])
```

| Node | Subscribes | Channel | Writes to |
|---|---|---|---|
| `/servo_rc` | `/mavros/mavros/in` | CH9 (`channels[8]`) | I2C `0x30` register `0x01` (servo angle) |
| `/wheel_rc` | `/mavros/mavros/in` | CH7 (`channels[6]`) | I2C `0x30` register `0x02` (wheel speed) |

`wheel_rc` maps CH7 to the 0–255 byte the ATtiny expects: `1500 µs` ≈ byte `128` (stop), a ±25 µs dead zone around it, and a ×2 gain, so full speed is reached about 250 µs from centre. `servo_rc` sends `210` (up) or `90` (down), and `128` (centre) when the node exits.

### No RC signal

PX4 reports `0 µs` on the channels when the transmitter or receiver is off. Since 1.0.1 both nodes treat `0 µs`, or any value outside **800–2200 µs**, as *no RC signal*:

- `wheel_rc` sends **stop** (`128`). If no valid CH7 frame arrives for **1 s** (RC stream stopped, receiver failsafe) while the wheel is still running, it stops the wheel — the log shows `Wheel: STOP (no RC signal)`.
- `servo_rc` ignores the frame and leaves the servo where it is.

Before 1.0.1 a switched-off transmitter read as "knob fully reversed": the wheel ran **full reverse** as soon as the RC nodes started.

## Known issue: rc=false doesn't disable RC nodes

`bumblebee.launch.py` accepts an `rc:=false` launch argument but **the RC nodes are added unconditionally**: there is no `IfCondition(LaunchConfiguration('rc'))` wrapped around `rc_delayed`. To truly disable the RC nodes you must comment them out in the launch file and redeploy. Tracked in [Known Issues](Known‐Issues).

```python
# Current (incorrect) — runs regardless of rc:=false
rc_delayed = TimerAction(period=25.0, actions=[servo_rc, wheel_rc])

# Workaround for now — comment the line above and rebuild / redeploy launch.
```

## Testing channels without flying

The fastest way to verify your transmitter is alive and the channel map is right:

```bash
# Live dump of all channels — sticks move, values change
ros2 topic echo /mavros/mavros/in | grep channels

# Look for specific channels (CH7, CH9 are indices 6, 8 in the channels array)
ros2 topic echo /mavros/mavros/in --field channels
```

Move the relevant stick or knob and watch the array. Typical output:

```text
channels: [1500, 1500, 1100, 1500, 1900, 1500, 1472, 1500, 2000, 0, ...]
                                                    ↑                  ↑
                                                  CH7=1472           CH9=2000
```

Also useful:

| Command | Purpose |
|---|---|
| `ros2 topic hz /mavros/mavros/in` | Confirm RC stream is alive (should be ~20 Hz). |
| `ros2 topic echo /mavros/mavros/in --field rssi` | Show RC link signal strength. |
| `tail -f /tmp/bumblebee.log \| grep -E 'wheel_rc\|servo_rc'` | See per-channel decoding live. |

A healthy `/tmp/bumblebee.log` line from `wheel_rc.py`:

```text
[wheel_rc.py-22] [INFO] [...] [wheel_rc]: Wheel: REV 6% (CH7=1472us, speed=113)
```

## Calibrating the transmitter

If channel values look reversed, frozen, or stuck at endpoints, run the RC calibration wizard in QGroundControl (`Vehicle Setup → Radio`). Bumblebee uses the standard PX4 RC calibration — no custom tooling required.

## Common errors

| Symptom | Likely cause | Fix |
|---|---|---|
| `/mavros/mavros/in` topic does not exist | MAVROS not connected, or `rc_io` plugin not loaded. | Check `~/mavros_params.yaml` lists `rc_io` in `plugin_allowlist`; restart `bumblebee.service`. |
| Topic exists but `channels` array is all zeros | Receiver not paired or PPM/SBUS pin wrong on FCU. | Bind the receiver, verify wiring to the RC input pin on PX4. |
| Servo or wheel jerks at boot | `servo_rc` / `wheel_rc` started before RC stream is stable. | The 25 s `TimerAction` is meant to prevent this — check it is still in place in the launch file. |
| Servo doesn't follow CH9 | Node crashed or I2C bus stuck. | `ros2 node list \| grep servo_rc`; if missing, check logs. If the I2C bus is wedged, see [GPIO and I2C](GPIO‐and‐I2C) for `i2c-recover.service`. |
| Wheel spins at boot before any stick movement | First CH7 reading is non-neutral. | The launch file fires a `wheel_init` `ExecuteProcess` that calls `set_servo_speed(128)` once at startup — make sure it ran. |
| Wheel runs full reverse while the transmitter is off | Image older than 1.0.1 — `0 µs` (no signal) was read as "knob fully reversed". | Flash the 1.0.1 image or install the update bundle ([Release v1.0.1](Release‐v1.0.1)); since 1.0.1 no signal means stop. |
| `rc:=false` does nothing | Known issue — flag not wired. | Comment out `rc_delayed` in `bumblebee.launch.py` and redeploy. |
| Sticks don't override OFFBOARD | `COM_RC_IN_MODE` changed in PX4 flash (e.g. to `1`, disabled). | Ask the maintainer to set it back to `0` in QGC or reload `PX4_parameters/px4_v0_0_2.params` — the companion does not re-apply it at boot. |

## See also

- [PX4 Parameters](PX4‐Parameters) — `COM_RC_IN_MODE`, `COM_RCL_EXCEPT`, `NAV_RCL_ACT`.
- [PX4 Params Backup](PX4‐Params‐Backup) — full `RC_MAP_*` values from `bumblebee.params`.
- [Operating Modes](Operating‐Modes) — RC override in OFFBOARD.
- [GPIO and I2C](GPIO‐and‐I2C) — ATtiny `0x30` register map.
- [MAVROS Integration](MAVROS‐Integration) — `rc_io` plugin and topic namespace.
- [Known Issues](Known‐Issues) — `rc:=false` flag is not wired.

**Related**: [Operating Modes](Operating‐Modes) · [GPIO and I2C](GPIO‐and‐I2C) · [PX4 Params Backup](PX4‐Params‐Backup) · [Safety](Safety)

---

◀ **Previous**: [Operating Modes](Operating‐Modes) · **Up**: [Home](Home) · **Next**: [Raspberry Pi Overview](Raspberry‐Pi‐Overview) ▶

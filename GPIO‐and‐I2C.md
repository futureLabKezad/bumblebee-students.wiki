# GPIO and I2C

This chapter covers the Raspberry Pi 5 peripheral bus beyond the flight controller — the ATtiny microcontroller that drives the LED strips, the servo, the wheel motor, and the on-board temperature sensors. Everything goes through a single I2C bus.

## Bus topology

<img width="1536" height="1024" alt="Image Jun 1, 2026 at 11_13_47 AM" src="https://github.com/user-attachments/assets/5353f573-a42f-4dfe-b02e-3dede3732424" />


| Property | Value |
|---|---|
| Bus | `/dev/i2c-1` |
| SDA pin | GPIO 2 (BCM) |
| SCL pin | GPIO 3 (BCM) |
| Slave address | `0x30` |
| Slave device | ATtiny (custom firmware) |
| Bus speed | 100 kHz (RPi 5 default) |
| Per-transaction timeout | 10 jiffies (~40 ms) — set by the library via `ioctl(I2C_TIMEOUT)` |

Only the user `lb` plus members of group `i2c` may open `/dev/i2c-1` without `sudo`. The `lb` user is already in the group on the production drone.

## Register map

| Register | Direction | Payload | Used by |
|---|---|---|---|
| `0x01` `REG_SERVO` | Write | 1 byte: angle 0-255 | `drone.set_servo_angle()` |
| `0x02` `REG_SPEED` | Write | 1 byte: speed 0-255 (128 = stop) | `drone.set_servo_speed()` |
| `0x03` `REG_TEMP` | Write trigger, then Read 2 bytes | trigger: no payload; read returns `(t_dc, t_main)` °C | `drone.read_temperature()` |
| `0x04` `REG_LED` | Write block | 5 bytes: `[strip, led, r, g, b]` | `drone.set_led()` |

All register constants are defined at the top of `~/ros2_ws/src/bumblebee/examples/drone.py`:

```python
_I2C_ADDR  = 0x30
_REG_LED   = 0x04
_REG_SERVO = 0x01
_REG_SPEED = 0x02
_REG_TEMP  = 0x03
```

## Servo

The servo is mounted on the VSG-2 connector and is typically used to open/close a payload claw. The angle range is **whatever range your physical servo accepts** — the ATtiny just maps 0-255 to its full PWM range.

```python
drone.set_servo_angle(0)     # one extreme
drone.set_servo_angle(128)   # centre
drone.set_servo_angle(255)   # other extreme
```

Internally:

```python
def set_servo_angle(angle):
    _led_init()
    _i2c_write_byte(_REG_SERVO, angle & 0xFF)
    time.sleep(0.02)
```

The 20 ms sleep absorbs the ATtiny's PWM update latency.

There is also a ROS 2 node `/servo_rc` that maps RC channel 9 (CH9, usually the left top-knob) to `set_servo_angle` so you can drive it from the transmitter. With no RC signal (0 µs, or outside 800–2200 µs) it leaves the servo where it is (since 1.0.1). See [RC Setup](RC‐Setup).

## Wheel motor

`set_servo_speed` (legacy name) writes to **register 0x02** which the ATtiny routes to the wheel motor connector. It is a continuous servo / ESC, so the byte means **speed**, not angle.

| Value | Meaning |
|---|---|
| 0 | Full reverse |
| 128 | Stop (neutral) |
| 160 | Slow forward |
| 200 | Forward |
| 255 | Full forward |

```python
drone.set_servo_speed(128)   # stop
drone.set_servo_speed(180)   # forward
drone.set_servo_speed(80)    # reverse
```

The launch file sends `128` once at boot through a one-shot Python `ExecuteProcess` so the wheel does not spin between FCU boot and the first RC frame:

```python
wheel_init = ExecuteProcess(
    cmd=['python3', '-c',
         'import sys; sys.path.insert(0, "/home/lb/ros2_ws/src/bumblebee/examples"); '
         'import drone; drone.set_servo_speed(128)'])
```

The `/wheel_rc` ROS 2 node maps RC channel 7 to wheel speed at runtime. Since 1.0.1 no RC signal (0 µs, or outside 800–2200 µs) means **stop**, and the wheel is stopped if no valid RC frame arrives for 1 s; before 1.0.1 an RC transmitter that was off read as "full reverse".

## Temperature sensors

The ATtiny exposes two on-board temperature sensors — `t_dc` (DC-DC converter) and `t_main` (main board). The read protocol is two transactions:

1. Write `_REG_TEMP` with no payload — tells the ATtiny to sample.
2. Wait ~50 ms.
3. Read 2 bytes.

```python
def read_temperature():
    _led_init()
    _i2c_bus.write_byte(_I2C_ADDR, _REG_TEMP)
    time.sleep(0.05)
    data = _i2c_bus.read_i2c_block_data(_I2C_ADDR, 0, 2)
    t_dc, t_main = data[0], data[1]
    return t_dc, t_main
```

Usage:

```python
t_dc, t_main = drone.read_temperature()
print(f'DC-DC: {t_dc} °C   Main: {t_main} °C')
```

## i2c-recover.service

After a hard reboot the ATtiny can come up mid-transaction — it "thinks" the master still owes it clock cycles, and **any** read or write hangs forever. The recovery script clocks SCL/SDA via GPIO until the slave returns to idle.

| File | Content |
|---|---|
| `/etc/systemd/system/i2c-recover.service` | systemd unit, `Type=oneshot`, `Before=bumblebee.service` |
| `/usr/local/sbin/i2c_recover.sh` | Wiggles GPIO 2 and GPIO 3 like 9 clock pulses |

```ini
[Unit]
Description=I2C bus recovery (unstick ATtiny slave after reboot)
Before=bumblebee.service

[Service]
Type=oneshot
ExecStart=/usr/local/sbin/i2c_recover.sh
RemainAfterExit=yes
```

The bumblebee main service waits for this to finish before starting. If you ever see `OSError: [Errno 121]` from a fresh boot, run it manually:

```bash
sudo /usr/local/sbin/i2c_recover.sh
```

## `/tmp/led_busy` lock file

This is a coordination flag, not an I2C register, but it lives in this same subsystem.

| Owner | Behaviour |
|---|---|
| `notify-manager.service` | Polls `/tmp/led_busy` once per cycle. Pauses while the file exists. (The older `led-default.service` did the same; it is disabled on current images.) |
| `drone.led_take_control()` | Creates the file. |
| `drone.led_release_control()` | Removes the file. |

This is the standard way to "borrow" the LED strip from the default rainbow pattern without stopping the service. See [LED Strip](LED‐Strip#led_take_control--led_release_control).

## Safety rule — no I2C from hot ROS 2 callbacks

> Do not write to I2C from a ROS 2 timer callback at >20 Hz.

This rule comes from operational experience. The Pi 5 I2C driver blocks the calling thread for the duration of the transaction (3-5 ms typical, up to the 40 ms timeout under contention). If a high-rate timer in a single-threaded executor calls I2C, the executor cannot service its other callbacks, and MAVROS pose subscribers start dropping packets. Worse, if **multiple** ROS 2 nodes (`/servo_rc`, `/wheel_rc`, your script) write at the same time the bus can wedge into a state recoverable only by `i2c_recover.sh` or a physical reset.

| Where | Allowed rate |
|---|---|
| Main thread (script `main()`) | Any |
| ROS 2 service callback | Any (one-shot per request) |
| ROS 2 topic callback | <= 20 Hz |
| ROS 2 timer callback | <= 20 Hz, prefer one-shot timers |
| Failsafe handler | **never** — see [Known Issues](Known‐Issues) |

Failsafes (e.g. "stop the wheel on RC loss") must be implemented as **event-driven one-shot writes**, never as periodic timers. A wedged I2C bus on a flying drone has no software workaround — it requires power-cycle.

## Debugging from the shell

```bash
# What's on the bus?
sudo i2cdetect -y 1
# Expect "30" at row 30, col 0.

# Stop the wheel immediately
i2cset -y 1 0x30 0x02 128

# Read the two temperature bytes (must trigger first via -w then read with -y)
i2cset -y 1 0x30 0x03         # trigger sample
sleep 0.1
i2cget -y 1 0x30 0x03 w       # read 2 bytes (word)

# Set a single LED red
# strip=0 (LED_1), led=0, r=255, g=0, b=0
i2ctransfer -y 1 w6@0x30 0x04 0 0 255 0 0
```

If `i2cdetect` does not show `30`, the ATtiny is unpowered or the bus is wedged. Run `sudo /usr/local/sbin/i2c_recover.sh` and retry.

## GPIO beyond I2C

Most other GPIOs on the Pi 5 are owned by something. Do not toggle them blindly.

| GPIO range | Owner |
|---|---|
| GPIO 0, 1 | ID EEPROM (HAT detection) |
| GPIO 2, 3 | I2C-1 (this chapter) |
| GPIO 4 | CSI camera 0 |
| GPIO 14, 15 | UART (`/dev/ttyAMA0`) — MAVLink to PX4 |
| GPIO 18, 19, 20, 21 | I2S audio (unused) |
| GPIO 22, 23, 24 | reserved for camera signalling |
| GPIO 25 | **free** |
| GPIO 26 | reserved (PMIC IRQ on some assemblies) |
| GPIO 27 | **free** |

If you need a free pin for a switch or status LED, use **GPIO 25** or **GPIO 27**. Everything else risks colliding with libcamera, the FCU UART, or the camera CSI hot-plug detect.

Set a free GPIO from Python:

```python
import gpiod
chip = gpiod.Chip('gpiochip4')          # RPi 5 uses gpiochip4
line = chip.get_line(25)
line.request(consumer='mything', type=gpiod.LINE_REQ_DIR_OUT)
line.set_value(1)
```

Old code using `/sys/class/gpio` still works but is deprecated under Ubuntu 24.04 — use `libgpiod` (`python3-gpiod`).

## Common Errors

| Symptom | Cause | Fix |
|---|---|---|
| `OSError: [Errno 121] Remote I/O error` | I2C bus wedged; ATtiny not ACKing. | `sudo /usr/local/sbin/i2c_recover.sh`. If persistent, power-cycle drone. |
| `Permission denied: '/dev/i2c-1'` | User not in `i2c` group. | `sudo usermod -aG i2c lb` then logout/login. On the production drone `lb` is already in the group. |
| `i2cdetect: command not found` | `i2c-tools` not installed. | `sudo apt install i2c-tools`. |
| Servo or wheel does not respond after reboot | `i2c-recover.service` did not run, or `bumblebee.service` started before it. | `systemctl status i2c-recover` — should be `active (exited)`. Re-run manually if it failed. |
| Temperature reads as 0 / 255 | Trigger and read collapsed into one transaction without the 50 ms gap. | Use `drone.read_temperature()` — it has the right delay. |
| LEDs flicker; servo jitters; wheel speed glitches | I2C bus saturated by simultaneous writes. | Reduce write rate; do not call I2C from hot loops. |
| `i2cset` works as root but fails as user | User not in `i2c` group, or `/dev/i2c-1` permissions stripped by a custom udev rule. | `ls -l /dev/i2c-1`; should be `crw-rw---- 1 root i2c`. |
| Bus hangs forever; script unkillable | Driver waiting on the slave; Python timeout did not propagate. | The library already sets `I2C_TIMEOUT=40ms`. If you still hang, kill `python3` and run `i2c_recover.sh`. |

## See also

- [LED Strip](LED‐Strip) — addressable RGB strips on register `0x04`.
- [RC Setup](RC‐Setup) — how `/servo_rc` and `/wheel_rc` drive the servo and wheel from RC channels.
- [Known Issues](Known‐Issues) — the full list of I2C-related gotchas.
- [Drone Py API](Drone‐Py‐API#i2c-peripherals) — the API-level reference.

**Related**: [LED Strip](LED‐Strip) · [RC Setup](RC‐Setup) · [Drone Py API](Drone‐Py‐API) · [Hardware Overview](Hardware‐Overview)

---

◀ **Previous**: [LED Strip](LED‐Strip) · **Up**: [Home](Home) · **Next**: [Camera](Camera) ▶

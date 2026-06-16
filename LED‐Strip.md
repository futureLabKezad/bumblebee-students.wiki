# LED Strip

Bumblebee has six addressable RGB strips around the airframe. Each strip is a chain of WS2812-compatible pixels driven by an ATtiny microcontroller. The Raspberry Pi 5 talks to the ATtiny over I2C — it never bit-bangs WS2812 timing itself.

## Hardware

| Item | Value |
|---|---|
| LEDs per strip | up to 11 |
| Number of strips | 6 (`LED_1` … `LED_6`) |
| Driver | ATtiny @ I2C addr `0x30` |
| Pi I2C bus | `/dev/i2c-1` |
| Pi pins | SDA = GPIO 2, SCL = GPIO 3 |
| LED protocol | WS2812 (driven by ATtiny — Pi is not in the timing loop) |
| Default service | `led-default.service` (rainbow + nav-light pattern) |

The ATtiny is the same chip that drives the servo and wheel motor — all three share the I2C bus. The strip indices are **ATtiny PA-pin** indices, which is why the numbering is not 0-5:

| Constant | Value | ATtiny pin |
|---|---|---|
| `drone.LED_1` | 0 | PA0 |
| `drone.LED_2` | 5 | PA5 |
| `drone.LED_3` | 1 | PA1 |
| `drone.LED_4` | 3 | PA3 |
| `drone.LED_5` | 2 | PA2 |
| `drone.LED_6` | 4 | PA4 |
| `drone.LED_ALL` | 255 | All pixels in a strip |
| `drone.STRIP_ALL` | 255 | All strips |

> Power-off: cold dark. The ATtiny runs on the same 5 V rail as the strips; when the drone is unpowered everything goes black.

## I2C protocol

The `set_led` register is `0x04`. Payload is exactly **5 bytes**:

| Byte | Field | Range |
|---|---|---|
| 0 | strip index (`LED_1` … `LED_6` or `STRIP_ALL=255`) | 0-5 or 255 |
| 1 | pixel index within strip (`LED_ALL=255` for all) | 0-10 or 255 |
| 2 | red | 0-255 |
| 3 | green | 0-255 |
| 4 | blue | 0-255 |

Implementation in `drone.py`:

```python
_REG_LED = 0x04

def set_led(strip, led, r, g, b):
    _led_init()
    _i2c_write_block(_REG_LED, [strip & 0xFF, led & 0xFF,
                                r & 0xFF, g & 0xFF, b & 0xFF])
    time.sleep(0.010)
```

The 10 ms sleep after every write is a deliberate rate limit — see [Common Errors](#common-errors) for why.

## API

| Function | Purpose |
|---|---|
| `drone.set_led(strip, led, r, g, b)` | Set one pixel, one strip, or everything. |
| `drone.led_off()` | All strips, all pixels, (0, 0, 0). |
| `drone.led_take_control()` | Create `/tmp/led_busy` — pauses `led-default.service`. |
| `drone.led_release_control()` | Remove `/tmp/led_busy` — default pattern resumes. |

### `set_led(strip, led, r, g, b)`

```python
# One pixel
drone.set_led(drone.LED_1, 0, 255, 0, 0)              # strip 1, pixel 0, red

# Whole strip
drone.set_led(drone.LED_3, drone.LED_ALL, 0, 0, 255)  # strip 3 all blue

# Every strip, every pixel
drone.set_led(drone.STRIP_ALL, drone.LED_ALL, 0, 255, 0)  # all green
```

### `led_off()`

Shorthand for `set_led(STRIP_ALL, LED_ALL, 0, 0, 0)`. Useful at script end.

### `led_take_control()` / `led_release_control()`

The systemd service `led-default.service` runs `/home/lb/ros2_ws/src/bumblebee/scripts/led_default.py`, which writes a rainbow + nav-light pattern about once per second. If your script writes to the strip at the same time, the user pattern flashes and is then overwritten on the next cycle.

`led_take_control()` creates `/tmp/led_busy`; the default service polls this file and pauses while it exists. `led_release_control()` removes the lock and lets the default resume.

```python
drone.led_take_control()
try:
    # ... custom pattern ...
    pass
finally:
    drone.led_release_control()    # always release, even on error
```

There is a 400 ms `time.sleep` inside `led_take_control()` so the default service has one full poll cycle to notice the lock before you start writing.

## Patterns

### Status indicator

```python
RED   = (255, 0, 0)
GREEN = (0, 255, 0)
BLUE  = (0, 0, 255)

def set_status(color):
    r, g, b = color
    drone.set_led(drone.STRIP_ALL, drone.LED_ALL, r, g, b)

drone.led_take_control()
set_status(GREEN)         # ready
drone.takeoff(1.0)
set_status(BLUE)          # flying
drone.fly_to(0, 1.5, 1.0)
set_status(RED)           # landing
drone.safe_land()
drone.led_release_control()
```

### Sweep along one strip

```python
import time

drone.led_take_control()
for i in range(11):
    drone.set_led(drone.LED_1, i, 255, 0, 0)
    time.sleep(0.05)
    drone.set_led(drone.LED_1, i, 0, 0, 0)
drone.led_release_control()
```

### Front-green / rear-red nav lights

```python
drone.led_take_control()
# Front strips green, rear strips red
drone.set_led(drone.LED_1, drone.LED_ALL, 0, 255, 0)
drone.set_led(drone.LED_2, drone.LED_ALL, 0, 255, 0)
drone.set_led(drone.LED_5, drone.LED_ALL, 255, 0, 0)
drone.set_led(drone.LED_6, drone.LED_ALL, 255, 0, 0)
```

Replicate `/home/lb/ros2_ws/src/bumblebee/scripts/led_default.py` for the production rainbow pattern.

### Heartbeat blink

```python
import time
drone.led_take_control()
try:
    for _ in range(20):
        drone.set_led(drone.STRIP_ALL, drone.LED_ALL, 0, 0, 255)
        time.sleep(0.5)
        drone.led_off()
        time.sleep(0.5)
finally:
    drone.led_release_control()
```

## Performance

The library inserts a `time.sleep(0.010)` after every `set_led` call. That gives a hard ceiling of roughly **100 writes per second**. Combine that with ATtiny I2C transaction latency (~3-5 ms) and you get a practical limit of **30-50 writes per second** for smooth animation.

Animating all 66 pixels (6 strips × 11 pixels) frame-by-frame is **not** possible at 30 fps — each pixel is a separate transaction. For full-strip uniform colour use `LED_ALL`, which sends a single transaction per strip. For per-pixel animation, plan one strip at a time at slower rates.

## Where the default pattern lives

| Path | Role |
|---|---|
| `/etc/systemd/system/led-default.service` | systemd unit. Starts at boot, after `i2c-recover.service`. |
| `/home/lb/ros2_ws/src/bumblebee/scripts/led_default.py` | The actual script. Polls `/tmp/led_busy`; pauses if present. |
| `/tmp/led_busy` | Lock file. Anyone (root or `lb`) can create/remove it. |

```bash
# Inspect status
systemctl status led-default

# Stop until next reboot (e.g. for long debugging)
sudo systemctl stop led-default

# Restart manually
sudo systemctl restart led-default
```

`drone.led_take_control()` is the **preferred** way — it leaves the service running but tells it to wait.

## Common Errors

| Symptom | Cause | Fix |
|---|---|---|
| `ImportError: No module named 'smbus2'` | I2C Python library missing. | `pip3 install smbus2` |
| `OSError: [Errno 121] Remote I/O error` | ATtiny not responding — bus needs recovery. | `sudo systemctl restart i2c-recover` or `sudo /usr/local/sbin/i2c_recover.sh`. |
| LEDs flicker or show wrong colours | I2C bus saturated by simultaneous servo, wheel, and LED writes; or 5 V undervoltage on the strip. | Reduce write rate; check battery voltage; do not call `set_led` from a ROS 2 timer at >20 Hz. |
| Pattern set by your script reverts after a second | `led-default.service` is overwriting it. | Call `drone.led_take_control()` before your loop. |
| `drone.led_take_control()` returns but pattern still cycles | The 400 ms wait inside `take_control` was interrupted, or you forgot to call `led_take_control` before the first `set_led`. | Always call `take_control` first. |
| One specific pixel never lights | Bad solder joint on that LED — a WS2812 fault propagates to all pixels after it. | Physical repair; in software you can avoid the dead range. |
| `set_led` succeeds but nothing happens | The strip is unpowered (check the 5 V regulator) or the ATtiny is in a stuck state. | Power-cycle the drone; if persistent, run `i2c_recover.sh`. |
| Bus hangs after rapid writes from a tight loop | Inter-call delay too short — sleep is mandatory. | Keep `time.sleep(0.010)` (the library already inserts it). Do not bypass `set_led` with raw `_i2c_write_block`. |

## Safety rules

1. **Never** write to LEDs from a ROS 2 timer callback at >20 Hz. I2C transactions block the executor and may starve MAVROS pose subscribers. See [Known Issues](Known-Issues.md).
2. **Never** write to I2C from a failsafe handler. A wedged ATtiny can only be recovered by a physical reset of the drone.
3. **Always** call `drone.led_release_control()` in a `finally` block. If your script crashes with the lock file still present, `led-default.service` stays paused until you remove `/tmp/led_busy` manually.

## See also

- [GPIO and I2C](GPIO-and-I2C.md) — full register map of the ATtiny.
- [Drone Py API](Drone-Py-API.md#led-strip) — LED API in the main reference.
- [Known Issues](Known-Issues.md) — I2C bus contention notes.

**Related**: [GPIO and I2C](GPIO-and-I2C.md) · [Drone Py API](Drone-Py-API.md) · [Code Examples](Code-Examples.md)

---

◀ **Previous**: [Motion Control](Motion-Control.md) · **Up**: [Home](Home.md) · **Next**: [GPIO and I2C](GPIO-and-I2C.md) ▶

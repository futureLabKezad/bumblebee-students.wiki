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
| Default owner | `notify-manager.service` (state-driven LED + buzzer) |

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

For effects that travel **around** the airframe, `drone.py` also defines `LED_RING` — the six
strips listed in physical ring order (front-left → body-left → rear-left → rear-right →
body-right → front-right):

```python
drone.LED_RING == [drone.LED_2, drone.LED_4, drone.LED_1,
                   drone.LED_3, drone.LED_5, drone.LED_6]
```

`led_rotate()` and `led_wipe()` (below) iterate this list so a beacon or wipe moves smoothly
around the drone instead of jumping by ATtiny pin number.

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

### Low-level

| Function | Purpose |
|---|---|
| `drone.set_led(strip, led, r, g, b)` | Set one pixel, one strip, or everything. |
| `drone.led_off()` | All strips, all pixels, (0, 0, 0). |
| `drone.led_take_control()` | Create `/tmp/led_busy` — pauses `notify-manager.service`. |
| `drone.led_release_control()` | Remove `/tmp/led_busy` — state-driven pattern resumes. |

### High-level animations

Ready-made, blocking effects that run for `duration` seconds and clean up after themselves.
See [High-level animations](#high-level-animations-1) below for full signatures.

| Function | Effect |
|---|---|
| `drone.led_solid(r, g, b, duration=None)` | Fill with a solid colour (hold, or for `duration`). |
| `drone.led_blink(r, g, b, freq=4, duration=3)` | On/off blink. |
| `drone.led_strobe(r, g, b, freq=8, duration=3)` | Fast alarm-style strobe. |
| `drone.led_breathe(r, g, b, period=2, duration=4)` | Smooth sine "breathing". |
| `drone.led_pulse(r, g, b, freq=6, duration=3)` | Fast breathing pulse. |
| `drone.led_rainbow(duration=5, brightness=0.4)` | Hue cycle across all strips. |
| `drone.led_rotate(r, g, b, duration=4, trail=True)` | Beacon rotating around `LED_RING`. |
| `drone.led_wipe(r, g, b, duration=2)` | Colour wipe filling the ring strip by strip. |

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

The systemd service `notify-manager.service` runs `/home/lb/ros2_ws/src/bumblebee/scripts/notify_manager.py`, the state machine that owns the strip (see [Sound and Notifications](Sound‐and‐Notifications)). If your script writes to the strip at the same time, the user pattern flashes and is then overwritten on the next cycle.

`led_take_control()` creates `/tmp/led_busy`; `notify_manager` polls this file and pauses while it exists. `led_release_control()` removes the lock and lets the state-driven pattern resume.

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

## High-level animations

These functions wrap the patterns above into one call each. They **block** for `duration`
seconds, then return. By default (`manage_control=True`) each one grabs `/tmp/led_busy` on
entry — pausing `notify_manager` — and releases it in a `finally` on exit, after which the
state machine resumes. Only one writer ever touches I2C `0x30` at a time; there are no
background timers or threads, which keeps the bus safe.

Common keyword arguments: `strip=STRIP_ALL` (target one strip or all), `manage_control=True`
(auto take/release the lock).

```python
# Solid colour. duration=None holds the colour and KEEPS the lock (persistent display)
# until you call led_off() or led_release_control(). A number holds it that long, then frees.
drone.led_solid(r, g, b, duration=None, strip=STRIP_ALL, manage_control=True)

# On/off blink at freq Hz.
drone.led_blink(r, g, b, freq=4.0, duration=3.0, strip=STRIP_ALL, manage_control=True)

# Fast alarm-style strobe (blink with a faster default).
drone.led_strobe(r, g, b, freq=8.0, duration=3.0, strip=STRIP_ALL, manage_control=True)

# Smooth sine "breathing" between min_b and max_b brightness (0.0-1.0).
drone.led_breathe(r, g, b, period=2.0, duration=4.0, min_b=0.1, max_b=1.0,
                  strip=STRIP_ALL, manage_control=True)

# Fast breathing pulse (used for the ArUco-search look).
drone.led_pulse(r, g, b, freq=6.0, duration=3.0, strip=STRIP_ALL, manage_control=True)

# Full-spectrum hue cycle. brightness caps global intensity so it does not dazzle.
drone.led_rainbow(duration=5.0, step=6, brightness=0.4, strip=STRIP_ALL, manage_control=True)

# Rotate one bright beacon around LED_RING. trail=True leaves a dim comet tail.
drone.led_rotate(r, g, b, duration=4.0, speed=6.0, trail=True, manage_control=True)

# Colour wipe: fill the ring one strip at a time.
drone.led_wipe(r, g, b, duration=2.0, manage_control=True)
```

Examples:

```python
drone.led_solid(0, 255, 0, duration=2.0)       # green for 2 s, then resume notify_manager
drone.led_blink(255, 0, 0, freq=2.0)           # red blink, 3 s
drone.led_strobe(255, 0, 0)                    # red alarm strobe, 3 s @ 8 Hz
drone.led_breathe(0, 0, 255, period=3.0, duration=6.0)
drone.led_rainbow(duration=4.0)                # rainbow celebration
drone.led_rotate(0, 255, 0, duration=5.0, speed=3.0)
drone.led_wipe(0, 0, 255, duration=3.0)
```

Holding a colour past the call (persistent display):

```python
drone.led_solid(255, 0, 0)                     # red, lock held
# ... other work, notify_manager stays paused ...
drone.led_release_control()                    # or drone.led_off()
```

## Animation examples

Standalone demos live in `/home/lb/ros2_ws/src/bumblebee/examples/animations/` (repo:
`drone/ros2_ws/src/bumblebee/examples/animations/`):

| File | Effect |
|---|---|
| `breathing.py` | white sine pulse on all strips (~3 s period) |
| `fire.py` | flickering fire (orange/red, random per pixel, ~15 fps) |
| `police.py` | alternating red/blue: the sides swap every 0.2 s |
| `rainbow.py` | synchronised rainbow cycle across all strips |
| `strobe.py` | white flash at 40 % brightness, about 2.4 flashes per second (150 ms on / 250 ms off) |
| `theater.py` | theatre chase (every 3rd pixel, yellow) |
| `rainbow_theater.py` | theatre chase (every 3rd pixel) in rainbow colours, 120 ms per step — new in 1.0.1 |

**Shows (new in 1.0.1).** Four more scripts are the light half of a show. They share the small
runner `_show.py` (each script only defines `frame(t)`, which the runner calls at a fixed
rate). When a show is started through the drone's API or the GCS,
`wifi_manager.py` adds a repeating buzzer melody — see
[Sound and Notifications](Sound‐and‐Notifications#shows-light--sound).

| File | Effect | Melody (API / GCS only) |
|---|---|---|
| `party.py` | rainbow spinning around `LED_RING`, one turn per 1.5 s | Mario theme (`TUNE_MARIO`) |
| `siren.py` | red/blue flasher: left (`LED_1`, `LED_2`, `LED_5`) and right (`LED_3`, `LED_4`, `LED_6`) swap every 0.25 s | two-tone hi-lo wail |
| `alarm.py` | red strobe on all strips, 2.5 flashes per second | three urgent chirps (`TUNE_WARN`) |
| `victory.py` | two gold strips chasing around `LED_RING` over a dim gold body | fanfare (`TUNE_VICTORY`) |

Any animation or show in this section can be started with `POST /api/led/animation` and body `{"name": "<file name without .py>"}`
on port `8765` (`wifi-manager.service`) and stopped with `POST /api/led/reset`; only one runs at
a time. In the GCS they are on the *Entertainment* tab, in both the macOS and the Windows app.

**Limits (since 1.0.2).** Nothing on the drone flashes more than **3 times per second**: a
faster flicker can trigger seizures in photosensitive people, so keep this limit in your own
animations too. Every animation and show started through the API **stops by itself after
2 minutes**; `GET /api/led/status` reports the seconds left in `remaining_s` (`null` when
nothing runs). A system alarm (flight controller lost, low battery) is shown over a running
animation: the animation pauses and gets the LEDs back when the alarm is over.

They all follow the same take-control / `finally` / release contract, which is the pattern to
copy for any custom animation that runs its own loop:

```python
import signal, time
import drone

_running = True
def _stop(*_):
    global _running
    _running = False
signal.signal(signal.SIGTERM, _stop)
signal.signal(signal.SIGINT, _stop)

drone.led_take_control()                        # pause notify_manager
try:
    while _running:
        drone.set_led(drone.STRIP_ALL, drone.LED_ALL, 0, 0, 255)
        time.sleep(0.5)
        drone.led_off()
        time.sleep(0.5)
finally:
    drone.led_off()
    drone.led_release_control()                 # resume notify_manager
```

## Performance

The library inserts a `time.sleep(0.010)` after every `set_led` call. That gives a hard ceiling of roughly **100 writes per second**. Combine that with ATtiny I2C transaction latency (~3-5 ms) and you get a practical limit of **30-50 writes per second** for smooth animation.

Animating all 66 pixels (6 strips × 11 pixels) frame-by-frame is **not** possible at 30 fps — each pixel is a separate transaction. For full-strip uniform colour use `LED_ALL`, which sends a single transaction per strip. For per-pixel animation, plan one strip at a time at slower rates.

## Where the default pattern lives

| Path | Role |
|---|---|
| `/etc/systemd/system/notify-manager.service` | systemd unit. Starts at boot, after `i2c-recover.service` and the ROS 2 stack. |
| `/home/lb/ros2_ws/src/bumblebee/scripts/notify_manager.py` | The actual script — the LED + buzzer state machine. Polls `/tmp/led_busy`; pauses if present. |
| `/tmp/led_busy` | Lock file. Anyone (root or `lb`) can create/remove it. |

```bash
# Inspect status
systemctl status notify-manager

# Stop until next reboot (e.g. for long debugging)
sudo systemctl stop notify-manager

# Restart manually
sudo systemctl restart notify-manager
```

> `notify-manager.service` replaced the older `led-default.service`, which is now disabled.
> Do not re-enable the old one — two writers would fight over I2C `0x30`. The state machine and
> its states are documented in [Sound and Notifications](Sound‐and‐Notifications).

`drone.led_take_control()` is the **preferred** way — it leaves the service running but tells it to wait.

## Common Errors

| Symptom | Cause | Fix |
|---|---|---|
| `ImportError: No module named 'smbus2'` | I2C Python library missing. | `pip3 install smbus2` |
| `OSError: [Errno 121] Remote I/O error` | ATtiny not responding — bus needs recovery. | `sudo systemctl restart i2c-recover` or `sudo /usr/local/sbin/i2c_recover.sh`. |
| LEDs flicker or show wrong colours | I2C bus saturated by simultaneous servo, wheel, and LED writes; or 5 V undervoltage on the strip. | Reduce write rate; check battery voltage; do not call `set_led` from a ROS 2 timer at >20 Hz. |
| Pattern set by your script reverts after a second | `notify-manager.service` is overwriting it. | Call `drone.led_take_control()` before your loop (the `drone.led_*` animations do this for you). |
| Status lights do not come back after a GCS animation or show | The animation is still running (at most 2 minutes since 1.0.2), or a crashed script left `/tmp/led_busy` behind. | *Stop* on the GCS *Entertainment* tab (`POST /api/led/reset` on port 8765) stops the animation and removes the lock. |
| `drone.led_take_control()` returns but pattern still cycles | The 400 ms wait inside `take_control` was interrupted, or you forgot to call `led_take_control` before the first `set_led`. | Always call `take_control` first. |
| One specific pixel never lights | Bad solder joint on that LED — a WS2812 fault propagates to all pixels after it. | Physical repair; in software you can avoid the dead range. |
| `set_led` succeeds but nothing happens | The strip is unpowered (check the 5 V regulator) or the ATtiny is in a stuck state. | Power-cycle the drone; if persistent, run `i2c_recover.sh`. |
| Bus hangs after rapid writes from a tight loop | Inter-call delay too short — sleep is mandatory. | Keep `time.sleep(0.010)` (the library already inserts it). Do not bypass `set_led` with raw `_i2c_write_block`. |

## Safety rules

1. **Never** write to LEDs from a ROS 2 timer callback at >20 Hz. I2C transactions block the executor and may starve MAVROS pose subscribers. See [Known Issues](Known‐Issues).
2. **Never** write to I2C from a failsafe handler. A wedged ATtiny can only be recovered by a physical reset of the drone.
3. **Always** call `drone.led_release_control()` in a `finally` block. If your script crashes with the lock file still present, `notify-manager.service` stays paused until you remove `/tmp/led_busy` manually. (The `drone.led_*` animations already release in their own `finally`.)

## See also

- [GPIO and I2C](GPIO‐and‐I2C) — full register map of the ATtiny.
- [Drone Py API](Drone‐Py‐API#led-strip) — LED API in the main reference.
- [Sound and Notifications](Sound‐and‐Notifications) — the `notify_manager` state machine that owns the strip, and the buzzer.
- [Known Issues](Known‐Issues) — I2C bus contention notes.

**Related**: [GPIO and I2C](GPIO‐and‐I2C) · [Drone Py API](Drone‐Py‐API) · [Sound and Notifications](Sound‐and‐Notifications) · [Code Examples](Code‐Examples)

---

◀ **Previous**: [Motion Control](Motion‐Control) · **Up**: [Home](Home) · **Next**: [GPIO and I2C](GPIO‐and‐I2C) ▶

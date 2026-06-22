# Sound and Notifications

Bumblebee can make noise and show its state without you writing any feedback code. Two
systems work together:

1. **Buzzer / tunes** — short melodies played on the flight controller's buzzer through
   MAVROS. Your scripts trigger these with `drone.play_sound(...)` / `drone.play_tune(...)`.
2. **`notify_manager`** — a background state machine that watches the drone (FCU link,
   battery, ArUco lock, Wi-Fi) and drives the LED strips **and** the buzzer automatically,
   so an idle drone already tells you what it is doing.

> Imports assumed throughout this page:
>
> ```python
> import sys
> sys.path.insert(0, '/home/lb/ros2_ws/src/bumblebee/examples')
> import drone
> ```

## How the buzzer works

The buzzer is a piezo speaker wired to the **flight controller** (not the Raspberry Pi). PX4
plays tunes on it; MAVROS exposes that over ROS 2.

| Item | Value |
|---|---|
| ROS 2 topic | `/mavros/play_tune` |
| Message type | `mavros_msgs/PlayTuneV2` |
| Fields | `format` (1 = `QBASIC1_1`, 2 = `MML_MODERN`), `tune` (string, ≤ 230 chars) |
| Publisher | created lazily by `drone.py` on the first `play_tune()` call |

The MAVROS `play_tune` plugin must be in the plugin allowlist (see
[MAVROS Integration](MAVROS‐Integration)). If it is missing, `play_tune()` raises a
`RuntimeError` explaining that `mavros_msgs.PlayTuneV2` is unavailable.

> **Telemetry guard.** `notify_manager` only sends a tune when
> `drone.get_telemetry().connected == True` — i.e. MAVROS ↔ FCU link is up. On a cold boot
> that is roughly 20-25 s after power-on, so the drone stays silent until the link is real.

## QBASIC notation in 60 seconds

Tunes are strings in the classic QBASIC `PLAY` language. A tune is a header plus a sequence
of notes:

| Token | Meaning | Example |
|---|---|---|
| `MF` / `MB` | Music foreground / background | `MF` |
| `T<n>` | Tempo in beats/min | `T180` |
| `L<n>` | Default note length (`4` = quarter, `8` = eighth, `16`…) | `L8` |
| `O<n>` | Octave 0-6 | `O5` |
| `A`–`G` | A note; append `#`/`+` for sharp, `-` for flat | `C`, `F#` |
| `<number>` | Per-note length override | `C4` = quarter C |
| `P<n>` | Pause / rest of length `n` | `P8` |
| `<` / `>` | Shift one octave down / up | `>C` |

So `MFT180L8O5CEG` = foreground, tempo 180, eighth notes, octave 5, play **C-E-G** (a major
triad). Keep tunes under **230 characters** — longer strings are rejected by MAVROS.

## Tune library

`drone.py` ships a set of ready-made tunes as module constants. Pass a constant straight to
`play_tune()`, or use its lowercase name with `play_sound()`.

### Short notifications

| Constant | QBASIC | Sounds like |
|---|---|---|
| `TUNE_BEEP` | `MFT200L32O5C` | ~0.1 s single beep |
| `TUNE_OK` | `MFT180L8O5CEG` | major triad C-E-G |
| `TUNE_ERROR` | `MFT180L8O5GEC<G` | descending minor motif |
| `TUNE_NOTIFY` | `MFT180L8O5E4C4` | two-tone "ding-dong" |
| `TUNE_ARMING` | `MFT180L8O4G4O5C4` | ready chirp |

### Flight events

| Constant | Sounds like |
|---|---|
| `TUNE_VICTORY` | rising fanfare to a high C |
| `TUNE_FAIL` | sad descending "wah" |
| `TUNE_TAKEOFF` | quick rising run on lift-off |
| `TUNE_LAND` | mirrored descending run on landing |
| `TUNE_WARN` | three urgent chirps |
| `TUNE_COUNTDOWN` | 3-2-1-go ticks |
| `TUNE_STARTUP` | boot / ready jingle |

### Melodies

| Constant | Tune |
|---|---|
| `TUNE_IMPERIAL_MARCH` | Imperial March (opening phrase) |
| `TUNE_MARIO` | Super Mario theme (opening phrase) |
| `TUNE_TETRIS` | Tetris / Korobeiniki (opening phrase) |

### Used by `notify_manager`

| Constant | Sounds like |
|---|---|
| `TUNE_CONNECTING` | long rising run (~1.4 s) |
| `TUNE_HOTSPOT` | rising "ready" arpeggio |
| `TUNE_LOWBATT` | urgent descending triad |

Call `drone.list_sounds()` for the live, sorted list of names accepted by `play_sound()`.

## Sound API

### `play_tune(tune, format='QBASIC')`

Play a raw tune string on the buzzer. `format` is `'QBASIC'` (default) or `'MML'`,
case-insensitive. Creates the `/mavros/play_tune` publisher on first use.

```python
drone.play_tune(drone.TUNE_OK)
drone.play_tune('MFT200L16O4CEGO5CEGO6C')      # custom rising run
```

### `play_sound(name, format='QBASIC')`

Play a **named** tune from the library (case-insensitive), or — if the name is not a known
tune — treat the argument as a raw tune string. The friendly wrapper most scripts use.

```python
drone.play_sound('victory')                    # plays TUNE_VICTORY
drone.play_sound('mario')
drone.play_sound('MFT180L8O5CEG')              # raw QBASIC fallback
```

### `beep(count=1, pitch='O5C', gap=True)`

Play `count` short beeps in a single tune message. `pitch` is the QBASIC octave+note;
`gap=True` inserts a short rest between beeps so they are distinguishable.

```python
drone.beep(3)                                  # three high-C beeps
drone.beep(2, pitch='O4G', gap=False)          # two low-G beeps, run together
```

### `list_sounds()`

Return the sorted list of names accepted by `play_sound()`.

```python
print(drone.list_sounds())
```

## Text-to-speech on the buzzer

`tts_buzzer.py` turns a short phrase into a QBASIC tune via `espeak-ng` phonemes — the buzzer
"speaks" in rough pitch contours. Output is capped at 230 characters.

```bash
python3 /home/lb/ros2_ws/src/bumblebee/scripts/tts_buzzer.py "hello world" en
# prints a QBASIC tune string
```

Supported languages include `en`, `en-us`, `en-gb`, `ru`, `de`, `fr`, `es`. Feed the result
straight into `play_tune`:

```python
import subprocess
tune = subprocess.check_output(
    ['python3', '/home/lb/ros2_ws/src/bumblebee/scripts/tts_buzzer.py', 'ready to fly', 'en'],
    text=True).strip()
drone.play_tune(tune)
```

## State machine: `notify_manager`

`notify_manager.py` is the single owner of the LED strips (I2C `0x30`) and the default buzzer
notifications. It polls the drone's condition and renders the **highest-priority** active
state as a colour/animation plus, for some states, a tune.

| State | Trigger | LED effect | Sound |
|---|---|---|---|
| `ERROR` | FCU link was up, then lost > 2 s | red strobe (~8 Hz) | `TUNE_ERROR`, once on entry |
| `LOW_BATTERY` | cell voltage 2.0–3.6 V | red blink (~4 Hz) | `TUNE_LOWBATT`, every 10 s |
| `ARUCO_LOCK` | markers fresh **and** yaw locked | green breathing pulse | silent |
| `ARUCO_SEARCH` | markers seen < 3 s ago | amber pulse (~6 Hz) | silent |
| `HOTSPOT` | Wi-Fi in AP / hotspot mode | cyan breathing | `TUNE_HOTSPOT`, once on entry |
| `CONNECTING` | Wi-Fi disconnected (debounced > 2 s) | rotating amber ring | `TUNE_CONNECTING`, every 8 s |
| `IDLE` | Wi-Fi connected, nothing else active | slow rainbow body | `TUNE_NOTIFY` on entry |

Priority is top-to-bottom: `ERROR` overrides everything, `IDLE` is the fallback. Battery and
FCU state come from `/get_telemetry`; ArUco freshness from the detector; Wi-Fi mode is polled
with `nmcli`. Every tune still passes the telemetry guard (silent until the FCU link is up).

> `notify_manager` and any `drone.led_*` animation share the strip through the `/tmp/led_busy`
> lock. When your script runs an animation, the lock pauses `notify_manager`; when it releases,
> the state machine resumes. See [LED Strip](LED‐Strip) for the locking contract.

### The service

`notify_manager` runs as a systemd service, started at boot after the I2C bus is recovered and
the ROS 2 stack is up:

```ini
# /etc/systemd/system/notify-manager.service
[Unit]
Description=Bumblebee state-driven LED + buzzer notifications
After=i2c-recover.service bumblebee.service NetworkManager.service
Wants=i2c-recover.service

[Service]
User=lb
ExecStart=/bin/bash -lc 'source /opt/ros/jazzy/setup.bash && \
  source /home/lb/ros2_ws/install/setup.bash && \
  exec /usr/bin/python3 -u /home/lb/ros2_ws/src/bumblebee/scripts/notify_manager.py'
Restart=always
RestartSec=2

[Install]
WantedBy=multi-user.target
```

```bash
systemctl status notify-manager          # inspect
sudo systemctl restart notify-manager     # restart
sudo systemctl stop notify-manager        # silence + free the strip for long debugging
```

> **Migration note.** `notify-manager.service` **replaces** the older `led-default.service`
> (a plain rainbow/nav-light loop). The old service is disabled — do not re-enable it, or two
> writers will fight over I2C `0x30`. Both respect `/tmp/led_busy`, so `drone.led_take_control()`
> still works exactly as before.

## Examples

### Play through the preset tunes

Based on `examples/misc/play_tunes.py`:

```python
import time
import drone

for name in ['beep', 'ok', 'error', 'notify', 'arming',
             'imperial_march', 'mario', 'tetris']:
    print('Playing:', name)
    drone.play_sound(name)
    time.sleep(4.0)
```

### Sound on flight events

```python
import sys
sys.path.insert(0, '/home/lb/ros2_ws/src/bumblebee/examples')
import drone

drone.enable_safe_interrupt()
if not drone.check_aruco(timeout=10):
    sys.exit('No markers.')

drone.play_sound('arming')        # ready chirp before lift-off
drone.takeoff(1.0)

try:
    drone.fly_to(0, 1.5, 1.0)
    drone.fly_to(0, 0, 1.0)
    drone.play_sound('victory')   # mission done
except Exception:
    drone.play_sound('error')     # something went wrong
    raise
finally:
    drone.play_sound('land')
    drone.safe_land(x=0, y=0)
```

## See also

- [LED Strip](LED‐Strip) — the animation API and the `/tmp/led_busy` locking contract.
- [Drone Py API](Drone‐Py‐API#sound) — sound functions in the main reference.
- [MAVROS Integration](MAVROS‐Integration) — the `play_tune` plugin allowlist.
- [System Services](System‐Services) — where `notify-manager.service` fits in the boot order.

**Related**: [LED Strip](LED‐Strip) · [Drone Py API](Drone‐Py‐API) · [Code Examples](Code‐Examples) · [System Services](System‐Services)

---

◀ **Previous**: [LED Strip](LED‐Strip) · **Up**: [Home](Home) · **Next**: [GPIO and I2C](GPIO‐and‐I2C) ▶

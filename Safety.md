# Safety

A drone with spinning props at 5000 RPM can break a finger, slice an eye, or set a curtain on fire. Read this chapter **before your first flight**, and re-read it after every long break.

> If the drone is doing something you do not understand — **kill the throttle on the RC transmitter first, ask questions second.**

## 1. Battery — LiPo handling

Bumblebee uses a 4S LiPo (4 cells in series, 14.8 V nominal, 16.8 V at full charge). LiPo chemistry is energy-dense but unforgiving. Mistakes can cause fires.

| Rule | Why |
|---|---|
| Never charge a LiPo unattended. | Cell venting can ignite within seconds. Charge on a fireproof surface, ideally in a LiPo bag. |
| Never discharge any cell below **3.3 V** (drone-wide ~13.2 V). | Below this the chemistry degrades irreversibly; the cell will puff and may catch fire on the next charge. |
| Never puncture, drop, or fold a LiPo. | Internal short → thermal runaway. |
| Storage charge: **3.8 V/cell** (~15.2 V pack). | Long-term storage at full charge swells cells. |
| Inspect for puffing before every flight. | A puffed cell goes in the LiPo disposal bin, not back in the drone. |

In-flight voltage check:

```python
import drone
t = drone.get_telemetry()
print(f"voltage={t.voltage:.2f} V  cell={t.cell_voltage:.2f} V")
```

> **The stock setup does not measure the battery.** PX4 battery measurement is off
> (`BAT1_SOURCE = -1` in `PX4_parameters/*.params`), so `voltage` / `cell_voltage` above are not a
> real reading and the GCS shows "—" for the battery. Measure the pack with a LiPo checker before
> and after every flight. See [Power Setup](Power‐Setup).

Land at 14.0 V or when any cell approaches 3.5 V — whichever comes first.

## 2. Propellers — never spin near hands

| Rule | Details |
|---|---|
| Props OFF when working at the bench. | Unscrew all four props before any code change you have not flown before. |
| Never hold the airframe by hand while powered. | The drone will try to fly. If you must run motor tests, clamp the frame to a heavy table. |
| 3-metre clear radius around the drone before arming. | This includes people, pets, walls, curtains. |
| Eye protection in the lab. | Carbon-fibre prop shards travel further than you expect. |

## 3. Arming kill — three layers

Always have all three layers ready:

1. **RC kill switch (hardware).** The fastest way to stop. Bind a switch on the transmitter to the disarm channel (PX4 `RC_MAP_ARM_SW` or kill-switch param). When that switch flips, motors stop **immediately**, even mid-flight (warning: this drops the drone).
2. **RC throttle to zero.** Less drastic — PX4 keeps attitude control but stops thrust. Useful for a controlled descent if the drone is misbehaving but not dangerously.
3. **Software disarm.** In a Python script:
   ```python
   drone.arming(False)        # disarms — drops if airborne
   # or, more graceful:
   drone.set_mode('AUTO.LAND')
   drone.safe_land()
   ```

The order to use them on a runaway:
1. Flip RC kill switch if drone is over a safe surface (mat, soft ground).
2. Otherwise, throttle to zero and try to guide it down with attitude on the RC.
3. Only use software disarm if you cannot reach the RC.

> **Ground wheel and servo with the RC off.** Since 1.0.1, when the transmitter is off (no RC signal) the ground-drive wheel stays stopped and the servo stays where it is. On older images a switched-off transmitter made the wheel run **full reverse** — keep hands clear of the wheel on those. See [RC Setup](RC‐Setup#no-rc-signal).

## 4. Indoor flight rules

| Rule | Why |
|---|---|
| Clear 3-metre radius around the drone before arming. | Vision-based control can drift up to 30 cm; you need slack. |
| No people **downstream** of the drone. | "Downstream" = direction the drone is travelling. A flyaway tracks forward. |
| Test new code first **without props**, then **with props at 5 cm altitude**, then full height. | Bugs surface in cheap places. |
| Keep the ArUco map flat and well-lit. | Bumblebee's primary position source is vision. If the map is curled or in shadow, EKF will reject the VPE and the drone will drift. |
| One pilot, one observer. | The pilot watches the drone. The observer watches your workstation terminal for `[WARN]`/`[ERROR]` lines and calls them out. |

## 5. Runaway response

A "runaway" means: the drone is doing something other than what your script told it to.

| Behaviour | Likely cause | First response |
|---|---|---|
| Climbing past commanded height | EKF rejecting VPE, altimeter drifting | Flip kill switch over a soft area. |
| Drifting horizontally | ArUco lost; EKF using stale vision | Switch RC to Position mode (if armed) and fly manually back. |
| Oscillating in place | OFFBOARD setpoints stuttering (e.g. Wi-Fi outage during a script) | `drone.safe_land()` or RC throttle down. |
| Spinning yaw | yaw-lock not engaged in `aruco_detect` | Kill switch, debrief in the lab. |
| Motors arm but drone does not lift | Underpowered battery; cold battery | Disarm. Replace battery. |

> **No automatic recovery while armed.** Since 1.0.1 the drone can restart its own ROS services — `bumblebee-ros-watchdog` when `/mavros/state` stops arriving through rosbridge, `bumblebee-clock-jump.timer` after a clock jump, and the ROS-domain re-check (`bumblebee-identity-recheck.timer`) when another drone on the Wi-Fi uses the same `ROS_DOMAIN_ID`. Each one restarts the flight stack (`bumblebee.service`) **only when PX4's own heartbeat says disarmed**; armed or unknown, it is left alone. The update installer `install_on_drone.sh` likewise refuses to run while PX4 reports armed or unknown. So if the GCS loses telemetry in the air, fly and land with the RC — nothing will reset the drone mid-flight.

## 6. Ctrl+C — soft interrupt

When you run a flight script from your workstation/terminal and hit Ctrl+C, by default rclpy raises `KeyboardInterrupt` mid-flight — the drone keeps its last setpoint, then PX4 fails safe to LAND when OFFBOARD times out. That is usually fine, but it is not predictable.

The `drone.py` library has a helper that traps SIGINT and lands cleanly:

```python
import drone

drone.enable_safe_interrupt()      # ← put this at the top of every flight script

drone.takeoff(1.5)
drone.navigate_wait(x=1.0, y=0.0, z=1.5, frame_id='aruco_map')
drone.safe_land()
```

With `enable_safe_interrupt()`:
- Ctrl+C → script calls `drone.safe_land()` before exiting.
- The drone descends at `MPC_LAND_SPEED=0.4` m/s and disarms on touchdown.

If you forget to enable safe interrupt, **do not press Ctrl+C while the drone is in the air**. Let your script finish, or use the RC.

## 7. Pre-flight checklist (read every time)

- [ ] Battery freshly charged, no puffing, voltage ≥ 15.5 V — measured with a LiPo checker (the drone does not report it).
- [ ] All four props secure and undamaged.
- [ ] RC transmitter on, bound, kill switch tested on the ground.
- [ ] Clear 3-metre radius.
- [ ] Workstation connected to the same Wi-Fi as the drone (or to its hotspot `Bumblebee-XXXX`).
- [ ] `ssh lb@bumblebee-xxxx.local` (or `ssh lb@<drone-ip>`) succeeds, `systemctl status bumblebee` is **active**.
- [ ] The bottom camera (`/main_camera/image_raw`, *Bottom* view in the GCS) shows the ArUco map, flat and well-lit.
- [ ] Your flight script starts with `drone.enable_safe_interrupt()`.
- [ ] Observer is reading the terminal output out loud.

> **ArUco is checked in the air, not on the ground.** `aruco_detect` only processes camera frames while the drone is armed or in OFFBOARD (`gate_by_flight_state`). On the ground `/aruco_detect/markers`, the GCS *ArUco* camera tab and ArUco map picture, and the vision pose `/mavros/mavros/pose_cov` (~30 Hz in flight) stay empty — that is expected. Earlier checklists asked for markers on `/aruco_detect/markers` before arming; with the gate that check cannot pass.

## Related reading

- [Quick Start](Quick‐Start) — first flight walkthrough
- [Power Setup](Power‐Setup) — battery chemistry and BEC sizing
- [Drone Py API](Drone‐Py‐API) — `safe_land`, `enable_safe_interrupt`, `arming`

**Related**: [Power Setup](Power‐Setup) · [Operating Modes](Operating‐Modes) · [RC Setup](RC‐Setup) · [Known Issues](Known‐Issues)

---

◀ **Previous**: [Glossary](Glossary) · **Up**: [Home](Home) · **Next**: [Ground Control Station](Ground‐Control‐Station) ▶

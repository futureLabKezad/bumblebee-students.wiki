# MAVROS Integration

MAVROS 2.14.0 is the bridge between our ROS 2 graph and PX4. It is the most-quirky moving part in the stack, and most of those quirks come from being a port of a ROS 1 codebase to ROS 2. This page collects the things you have to know to write code that actually receives data and writes parameters successfully.

**Package**: `ros-jazzy-mavros 2.14.0-1noble.20260125` (apt).
**Process**: `mavros_node`, started from [Launch-Pipeline § MAVROS node](Launch‐Pipeline#mavros-node).
**Config**: `/home/lb/mavros_params.yaml` (external YAML, intentionally outside the colcon workspace; repo: `drone/system/mavros_params.yaml`). Since SD image 1.0.1 its `fcu_url` is only the fallback — the baud is detected at every start (see [below](#fcu_url-devttyama0115200)).

Related:
- [System-Architecture](System‐Architecture)
- [Simple-Offboard](Simple‐Offboard) — the C++ node that lives directly above MAVROS
- [Vision-Pose-Pipeline](Vision‐Pose‐Pipeline) — uses MAVROS vision_pose plugin
- [TF-Frames](TF‐Frames) — relies on MAVROS `tf.send: true`

## The two-node split

MAVROS 2.x ships as a single OS process (`mavros_node`) that **exposes two ROS 2 nodes**:

| ROS 2 node | Owns | Examples |
|---|---|---|
| `/mavros` | Top-level state and command interfaces | `/mavros/state`, `/mavros/battery`, `/mavros/extended_state`, `/mavros/set_mode`, `/mavros/setpoint_raw/*`, `/mavros/{add,del}_endpoint` |
| `/mavros/mavros` | Plugin container — everything that comes from a MAVROS plugin (IMU, local_position, command, param, vision_pose, rc_io, …) | `/mavros/mavros/pose`, `/mavros/mavros/velocity_body`, `/mavros/mavros/data`, `/mavros/mavros/arming`, `/mavros/mavros/set`, `/mavros/mavros/command`, `/mavros/mavros/pose_cov` |

This is the single biggest source of "I copied the ROS 1 tutorial and nothing publishes" bugs. In ROS 1 / MAVROS 1, all topics lived under `/mavros/...`. In MAVROS 2, plugins live one namespace deeper, under `/mavros/mavros/...`.

That's also why `simple_offboard` has six remappings (see [Launch-Pipeline § the six remappings](Launch‐Pipeline#the-six-remappings--why-they-are-critical)):

| Legacy name (ROS 1 / MAVROS 1) | Real MAVROS 2 name |
|---|---|
| `/mavros/local_position/pose` | `/mavros/mavros/pose` |
| `/mavros/local_position/velocity_body` | `/mavros/mavros/velocity_body` |
| `/mavros/cmd/arming` | `/mavros/mavros/arming` |
| `/mavros/setpoint_position/local` | `/mavros/mavros/local` |
| `/mavros/setpoint_attitude/cmd_vel` | `/mavros/mavros/cmd_vel` |
| `/mavros/setpoint_attitude/thrust` | `/mavros/mavros/thrust` |

### Plugin loader cosmetic glitch

`ros2 node list` on the running drone shows `/mavros/mavros` **11 times**. This is because the MAVROS 2 plugin loader registers a node copy per plugin (each one in the `plugin_allowlist`, of which there are 11). They are all the same node — same publishers, same services — but `ros2 node info /mavros/mavros` will print:

```
WARN: More than one node with the same name found.
```

The output is still correct — it just refers to the most recently-matched instance. **Treat the warning as cosmetic.** Same goes for `/mavros` showing up ~3 times.

## Configuration

`/home/lb/mavros_params.yaml`:

```yaml
mavros:
  ros__parameters:
    fcu_url: /dev/ttyAMA0:115200
    gcs_url: tcp-l://0.0.0.0:5760
    gcs_quiet_mode: true
    conn.timeout: 8
    map_frame: map
    odom_frame: odom
    base_link_frame: base_link
    plugin_allowlist:
      - sys_status
      - statustext
      - imu
      - local_position
      - command
      - param
      - vision_pose
      - rc_io
      - manual_control
      - setpoint_position
      - setpoint_attitude
      - setpoint_velocity
      - play_tune

mavros/mavros:
  ros__parameters:
    tf.send: true
    tf.frame_id: map
    tf.child_frame_id: base_link
```

### `fcu_url: /dev/ttyAMA0:115200`

The MAVLink serial connection to PX4 on `/dev/ttyAMA0`. Since 1.0.1 the baud is **auto-detected at every start**: PX4's TELEM baud (`SER_TEL1_BAUD`) differs between drones — even the repo's parameter snapshots differ (921600 in `px4_v0_0_1.params`, 115200 in `px4_v0_0_2.params`) — and a fixed wrong rate leaves MAVROS reading garbage (no telemetry, no buzzer, no flight).

How it works (`scripts/fcu_detect.py`, run by `start_bumblebee.sh` before MAVROS opens the port):

- It only **listens** on the UART (never writes to it) and picks the rate at which CRC-valid MAVLink frames arrive. Rates tried: the remembered one, the one in this YAML, then 921600, 115200, 57600 and other common rates.
- The rate that worked is remembered in `/home/lb/.bumblebee/fcu_url`. If the flight controller is silent (off, still booting), the remembered rate — or the YAML's 115200 — is used.
- The result is passed to MAVROS as `fcu_url` by the launch file (`BB_FCU_URL`, see [Launch-Pipeline § MAVROS node](Launch‐Pipeline#mavros-node)).

The typical PX4 setting is 921600. The `115200` in this file is now just the default the detector falls back to.

*Before 1.0.1* the rate was fixed at 115200 for every drone (drone .6 had needed it because of UART errors on long cable runs, and drone .3 was harmonised with it). At 115200 PX4 cannot reply to `AUTOPILOT_VERSION` requests inside MAVROS's startup window, so the log gets:

```
[mavros.mavros]: VER: autopilot version service timeout
[mavros.mavros]: VER: command plugin service call failed
```

MAVROS falls back to default capabilities. Everything that matters (telemetry, setpoints, arming, param writes, vision_pose) still works. On a drone whose link runs at 115200 these two `VER:` messages are still **expected** — ignore them.

### `gcs_url: tcp-l://0.0.0.0:5760`

MAVROS runs as a **TCP server** on port 5760. To connect QGroundControl or MAVProxy:

- **QGC**: Application Settings → Comm Links → Add → TCP, Host `<drone-ip>`, Port `5760`.
- **MAVProxy**: `mavproxy.py --master tcp:<drone-ip>:5760`.

`gcs_quiet_mode: true` suppresses STATUSTEXT message echoing to the GCS — without it, the GCS console floods with every `WARN`-level message MAVROS forwards.

The drone's own safety checks also read this port: `scripts/fcu_armed.py` listens (read-only) for PX4's own HEARTBEAT here to tell **armed / disarmed / unknown** without going through ROS. The update installer (`install_on_drone.sh`) refuses to run unless it says disarmed, and the domain move in `set_identity.sh`, `bumblebee-clock-jump` and `bumblebee-ros-watchdog` restart the flight stack only when it says disarmed — see [System-Services](System‐Services).

### `tf.send: true`, and why it must live under `mavros/mavros:`

```yaml
mavros/mavros:
  ros__parameters:
    tf.send: true
    tf.frame_id: map
    tf.child_frame_id: base_link
```

This controls whether the **local_position plugin** publishes `/tf` (specifically the `map → base_link` edge). The local_position plugin is owned by the plugin container node `/mavros/mavros`, not the main `/mavros` node — so the parameter has to be set under the `mavros/mavros:` YAML block. Setting it under `mavros:` is silently ignored.

**You cannot set this at runtime via `ros2 param set`.** The reason is the param plugin (also part of the plugin container) intercepts `SetParameters` and tries to forward the change to PX4 as a PX4 parameter — `tf.send` is not a PX4 parameter, so PX4 rejects it, and the ROS-side value never changes. The only reliable way is the YAML file at startup.

`set_params.py` also attempts to set `tf.send=true` via `SetParameters` on the running node (defensive, "belt-and-suspenders"). That attempt usually fails for the reason above, but it does no harm because the YAML has already set it.

### `plugin_allowlist`

MAVROS has ~30 plugins available. We enable only the 13 needed for our pipeline. Skipping the rest reduces CPU, avoids ~50 unused topics, and prevents MAVROS from spamming the log with `Plugin disabled` notices for things we don't care about (GPS, mocap, gimbal, ftp, …).

| Plugin | Why we need it |
|---|---|
| `sys_status` | `/mavros/state`, `/mavros/battery`, `/mavros/extended_state` (battery data is empty: PX4 battery measurement is off, `BAT1_SOURCE = -1`, so the GCS shows "—") |
| `statustext` | PX4 STATUSTEXT messages on `/mavros/statustext/recv` |
| `imu` | `/mavros/mavros/data` at 50 Hz (used by some logging) |
| `local_position` | `/mavros/mavros/pose`, `/mavros/mavros/velocity_body`, TF publishing |
| `command` | `/mavros/mavros/command` (`CommandLong`), used for `SET_MESSAGE_INTERVAL` and more |
| `param` | `/mavros/mavros/set` (`ParamSetV2`) for writing PX4 params |
| `vision_pose` | Subscribes to `/mavros/mavros/pose_cov` and forwards to PX4 |
| `rc_io` | RC channel topics for `servo_rc.py` and `wheel_rc.py` |
| `manual_control` | RC override path |
| `setpoint_position`, `setpoint_attitude`, `setpoint_velocity` | `simple_offboard` publishes through these |
| `play_tune` | `/mavros/play_tune` — buzzer tunes from `drone.play_tune()` and `notify_manager.py` |

To add a new plugin (e.g. `distance_sensor` for a future rangefinder): append it to the list and restart `bumblebee.service`.

## QoS rules you cannot ignore

If you subscribe with the wrong QoS profile, you get **zero** callbacks. No error, no warning — just silence. This burns hours of debugging time the first time you hit it.

| Topic family | QoS required by publisher | What happens with wrong QoS |
|---|---|---|
| `/mavros/state` | RELIABLE **+ TRANSIENT_LOCAL**, depth 1 | Default RELIABLE-only subscription: zero messages until the next state change |
| `/mavros/mavros/pose`, `/velocity_body`, `/data`, `/data_raw`, `/odom` | BEST_EFFORT (`SensorDataQoS()` equivalent) | Default RELIABLE subscription: zero messages |
| `/mavros/mavros/pose_cov` | RELIABLE depth 1 (default) | Works with defaults |
| `/mavros/battery`, `/extended_state` | BEST_EFFORT | Default RELIABLE: zero messages |
| `/tf_static` | TRANSIENT_LOCAL | Default volatile subscription: empty until next publisher restarts |

### Subscribing in Python

```python
from rclpy.qos import QoSProfile, ReliabilityPolicy, DurabilityPolicy, QoSPresetProfiles

# /mavros/state
state_qos = QoSProfile(
    depth=1,
    reliability=ReliabilityPolicy.RELIABLE,
    durability=DurabilityPolicy.TRANSIENT_LOCAL,
)
node.create_subscription(State, '/mavros/state', state_cb, state_qos)

# /mavros/mavros/pose
sensor_qos = QoSPresetProfiles.SENSOR_DATA.value
node.create_subscription(PoseStamped, '/mavros/mavros/pose', pose_cb, sensor_qos)
```

### Subscribing in C++

```cpp
// /mavros/state
state_sub_ = create_subscription<mavros_msgs::msg::State>(
    "/mavros/state",
    rclcpp::QoS(1).reliable().transient_local(),
    state_cb);

// /mavros/mavros/pose
pose_sub_ = create_subscription<geometry_msgs::msg::PoseStamped>(
    "/mavros/local_position/pose",       // remapped to /mavros/mavros/pose
    rclcpp::SensorDataQoS(),             // BEST_EFFORT, KEEP_LAST 5
    pose_cb);
```

See [Simple-Offboard § Subscriptions](Simple‐Offboard#subscriptions-with-custom-qos) for the real code.

## Vision pose: `/mavros/mavros/pose_cov`, NOT `/mavros/vision_pose/pose`

The most common misconception (including in old documentation): "Publish to `/mavros/vision_pose/pose` to feed PX4 EKF2 vision_pose". **This is wrong for MAVROS 2.x.**

The MAVROS 2 `vision_pose` plugin subscribes to its own node-relative topic `~/pose_cov`, which resolves to `/mavros/mavros/pose_cov`. Publishing to `/mavros/vision_pose/pose` reaches nothing — that topic does not exist on a running stack:

```bash
$ ros2 topic list | grep vision_pose
$    # empty
```

The real publisher is `vpe_fix.py`:

```python
self.vpe_pub = self.create_publisher(
    PoseWithCovarianceStamped, '/mavros/mavros/pose_cov', 1)
```

Full details in [Vision-Pose-Pipeline](Vision‐Pose‐Pipeline).

## PX4 parameter writes

In ROS 1 / MAVROS 1, you wrote PX4 parameters with `rosservice call /mavros/param/set ...`. **This service does not exist in MAVROS 2.x.** Trying it returns "service unavailable" and the parameter is unchanged.

The correct path is `/mavros/mavros/set` with type `mavros_msgs/ParamSetV2`:

```python
from mavros_msgs.srv import ParamSetV2
from rcl_interfaces.msg import ParameterValue, ParameterType

client = node.create_client(ParamSetV2, '/mavros/mavros/set')
client.wait_for_service(timeout_sec=5.0)

req = ParamSetV2.Request()
req.param_id = 'MPC_LAND_SPEED'

pval = ParameterValue()
pval.type = ParameterType.PARAMETER_DOUBLE
pval.double_value = 0.4
req.value = pval

future = client.call_async(req)
rclpy.spin_until_future_complete(node, future, timeout_sec=5.0)
print(future.result().success)   # True on success
```

Use `PARAMETER_INTEGER` (and `integer_value`) for int params, `PARAMETER_DOUBLE` for floats. PX4 differentiates int and float internally — wrong type fails silently.

### Reading PX4 params

`ros2 service call` for *reading* a single param is awkward. The proper way is the topic `/mavros/mavros/event` (`ParamEvent` messages) — MAVROS pulls the whole PX4 param list on startup, then publishes change events. You subscribe and filter by param ID.

`ros2 param get /mavros/mavros MPC_LAND_SPEED` does **not** read a PX4 parameter — it reads a ROS-level parameter on the MAVROS node. MAVROS does not mirror PX4 parameters into ROS parameters.

## Closed-loop topic `/mavros/local_position/pose`

You will see both `/mavros/local_position/pose` *and* `/mavros/mavros/pose` in `ros2 topic list`. They have the same content. Here is what is going on:

<img width="1773" height="887" alt="Image Jun 1, 2026 at 11_29_37 AM" src="https://github.com/user-attachments/assets/e8047422-13aa-4825-af49-23c6b699d15c" />


In other words, the plugin's own real output is the BEST_EFFORT topic. The plugin then subscribes to itself and republishes a RELIABLE copy under the ROS 1 legacy name. This is purely a backwards-compatibility hack for code that has not yet been ported. Prefer the canonical name in new code.

## Log markers in `/tmp/bumblebee.log`

Just before MAVROS starts, the baud detector writes one line (since 1.0.1), e.g.:

```
fcu_detect: flight controller found at /dev/ttyAMA0:115200
fcu_detect: flight controller talks at 921600 baud, not the configured 115200; using /dev/ttyAMA0:921600
fcu_detect: no MAVLink on /dev/ttyAMA0 at any tested rate (flight controller off?), using /dev/ttyAMA0:115200
```

When MAVROS comes up cleanly, you will see:

```
[mavros]: CON: Got HEARTBEAT, connected. FCU: PX4 Autopilot
[mavros.mavros]: IMU: Attitude quaternion IMU detected!
[mavros.mavros]: RC_CHANNELS message detected!
[mavros.mavros]: PR: start force pull
[mavros.mavros]: VER: autopilot version service timeout      ← expected at 115200
[mavros.mavros]: VER: command plugin service call failed     ← expected at 115200
```

Other normal noise:

| Log line | Meaning |
|---|---|
| `FCU: EVENT 11047904 with args ...` | PX4 EVENT MAVLink message, decoded partially by MAVROS. Usually a mode transition or capability advert. Ignore. |
| `CMD: Unexpected command 176, result 0` | A MAV_CMD that PX4 has not registered as a callback yet (often happens during the boot window). Retry. |
| `PR: param pulled OK` | Param table pull from PX4 completed. Usually around 30 s after boot. |

Things that are *not* normal:

| Log line | What it means |
|---|---|
| `CON: HEARTBEAT timeout` (repeated) | UART/USB to FCU is down — or PX4 was off when the baud was probed; with PX4 powered and the drone on the ground, restart `bumblebee.service` |
| `local_position: ... message timeout` | PX4 LOCAL_POSITION_NED message not arriving — EKF2 not converged, or `SET_MESSAGE_INTERVAL` not honoured |
| `vision_pose: rejecting outdated pose` | `vpe_fix` is publishing stale data — check ArUco visibility |
| `Cannot open device /dev/ttyAMA0` | UDEV or permissions issue — check `lb` is in the `dialout` group |

## Cheat sheet

| Task | Path |
|---|---|
| Topic naming | `/mavros/<state-ish>` for main node, `/mavros/mavros/<sensor-ish>` for plugin container |
| QoS for `/mavros/state` | RELIABLE + TRANSIENT_LOCAL |
| QoS for `/mavros/mavros/*pose*`, `*velocity*`, `*data*` | BEST_EFFORT (`SensorDataQoS()`) |
| Vision pose input topic | `/mavros/mavros/pose_cov` |
| Write a PX4 param | `/mavros/mavros/set` (`ParamSetV2`) |
| Arm/disarm | `/mavros/mavros/arming` (`CommandBool`) |
| Set flight mode | `/mavros/set_mode` (`SetMode`) |
| Generic MAVLink command | `/mavros/mavros/command` (`CommandLong`) |
| `tf.send` change | YAML only, runtime `ros2 param set` does **not** work |
| Baud rate | Auto-detected at start (`fcu_detect.py`, remembered in `~/.bumblebee/fcu_url`); at 115200 the `VER: timeout` lines are expected, harmless |
| Plugin allowlist | Add to YAML, restart `bumblebee.service` |

**Related**: [Simple Offboard](Simple‐Offboard) · [System Architecture](System‐Architecture) · [PX4 Parameters](PX4‐Parameters) · [TF Frames](TF‐Frames) · [ROS 2 Graph](ROS‐2‐Graph)

---

◀ **Previous**: [Simple Offboard](Simple‐Offboard) · **Up**: [Home](Home) · **Next**: [TF Frames](TF‐Frames) ▶

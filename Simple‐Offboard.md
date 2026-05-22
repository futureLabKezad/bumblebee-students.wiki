# simple_offboard (C++ flight core)

`simple_offboard` is the C++ node that owns the flight-control loop. Python flight scripts call its ROS 2 services (`/navigate`, `/land`, `/set_position`, …); it talks to MAVROS, publishes setpoints at 50 Hz, and broadcasts the body-frame TF.

Source: `~/ros2_ws/src/bumblebee/src/cpp/simple_offboard.cpp` (1138 lines). Note the path uses `src/cpp/`, **not** `src/` root — this matters when re-running `touch` for an incremental rebuild.

Binary: `~/ros2_ws/build/bumblebee/simple_offboard` (~6.2 MB). Installed via a symlink in `~/ros2_ws/install/bumblebee/lib/bumblebee/simple_offboard`.

Related:
- [System-Architecture](System-Architecture.md) — where this node sits in the stack
- [Launch-Pipeline § simple_offboard node](Launch-Pipeline.md#simple_offboard-node) — startup parameters and remappings
- [MAVROS-Integration](MAVROS-Integration.md) — why we remap so many topics
- [TF-Frames](TF-Frames.md) — `base_link`, `body`, `navigate_target`

## Origin and licence

```cpp
/*
 * Simplified copter control in OFFBOARD mode
 * Copyright (C) 2019 Copter Express Technologies
 * Migrated to ROS 2 (Jazzy)
 *
 * Distributed under MIT License
 * (available at https://opensource.org/licenses/MIT).
 */
```

Originally written as `simple_offboard` for the `clover` educational drone (Copter Express Technologies, ROS 1 Noetic). We ported it to ROS 2 Jazzy and adapted it for our hardware (Pi 5, MAVROS 2.14, two cameras, ATtiny I2C peripherals).

## Dependencies

```cpp
#include <rclcpp/rclcpp.hpp>
#include <tf2/utils.h>
#include <tf2/LinearMath/Quaternion.h>
#include <tf2_ros/buffer.h>
#include <tf2_ros/transform_listener.h>
#include <tf2_ros/transform_broadcaster.h>
#include <tf2_ros/static_transform_broadcaster.h>
#include <tf2_geometry_msgs/tf2_geometry_msgs.hpp>

#include <std_srvs/srv/trigger.hpp>
#include <geometry_msgs/msg/pose_stamped.hpp>
#include <geometry_msgs/msg/twist_stamped.hpp>
#include <geometry_msgs/msg/vector3_stamped.hpp>
#include <sensor_msgs/msg/nav_sat_fix.hpp>
#include <sensor_msgs/msg/battery_state.hpp>
#include <sensor_msgs/msg/range.hpp>

#include <mavros_msgs/srv/command_bool.hpp>
#include <mavros_msgs/srv/set_mode.hpp>
#include <mavros_msgs/msg/position_target.hpp>
#include <mavros_msgs/msg/attitude_target.hpp>
#include <mavros_msgs/msg/thrust.hpp>
#include <mavros_msgs/msg/state.hpp>
#include <mavros_msgs/msg/status_text.hpp>
#include <mavros_msgs/msg/manual_control.hpp>
#include <mavros_msgs/msg/altitude.hpp>

#include <bumblebee/srv/get_telemetry.hpp>
#include <bumblebee/srv/navigate.hpp>
#include <bumblebee/srv/navigate_global.hpp>
#include <bumblebee/srv/set_altitude.hpp>
#include <bumblebee/srv/set_yaw.hpp>
#include <bumblebee/srv/set_yaw_rate.hpp>
#include <bumblebee/srv/set_position.hpp>
#include <bumblebee/srv/set_velocity.hpp>
#include <bumblebee/srv/set_attitude.hpp>
#include <bumblebee/srv/set_rates.hpp>
#include <bumblebee/msg/state.hpp>

#include <GeographicLib/Geodesic.hpp>
```

`GeographicLib` is only used by `navigate_global` for lat/lon → metres conversion. Everything else is stock ROS 2 / MAVROS.

## Node parameters

Constructor defaults (some can be overridden via launch parameters):

| Member | Default | Meaning |
|---|---|---|
| `mavros_` | `"mavros"` | Sibling node name. Used to construct service client topic names. |
| `body_.child_frame_id` | `"body"` | Name of the yaw-only TF that `simple_offboard` broadcasts. |
| `target_.child_frame_id` | `"navigate_target"` | TF for the current `/navigate` setpoint. |
| `setpoint_.child_frame_id` | `"setpoint"` | TF for instantaneous setpoint (rarely used). |
| `terrain_.child_frame_id` | `"terrain"` | Terrain frame for range-based modes. |
| `terrain_frame_mode_` | `"altitude"` (overridden in launch to `"range"`) | How terrain frame is computed. |
| `auto_release_` | `true` | Auto-disarm after landing completes. |
| `land_only_in_offboard_` | `true` | `/land` is rejected unless current mode is `OFFBOARD`. |
| `nav_from_sp_` | `true` | `/navigate` starts trajectory from the last setpoint, not the current pose. |
| `check_kill_switch_` | `true` | Refuse to enter OFFBOARD if the PX4 kill switch is engaged. |
| `default_speed_` | `0.5` m/s | Speed used when `/navigate` is called with `speed=0`. |
| `arming_timeout` | `15.0` s (overridden in launch) | How long to wait for the `arming(true)` future before giving up. |
| `state_timeout_` | `3.0` s | `/mavros/state` must be fresher than this; otherwise services return `connection lost`. |

## Threading model

This is the single most important section of this page. Misconfiguring callback groups will cause `/navigate auto_arm=true` to deadlock with no log message.

```cpp
auto exec = std::make_shared<rclcpp::executors::MultiThreadedExecutor>(
    rclcpp::ExecutorOptions(), /*num_threads=*/2);
exec->add_node(node);
exec->spin();
```

We use a `MultiThreadedExecutor` with **two** OS threads, and **two** `MutuallyExclusive` callback groups:

| Group | Members | Why it lives there |
|---|---|---|
| `cb_grp_srvs_` | Service **servers**: `/navigate`, `/land`, `/get_telemetry`, `/set_position`, `/set_velocity`, `/set_attitude`, `/set_rates`, `/set_yaw`, `/set_yaw_rate`, `/set_altitude`, `/navigate_global`, `/release` | Service handlers can block during `offboardAndArm()` while waiting on `future.wait_for()`. Putting them in a MutuallyExclusive group means a second concurrent `/navigate` is queued, not interleaved. |
| `cb_grp_concurrent_` | Subscriptions (`/mavros/state`, pose, velocity), the 50 Hz setpoint timer, **and service clients** (`arming_`, `set_mode_`) | These run on the *other* thread while a service handler is blocked, so callbacks (incoming pose, MAVROS responses) keep arriving. |

### Why service clients MUST be in `cb_grp_concurrent_`

This is the critical rule. When `/navigate` is handled:

1. Handler runs on thread A (in `cb_grp_srvs_`).
2. Handler calls `set_mode_->async_send_request(req)` → gets a `future`.
3. Handler calls `future.wait_for(5s)` — thread A is now blocked.
4. MAVROS publishes the service response. **The response is delivered as a callback on the executor.**
5. If the service client lives in `cb_grp_srvs_` (the same MutuallyExclusive group as the handler), the executor cannot run the response callback — thread A is blocked, thread B doesn't own the group. → `future` never resolves → 5 s timeout → `set_mode("OFFBOARD")` "fails" → `/navigate` returns error. **No log mentions a deadlock.**
6. If the service client lives in `cb_grp_concurrent_`, thread B handles the response, the future resolves immediately, the handler unblocks, arming proceeds.

The symptom of the misconfigured version is that `/navigate auto_arm=true` always returns success on the *second* call but never on the first. This bug appeared in our port more than once. Fix:

```cpp
arming_ = create_client<mavros_msgs::srv::CommandBool>(
    "/mavros/cmd/arming",                  // remapped to /mavros/mavros/arming
    rclcpp::ServicesQoS(),
    cb_grp_concurrent_);                   // ← MUST be here, not cb_grp_srvs_

set_mode_ = create_client<mavros_msgs::srv::SetMode>(
    "/mavros/set_mode",
    rclcpp::ServicesQoS(),
    cb_grp_concurrent_);
```

## Subscriptions with custom QoS

```cpp
state_sub_ = create_subscription<mavros_msgs::msg::State>(
    "/mavros/state",
    rclcpp::QoS(1).reliable().transient_local(),
    [this](mavros_msgs::msg::State::SharedPtr msg) { state_ = *msg; },
    sub_opts_with_concurrent_group);

pose_sub_ = create_subscription<geometry_msgs::msg::PoseStamped>(
    "/mavros/local_position/pose",      // remapped → /mavros/mavros/pose
    rclcpp::SensorDataQoS(),            // BEST_EFFORT depth 5
    [this](geometry_msgs::msg::PoseStamped::SharedPtr msg) { pose_ = *msg; },
    sub_opts_with_concurrent_group);

velocity_sub_ = create_subscription<geometry_msgs::msg::TwistStamped>(
    "/mavros/local_position/velocity_body",  // remapped → /mavros/mavros/velocity_body
    rclcpp::SensorDataQoS(),
    ...);
```

Three things to notice:

1. `/mavros/state` requires **RELIABLE + TRANSIENT_LOCAL** (`QoS(1).reliable().transient_local()`). Anything else gets zero messages.
2. Pose and velocity are **BEST_EFFORT** — `rclcpp::SensorDataQoS()` constructs the right profile. A default RELIABLE subscription gets nothing.
3. All subscriptions are placed in `cb_grp_concurrent_` via `SubscriptionOptions` so the callbacks run on thread B even while a service handler is running on thread A.

See [MAVROS-Integration § QoS](MAVROS-Integration.md#qos-rules-you-cannot-ignore) for the underlying MAVROS rules.

## Publishers

```cpp
target_pub_   = create_publisher<mavros_msgs::msg::PositionTarget>(
    "/mavros/setpoint_raw/local", 1);
attitude_pub_ = create_publisher<mavros_msgs::msg::AttitudeTarget>(
    "/mavros/setpoint_raw/attitude", 1);
state_pub_    = create_publisher<bumblebee::msg::State>("state", 1);
```

`PositionTarget` on `/mavros/setpoint_raw/local` results in MAVROS sending the `SET_POSITION_TARGET_LOCAL_NED` MAVLink message to PX4. This is the "everything in one message" setpoint format — frame, type-mask, position, velocity, acceleration, yaw, yaw-rate. The type-mask bits decide which fields PX4 should honour.

`AttitudeTarget` similarly results in `SET_ATTITUDE_TARGET`.

`bumblebee/msg/State` (our own type) is a high-level status snapshot published at 50 Hz alongside setpoints — useful for the web UI.

## Setpoint timer (50 Hz)

```cpp
setpoint_timer_ = create_wall_timer(
    std::chrono::milliseconds(20),
    std::bind(&SimpleOffboard::publishSetpoint, this),
    cb_grp_concurrent_);
```

PX4 requires this stream. **If publication of setpoints drops for more than ~0.5 s, PX4 falls out of OFFBOARD into `HOLD` or `LAND`.** That is the protective behaviour built into PX4, and we must not block this timer.

Inside the timer, the active setpoint type is chosen:

```cpp
enum setpoint_type_t {
    NONE, NAVIGATE, NAVIGATE_GLOBAL,
    POSITION, VELOCITY, ATTITUDE, RATES,
    _ALTITUDE, _YAW, _YAW_RATE,
};
enum yaw_type_t { YAW, YAW_RATE, TOWARDS };
```

Pseudocode:

```cpp
void publishSetpoint() {
    auto now = this->now();
    switch (setpoint_type_) {
        case NAVIGATE: {
            // Linear interpolation from start_pose_ to target_, at speed_
            auto progress = std::min(1.0, (now - start_time_).seconds() * speed_ / dist_);
            auto interp = lerp(start_pose_, target_, progress);
            publishPositionTarget(interp.position, interp.yaw);
            broadcastTF(map_to_navigate_target_, target_);
            break;
        }
        case POSITION:
            publishPositionTarget(target_.position, target_.yaw);
            break;
        case VELOCITY:
            publishPositionTarget_VelocityOnly(velocity_target_);
            break;
        case ATTITUDE:
            publishAttitudeTarget(attitude_target_);
            break;
        ...
        case NONE:
            return;  // do not publish — PX4 will fall out of OFFBOARD
    }
    // Always broadcast base_link → body (yaw-only)
    broadcastBodyTF();
    // Publish bumblebee/State snapshot
    publishState();
}
```

## TF broadcaster

Two broadcasters:

| Broadcaster | Frames published | Rate |
|---|---|---|
| `tf_broadcaster_` (dynamic) | `base_link → body` (yaw-only), `map → navigate_target` (when nav active) | 50 Hz (in the setpoint timer) |
| `static_tf_broadcaster_` | one-shot frames if/when needed | once |

### Why `Time(0, 0, RCL_ROS_TIME)` for lookupTransform

```cpp
auto tf = tf_buffer_.lookupTransform(
    target_frame, source_frame,
    rclcpp::Time(0, 0, RCL_ROS_TIME),    // ← time=0 means "latest available"
    std::chrono::milliseconds(50));      // ← timeout for buffering, not for the lookup itself
```

If you call `lookupTransform(..., this->now())`, TF2 attempts to extrapolate the chain at "right now". MAVROS publishes pose with a 3–5 ms delay vs. its sample stamp, so "right now" is always slightly in the future of the most recent data — and TF2 refuses to extrapolate into the future. You get:

```
tf2::ExtrapolationException: Lookup would require extrapolation into the future.
```

`Time(0, 0, RCL_ROS_TIME)` is the canonical way to say "give me the most recent transform you have, do not extrapolate". Use it in *every* `lookupTransform` in this codebase. The same rule applies in Python (`tf2_ros.Buffer.lookup_transform(target, source, Time())`).

See [TF-Frames § lookup rule](TF-Frames.md#why-time000rcl_ros_time-for-lookups).

## Service clients

```cpp
arming_   = create_client<mavros_msgs::srv::CommandBool>(
    "/mavros/cmd/arming",                  // remap → /mavros/mavros/arming
    rclcpp::ServicesQoS(),
    cb_grp_concurrent_);
set_mode_ = create_client<mavros_msgs::srv::SetMode>(
    "/mavros/set_mode",
    rclcpp::ServicesQoS(),
    cb_grp_concurrent_);
```

Both are used by `offboardAndArm()`, the private helper that puts the FCU into OFFBOARD and arms:

```cpp
bool offboardAndArm() {
    // 1) Switch to OFFBOARD (5 s timeout)
    auto mode_req = std::make_shared<SetMode::Request>();
    mode_req->custom_mode = "OFFBOARD";
    auto mode_future = set_mode_->async_send_request(mode_req);
    if (mode_future.wait_for(5s) != std::future_status::ready ||
        !mode_future.get()->mode_sent) {
        return false;
    }

    // 2) Arm (15 s timeout — arming on PX4 typically takes ~9 s)
    auto arm_req = std::make_shared<CommandBool::Request>();
    arm_req->value = true;
    auto arm_future = arming_->async_send_request(arm_req);
    if (arm_future.wait_for(15s) != std::future_status::ready ||
        !arm_future.get()->success) {
        return false;
    }
    return true;
}
```

The 15 s arming timeout exists because PX4 prearm checks take time — battery voltage, calibration, EKF settled, GPS lock if required, etc. Empirically ~9 s on our hardware. 15 s gives margin.

## `/navigate` behaviour, step by step

```
1.  lookupTransform(frame_id, "map", Time(0,0))
       → convert request from frame_id (default "map") into map coordinates
2.  Decide start point:
       if nav_from_sp_  →  use last published setpoint as start
       else             →  use current pose_ as start
3.  Compute trajectory:
       dist  = |target - start|
       speed = request.speed if request.speed > 0 else default_speed_
       time_to_arrive = dist / speed
4.  If request.auto_arm and state_.mode != "OFFBOARD":
       offboardAndArm()   # blocks up to 5 + 15 = 20 s
       if it fails → return error
5.  setpoint_type_ = NAVIGATE
6.  Return Response{success: true} immediately
```

The service does not block until arrival — that's `drone.navigate_wait()` on the Python side. See [drone.py API](https://github.com/) (covered separately).

## `/land` behaviour

```cpp
auto land_handler = [&](const Trigger::Request, Trigger::Response resp) {
    if (land_only_in_offboard_ && state_.mode != "OFFBOARD") {
        resp.success = false;
        resp.message = "/land refused: PX4 mode is " + state_.mode + " (need OFFBOARD)";
        return;
    }
    auto req = std::make_shared<SetMode::Request>();
    req->custom_mode = "AUTO.LAND";
    auto fut = set_mode_->async_send_request(req);
    if (fut.wait_for(5s) != std::future_status::ready) {
        resp.success = false;
        return;
    }
    resp.success = fut.get()->mode_sent;

    if (auto_release_ && resp.success) {
        waitUntilDisarmed(15s);   // poll state_.armed
        setpoint_type_ = NONE;     // stop the setpoint stream
    }
};
```

A nuance: `drone.safe_land()` on the Python side calls `drone.set_param("MPC_LAND_SPEED", 0.4)` *before* `/land`. PX4 default `MPC_LAND_SPEED` is 1.5 m/s — too fast for the educational drone. 0.4 m/s gives students time to react.

## Build on the drone

The C++ build does **not** cross-compile from a workstation. It runs on the Pi 5 itself.

```bash
ssh lb@<drone-ip>
cd ~/ros2_ws
source /opt/ros/jazzy/setup.bash

# Force recompile after source change (otherwise ccache may skip it):
touch build/bumblebee/CMakeFiles/simple_offboard.dir/src/cpp/simple_offboard.cpp.o

colcon build --packages-select bumblebee --cmake-args -DCMAKE_BUILD_TYPE=Release
```

Build takes ~10 minutes on a Pi 5 (single C++ TU, heavy template expansion from rclcpp and tf2). After success:

```
install/bumblebee/lib/bumblebee/simple_offboard
    ↳ symlink → build/bumblebee/simple_offboard
```

Restart the stack to pick up the new binary:

```bash
echo lb | sudo -S systemctl restart bumblebee
tail -F /tmp/bumblebee.log
```

`CMakeLists.txt` (in `~/ros2_ws/src/bumblebee/`) references `src/cpp/simple_offboard.cpp`:

```cmake
add_executable(simple_offboard src/cpp/simple_offboard.cpp)
ament_target_dependencies(simple_offboard
    rclcpp tf2 tf2_ros tf2_geometry_msgs
    std_srvs geometry_msgs sensor_msgs
    mavros_msgs bumblebee)
target_link_libraries(simple_offboard ${GeographicLib_LIBRARIES})
```

## How to inspect at runtime

```bash
# Is the node up?
ros2 node info /simple_offboard

# What services does it offer?
ros2 service list | grep -E '(navigate|land|set_|get_telemetry)'

# Call /get_telemetry
ros2 service call /get_telemetry bumblebee/srv/GetTelemetry "{frame_id: 'map'}"

# Watch the setpoint stream
ros2 topic hz /mavros/setpoint_raw/local

# Watch the body TF being broadcast
ros2 run tf2_ros tf2_echo base_link body

# Watch the State publisher (high-level snapshot)
ros2 topic echo /state --once
```

## Common bugs and their signatures

| Symptom | Likely cause |
|---|---|
| `/navigate auto_arm=true` always times out at 15 s | Service clients in wrong callback group (see [Threading model](#threading-model)) |
| `/navigate` returns success but drone does not move | `setpoint_raw/local` topic not connected to MAVROS — check remappings |
| Drone falls out of OFFBOARD into HOLD ~0.5 s after takeoff | Setpoint timer blocked. Check that `cb_grp_concurrent_` is healthy and not piled up on a slow callback. |
| TF lookup throws `extrapolation into the future` | Using `this->now()` instead of `Time(0,0,RCL_ROS_TIME)` |
| `/land` returns "refused: mode is …" | `land_only_in_offboard_ = true` and PX4 is in POSCTL/STABILIZED. Either switch to OFFBOARD first or change parameter. |
| No pose data (`pose_.header.stamp == 0`) | Subscribed with default QoS instead of `SensorDataQoS()` — silent zero-callbacks |
| No state data (mode stays empty string) | Subscribed without `transient_local` |
| Arming returns success but disarms 1 s later | PX4 prearm check fails after acceptance — check `/mavros/statustext/recv` and PX4 console |


---

**See also**: [Home](Home.md) · [Repository on GitHub](https://github.com/futureLabKezad/bumblebee-students)

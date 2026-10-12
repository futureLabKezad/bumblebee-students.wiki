# ROS 2 and Python

You can fly Bumblebee for weeks without touching raw `rclpy`. The `drone` module hides all the ROS 2 plumbing behind functions like `drone.takeoff()` and `drone.fly_to()`. Eventually you will want to read a topic that `drone.py` does not expose, write a custom node, or debug why a subscription returns no data. This chapter covers exactly the parts of ROS 2 Jazzy you need to do that on Bumblebee.

## The four primitives

| Concept | One-line definition | Example on Bumblebee |
|---|---|---|
| **Node** | A process (or a class running inside a process) that talks ROS 2. | `/simple_offboard`, `/mavros`, `/aruco_detect` |
| **Topic** | A named, typed, asynchronous stream (publish / subscribe). | `/mavros/mavros/pose` (PoseStamped @ ~50 Hz) |
| **Service** | A named, typed, synchronous request/response call. | `/navigate`, `/get_telemetry`, `/mavros/mavros/arming` |
| **Parameter** | A typed key/value on a node, read/written via service. | `/mavros/mavros tf.send`, `/simple_offboard default_speed` |

A node can be a publisher, a subscriber, a service server, a service client, or all of the above. The `flight` node that `drone.py` creates is a service **client** — it calls services hosted by `simple_offboard` and MAVROS.

## The rclpy import pattern

Every Python node on Bumblebee follows the same skeleton:

```python
import rclpy
from rclpy.node import Node

class MyNode(Node):
    def __init__(self):
        super().__init__('my_node')          # name shown in `ros2 node list`
        # publishers, subscribers, services go here

def main():
    rclpy.init()
    node = MyNode()
    try:
        rclpy.spin(node)                     # blocking event loop
    except KeyboardInterrupt:
        pass
    node.destroy_node()
    rclpy.shutdown()

if __name__ == '__main__':
    main()
```

You can see this exact pattern in `~/ros2_ws/src/bumblebee/examples/subscriber.py`, in `~/ros2_ws/src/bumblebee/scripts/wheel_rc.py`, and inside `drone.py` itself (where the node is named `flight`).

## QoS — silent no-data is almost always QoS

ROS 2 publishers and subscribers must agree on **Quality of Service** policies. If they disagree, no data flows and **no error is printed**. This is the single most common source of confusion on Bumblebee.

The three policies that matter:

| Policy | Values | What it controls |
|---|---|---|
| Reliability | `RELIABLE` / `BEST_EFFORT` | Re-transmit dropped packets or accept loss. |
| Durability | `VOLATILE` / `TRANSIENT_LOCAL` | Whether a late subscriber gets the last published value. |
| History / depth | `KEEP_LAST(n)` / `KEEP_ALL` | Size of the local queue. |

The Bumblebee stack has three QoS profiles you must match exactly:

| Topic | Required subscriber QoS | rclpy expression |
|---|---|---|
| `/mavros/state` | `RELIABLE` + **`TRANSIENT_LOCAL`** | `QoSProfile(reliability=RELIABLE, durability=TRANSIENT_LOCAL, depth=1)` |
| `/mavros/mavros/pose` | `BEST_EFFORT` + `VOLATILE` | `rclpy.qos.qos_profile_sensor_data` |
| `/mavros/mavros/velocity_body` | `BEST_EFFORT` + `VOLATILE` | `rclpy.qos.qos_profile_sensor_data` |

`/mavros/state` is published at 1 Hz with **TRANSIENT_LOCAL** durability — when you subscribe late, you receive the last value. If you subscribe with plain `RELIABLE` (the rclpy default), the QoS endpoints are incompatible and you receive nothing.

Sensor topics (`pose`, `velocity_body`, IMU) publish at 50 Hz with **BEST_EFFORT**. Subscribing with `RELIABLE` is also incompatible — you get nothing.

Example of a correct subscription to `/mavros/state`:

```python
from rclpy.qos import QoSProfile, ReliabilityPolicy, DurabilityPolicy
from mavros_msgs.msg import State

qos = QoSProfile(
    reliability=ReliabilityPolicy.RELIABLE,
    durability=DurabilityPolicy.TRANSIENT_LOCAL,
    depth=1,
)
self.create_subscription(State, '/mavros/state', self.state_cb, qos)
```

And to `/mavros/mavros/pose`:

```python
from rclpy.qos import qos_profile_sensor_data
from geometry_msgs.msg import PoseStamped

self.create_subscription(PoseStamped, '/mavros/mavros/pose',
                         self.pose_cb, qos_profile_sensor_data)
```

## Services from inside callbacks deadlock

This is the second most common pitfall on Bumblebee.

A node with a single-threaded executor (`rclpy.spin(node)`) runs **one callback at a time**. If your callback for `/aruco_detect/markers` synchronously calls `/get_telemetry` and waits for the result, the spinner is busy in the callback and cannot deliver the response — the future never resolves. The drone freezes.

Two safe patterns:

**Pattern A — `call_async` + `MultiThreadedExecutor`:**

```python
from rclpy.executors import MultiThreadedExecutor
from rclpy.callback_groups import ReentrantCallbackGroup

class MyNode(Node):
    def __init__(self):
        super().__init__('my_node')
        self.cb_group = ReentrantCallbackGroup()
        self.client = self.create_client(GetTelemetry, '/get_telemetry',
                                         callback_group=self.cb_group)

def main():
    rclpy.init()
    node = MyNode()
    exec = MultiThreadedExecutor(num_threads=2)
    exec.add_node(node)
    exec.spin()
```

This is the pattern `drone.py` uses — see `_init()` in `~/ros2_ws/src/bumblebee/examples/drone.py` lines 294-325. The C++ flight core `simple_offboard` uses the same pattern with two callback groups, documented in [Simple Offboard](Simple‐Offboard).

**Pattern B — call from `main()`, not from a callback:**

If your script is a top-level flight script (like the ones in `examples/`), just call services from the main flow. That is what `drone.takeoff()`, `drone.fly_to()` etc. do — they block on the main thread while a background spin thread services the responses. You never run into the deadlock because you are never inside a callback.

## TF2 — always use `Time(0, 0, RCL_ROS_TIME)`

When you look up a transform between frames (for example `map → body`) you must specify a timestamp. The intuitive choice — `self.get_clock().now()` — is **wrong** on Bumblebee. TF2 cannot extrapolate into the future, and MAVROS publishes `map → base_link` with a 3-5 ms delay relative to wall time. You get `"extrapolation into the future"` errors that pollute the log.

Always pass `rclpy.time.Time()` (which is `Time(0, 0, RCL_ROS_TIME)` — meaning "the latest available"):

```python
from rclpy.time import Time
import tf2_ros

try:
    tf = self.tf_buffer.lookup_transform(
        'map', 'body', Time(),                # latest available
        timeout=rclpy.duration.Duration(seconds=0.05))
except tf2_ros.TransformException as e:
    self.get_logger().warn('TF lookup failed: %s' % e)
```

The C++ flight core uses the same trick — `rclcpp::Time(0, 0, RCL_ROS_TIME)`. See [Simple Offboard](Simple‐Offboard) and [TF Frames](TF‐Frames).

## Bash one-liners for inspection

You will run these constantly while debugging. Source ROS 2 first:

```bash
source /opt/ros/jazzy/setup.bash
```

Over SSH on the drone the drone's own `ROS_DOMAIN_ID` is already set for you. On a laptop on the same Wi-Fi, also run `export ROS_DOMAIN_ID=<n>` with that drone's number: since 1.0.1 every drone has its own domain (1..101), found in `/etc/bumblebee/ros.env` on the drone, in the Bonjour TXT record `ros_domain`, and in the report of `drone/tools/check_drone.sh` (run on the drone). Without it the laptop sees none of the drone's topics. See [Visualization (rviz, rqt)](Visualization‐rviz‐rqt).

| Command | Purpose |
|---|---|
| `ros2 node list` | All currently running nodes. |
| `ros2 node info /simple_offboard` | Publishers, subscribers, services, parameters of one node. |
| `ros2 topic list` | All active topics. |
| `ros2 topic list -t` | Topics annotated with message types. |
| `ros2 topic echo /mavros/state` | Stream messages from a topic. `Ctrl+C` to stop. |
| `ros2 topic echo --qos-reliability best_effort /mavros/mavros/pose` | Echo a BEST_EFFORT topic (the default reliability flag is `reliable`, which yields silence). |
| `ros2 topic hz /main_camera/image_raw` | Measure publish rate. Should print ~10 Hz. |
| `ros2 topic info -v /mavros/state` | Show publisher QoS — useful for matching. |
| `ros2 service list` | All advertised services. |
| `ros2 service call /get_telemetry bumblebee/srv/GetTelemetry "{frame_id: 'map'}"` | One-shot service call from the shell. |
| `ros2 param list /mavros/mavros` | Parameters on a node. |
| `ros2 param get /mavros/mavros tf.send` | Read one parameter. |
| `ros2 param set /simple_offboard default_speed 0.8` | Write a parameter at run time. |
| `ros2 interface show bumblebee/srv/Navigate` | Inspect a service definition. |

## Where ROS 2 lives on the drone

| Path | Contents |
|---|---|
| `/opt/ros/jazzy/` | ROS 2 Jazzy install. `source /opt/ros/jazzy/setup.bash` makes it active. |
| `~/ros2_ws/src/bumblebee/` | Project source tree. |
| `~/ros2_ws/build/bumblebee/` | colcon build artefacts. |
| `~/ros2_ws/install/bumblebee/` | Installed copies of scripts and the C++ binary. |
| `/tmp/bumblebee.log` | Runtime log from `bumblebee.service`. |
| `~/.ros/log/` | Per-node rotating logs. |

## Common Errors

| Symptom | Cause | Fix |
|---|---|---|
| `ros2 topic echo /mavros/mavros/pose` shows nothing | Default echo QoS is `RELIABLE`. The publisher is `BEST_EFFORT`. | `ros2 topic echo --qos-reliability best_effort /mavros/mavros/pose` |
| `Subscription created but `cb` never called` | Wrong QoS — see the table above. | Use `qos_profile_sensor_data` for pose/velocity, `TRANSIENT_LOCAL` for `/mavros/state`. |
| `extrapolation into the future` repeated in log | TF lookup with `now()` instead of `Time()`. | Pass `rclpy.time.Time()` (zero) — "latest available". |
| `Service call hangs forever` | Synchronous service call from inside another callback on a single-threaded executor. | Use `MultiThreadedExecutor` with `ReentrantCallbackGroup`, or call from outside callbacks. |
| `ros2: command not found` | ROS 2 environment not sourced in your shell. | `source /opt/ros/jazzy/setup.bash` |
| `Package 'bumblebee' not found` | `~/ros2_ws/install/setup.bash` not sourced. | `source ~/ros2_ws/install/setup.bash` after the system one. |
| `more than one node found with name` | MAVROS 2.x plugins reuse the `/mavros/mavros` name across ~11 plugin instances. | Cosmetic. See [MAVROS Integration](MAVROS‐Integration). |
| `Parameter set rejected` on `/mavros/mavros` | MAVROS intercepts `SetParameters` and forwards to PX4. Some params are read-only. | Use `ros2 service call /mavros/mavros/set mavros_msgs/srv/ParamSetV2 ...` or edit `/home/lb/mavros_params.yaml`. See [PX4 Parameters](PX4‐Parameters). |

## Next

- [Drone Py API](Drone‐Py‐API) — the public surface of the library.
- [Motion Control](Motion‐Control) — how to drive the drone with the API.
- [ROS 2 Graph](ROS‐2‐Graph) — full topic / service map on Bumblebee.
- [Simple Offboard](Simple‐Offboard) — the C++ flight core, for when you want to know what `navigate` actually does.

**Related**: [Programming Introduction](Programming‐Introduction) · [Drone Py API](Drone‐Py‐API) · [ROS 2 Graph](ROS‐2‐Graph) · [MAVROS Integration](MAVROS‐Integration) · [Glossary](Glossary)

---

◀ **Previous**: [Programming Introduction](Programming‐Introduction) · **Up**: [Home](Home) · **Next**: [Drone Py API](Drone‐Py‐API) ▶

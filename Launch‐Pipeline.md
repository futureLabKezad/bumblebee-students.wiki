# Launch Pipeline

Everything starts from one file. When systemd brings up the drone, it runs `start_bumblebee.sh`, which runs `ros2 launch bumblebee bumblebee.launch.py`. That launch file owns the entire process tree.

This page walks through that launch file end to end: every argument, every node, every timer, and the reasoning behind the parts that look strange.

**File** (authoritative copy on the drone): `~/ros2_ws/src/bumblebee/launch/bumblebee.launch.py`
**Installed copy** (kept in sync; `diff` is empty): `~/ros2_ws/install/bumblebee/share/bumblebee/launch/bumblebee.launch.py`
**Length**: 346 lines.

Related:
- [System-Architecture](System-Architecture.md) — high-level picture
- [ROS-2-Graph](ROS-2-Graph.md) — what the running graph looks like
- [Simple-Offboard](Simple-Offboard.md) — the C++ node started below
- [MAVROS-Integration](MAVROS-Integration.md) — the MAVROS YAML referenced below

## Launch arguments

The file declares 13 launch arguments with `DeclareLaunchArgument`. Most are leftovers from the ROS 1 Clover launch script that have not been wired up yet (or have been replaced by systemd units).

| Argument | Default | Wired up? | Notes |
|---|---|---|---|
| `fcu_conn` | `uart` | partially | Used as documentation; actual connection comes from `mavros_params.yaml` (`fcu_url: /dev/ttyAMA0:115200`). |
| `fcu_ip` | `127.0.0.1` | no | Reserved for SITL configurations; not consumed by any node. |
| `fcu_sys_id` | `1` | yes | Passed to MAVROS as `target_system_id` parameter. |
| `gcs_bridge` | `tcp` | no | Documentation only; GCS connection is fixed via `gcs_url: tcp-l://0.0.0.0:5760` in YAML. |
| `web_video_server` | `true` | yes | Controls `ros_mjpeg_server.py` startup. |
| `rosbridge` | `true` | yes | Controls `rosbridge_websocket` + `tf2_web_republisher`. |
| `main_camera` | `true` | no | Declared but `IfCondition` not attached; the main_camera node always starts. |
| `optical_flow` | `false` | yes | Wraps the `optical_flow_node` in `IfCondition`. Off by default since ArUco VPE replaced OF. |
| `aruco` | `true` | yes | Wraps the `aruco.launch.py` include. |
| `rangefinder_vl53l1x` | `false` | no | Declared but unused. Hardware is not installed on drone .3. |
| `led` | `false` | no | LED daemon runs out of systemd as a separate service. |
| `blocks` | `false` | no | Reserved for the Blockly programming interface, not used at runtime. |
| `rc` | `false` | **dead flag** | `servo_rc` and `wheel_rc` start unconditionally via `TimerAction` regardless of this flag. See [Known-Issues](Known-Issues.md). |
| `force_init` | `true` | yes | Forwarded to `aruco.launch.py`. |
| `simulator` | `false` | no | Reserved for Gazebo SITL flow, kept in [bumblebee_sim/](https://github.com/) tree. |

The full file is 346 lines, of which roughly 35 are argument boilerplate.

## Startup timeline

```
t=0 s   ──┬── mavros_node                              (respawn=true)
         ├── simple_offboard                           (C++ flight core)
         ├── qos_relay                                 (best_effort → reliable)
         ├── main_camera                               (v4l2 + libcamera shim)
         ├── main_camera_fix                           (YUYV → RGB, 10 Hz)
         ├── main_camera_frame   (static TF)
         ├── second_camera_frame (static TF)
         ├── camera_markers                            (C++ overlay)
         ├── web_video_server (ros_mjpeg_server)       (:8080)
         ├── rosbridge_launch                          (:9090)
         ├── tf2_web_republisher
         ├── set_params                                (PX4 param loader, exits quickly)
         ├── bumblebee_unified_controller              (manual-mode bridge)
         ├── sys_metrics                               (:8888)
         └── wheel_init  (one-shot)                    (I2C neutral pulse to ATtiny)

t=8 s   ──┬── second_camera                            (delayed so main claims ISP)
         └── second_camera_fix

t=15 s  ──┬── aruco_launch  (aruco_detect + vpe_fix)
         └── optical_flow                              (only if optical_flow=true)

t=25 s  ──┬── servo_rc                                 (RC CH9 → I2C 0x30)
         └── wheel_rc                                  (RC CH7 → I2C 0x30)
```

**Why these timers**:

| Delay | Reason |
|---|---|
| `+8 s` second camera | Letting `main_camera` fully open and claim PiSP ISP buffers first. Starting both at once causes one of them to lose the V4L2 race and respawn-loop. |
| `+15 s` ArUco + OF | These nodes subscribe to `/main_camera/image_raw`, which only exists after `camera_fix.py` is publishing. Without the delay, ArUco starts, fails its image-transport handshake, and respawns. |
| `+25 s` RC nodes | `servo_rc.py` and `wheel_rc.py` subscribe to MAVROS RC topics. MAVROS itself needs ~20 s after launch to receive the first `RC_CHANNELS` MAVLink message and start publishing. |

Order matters: timers are stacked, not sequential. The clock starts when `LaunchDescription` is processed. By `t=25`, the stack should be fully populated.

## MAVROS node

```python
mavros_node = Node(
    package='mavros', executable='mavros_node', name='mavros',
    output='screen',
    respawn=True, respawn_delay=5.0,
    parameters=[
        '/home/lb/mavros_params.yaml',
        {'target_system_id': fcu_sys_id},
    ],
)
```

`respawn=True` means if MAVROS dies (FCU went offline, USB-serial dropped) the systemd-launched process supervisor restarts it after 5 s. The configuration lives in the external YAML at `/home/lb/mavros_params.yaml` — see [MAVROS-Integration § configuration](MAVROS-Integration.md#configuration).

## simple_offboard node

```python
simple_offboard = Node(
    package='bumblebee', executable='simple_offboard', name='simple_offboard',
    parameters=[{
        'reference_frames.main_camera_optical': 'map',
        'terrain_frame_mode': 'range',
        'arming_timeout': 15.0,
    }],
    remappings=[
        ('/mavros/local_position/pose',          '/mavros/mavros/pose'),
        ('/mavros/local_position/velocity_body', '/mavros/mavros/velocity_body'),
        ('/mavros/cmd/arming',                   '/mavros/mavros/arming'),
        ('/mavros/setpoint_position/local',      '/mavros/mavros/local'),
        ('/mavros/setpoint_attitude/cmd_vel',    '/mavros/mavros/cmd_vel'),
        ('/mavros/setpoint_attitude/thrust',     '/mavros/mavros/thrust'),
    ],
)
```

### The six remappings — why they are critical

The `simple_offboard.cpp` source was written for ROS 1 / MAVROS 1 topic names: `/mavros/local_position/pose`, `/mavros/cmd/arming`, etc. MAVROS 2.x publishes the *same data* under different topic names: `/mavros/mavros/pose`, `/mavros/mavros/arming`, etc.

Rather than rewrite the C++ source, we remap the legacy names at launch:

| Source-code topic (`simple_offboard.cpp`) | Actual MAVROS 2.x topic |
|---|---|
| `/mavros/local_position/pose` | `/mavros/mavros/pose` |
| `/mavros/local_position/velocity_body` | `/mavros/mavros/velocity_body` |
| `/mavros/cmd/arming` | `/mavros/mavros/arming` |
| `/mavros/setpoint_position/local` | `/mavros/mavros/local` |
| `/mavros/setpoint_attitude/cmd_vel` | `/mavros/mavros/cmd_vel` |
| `/mavros/setpoint_attitude/thrust` | `/mavros/mavros/thrust` |

Drop *any* of these and `simple_offboard` reports zero subscribers / zero callbacks for the corresponding topic. Pose subscription drops are silent — the node thinks it has no telemetry and refuses to arm. See [MAVROS-Integration § The two-node split](MAVROS-Integration.md#the-two-node-split) for why MAVROS 2 uses these names.

## libcamera shim

The Raspberry Pi 5 ISP (PiSP) is incompatible with the mainline kernel's V4L2 implementation — frames come out with a 5-row tile artifact and broken buffer strides. The fix is to preload the userspace **libcamera RPi fork v0.7.0** which knows how to drive PiSP through `/dev/video*` correctly.

Every camera node gets this environment block:

```python
_LIBCAM = '/home/lb/libcamera/build'
_libcam_extra_env = {
    'LD_PRELOAD': _LIBCAM + '/src/v4l2/v4l2-compat.so',
    'LD_LIBRARY_PATH': [
        _LIBCAM + '/src/libcamera:',
        _LIBCAM + '/src/libcamera/base:',
        _LIBCAM + '/subprojects/libpisp/src:',
        EnvironmentVariable('LD_LIBRARY_PATH', default_value=''),
    ],
    'LIBCAMERA_IPA_MODULE_PATH': _LIBCAM + '/src/ipa/rpi/pisp',
}
```

How the shim works:

1. `LD_PRELOAD` injects `v4l2-compat.so` from the RPi libcamera build *before* the kernel's V4L2 ioctls are resolved.
2. The shim intercepts V4L2 calls, translates them into libcamera calls, and uses the PiSP IPA module to format frames correctly.
3. The application (`v4l2_camera_node`) thinks it is talking to a normal V4L2 device.

Stock libcamera 0.6.0 from apt is installed too but **not used** — its PiSP support has buffer-stride bugs. The RPi fork lives at `/home/lb/libcamera/build` and is not packaged.

## Main camera + camera_fix

```python
main_camera = Node(
    package='v4l2_camera', executable='v4l2_camera_node', name='main_camera',
    respawn=True, respawn_delay=3.0,
    additional_env=_libcam_extra_env,
    parameters=[{
        'video_device': '/dev/main_camera',
        'image_size': [640, 480],
        'pixel_format': 'YUYV',
        'camera_frame_id': 'main_camera_optical',
        'output_encoding': 'yuv422_yuy2',
        'camera_info_url': 'file:///home/lb/.ros/camera_info/main_camera_640x480.yaml',
    }],
    remappings=[
        ('image_raw',   'main_camera/image_raw_yuv'),
        ('camera_info', 'main_camera/camera_info_raw'),
    ],
)
```

`/dev/main_camera` is a udev symlink to `/dev/video8`. Real device numbering is hardware-dependent, so the symlink stabilises naming across reboots.

Output goes to `/main_camera/image_raw_yuv` (YUYV-encoded). Anything that wants RGB needs `camera_fix.py`:

```python
main_camera_fix = Node(
    package='bumblebee', executable='camera_fix.py', name='main_camera_fix',
    namespace='main_camera',
    parameters=[{
        'input_topic': 'image_raw_yuv',
        'output_topic': 'image_raw',
        'row_period': 5,
    }],
)
```

`camera_fix.py`:

1. Extracts every 5th row (`row_period=5`) — the PiSP ISP places real pixel data on every fifth row, the rest is padding from a tile-decoding artifact.
2. Converts YUYV to RGB.
3. Publishes to `/main_camera/image_raw` at ~10 Hz (the input is 50 Hz, output is decimated 5×).

Subscribers downstream (`aruco_detect`, `camera_markers`, MJPEG server) all use `/main_camera/image_raw`.

## Static TF (cameras)

Two `static_transform_publisher` nodes set up the camera frames at launch time:

```python
main_camera_frame = Node(
    package='tf2_ros', executable='static_transform_publisher',
    name='main_camera_frame',
    arguments=['0.05', '0', '-0.07',
               '-1.5707963', '0', '3.1415926',
               'base_link', 'main_camera_optical'],
)
# 5 cm forward, 7 cm below base_link;  RPY = (-π/2, 0, π) — looking down

second_camera_frame = Node(
    package='tf2_ros', executable='static_transform_publisher',
    name='second_camera_frame',
    arguments=['0.05', '0', '0.05',
               '-1.5707963', '0', '0',
               'base_link', 'second_camera_optical'],
)
# 5 cm forward, 5 cm above base_link;  RPY = (-π/2, 0, 0) — looking forward
```

Convention for `static_transform_publisher` arguments: `x y z roll pitch yaw parent child`.

For full TF dynamics, see [TF-Frames](TF-Frames.md).

## ArUco pipeline (delayed include)

```python
aruco_launch = IncludeLaunchDescription(
    PythonLaunchDescriptionSource(
        PathJoinSubstitution([FindPackageShare('bumblebee'),
                              'launch', 'aruco.launch.py'])
    ),
    condition=IfCondition(LaunchConfiguration('aruco')),
    launch_arguments={
        'aruco_vpe': 'true',
        'force_init': 'false',
    }.items(),
)

aruco_delayed = TimerAction(period=15.0,
                            actions=[aruco_launch, optical_flow])
```

`aruco.launch.py` is included with a 15 s delay. It brings up `aruco_detect.py` (DICT_4X4_100, 7-marker map) and `vpe_fix.py` (vision-pose publisher). Full coverage in [Vision-Pose-Pipeline](Vision-Pose-Pipeline.md).

## Web stack

Three nodes provide the web frontend, in a fixed bundle:

```python
web_video_server = Node(                       # historical name; actually
    package='bumblebee',                        # bumblebee/ros_mjpeg_server.py
    executable='ros_mjpeg_server.py',
    name='ros_mjpeg_server',
    respawn=True, respawn_delay=5.0,
    condition=IfCondition(LaunchConfiguration('web_video_server')),
)
# port 8080, e.g.  http://<drone-ip>:8080/stream?topic=/main_camera/image_raw

rosbridge_launch = IncludeLaunchDescription(
    AnyLaunchDescriptionSource(
        PathJoinSubstitution([FindPackageShare('rosbridge_server'),
                              'launch', 'rosbridge_websocket_launch.xml'])
    ),
    condition=IfCondition(LaunchConfiguration('rosbridge')),
)
# port 9090, WebSocket

tf2_web_republisher = Node(
    package='tf2_web_republisher',
    executable='tf2_web_republisher_node',
    condition=IfCondition(LaunchConfiguration('rosbridge')),
)

qos_relay = Node(           # BEST_EFFORT → RELIABLE bridge
    package='bumblebee', executable='qos_relay.py',
    respawn=True, respawn_delay=5.0,
)
```

`qos_relay` is required because rosbridge only handles RELIABLE topics. Sensor topics (camera, IMU) are BEST_EFFORT — without a relay, the web UI sees no data.

## set_params (one-shot)

```python
set_params = Node(
    package='bumblebee', executable='set_params.py', name='set_params',
)
```

`set_params.py` waits ~25 s for an FCU connection, then writes a batch of PX4 parameters via `ParamSetV2` calls to `/mavros/mavros/set`, and asks PX4 to up-stream certain MAVLink message rates with `MAV_CMD_SET_MESSAGE_INTERVAL` (msgid 32 = LOCAL_POSITION_NED at 50 Hz). Then it exits.

Importantly, `set_params.py` does **not** touch EKF2 vision parameters — those are gated by `vpe_fix.py` and switched in real time. See [Vision-Pose-Pipeline § gate logic](Vision-Pose-Pipeline.md#gate-logic).

## bumblebee_bridge

```python
bumblebee_bridge = Node(
    package='bumblebee_bridge', executable='bumblebee_controller',
    name='bumblebee_unified_controller',
    respawn=True, respawn_delay=5.0,
    parameters=[{'mode': 'manual'}],
)
```

This node lives in a sibling package (`bumblebee_bridge`, not `bumblebee`). It is the controller behind the manual-mode web UI — it accepts high-level commands from the GCS frontend and translates them into `simple_offboard` service calls. Out of scope for this Internals section.

## wheel_init (one-shot ExecuteProcess)

```python
wheel_init = ExecuteProcess(
    cmd=['python3', '-c',
         'import sys; sys.path.insert(0, "/home/lb/ros2_ws/src/bumblebee/examples"); '
         'import drone; drone.set_servo_speed(128); print("wheel: stop sent")'],
    output='screen',
)
```

At `t=0` this fires once, calling `drone.set_servo_speed(128)`. 128 is the neutral midpoint for the wheel ESC — sending it explicitly is how the ESC enters "armed but stopped" state. Without this, some ESC firmwares refuse to engage until they see a neutral pulse.

The trick of inlining a Python `-c` instead of running a script file is so that the import path can be set before importing `drone.py` — no install step required for a single one-shot.

## sys_metrics (currently duplicated)

```python
sys_metrics = ExecuteProcess(
    cmd=['python3', '/home/lb/sys_metrics.py'],
    respawn=True, respawn_delay=3.0,
)
```

This launches a CPU/temp metrics HTTP server on `:8888`. Note: **the same script is also enabled as `sys_metrics.service` in systemd**. The launch-spawned copy fails to bind the port and crash-loops. Considered a known cosmetic bug — see [Known-Issues](Known-Issues.md).

## RC delay

```python
servo_rc = Node(package='bumblebee', executable='servo_rc.py', ...)
wheel_rc = Node(package='bumblebee', executable='wheel_rc.py', ...)
rc_delayed = TimerAction(period=25.0, actions=[servo_rc, wheel_rc])
```

Both nodes subscribe to MAVROS RC channels (`/mavros/mavros/in`, RC_CHANNELS MAVLink message). Starting them before MAVROS has its first `RC_CHANNELS` message wastes a respawn cycle. 25 s is the empirically-found minimum that gives MAVROS reliable RC publishing.

Note the `rc` argument is declared and defaults to `false`, but the `TimerAction` does not wrap an `IfCondition`. So the RC nodes start regardless of the `rc` flag — the flag is dead. To actually disable them, you have to stop the launch file from declaring `rc_delayed`. See [Known-Issues](Known-Issues.md).

## Final LaunchDescription

```python
return LaunchDescription(args + [
    mavros_node,
    simple_offboard,
    qos_relay,
    main_camera,
    main_camera_fix,
    second_camera_delayed,      # +8 s
    main_camera_frame,
    second_camera_frame,
    camera_markers,
    aruco_delayed,              # +15 s
    rc_delayed,                 # +25 s
    web_video_server,
    rosbridge_launch,
    tf2_web_republisher,
    set_params,
    bumblebee_bridge,
    sys_metrics,
    wheel_init,
])
```

The list is *not* ordered for startup — ROS 2 launch starts everything concurrently. The order in the list affects only how the actions are scheduled, not the eventual graph. The `TimerAction`-wrapped entries enforce delays; everything else fires at `t=0`.

## How to inspect at runtime

```bash
# what is currently up?
ssh lb@<drone-ip> 'ros2 node list'

# what arguments was the launch invoked with?
ssh lb@<drone-ip> 'ps auxww | grep ros2'

# tail the launch log
ssh lb@<drone-ip> 'tail -F /tmp/bumblebee.log'

# restart everything cleanly
ssh lb@<drone-ip> 'echo lb | sudo -S systemctl restart bumblebee'
```

For the topic and node tables that come out of the running system, jump to [ROS-2-Graph](ROS-2-Graph.md).


---

**See also**: [Home](Home.md) · [Repository on GitHub](https://github.com/futureLabKezad/bumblebee-students)

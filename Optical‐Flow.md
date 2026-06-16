# Optical Flow

**Status: disabled on the current Bumblebee build.** All indoor positioning is handled by ArUco markers — see [ArUco Markers](ArUco-Markers.md).

This page is intentionally short. It exists so flight scripts can refer to it when explaining why no flow-based velocity feedback is available, and so anyone porting an older flow-based example knows where to look.

## Why it is off

| Reason | Detail |
|---|---|
| ArUco gives absolute pose | Optical flow only estimates velocity / drift. ArUco gives a fixed-frame `(x, y, yaw)` directly, so EKF2 fuses position **and** velocity from one source. |
| Avoids estimator conflicts | Running optical flow alongside vision pose used to feed two different velocity estimates into EKF2 and produced beating / wobble. |
| Lighting sensitivity | Flow needs consistent texture on the floor. Indoor educational settings (smooth tiles, shiny epoxy) usually give bad flow but excellent ArUco contrast. |

The default in `bumblebee.launch.py`:

```python
DeclareLaunchArgument('optical_flow', default_value='false'),
```

and the corresponding node:

```python
optical_flow = Node(
    package='bumblebee',
    executable='optical_flow_node',
    name='optical_flow',
    condition=IfCondition(LaunchConfiguration('optical_flow')),
    parameters=[{
        'calc_flow_gyro': True,
        'roi_rad': 0.8,
        'disable_on_vpe': False,
    }],
    remappings=[
        ('image_raw',   'main_camera/image_raw'),
        ('camera_info', 'main_camera/camera_info'),
    ],
)
```

## Re-enabling it

If you have a research reason to use flow, you can turn it on with the launch argument:

```bash
ros2 launch bumblebee bumblebee.launch.py optical_flow:=true
```

The `optical_flow_node` is still built into the `bumblebee` package — only the launch flag is off.

**Caveats** if you re-enable it:

| Caveat | Why |
|---|---|
| You must also stop `vpe_fix` from publishing, or change the EKF2 fusion mask | Otherwise EKF2 will receive both an ArUco pose and an OF velocity and the estimate will fight itself. |
| Calibration matters | The current `main_camera_640x480.yaml` is a default pinhole — see [Camera](Camera.md). Bad intrinsics give bad metric flow. |
| The ROI is centred — make sure it sees the floor | `roi_rad: 0.8` is the half-cone in radians around the camera optical axis used for flow. |

## Better alternatives

| If you need... | Use this |
|---|---|
| Indoor positioning without GPS | [ArUco Markers](ArUco-Markers.md) — what we already do |
| Velocity feedback for outdoor or feature-poor floors | A dedicated PMW3901 optical-flow sensor wired directly to the FCU. PX4 supports it natively over the same MAVLink link, with no companion processing needed. |
| Position hold over a non-marked area | Combine ArUco "anchor" markers at the corners with PX4's built-in position hold once EKF has locked. |

## File locations

```
~/ros2_ws/src/bumblebee/src/<...>/optical_flow_node.cpp   # source (kept, not built into the running stack)
~/ros2_ws/src/bumblebee/launch/bumblebee.launch.py        # `optical_flow` argument (default: false)
```

See [Vision Pose Pipeline](Vision-Pose-Pipeline.md) for how the ArUco-based replacement integrates with EKF2.

**Related**: [Vision Pose Pipeline](Vision-Pose-Pipeline.md) · [ArUco Markers](ArUco-Markers.md) · [Sensor Calibration](Sensor-Calibration.md) · [PX4 Parameters](PX4-Parameters.md)

---

◀ **Previous**: [ArUco Markers](ArUco-Markers.md) · **Up**: [Home](Home.md) · **Next**: [Code Examples](Code-Examples.md) ▶

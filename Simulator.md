# Simulator

You can fly Bumblebee in software before the real one ever leaves the table. The simulator uses **Gazebo** for the 3D world and **PX4 SITL** for the flight stack — exactly the same PX4 firmware that runs on the real FCU, just compiled for x86 and talking to a virtual drone instead of one with real motors.

## Where the simulator lives

The Gazebo / SITL setup is kept in a **separate folder**, not in this drone repo:

```
~/bumblebee_sim/
```

| Why a separate folder | Reason |
|---|---|
| Size | Sim binaries, world files, and PX4 SITL build artifacts are about 2 GB. The drone repo stays small. |
| Build environment | SITL needs `gz-sim`, Gazebo plugins, and a host PX4 toolchain — all of which are useless on the actual Pi 5. |
| Repo hygiene | A drone repo should only contain code that runs on the drone. Sim assets belong with sim tooling. |

This is project policy — do **not** commit Gazebo worlds, drone meshes, or `PX4-Autopilot/` build output to the production drone repo.

Detailed setup, world files, and run instructions live in `bumblebee_sim/README.md`. This page is a pointer.

Step-by-step installation guides with ready-made download bundles exist for both desktop platforms:

- **Windows** — [Gazebo Setup (Windows)](Gazebo‐Setup‐(Windows)): WSL2 + pre-built image, installs in minutes
- **macOS** — [Gazebo Setup (macOS)](Bumblebee‐Gazeba‐Setup‐(macOS)): native install on Apple Silicon

## Targeting sim from your existing flight script

The same [`drone.py`](Drone‐Py‐API) script that flies the real drone can fly a simulated one. What changes is **only**:

| Setting | Real drone (`<drone-ip>`) | Simulator (localhost) |
|---|---|---|
| MAVROS `fcu_url` | `/dev/ttyAMA0:<baud>` — baud auto-detected at every start by `fcu_detect.py` (typically 921600; `mavros_params.yaml` default and pre-1.0.1 fixed value: 115200) | `udp://:14540@127.0.0.1:14557` |
| Launch arg | (default) | `ros2 launch bumblebee bumblebee.launch.py simulator:=true` |
| Cameras | Real CSI cameras | Gazebo virtual camera (already publishes to `/main_camera/image_raw`) |
| ArUco map | `map.txt` on disk | Same `map.txt` — markers are placed inside the Gazebo world to match |

`bumblebee.launch.py` already accepts `simulator:=true`:

```python
DeclareLaunchArgument('simulator', default_value='false'),
```

When the argument is `true`, the launch should be configured so MAVROS uses the UDP transport and the camera nodes are replaced by the Gazebo camera bridge. (The exact switch is implemented in the sim folder — see its `README.md`.)

## Headless PX4 SITL — the bare minimum

If you only need PX4 SITL (no Gazebo GUI), from a PX4-Autopilot source tree:

```bash
make px4_sitl gz_x500           # spawns PX4 + Gazebo (default model)
make px4_sitl none_iris         # spawns PX4 only (no Gazebo) — useful for CI
```

PX4 listens for MAVROS on UDP `14540` by default, which is exactly the `fcu_url` we use above.

## What works in sim today

| Subsystem | Sim status |
|---|---|
| MAVROS ↔ PX4 over UDP | Works (same plugin set as real flight) |
| `simple_offboard` (`/navigate`, `/land`, `/get_telemetry`) | Works |
| `drone.py` flight scripts | Works without modification |
| Camera image stream | Works via Gazebo's camera sensor → ROS bridge |
| ArUco detection on sim camera | Works if marker textures are present in the world |
| `vpe_fix.py` and EKF2 vision fusion | Works — the gate logic is identical |
| I2C / LED strip / wheel servo | **Does not work** — those need real hardware |

## When to use sim

| Use case | Sim? | Why |
|---|---|---|
| Try a new waypoint pattern | Yes | Crash a virtual drone, not a real one |
| Test `safe_land` precision | Yes | Same control law, no batteries |
| Test new EKF2 parameters | Yes | Worst case you restart |
| Test camera_fix YUYV decoding | No | Sim camera is not PiSP; no 5-row artifact |
| Test the libcamera shim | No | No libcamera in sim |
| Test the RC servo on CH7 / CH9 | No | No I2C |

## Common Errors (pointer)

The sim folder's `README.md` covers Gazebo plugin paths, PX4 build issues, and the "QGroundControl can connect but MAVROS can't" UDP forwarding pattern. This wiki does not duplicate that material — see `bumblebee_sim/README.md`.

## See also

- [drone.py API](Drone‐Py‐API) — the same library targets sim and real
- [MAVROS Integration](MAVROS‐Integration) — UDP vs UART transport
- [System Architecture](System‐Architecture) — how MAVROS, simple_offboard and PX4 fit together (identical in sim)

**Related**: [Drone Py API](Drone‐Py‐API) · [Code Examples](Code‐Examples) · [ROS 2 and Python](ROS‐2‐and‐Python) · [Gazebo Setup (Windows)](Gazebo‐Setup‐(Windows)) · [Gazebo Setup (macOS)](Bumblebee‐Gazeba‐Setup‐(macOS))

---

◀ **Previous**: [Visualization (rviz, rqt)](Visualization‐rviz‐rqt) · **Up**: [Home](Home) · **Next**: [Gazebo Setup (Windows)](Gazebo‐Setup‐(Windows)) ▶

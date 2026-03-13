# 🐝 ArUco Map Navigation on Bumblebee — Setup Guide

A step-by-step guide for configuring ArUco marker map navigation on a drone running the **bumblebee** package (COEX).

## 📋 Table of Contents

- [Requirements](#requirements)
- [Step 1 — Measure Your Field](#step-1--measure-your-field)
- [Step 2 — Create the Map File](#step-2--create-the-map-file)
- [Step 3 — Upload the Map to the Drone](#step-3--upload-the-map-to-the-drone)
- [Step 4 — Launch File Configuration](#step-4--launch-file-configuration)
- [Step 5 — Verify the Map](#step-5--verify-the-map)
- [Step 6 — Flight Script](#step-6--flight-script)
- [Common Errors](#common-errors)


## Requirements

- Drone running the `bumblebee` package
- ROS Noetic
- Printed ArUco markers (dictionary `DICT_4X4_50` or equivalent)
- SSH access to the drone's onboard computer
- A ruler or measuring tape


## Step 1 — Measure Your Field

Before creating the map file you need to collect the following data from your physical field.

### 1.1 Find marker IDs

Run this command and bring each marker in front of the camera — the ID will appear in the terminal:

```bash
rostopic echo /aruco_detect/markers
```

Write down each marker ID and its approximate position on the field.

### 1.2 Measure marker size

Measure only the **black square** — do not include the white border.

```
┌──────────────────┐
│  white border    │
│  ┌────────────┐  │
│  │            │  │  ← measure only this black square
│  │   BLACK    │  │
│  │            │  │
│  └────────────┘  │
│                  │
└──────────────────┘
        ↑
   DO NOT include this
```

### 1.3 Measure distances between markers

Measure the distance between the **centers** of adjacent markers — both along and across the field.

### 1.4 Fill in your values

Use this table to record your measurements before writing the map file:

| Parameter | Your value |
|-----------|-----------|
| Marker IDs | e.g. `0, 1, 2, 3, 11, 12, 13` |
| Black square size (most markers) | e.g. `0.29 m` |
| Black square size (special markers) | e.g. `0.19 m` for marker 0 |
| Distance between markers along field (Y) | e.g. `1.76 m` |
| Distance from start marker to first row (Y) | e.g. `1.88 m` |
| Distance between columns (X) | e.g. `1.95 m` |


## Step 2 — Create the Map File

### File format

Each line in the map file describes one marker:

```
id  size  x  y  z  angle_z  angle_y  angle_x
```

| Field | Description |
|-------|-------------|
| `id` | Marker ID number |
| `size` | Black square size in **meters** |
| `x` | Position on X axis in meters (left/right) |
| `y` | Position on Y axis in meters (forward/back) |
| `z` | Height in meters (`0` for floor markers) |
| `angle_z/y/x` | Rotation in radians (`0` if marker lies flat) |

### Coordinate system

```
        Y+
        ↑
        │   [far end]
        │
        │  marker_A    marker_B
        │  marker_C    marker_D
        │  marker_E    marker_F
        │
        └──────────────────→ X+
   [origin]            [right]
```

- **X+** — right
- **Y+** — forward (away from start)
- **Z+** — up
- Markers to the **left** of origin have **negative X**

### Example map file

> 📝 The values below are **examples only** — replace them with your own measurements.

```
# id   size    x      y     z  rz  ry  rx
0      0.19   0.00   0.00   0   0   0   0
1      0.29   0.00   1.50   0   0   0   0
2      0.29   0.00   3.00   0   0   0   0
3      0.29   0.00   4.50   0   0   0   0
11     0.29  -2.00   1.50   0   0   0   0
12     0.29  -2.00   3.00   0   0   0   0
13     0.29  -2.00   4.50   0   0   0   0
```

### How to calculate Y coordinates

```
marker_0:  y = 0.00               (origin)
marker_1:  y = 0.00 + dist_0_to_1
marker_2:  y = marker_1_y + dist_between_rows
marker_3:  y = marker_2_y + dist_between_rows
```

### How to calculate X coordinates

```
left column:   x = -column_distance   (negative)
right column:  x = 0.00               (origin column)
```

## Step 3 — Upload the Map to the Drone

### Map folder path in bumblebee

```
~/catkin_ws/src/bumblebee/aruco_pose/map/
```

> ⚠️ This path is **different** from standard Clover (`~/catkin_ws/src/clover/aruco_pose/map/`)

### Option A — Write directly on the drone (SSH)

```bash
nano ~/catkin_ws/src/bumblebee/aruco_pose/map/map.txt
```

Paste your map contents, save with `Ctrl+O`, exit with `Ctrl+X`.

### Option B — Copy from your computer via SCP

```bash
scp map.txt lb@192.168.11.1:~/catkin_ws/src/bumblebee/aruco_pose/map/map.txt
```

### Verify the file

```bash
cat ~/catkin_ws/src/bumblebee/aruco_pose/map/map.txt
```

## Step 4 — Launch File Configuration

In `aruco_pose/launch/launch.xml` (or equivalent), make sure the map is referenced:

```xml
<param name="map" value="$(find aruco_pose)/map/map.txt"/>
```

Ensure detection is enabled:

```xml
<arg name="aruco_detect" default="true"/>
<arg name="aruco_map"    default="true"/>
<arg name="aruco_vpe"    default="true"/>
```

### Start the stack

```bash
roslaunch bumblebee sample.launch
```


## Step 5 — Verify the Map

After launching, open in a browser (connected to the drone's WiFi):

```
http://192.168.11.1:8080/snapshot?topic=/aruco_map/image
```

✅ All markers should appear at their correct positions.

For a live debug stream:

```
http://192.168.11.1:8080/stream_viewer?topic=/aruco_map/debug
```



## Step 6 — Flight Script

> ⚠️ In bumblebee use `from bumblebee import srv`, **not** `from clover import srv`

### Check SetVelocity signature before using it

```bash
rossrv show bumblebee/SetVelocity
```

Expected output:
```
float32 vx
float32 vy
float32 vz
float32 yaw
string frame_id
bool auto_arm

bool success
string message
```

### Takeoff, hover, land

```python
import rospy
from bumblebee import srv
from std_srvs.srv import Trigger
import time

rospy.init_node('flight')

navigate     = rospy.ServiceProxy('navigate', srv.Navigate)
set_velocity = rospy.ServiceProxy('set_velocity', srv.SetVelocity)
land         = rospy.ServiceProxy('land', Trigger)

# Arm
print('Arming...')
navigate(x=0, y=0, z=0, frame_id='body', auto_arm=True)
time.sleep(2)

# Climb (adjust vz and sleep duration to reach your target height)
print('Taking off...')
set_velocity(vx=0, vy=0, vz=1.0, yaw=0, frame_id='body', auto_arm=False)
time.sleep(1.0)  # ~1 meter at 1 m/s — tune this for your field

# Hover
set_velocity(vx=0, vy=0, vz=0, yaw=0, frame_id='body', auto_arm=False)
print('Hovering...')
time.sleep(5)

# Land
print('Landing...')
land()
```

### Fly to a specific marker

```python
# Fly above marker with ID=1 at 1.5 m height
navigate(x=0, y=0, z=1.5, frame_id='aruco_1')
time.sleep(5)
```

Replace `aruco_1` with `aruco_<your_marker_id>`.


## Common Errors

### `farme_id is not an attribute of SetVelocityRequest`
Typo — use `frame_id` not `farme_id`.

### `No module named 'hardware'`
`sys.path.append` must point to the **folder**, not the file:

```python
import sys
# ❌ Wrong — points to the file
sys.path.append('/home/lb/.../bumblebee_bridge/hardware.py')

# ✅ Correct — points to the folder
sys.path.append('/home/lb/catkin_ws/src/bumblebee_bridge/src/bumblebee_bridge')
from hardware import ShmelHardware
```

### `ModuleNotFoundError: No module named 'clover'`
```python
# ❌ Wrong
from clover import srv

# ✅ Correct
from bumblebee import srv
```

### `yaml.parser.ParserError` on rosservice call
Wrap all arguments in one set of curly braces with commas:
```bash
# ❌ Wrong
rosservice call /mavros/param/set "param_id: 'MPC_THR_HOVER' value: {integer: 0, real: 0.69}"

# ✅ Correct
rosservice call /mavros/param/set "{param_id: 'MPC_THR_HOVER', value: {integer: 0, real: 0.69}}"
```

### Map loads but markers are in wrong positions
- Double-check that you measured the **black square only** (not including white border)
- Verify distances are measured between **centers** of markers
- Check the sign of X — left column should be negative X



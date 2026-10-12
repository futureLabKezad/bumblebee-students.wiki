# Sensor Calibration

The Bumblebee carries two CSI cameras, an IMU (in the FCU), a magnetometer, and a barometer. Each one needs calibration:

- **Cameras** — intrinsic matrix and distortion coefficients, stored as YAML on the RPi 5.
- **IMU / accelerometer** — calibrated once per airframe via QGroundControl.
- **Magnetometer / compass** — calibrated once per location (or after major metal-environment changes) via QGroundControl.
- **EKF2 (PX4 in-flight estimator)** — auto-calibrated by PX4 on the ground at boot. Your job is to **not move the drone for the first 30 seconds**.

## Camera calibration — current state

The YAML files live at:

| File | Resolution | Default? |
|---|---|---|
| `/home/lb/.ros/camera_info/main_camera_640x480.yaml` | 640×480 | Yes — used by the running stack |
| `/home/lb/.ros/camera_info/second_camera_320x240.yaml` | 320×240 (template only) | Yes — although `second_camera` actually streams at 640×480 |
| `/home/lb/.ros/camera_info/main_camera_320x240.yaml` | 320×240 | Backup, not used |

### Current `main_camera_640x480.yaml`

```yaml
image_width: 640
image_height: 480
camera_name: main_camera
camera_matrix:
  rows: 3
  cols: 3
  data: [560.0, 0.0, 320.0, 0.0, 560.0, 240.0, 0.0, 0.0, 1.0]
distortion_model: plumb_bob
distortion_coefficients:
  rows: 1
  cols: 5
  data: [0.0, 0.0, 0.0, 0.0, 0.0]
rectification_matrix:
  rows: 3
  cols: 3
  data: [1.0, 0.0, 0.0, 0.0, 1.0, 0.0, 0.0, 0.0, 1.0]
projection_matrix:
  rows: 3
  cols: 4
  data: [560.0, 0.0, 320.0, 0.0, 0.0, 560.0, 240.0, 0.0, 0.0, 0.0, 1.0, 0.0]
```

This is a **default placeholder**: `fx = fy = 560`, `cx = 320`, `cy = 240`, all five distortion coefficients zero.

### What is wrong with the placeholder

The physical lens on the main camera is an **OV5647 fisheye**. A real calibration for it has:

| Parameter | Real value (approx.) | Placeholder |
|---|---|---|
| `fx` | ~509 | 560 |
| `fy` | ~631 | 560 |
| `k1, k2, p1, p2, k3` | non-zero (substantial radial + tangential distortion) | all 0 |

Consequences of leaving the placeholder in place:
- ArUco pose estimation has up to **5–10 % error** in marker depth.
- The ArUco map will appear slightly distorted, especially at the image edges.
- The drone may drift a few centimetres from the commanded position.

For the current educational mission set this is acceptable. For research-grade work, recalibrate.

### Second camera

```yaml
image_width: 320
image_height: 240
camera_name: /base/axi/pcie@120000/rp1/i2c@8
camera_matrix:
  data: [280.0, 0, 160.0, 0, 280.0, 120.0, 0, 0, 1.0]
distortion_coefficients:
  data: [0, 0, 0, 0, 0]
```

Same situation: placeholder pinhole, no distortion. The `camera_name` field has a weird device path — that does not break anything, but if you regenerate this file with the calibrator, the name will be normalised to `second_camera`.

## Recalibrating a camera

You need:

- A printed checkerboard. Standard ROS choice: **8×6 inner corners, 25 mm squares** (so the printed board is 9×7 squares total).
- The checkerboard must be **flat** — glue it to a rigid surface.
- Good even lighting (no glare on the print).

### Step 1 — Stop the camera node briefly

```bash
ssh lb@<drone-ip>
sudo systemctl stop bumblebee
```

This frees the camera so the calibrator can subscribe without contention.

### Step 2 — Start just the camera

```bash
source /opt/ros/jazzy/setup.bash
source ~/ros2_ws/install/setup.bash
ros2 run v4l2_camera v4l2_camera_node \
    --ros-args \
    -p video_device:=/dev/main_camera \
    -p image_size:='[640, 480]' \
    -p pixel_format:=YUYV \
    -r __ns:=/main_camera
```

(The exact incantation may vary — refer to `bumblebee.launch.py` for the production parameters.)

### Step 3 — Run the calibrator

In a second SSH session:

```bash
source /opt/ros/jazzy/setup.bash
ros2 run camera_calibration cameracalibrator \
    --size 8x6 --square 0.025 \
    --ros-args -r image:=/main_camera/image_raw_yuv \
                -r camera:=/main_camera
```

A window opens showing the live camera feed. Move the checkerboard across the field of view: left, right, up, down, near, far, tilt X, tilt Y, tilt Z. The progress bars on the right fill up as you cover more poses. When all four bars are green, click **CALIBRATE**, then **SAVE**, then **COMMIT**.

The calibrator writes `/home/lb/.ros/camera_info/main_camera.yaml`. Rename it to match what the launch file expects:

```bash
mv /home/lb/.ros/camera_info/main_camera.yaml \
   /home/lb/.ros/camera_info/main_camera_640x480.yaml
```

### Step 4 — Restart the stack

```bash
sudo systemctl start bumblebee
```

Verify the new intrinsics took effect:

```bash
ros2 topic echo /main_camera/camera_info -n 1
```

`k` (camera matrix) should reflect your new `fx` and `fy`. If it still shows 560s, the YAML was not picked up — check that the file path matches `camera_info_url` in the launch file.

## IMU and compass calibration — QGroundControl

QGroundControl (QGC) is the tool for PX4 sensor calibration (the [Bumblebee GCS](Ground‐Control‐Station) app is for watching and flying the drone). Bumblebee exposes a TCP MAVLink bridge at `tcp://<drone-ip>:5760` so you do not need a physical USB cable.

### Connecting QGC to the drone

1. Make sure your workstation and the drone are on the same Wi-Fi.
2. Open QGroundControl.
3. Application Settings → Comm Links → **Add** → name `Bumblebee`, type **TCP**, host `<drone-ip>`, port `5760`. Save.
4. Click **Connect**. QGC should connect within a few seconds and show the drone in the top bar.

### IMU / accelerometer calibration

QGC → Vehicle Setup → Sensors → **Accelerometer**.

QGC will walk you through six orientations (flat, on each side, upside down, nose up, nose down, tail up, tail down). For each pose, **hold the drone perfectly still** for the few seconds requested. The calibration is saved to PX4 parameters and persists across reboots.

### Compass / magnetometer calibration

QGC → Vehicle Setup → Sensors → **Compass**.

You rotate the drone around three axes for ~30 seconds each. Move slowly and smoothly. Stay away from large metal objects (table legs, motor housings of other drones). Sit on a stool in the middle of a clear floor space.

A successful compass calibration is essential for outdoor flight (GPS). Indoors with vision pose, compass quality matters less — but PX4 still uses heading from the compass, so a botched calibration causes slow yaw drift.

## EKF2 auto-calibration at boot

PX4's EKF2 runs a gyro bias estimation when it boots. If the drone is moving (being carried, on a vibrating table, in a car), the bias will be wrong and the drone will drift in flight.

**Rule:** after powering on, **do not move the drone for 30 seconds**. Place it on the floor, walk away, count to 30.

PX4 publishes its readiness via `/mavros/state` — `connected: true` and a stable EKF status are the indicators. Once `simple_offboard` accepts a navigate request without complaining, EKF2 is happy.

## Quick verification script

After any calibration change, run this sanity check:

```bash
# Camera intrinsics
ros2 topic echo /main_camera/camera_info -n 1 | grep -A1 'k:'

# EKF status (last "STATUSTEXT" lines)
ros2 topic echo /mavros/statustext/recv -n 5

# Position estimate stability — let it run for 10 seconds while drone is still
ros2 topic hz /mavros/mavros/pose
# expected: ~30 Hz, no gaps
```

If all three look healthy, you are ready to fly.

## Common Errors

| Symptom | Likely cause | Fix |
|---|---|---|
| `camera_info` shows 560s after calibration | YAML written to wrong filename | `ls /home/lb/.ros/camera_info/` and rename to match `camera_info_url` in launch. |
| ArUco depth seems wrong by ~10 % | Default placeholder intrinsics still in use | Recalibrate the main camera. |
| Compass calibration "failed" in QGC | Sitting next to a metal table or another drone | Move to open floor, retry. |
| Drone yaws slowly during hover | Stale compass calibration | Re-run compass calibration via QGC. |
| Drone drifts horizontally in straight lines | Accelerometer not calibrated or IMU bias estimation interrupted | Re-run accel calibration; do not move the drone in the first 30 s after power-on. |

## See also

- [Camera](Camera) — the camera pipeline software
- [Hardware Overview](Hardware‐Overview) — which physical sensor is which
- [Quick Start](Quick‐Start) — pre-flight checks

**Related**: [Hardware Overview](Hardware‐Overview) · [PX4 Parameters](PX4‐Parameters) · [Optical Flow](Optical‐Flow) · [Vision Pose Pipeline](Vision‐Pose‐Pipeline)

---

◀ **Previous**: [Power Setup](Power‐Setup) · **Up**: [Home](Home) · **Next**: [PX4 Firmware](PX4‐Firmware) ▶

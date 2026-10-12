# Camera

Bumblebee carries **two CSI cameras** on the Raspberry Pi 5: a downward-facing camera used by the ArUco positioning pipeline, and a forward-facing camera used for monitoring and student experiments. Both feeds are exposed as standard ROS 2 image topics and as MJPEG streams in the browser.

See also: [ArUco Markers](ArUco‐Markers), [Video Stream](Video‐Stream), [Sensor Calibration](Sensor‐Calibration), [Known Issues](Known‐Issues).

## Hardware

| Camera | Sensor | CSI port | Role | Image topic |
|---|---|---|---|---|
| `/dev/main_camera` | OV5647 (typical) | `1f00128000.csi` (CAM1) | Downward — feeds ArUco | `/main_camera/image_raw` |
| `/dev/second_camera` | OV5647 (typical) | `1f00110000.csi` (CAM0) | Forward — monitoring | `/second_camera/image_raw` |

Both devices are CSI-2 attached. The Pi 5 routes them through the on-board PiSP ISP, not through the legacy `bcm2835-v4l2` driver as on Pi 4.

## Stable symlinks (udev)

The kernel may assign different `/dev/video*` numbers on each boot (libcamera creates several nodes per CSI port: capture, metadata, statistics). To make the drone deterministic, udev creates stable symlinks based on the CSI controller address.

`/etc/udev/rules.d/99-bumblebee-cameras.rules` (repo copy: `drone/system/udev/99-bumblebee-cameras.rules`):

```
# Stable camera symlinks for Bumblebee drone
# 1f00128000.csi = downward-facing (main camera, used for ArUco)
# 1f00110000.csi = forward-facing (second camera)
SUBSYSTEM=="video4linux", ENV{ID_PATH}=="platform-1f00128000.csi", ATTR{index}=="0", SYMLINK+="main_camera"
SUBSYSTEM=="video4linux", ENV{ID_PATH}=="platform-1f00110000.csi", ATTR{index}=="0", SYMLINK+="second_camera"
```

`ATTR{index}=="0"` matches only the capture node (each CSI controller exposes several `/dev/video*` devices — capture, metadata, statistics — but we only want the one that yields image frames).

After editing rules: `sudo udevadm control --reload-rules && sudo udevadm trigger`.

## Capture stack — v4l2_camera with the libcamera shim

The ROS 2 package `v4l2_camera` expects a "classic" V4L2 device. Raspberry Pi 5 instead exposes cameras through **libcamera**. To bridge the two we use a locally built **libcamera 0.7.0+rpt20260205** (Raspberry Pi fork) and `LD_PRELOAD` its V4L2 compatibility shim into `v4l2_camera_node`.

From `bumblebee.launch.py`:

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

| Why this version | Reason |
|---|---|
| `libcamera 0.7.0+rpt20260205` | Newest Raspberry Pi fork with PiSP support |
| Locally built, **not** `apt` `ros-jazzy-libcamera 0.6.0` | The apt build lacks the `v4l2-compat.so` shim used here |
| Hosted at `/home/lb/libcamera/build/...` | Stays out of `~/ros2_ws` so `colcon` does not touch it |

The **downward** camera process additionally gets `LIBCAMERA_RPI_TUNING_FILE=/home/lb/ov5647_aruco.json` (repo copy: `drone/system/camera/ov5647_aruco.json`): a custom AGC tuning that caps the shutter at 8 ms, so auto exposure raises analogue gain instead of blurring the ArUco markers in flight. The forward camera keeps the stock tuning.

## The 5-row PiSP tile artifact

The Pi 5 PiSP ISP writes YUYV output in 5-row tiles:

| Row index | Contents |
|---|---|
| `N % 5 == 0` | Valid YUYV data, all columns OK |
| `N % 5 == 1..4` | Contains one 160-pixel zero-filled column (rotating pattern) |

`v4l2_camera` assumes a "normal" stride and reads the whole buffer linearly. The result is a frame full of green / zero scan-lines if you view `image_raw_yuv` directly.

## The fix — `camera_fix.py`

`~/ros2_ws/src/bumblebee/src/python/camera_fix.py` runs **once per camera** (as a namespaced node: `main_camera_fix`, `second_camera_fix`). It:

1. Subscribes to the raw YUYV stream (`image_raw_yuv`) with `BEST_EFFORT` QoS (depth 1).
2. Reshapes the buffer to `(H, step)` and keeps every 5th row: `valid = rows[0::5]`.
3. Takes only the **Y (luma) plane** of those rows — no colour conversion, because `aruco_detect` works on grey anyway.
4. Repeats each kept row 5 times (`np.repeat`) so downstream subscribers see the declared `(W, H)`.
5. Publishes `image_raw` as **`mono8`** (greyscale) with `RELIABLE` QoS (matching `image_transport`'s `CameraSubscriber`). Every input frame is republished; the code notes ≥ 22 Hz on the Pi 5 (about 8.6 Hz with the older colour path).
6. Re-publishes `camera_info` with the **same timestamp** as the image so `aruco_detect` can sync the pair.

```python
self.sub_qos = QoSProfile(reliability=BEST_EFFORT, history=KEEP_LAST, depth=1)
self.pub = self.create_publisher(Image, self.out_topic, 10)   # RELIABLE
```

Watchdog: after 10 s without frames it logs a warning; after another 10 s the node exits and the launch file respawns a clean process (`respawn=True`) — this catches the v4l2 node respawning after a USB / power glitch.

> Before 1.0.1 the repo also carried an older `src/camera_fix.py` (YUYV → RGB conversion, `rgb8` output) that a `colcon build` from the repo would install. It never ran on the V1.0.0-beta image and was removed in 1.0.1; the build now installs `src/python/camera_fix.py`, the copy the image runs.

## Topics

| Topic | Rate | QoS | Source | Used by |
|---|---|---|---|---|
| `/main_camera/image_raw_yuv` | camera rate (main camera requests 30 fps) | BEST_EFFORT | `v4l2_camera_node` | `camera_fix.py` only |
| `/main_camera/image_raw` | same as input | RELIABLE, mono8 | `camera_fix.py` | `aruco_detect.py`, web stream |
| `/main_camera/camera_info_raw` | camera rate | BEST_EFFORT | `v4l2_camera_node` | `camera_fix.py` only |
| `/main_camera/camera_info` | with each image | RELIABLE | `camera_fix.py` | `aruco_detect.py`, `camera_markers` (first message only) |
| `/main_camera/camera_markers` | once (latched) | TRANSIENT_LOCAL | `camera_markers` (C++) | RViz camera model (`visualization_msgs/MarkerArray`) — not an image |
| `/second_camera/image_raw_yuv` | camera rate | BEST_EFFORT | `v4l2_camera_node` | `camera_fix.py` only |
| `/second_camera/image_raw` | same as input | RELIABLE, mono8 | `camera_fix.py` | Web stream |

`camera_fix` drops no frames: it keeps every 5th **row** of every frame, so the output rate follows the camera. `aruco_detect` only subscribes to `/main_camera/image_raw` while the drone is armed or in OFFBOARD (`gate_by_flight_state`).

## Launch order

`bumblebee.launch.py` starts the cameras with a deliberate sequence to avoid ISP buffer contention:

| t (s) | Action |
|---|---|
| 0 | `main_camera` (v4l2) + `main_camera_fix` |
| 8 | `second_camera` (v4l2) + `second_camera_fix` (`TimerAction(period=8.0, ...)`) |
| 15 | `aruco_detect` + optional `optical_flow` |
| 25 | RC nodes (`servo_rc`, `wheel_rc`) |

Without the 8-second offset, the second `v4l2_camera_node` often fails with `failed to allocate buffer` because the main camera has not yet exclusively claimed the PiSP pipeline.

## Calibration files

Loaded by `v4l2_camera_node` via `camera_info_url:`. The files on the image are kept in the repo under `drone/system/camera/camera_info/` (`main_camera_320x240`, `_640x480`, `_640x96`, `_960x720`, `second_camera_320x240`).

`/home/lb/.ros/camera_info/main_camera_640x480.yaml` (the one the launch file uses):

```yaml
image_width: 640
image_height: 480
camera_name: main_camera
camera_matrix:
  rows: 3
  cols: 3
  data: [251.985500, 0.000000, 352.087633, 0.000000, 314.813592, 306.346947, 0.000000, 0.000000, 1.000000]
distortion_model: equidistant
distortion_coefficients:
  rows: 1
  cols: 4
  data: [0.205930, -0.390409, 0.339689, -0.115712]
```

This is a real **fisheye** calibration of the OV5647 lens (`equidistant` model, 4 distortion coefficients; `fx ≈ 252`, `fy ≈ 315`, `cx ≈ 352`, `cy ≈ 306`). `aruco_detect` sees the `equidistant` model and undistorts with OpenCV's fisheye functions. Older versions of this page showed a `fx = fy = 560` pinhole placeholder for this file; that is not what the image ships. See [Sensor Calibration](Sensor‐Calibration) for how to calibrate.

`second_camera_320x240.yaml` is a default `fx=280` pinhole placeholder (zero distortion) — not critical, because the second camera is not used for positioning. `main_camera_320x240.yaml` and `main_camera_960x720.yaml` are pinhole placeholders too.

## Viewing the camera live

| Method | URL / command |
|---|---|
| Browser MJPEG | `http://<drone-ip>:8080/stream?topic=/main_camera/image_raw` |
| Browser MJPEG (ArUco overlay, only armed or in OFFBOARD) | `http://<drone-ip>:8080/stream?topic=/aruco_detect/debug` |
| Browser MJPEG (forward) | `http://<drone-ip>:8080/stream?topic=/second_camera/image_raw` |
| ROS 2 from your workstation | `export ROS_DOMAIN_ID=<n>` of that drone first (each drone has its own since 1.0.1 — see [Visualization rviz rqt](Visualization‐rviz‐rqt)), then `ros2 run rqt_image_view rqt_image_view /main_camera/image_raw` |
| Topic stats on the drone | `ros2 topic hz /main_camera/image_raw` |

## Changing resolution

1. Capture a new calibration YAML for the target resolution.
2. Place it on the drone at `/home/lb/.ros/camera_info/main_camera_<W>x<H>.yaml`.
3. Edit `bumblebee.launch.py` for the v4l2 node — set `image_size: [W, H]` and `camera_info_url`.
4. Re-deploy the launch file to both locations (see [System Services](System‐Services)).
5. `sudo systemctl restart bumblebee`.

`camera_fix` itself adapts to the `(H, W)` it reads from the message header — no change needed.

## Common Errors

| Symptom | Likely cause | Fix |
|---|---|---|
| Image is black | libcamera shim env is missing — `v4l2_camera_node` is using kernel V4L2 with no source | Make sure `LD_PRELOAD` points to the local `v4l2-compat.so`. Restart `bumblebee` service. |
| Only every 5th row visible, the rest is green | `camera_fix.py` is not running on that namespace | `ros2 node list \| grep camera_fix` — if missing, check `/tmp/bumblebee.log`. |
| `failed to allocate buffer` at startup | `second_camera` started before `main_camera` claimed PiSP | Keep the `TimerAction(period=8.0, ...)` in launch. |
| Subscriber sees random pixels in custom Python code | Subscribed to `image_raw_yuv` (YUYV) instead of `image_raw` (`mono8` greyscale) | Always subscribe to `<camera>/image_raw` unless you specifically need YUYV. |
| `image_raw` exists but rate is 0 Hz | v4l2 node respawning. Look for repeated `LIBCAMERA: failed to acquire` in `/tmp/bumblebee.log` | Usually transient. If permanent, check the CSI cable and `dmesg \| grep -i csi`. |
| `camera_fix` reports no frames and the streams freeze 1–2 min after boot (image older than 1.0.1) | Fast DDS shared-memory transport stopped the drone's nodes exchanging data (Fast-DDS #6569) | Update to 1.0.1: Fast DDS over UDP for every service, and `bumblebee-ros-watchdog` restarts the ROS services if it happens anyway (only with PX4 disarmed). See [Known Issues](Known‐Issues). |
| Symlink `/dev/main_camera` missing after reboot | Camera enumeration changed; udev rule did not match | `ls -l /sys/class/video4linux/video*/device/of_node` and confirm CSI controller addresses match the rule. |
| `image_transport` errors about missing `camera_info` | `camera_info_raw` is publishing but `camera_fix` has not yet republished `camera_info` | Wait ~1 s for `camera_fix` to warm up — `aruco_detect` is delayed 15 s for exactly this reason. |

## File locations on the drone

```
~/ros2_ws/src/bumblebee/src/python/camera_fix.py
~/ros2_ws/src/bumblebee/launch/bumblebee.launch.py
/home/lb/.ros/camera_info/main_camera_640x480.yaml
/home/lb/.ros/camera_info/second_camera_320x240.yaml
/home/lb/ov5647_aruco.json                             # AGC tuning, downward camera
/home/lb/libcamera/build/                              # local libcamera 0.7.0
/etc/udev/rules.d/99-bumblebee-cameras.rules
```

Repo copies of the drone-only files: `drone/system/camera/` (calibrations, tuning) and `drone/system/udev/99-bumblebee-cameras.rules`.

**Related**: [Video Stream](Video‐Stream) · [ArUco Markers](ArUco‐Markers) · [Vision Pose Pipeline](Vision‐Pose‐Pipeline) · [Sensor Calibration](Sensor‐Calibration) · [Hardware Overview](Hardware‐Overview)

---

◀ **Previous**: [GPIO and I2C](GPIO‐and‐I2C) · **Up**: [Home](Home) · **Next**: [ArUco Markers](ArUco‐Markers) ▶

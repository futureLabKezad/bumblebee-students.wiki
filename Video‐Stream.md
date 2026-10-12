# Video Stream

The Bumblebee exposes its camera feeds over plain HTTP MJPEG, so any browser on the same Wi-Fi can view them — no ROS client, no plugin. The stream server is launched automatically by `bumblebee.service`.

## What's Running

| Component | Where | Port |
|---|---|---|
| `ros_mjpeg_server.py` | `~/ros2_ws/install/bumblebee/lib/bumblebee/` | `0.0.0.0:8080` (HTTP / MJPEG) |
| `rosbridge_websocket` | rosbridge_suite | `0.0.0.0:9090` (WebSocket) |

Both are started by `bumblebee.launch.py`. The drone advertises both ports over Bonjour (service `_bumblebee._tcp`, TXT `mjpeg=8080` and `rosbridge=9090`), which is how the GCS finds them. If they aren't responding, the most common cause is that `bumblebee.service` is not running — check first with `systemctl status bumblebee` ([System-Self-Check](System‐Self‐Check)).

## Endpoints

Open these in any browser while your workstation is on the same Wi-Fi as the drone (see [Wi-Fi-Connection](Wi‐Fi‐Connection)). Instead of `<drone-ip>` you can use the drone's name, `bumblebee-xxxx.local`. On the drone's own hotspot `Bumblebee-XXXX` the drone is at `10.42.0.1`.

### Live MJPEG streams

| URL | What you see |
|---|---|
| `http://<drone-ip>:8080/stream?topic=/main_camera/image_raw` | Downward camera, greyscale, post-`camera_fix` |
| `http://<drone-ip>:8080/stream?topic=/aruco_detect/debug` | Downward camera with detected ArUco markers drawn in (*ArUco* tab in the GCS) |
| `http://<drone-ip>:8080/stream?topic=/aruco_map/image` | Top-down ArUco map picture (the map view in the GCS) |
| `http://<drone-ip>:8080/stream?topic=/second_camera/image_raw` | Forward camera |

> **ArUco pictures only in flight.** `aruco_detect` processes camera frames only while the drone is **armed or in OFFBOARD** (`gate_by_flight_state`), so `/aruco_detect/debug` and `/aruco_map/image` stay empty on the ground. The plain camera streams always work.

Optional query parameters, taken from the **first** viewer of a topic: `quality` (JPEG 1–100, default 60), `fps` (default 5, `0` = uncapped), `width` (default 320 px, `0` = full size; aspect ratio is kept). Example: `.../stream?topic=/main_camera/image_raw&fps=10&width=640`.

`/main_camera/camera_markers` is not an image — it is the RViz camera model (`visualization_msgs/MarkerArray`) — and cannot be streamed.

### Single frame snapshot

The server has only the `/stream` endpoint (any other path returns `400 Use /stream?topic=/camera/image_raw`). To save one frame, read the first image from the stream — e.g. with the Python snippet under [Pull frames in Python](#pull-frames-in-python-from-your-workstation), or:

```bash
ffmpeg -i 'http://<drone-ip>:8080/stream?topic=/main_camera/image_raw' -frames:v 1 frame.jpg
```

### rosbridge WebSocket

```text
ws://<drone-ip>:9090
```

For programmatic browser access — subscribe to topics, call services, publish goals, all from JavaScript via `roslibjs`. The web UI in `www/` uses this for telemetry and the joystick.

## Topic Frame Rates

The downward camera is the perception sensor. Both cameras go through `camera_fix.py`, which republishes every frame (it drops rows, not frames):

| Stage | Rate | Why |
|---|---|---|
| `v4l2_camera_node` raw YUYV | camera rate (main camera requests 30 fps) | Sensor output via the libcamera shim |
| `camera_fix.py` greyscale (`mono8`) | same as input (code comments: ≥ 22 Hz on the Pi 5) | Keeps every 5th row (luma only) to bypass the PiSP ISP 5-row stride artifact |
| `aruco_detect` markers out | up to the camera rate | Limited by source and CPU; only while armed or in OFFBOARD |
| MJPEG stream | `fps` query parameter (default 5) | Throttled per topic by `ros_mjpeg_server.py` |

> Background: the PiSP image-signal processor on the Pi 5 emits YUYV with a 5-row repeating tile pattern when fed from the OV5647 sensors at certain resolutions. `camera_fix.py` keeps every 5th row, takes the Y (luma) plane and repeats each row 5 times — a greyscale image at the declared size, with reduced vertical detail. Earlier versions of this page described an RGB, 10 Hz output; that was a stale copy of `camera_fix.py` that did not run on the image. See [Camera](Camera) for the full pipeline.

## Watching from a Script

### `mpv` or `ffplay` (CLI)

```bash
mpv 'http://<drone-ip>:8080/stream?topic=/main_camera/image_raw'
ffplay 'http://<drone-ip>:8080/stream?topic=/main_camera/image_raw'
```

### Embedded `<img>` tag

```html
<img src="http://<drone-ip>:8080/stream?topic=/main_camera/image_raw&width=640"
     width="640" height="480">
```

The MJPEG stream is a single multipart/x-mixed-replace HTTP response — browsers handle it natively in `<img>` tags.

### Pull frames in Python from your workstation

```python
import cv2
cap = cv2.VideoCapture('http://<drone-ip>:8080/stream?topic=/main_camera/image_raw')
ok, frame = cap.read()
cv2.imwrite('snap.jpg', frame)
```

(OpenCV's FFmpeg backend speaks MJPEG-over-HTTP natively.)

## Verifying Locally on the Drone

```bash
ros2 topic hz /main_camera/image_raw          # should follow the camera rate
ros2 topic hz /aruco_detect/markers           # only while armed or in OFFBOARD
ros2 topic info /main_camera/image_raw -v     # publisher count, QoS
```

If `ros2 topic hz` shows 0 Hz but `ros2 topic list` includes the topic, no publisher is alive — check `/main_camera_fix` in `ros2 node list`.

## Common Errors

| Symptom | Cause | Fix |
|---|---|---|
| Black stream in browser | Camera node not running | `systemctl status bumblebee`; restart stack |
| First frame appears, then frozen | Wrong topic name in URL | Check spelling, see endpoints table |
| Streams and GCS telemetry freeze 1–2 min after boot | Before 1.0.1: Fast DDS shared-memory transport stopped the drone's nodes exchanging data (Fast-DDS #6569) | Update to 1.0.1 (Fast DDS over UDP; `bumblebee-ros-watchdog` restarts the ROS services when PX4 is disarmed). On the ground: `sudo systemctl restart bumblebee`. See [Known Issues](Known‐Issues) |
| `Connection refused` on :8080 | `ros_mjpeg_server.py` didn't start | `grep mjpeg /tmp/bumblebee.log` |
| Stream lags by several seconds | Wi-Fi RSSI low | Move closer to the access point your drone and workstation are using |
| `/aruco_detect/debug` or `/aruco_map/image` empty on the ground | Expected — ArUco detection runs only while armed or in OFFBOARD | Nothing to fix — it appears during an armed flight. On the ground, check the map with `/main_camera/image_raw` |
| `/aruco_detect/debug` empty in flight | `aruco_detect` node missing, no markers in frame, or `aruco_map` not configured | Check `ros2 node list`, confirm the default 7-marker map is loaded, then [System-Self-Check](System‐Self‐Check) |
| `400 Use /stream?topic=...` | Wrong path (e.g. `/snapshot`) or no `topic=` | Use `/stream?topic=<image topic>` |
| Vertical 5-row banding visible | `camera_fix` bypassed | Confirm `/main_camera_fix` is running |

## See Also

- [System-Self-Check](System‐Self‐Check) — verify the stack and rates
- [System-Services](System‐Services) — every systemd unit and its log
- [Wi-Fi-Connection](Wi‐Fi‐Connection) — reach the drone from your workstation

**Related**: [Camera](Camera) · [Raspberry Pi Overview](Raspberry‐Pi‐Overview) · [Ground Control Station](Ground‐Control‐Station) · [System Services](System‐Services) · [Visualization rviz rqt](Visualization‐rviz‐rqt)

---

◀ **Previous**: [System Self-Check](System‐Self‐Check) · **Up**: [Home](Home) · **Next**: [System Services](System‐Services) ▶

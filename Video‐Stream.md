# Video Stream

The Bumblebee exposes its camera feeds over plain HTTP MJPEG, so any browser on the same Wi-Fi can view them — no ROS client, no plugin. The stream server is launched automatically by `bumblebee.service`.

## What's Running

| Component | Where | Port |
|---|---|---|
| `ros_mjpeg_server.py` | `~/ros2_ws/install/bumblebee/lib/bumblebee/` | `0.0.0.0:8080` (HTTP / MJPEG) |
| `rosbridge_websocket` | rosbridge_suite | `0.0.0.0:9090` (WebSocket) |

Both are started by `bumblebee.launch.py`. If they aren't responding, the most common cause is that `bumblebee.service` is not running — check first with `systemctl status bumblebee` ([System-Self-Check](System‐Self‐Check)).

## Endpoints

Open these in any browser while your workstation is on the same Wi-Fi as the drone (see [Wi-Fi-Connection](Wi‐Fi‐Connection)). In AP fallback mode, replace `<drone-ip>` with `192.168.11.1`.

### Live MJPEG streams

| URL | What you see |
|---|---|
| `http://<drone-ip>:8080/stream?topic=/main_camera/image_raw` | Raw downward camera, 10 Hz, post-`camera_fix` |
| `http://<drone-ip>:8080/stream?topic=/main_camera/camera_markers` | Downward camera with detected ArUco markers overlaid |
| `http://<drone-ip>:8080/stream?topic=/aruco_detect/debug` | Detection quality debug overlay (corner quality, yaw lock) |
| `http://<drone-ip>:8080/stream?topic=/second_camera/image_raw` | Forward camera |

### Single frame snapshot

```text
http://<drone-ip>:8080/snapshot?topic=/main_camera/image_raw
```

Returns one JPEG (Content-Type: `image/jpeg`). Useful for scripted screenshots:

```bash
curl -o frame.jpg 'http://<drone-ip>:8080/snapshot?topic=/main_camera/image_raw'
```

### rosbridge WebSocket

```text
ws://<drone-ip>:9090
```

For programmatic browser access — subscribe to topics, call services, publish goals, all from JavaScript via `roslibjs`. The web UI in `www/` uses this for telemetry and the joystick.

## Topic Frame Rates

The downward camera is the perception sensor. It is intentionally throttled to **10 Hz** by `camera_fix.py`:

| Stage | Rate | Why |
|---|---|---|
| `v4l2_camera_node` raw YUYV | 50 Hz | Sensor native |
| `camera_fix.py` decimated RGB | 10 Hz | Extracts every 5th row to bypass the PiSP ISP 5-row stride artifact |
| `aruco_detect` markers out | up to 10 Hz | Limited by source |

The forward camera does not run through `camera_fix.py` and streams at its native frame rate.

> Background: the PiSP image-signal processor on the Pi 5 emits YUYV with a 5-row repeating tile pattern when fed from the OV5647 sensors at certain resolutions. `camera_fix.py` extracts every 5th row and converts YUYV→RGB, sacrificing vertical resolution for a usable image. See [Camera](Camera) for the full pipeline.

## Watching from a Script

### `mpv` or `ffplay` (CLI)

```bash
mpv 'http://<drone-ip>:8080/stream?topic=/main_camera/image_raw'
ffplay 'http://<drone-ip>:8080/stream?topic=/main_camera/image_raw'
```

### Embedded `<img>` tag

```html
<img src="http://<drone-ip>:8080/stream?topic=/main_camera/camera_markers"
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
ros2 topic hz /main_camera/image_raw          # should print ~ 10 Hz
ros2 topic hz /main_camera/camera_markers     # rate matches markers found
ros2 topic info /main_camera/image_raw -v     # publisher count, QoS
```

If `ros2 topic hz` shows 0 Hz but `ros2 topic list` includes the topic, no publisher is alive — check `/main_camera_fix` in `ros2 node list`.

## Common Errors

| Symptom | Cause | Fix |
|---|---|---|
| Black stream in browser | Camera node not running | `systemctl status bumblebee`; restart stack |
| First frame appears, then frozen | Wrong topic name in URL | Check spelling, see endpoints table |
| `Connection refused` on :8080 | `ros_mjpeg_server.py` didn't start | `grep mjpeg /tmp/bumblebee.log` |
| Stream lags by several seconds | Wi-Fi RSSI low | Move closer to the access point your drone and workstation are using |
| Stream shows but no ArUco overlay on `/main_camera/camera_markers` | `aruco_detect` node missing | Check `ros2 node list`, then [System-Self-Check](System‐Self‐Check) |
| `/aruco_detect/debug` empty | No markers in frame, or `aruco_map` not configured | Confirm the default 7-marker map is loaded |
| Vertical 5-row banding visible | `camera_fix` bypassed | Confirm `/main_camera_fix` is running |

## See Also

- [System-Self-Check](System‐Self‐Check) — verify the stack and rates
- [System-Services](System‐Services) — every systemd unit and its log
- [Wi-Fi-Connection](Wi‐Fi‐Connection) — reach the drone from your workstation

**Related**: [Camera](Camera) · [Raspberry Pi Overview](Raspberry‐Pi‐Overview) · [Ground Control Station](Ground‐Control‐Station) · [System Services](System‐Services) · [Visualization rviz rqt](Visualization‐rviz‐rqt)

---

◀ **Previous**: [System Self-Check](System‐Self‐Check) · **Up**: [Home](Home) · **Next**: [System Services](System‐Services) ▶

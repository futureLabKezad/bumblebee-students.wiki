# Vision Pose Pipeline

This chapter follows a single byte of position data from a pixel in the downward camera all the way into the PX4 EKF2. Understanding this path is the prerequisite for debugging "the drone jumped when I switched to OFFBOARD" or "vpe is publishing but PX4 doesn't see it".

> **About the gate.** The flash default for `EKF2_EV_CTRL` on this drone is `15` (vision fusion enabled — see [PX4 Params Backup](PX4‐Params‐Backup)). On the current stack (V1.0.0-beta and 1.0.1) `vpe_fix.py` does **not** change it: it gates vision by publishing `/mavros/mavros/pose_cov` or withholding it (when armed, only in OFFBOARD with fresh markers), and it refuses any request to set `EKF2_EV_CTRL = 0` while armed. Older versions flipped `EKF2_EV_CTRL` between `0` and `15`; the `EKF2_EV_CTRL` parts of the gate description and code excerpts below describe that older version. Also, `aruco_detect` only processes camera frames while the drone is armed or in OFFBOARD (`gate_by_flight_state`), so on the ground there is no vision pose to publish.

The pipeline:

<img width="1836" height="856" alt="Image Jun 1, 2026 at 12_08_29 PM" src="https://github.com/user-attachments/assets/f1f3c4b1-1b48-4507-989c-35ba0b0f24a4" />


Related:
- [System-Architecture](System‐Architecture)
- [MAVROS-Integration § Vision pose](MAVROS‐Integration#vision-pose-mavrosmavrospose_cov-not-mavrosvision_posepose) — why the topic name is what it is
- [TF-Frames](TF‐Frames) — `aruco_map` subtree
- [Launch-Pipeline § ArUco pipeline](Launch‐Pipeline#aruco-pipeline-delayed-include)

## Roles in the pipeline

| Component | File | Role |
|---|---|---|
| `aruco_detect.py` | `~/ros2_ws/src/bumblebee/src/python/aruco_detect.py` | OpenCV-based detector. Loads a 7-marker map. Solves the drone's pose in the map frame from any subset of visible markers. Publishes `/aruco_map/pose` and per-marker TFs. |
| `vpe_fix.py` | `~/ros2_ws/src/bumblebee/src/python/vpe_fix.py` | **The lynchpin.** Gates vision_pose by armed-state and flight-mode. Sets `EKF2_EV_CTRL` accordingly. Republishes the latest ArUco pose at a fixed 30 Hz. Drops stale poses. |
| MAVROS vision_pose plugin | apt | Subscribes to `~/pose_cov` (`/mavros/mavros/pose_cov`). Converts to MAVLink `ODOMETRY` / `VISION_POSITION_ESTIMATE`. Sends to PX4. |
| PX4 EKF2 | FCU firmware | Estimator. With `EKF2_EV_CTRL=15`, fuses vision pose (horizontal + vertical position + velocity + yaw) with the IMU and barometer. |

## vpe_fix.py — full source walkthrough

The file is 167 lines. Its job description from the docstring:

```python
"""
vpe_fix.py -- publishes vision_pose at 30Hz using last known pose.

Fills gaps between sparse ArUco detections so PX4 EKF stays valid.
No smoothing filter here -- the PX4 EKF handles noise internally via
EKF2_EVP_NOISE. Adding a filter here only introduces lag in the control loop.

MAVROS 2.x topic note:
  The vision_pose plugin subscribes to ~/pose_cov (/mavros/mavros/pose_cov).
  Publishing PoseWithCovarianceStamped there reaches MAVROS correctly.

Gate logic:
  VPE is sent AND EKF2_EV_CTRL=15 (vision fusion ON) when:
    1. Drone is DISARMED -- pre-arm EKF warm-up so there is no position jump
       when OFFBOARD starts.
    2. Mode is OFFBOARD (autonomous flight).
  VPE is blocked AND EKF2_EV_CTRL=0 (vision fusion OFF) when:
    - Drone is ARMED in non-OFFBOARD mode (manual RC, POSCTL, STABILIZED).
      PX4 uses its own sensors exclusively; ArUco must not interfere.

Staleness:
  VPE is only published while the ArUco pose is fresh (< POSE_TIMEOUT seconds
  old). When the marker is lost, stale data is NOT sent. PX4 EKF falls back
  to barometer + IMU rather than drifting sideways on a frozen estimate.
"""
```

### Constants

```python
_POS_VARIANCE   = 0.30 ** 2   # 0.0900 m^2  XY
_POS_Z_VARIANCE = 2.00 ** 2   # 4.0000 m^2  Z (loose -- baro handles altitude)
_YAW_VARIANCE   = 0.05 ** 2   # 0.0025 rad^2

_POSE_TIMEOUT   = 0.5          # seconds before stale pose stops being published

_EV_CTRL_ON  = 15  # bits: horizontal + vertical + velocity + yaw fusion
_EV_CTRL_OFF = 0   # vision fusion completely disabled
```

### Subscriptions

```python
state_qos = QoSProfile(
    depth=1,
    reliability=ReliabilityPolicy.RELIABLE,
    durability=DurabilityPolicy.TRANSIENT_LOCAL,
)
self.create_subscription(State, '/mavros/state', self.state_callback, state_qos)
self.create_subscription(
    PoseWithCovarianceStamped, '/aruco_map/pose',
    self.aruco_map_callback, 1)
self.create_subscription(
    MarkerArray, '/aruco_detect/markers',
    self.markers_callback, 1)
self.create_timer(1.0 / 30.0, self.publish_timer)
```

| Subscription | Topic | QoS | Purpose |
|---|---|---|---|
| `state_callback` | `/mavros/state` | RELIABLE + TRANSIENT_LOCAL | Watch `armed` and `mode` to decide gate state |
| `aruco_map_callback` | `/aruco_map/pose` | RELIABLE depth 1 (default) | Receive the latest computed pose |
| `markers_callback` | `/aruco_detect/markers` | RELIABLE depth 1 | Only used to populate `visible_ids` for log lines |
| timer | — | — | Fires at 30 Hz to publish (or skip) |

### Publisher

```python
self.vpe_pub = self.create_publisher(
    PoseWithCovarianceStamped, '/mavros/mavros/pose_cov', 1)
```

Topic name is **`/mavros/mavros/pose_cov`**, not `/mavros/vision_pose/pose`. See [MAVROS-Integration § Vision pose](MAVROS‐Integration#vision-pose-mavrosmavrospose_cov-not-mavrosvision_posepose) for why.

### Gate logic

```python
def state_callback(self, msg):
    """Gate VPE and EKF2_EV_CTRL based on arm state and flight mode."""
    was_active = self.vpe_active
    in_offboard = (msg.mode == 'OFFBOARD')
    pre_arm = not msg.armed
    self.vpe_active = in_offboard or pre_arm

    if self.vpe_active != was_active:
        reason = 'OFFBOARD' if in_offboard else ('disarmed' if pre_arm else msg.mode)
        if self.vpe_active:
            self.get_logger().info('vpe_fix: gate OPEN (%s) -> EKF2_EV_CTRL=%d' % (
                reason, _EV_CTRL_ON))
            self._set_ev_ctrl(_EV_CTRL_ON)
        else:
            self.get_logger().info('vpe_fix: gate CLOSED (armed, mode=%s) -> EKF2_EV_CTRL=%d' % (
                msg.mode, _EV_CTRL_OFF))
            self._set_ev_ctrl(_EV_CTRL_OFF)
```

The truth table:

| `armed` | `mode` | Gate | `EKF2_EV_CTRL` |
|---|---|---|---|
| `false` | (any) | **OPEN** | 15 (vision ON) |
| `true` | `OFFBOARD` | **OPEN** | 15 (vision ON) |
| `true` | `POSCTL` | CLOSED | 0 (vision OFF) |
| `true` | `STABILIZED` | CLOSED | 0 |
| `true` | `AUTO.LAND` | CLOSED | 0 |
| `true` | `MANUAL` | CLOSED | 0 |

Why pre-arm = open: PX4 EKF2 needs ~2 seconds of consistent vision_pose before it will accept it as a reference. If we waited until OFFBOARD to start feeding vision, the first OFFBOARD command would arrive with a still-warming EKF, and the drone would jump as the EKF snapped to the new estimate. By publishing while disarmed, EKF2 is already settled by the time the student calls `drone.takeoff()`.

Why armed + non-OFFBOARD = closed: in manual RC flight (POSCTL / STABILIZED), the pilot expects the drone to respond to stick input only. Feeding vision pose would let ArUco yank the position estimate around the pilot's commands. Cut it off completely.

### EKF2_EV_CTRL setter

```python
def _set_ev_ctrl(self, value):
    """Set EKF2_EV_CTRL via MAVROS ParamSetV2 (non-blocking)."""
    if not self.param_client.service_is_ready():
        return
    pval = ParameterValue()
    pval.type = ParameterType.PARAMETER_INTEGER
    pval.integer_value = value
    req = ParamSetV2.Request()
    req.param_id = 'EKF2_EV_CTRL'
    req.value = pval
    future = self.param_client.call_async(req)
    future.add_done_callback(
        lambda f: self.get_logger().info(
            'vpe_fix: EKF2_EV_CTRL=%d %s' % (
                value, 'OK' if f.result() and f.result().success else 'FAIL')))
```

Notes:

- Async — `call_async()` returns immediately, the done-callback logs success/failure.
- If the param service isn't ready yet (e.g. during very early boot), we just skip the call.
- `_EV_CTRL_ON = 15` is the bitmask: bit 0 = horizontal position, bit 1 = vertical position, bit 2 = velocity, bit 3 = yaw. All four enabled.

`set_params.py` does **not** touch `EKF2_EV_CTRL`. `vpe_fix.py` is the only place this PX4 parameter is written from. Treat `vpe_fix.py` as the single owner of the vision-fusion switch.

### ArUco pose handler

```python
def aruco_map_callback(self, msg):
    self.last_pose = msg.pose.pose
    self.last_pose_time = self.get_clock().now()
    if any(msg.pose.covariance):
        self.last_cov = list(msg.pose.covariance)
    else:
        self.last_cov = None
```

Two things to notice:

- We don't republish here — only update the cache. Publishing happens on the 30 Hz timer.
- If `aruco_detect` provides a non-zero covariance, we pass it through. Otherwise we substitute the fixed fallback (see below).

### Markers handler — log only

```python
def markers_callback(self, msg):
    self.visible_ids = [m.id for m in msg.markers]
```

This list is only used in the periodic log line. It is not used to decide whether to publish.

### Publish timer

```python
def publish_timer(self):
    if self.last_pose is None or not self.vpe_active:
        return
    age = (self.get_clock().now() - self.last_pose_time).nanoseconds / 1e9
    if age > _POSE_TIMEOUT:
        return

    out = PoseWithCovarianceStamped()
    out.header.stamp = self.get_clock().now().to_msg()
    out.header.frame_id = 'map'
    out.pose.pose = self.last_pose

    if self.last_cov is not None:
        out.pose.covariance = self.last_cov
    else:
        cov = [0.0] * 36
        cov[0]  = _POS_VARIANCE
        cov[7]  = _POS_VARIANCE
        cov[14] = _POS_Z_VARIANCE
        cov[21] = 1e6
        cov[28] = 1e6
        cov[35] = _YAW_VARIANCE
        out.pose.covariance = cov

    self.vpe_pub.publish(out)
    self.published += 1
    if self.published % 90 == 1:
        self.get_logger().info(
            'vpe_fix: published %d | z=%.3f | markers=%s' % (
                self.published, out.pose.pose.position.z, self.visible_ids))
```

Three gates between "have data" and "publish":

1. `self.last_pose is None` — no ArUco pose received yet → skip.
2. `not self.vpe_active` — gate is closed (armed non-OFFBOARD) → skip.
3. `age > _POSE_TIMEOUT` (0.5 s) — last ArUco update was too long ago → skip.

If all three pass, we rebuild a message with **the current clock as the stamp** (not the original ArUco stamp — this is intentional, see "Why timestamp now?" below), the cached pose, and either the cached covariance or the fallback.

### Why publish 30 Hz when ArUco gives ~10 Hz?

PX4 EKF2 has a vision-pose timeout (`EKF2_EV_DELAY` plus a margin). If the topic gaps exceed that, EKF2 marks the vision source unhealthy and starts fading its weight. 10 Hz with jitter is borderline; some frames may be 150 ms apart, others 50 ms. By republishing at a stable 30 Hz with the latest cached value, EKF2 sees a metronome — no jitter from the perspective of the estimator.

The cost is that we are repeating samples up to 3× in a row when ArUco is running at 10 Hz. This is fine: EKF2 already does covariance-weighted fusion. Identical repeat samples contribute the same information; they don't *add* false information.

### Why timestamp now, not the original ArUco stamp?

If we kept the original ArUco stamp, PX4 EKF2's "vision pose is K ms old" calculation would gradually shift the apparent age forward by up to 90 ms (the gap between two ArUco frames at 10 Hz). EKF2 has a parameter `EKF2_EV_DELAY` for the expected fixed latency of the vision source; using `now()` as the stamp keeps that latency constant.

This is a deliberate choice and the docstring explicitly endorses it ("No smoothing filter here -- the PX4 EKF handles noise internally").

### Why no smoothing filter here?

PX4 EKF2 already runs a Kalman update at 250 Hz with explicit vision-noise parameters (`EKF2_EVP_NOISE` for position, `EKF2_EVV_NOISE` for velocity, `EKF2_EVA_NOISE` for angle). Adding a low-pass here would introduce extra lag *and* duplicate work the estimator is already doing. The cleanest design is: `vpe_fix` does staleness gating; PX4 does noise filtering. Don't mix layers.

### Covariance fallback

When `aruco_detect` provides zero covariance (`all(msg.pose.covariance) == 0`), `vpe_fix` substitutes fixed values:

| Diagonal entry | Value | Meaning |
|---|---|---|
| `cov[0]` (x) | 0.09 m² (σ = 0.30 m) | XY position variance — reasonable for ArUco at our marker sizes |
| `cov[7]` (y) | 0.09 m² | same |
| `cov[14]` (z) | 4.0 m² (σ = 2.0 m) | **Loose** — baro is more accurate at altitude than ArUco-from-down-camera, so we let EKF2 weight it down |
| `cov[21]` (roll) | 1e6 | Effectively infinite — IMU does roll/pitch much better than ArUco |
| `cov[28]` (pitch) | 1e6 | same |
| `cov[35]` (yaw) | 0.0025 rad² (σ = 0.05 rad ≈ 2.9°) | Tight — ArUco gives good yaw |

Setting roll/pitch covariance to `1e6` is the standard way to tell EKF2 "do not use this measurement for this axis". Vision is contributing horizontal position and yaw; IMU handles attitude.

### Log marker

```
[vpe_fix.py-20] [INFO] [...] [vpe_publisher]: vpe_fix: published 19801 | z=0.392 | markers=[0]
```

One line every 90 publications (≈ 3 s at 30 Hz). Tells you:

- How many vision_pose messages have been sent total (`published`)
- Current altitude (`z`)
- Which marker IDs are currently visible (`markers`)

If you see `markers=[]` for more than 2 s while the drone should be looking at markers, ArUco is not detecting — flicker the camera or check `/main_camera/image_raw`.

## Topic flow at a glance

| Topic | Publisher | Subscriber |
|---|---|---|
| `/main_camera/image_raw` | `camera_fix.py` | `aruco_detect.py`, `camera_markers` |
| `/main_camera/camera_info` | `camera_fix.py` | `aruco_detect.py` |
| `/aruco_detect/markers` | `aruco_detect.py` | `vpe_fix.py`, `camera_markers` |
| `/aruco_detect/debug` | `aruco_detect.py` | `ros_mjpeg_server` (web stream) |
| `/aruco_map/pose` | `aruco_detect.py` | `vpe_fix.py` |
| `/mavros/state` | `/mavros` | `vpe_fix.py` |
| `/mavros/mavros/pose_cov` | `vpe_fix.py` | MAVROS vision_pose plugin |

## Common errors

| Symptom | Likely cause | Fix |
|---|---|---|
| QGroundControl: `ekf2_aid_src_ev_pos` flag not set | Either gate is CLOSED (armed in POSCTL/etc.) or `vpe_fix` is not running | Check `/mavros/state` mode; check `ros2 node list \| grep vpe` |
| Drone jumps when entering OFFBOARD | ArUco pose was stale, EKF2 corrected hard | Make sure markers are visible and `vpe_fix` log says `gate OPEN` for ≥2 s before takeoff. Use `drone.check_aruco()` and `drone.wait_position_stable()` in scripts. |
| `EKF2_EV_CTRL=15 FAIL` in log | Param service not ready, or PX4 rejected the value | Restart `bumblebee.service`; check `/mavros/statustext/recv` for PX4 error |
| `vpe_fix: published 0` log line persists | Either no ArUco pose ever received, or gate never opened | Verify `/aruco_map/pose` has a publisher: `ros2 topic info /aruco_map/pose -v`. Check `vpe_active` by toggling armed/mode. |
| Altitude oscillates after vpe goes active | Z covariance too tight, EKF2 fighting baro | Already mitigated — `cov[14] = 4.0` is loose by design. If still happens, check `EKF2_EVP_NOISE`. |
| `vpe_fix: gate CLOSED (armed, mode=POSCTL)` immediately after arming | This is correct behaviour — vision is intentionally disabled in manual modes | Not a bug |
| ArUco visible but `markers=[]` in vpe log | `/aruco_detect/markers` subscription broken or `aruco_detect` not publishing | `ros2 topic hz /aruco_detect/markers` |

## Sanity check sequence

To verify the pipeline end-to-end:

```bash
ssh lb@<drone-ip>

# 1. ArUco detector is publishing markers
ros2 topic hz /aruco_detect/markers

# 2. ArUco map pose is computed
ros2 topic hz /aruco_map/pose

# 3. vpe_fix is publishing
ros2 topic hz /mavros/mavros/pose_cov

# 4. MAVROS is forwarding (look at the vpe MAVLink stream)
#    PX4 console: `listener vehicle_visual_odometry`

# 5. EKF2 accepts it — in QGroundControl:
#    Analyze Tools → MAVLink Inspector → vehicle_estimator_status_flags
#    look for control_status_flags_ev_pos = true
```

If steps 1–3 pass but step 5 fails, suspect `EKF2_EV_CTRL`. If 1–2 pass but 3 doesn't, suspect gate state in `vpe_fix`. If 1 fails, the issue is upstream — camera, image_fix, or detection thresholds.

**Related**: [ArUco Markers](ArUco‐Markers) · [Camera](Camera) · [MAVROS Integration](MAVROS‐Integration) · [TF Frames](TF‐Frames) · [Optical Flow](Optical‐Flow)

---

◀ **Previous**: [TF Frames](TF‐Frames) · **Up**: [Home](Home) · **Next**: [Logs](Logs) ▶

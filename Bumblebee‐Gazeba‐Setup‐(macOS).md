# Bumblebee-Gazeba-Setup-(macOS)

> **Platform note:** This page documents the **macOS** version of the instructions — specifically **macOS 26 (Tahoe), Apple Silicon (arm64)**. Steps, paths, and workarounds below are macOS-specific and do not apply as-is to Linux.

Guide to the Bumblebee simulator on macOS arm64 (Tahoe 26). Covers: first-time setup via `install.sh`, the typical work cycle, Gazebo GUI tips, and a breakdown of the familiar gotchas.

---

## Contents

- [1. Installing on a new Mac](#1-installing-on-a-new-mac)
- [2. Running the simulation](#2-running-the-simulation)
- [3. Flying — flight scripts](#3-flying--flight-scripts)
- [4. Gazebo GUI — tips](#4-gazebo-gui--tips)
- [5. Troubleshooting](#5-troubleshooting)
- [6. Useful commands](#6-useful-commands)
- [7. File structure](#7-file-structure)

---

## 1. Installing on a new Mac

### Prerequisites

- macOS 26 (Tahoe) on Apple Silicon (M1/M2/M3/M4)
- Xcode Command Line Tools: `xcode-select --install`
- Internet access (pulls brew, PX4, conda packages)
- ~20 GB free disk space
- 1–2 hours for the first PX4 + colcon build

### Steps

```bash
# 1. Download and unpack the bundle
cd ~
tar -xzf ~/Downloads/bumblebee_install.tar.gz
# → creates ~/bumblebee_install/

# 2. Run the installer
bash ~/bumblebee_install/install.sh
```

The script is **idempotent** — you can rerun it as many times as you like. If it fails at some step, fix it by hand and run again — it will resume from the same place.

### What happens, step by step

1. `preflight` — checks arm64 / Tahoe / Xcode CLT
2. `brew` — Homebrew + Brewfile (gz-sim10, gz-transport15, ruby, tmux, gstreamer, opencv, miniforge)
3. `conda` — Miniforge + RoboStack env `bumblebee` (ros-jazzy-desktop + mavros + ros-gz-*)
4. `px4` — clone PX4-Autopilot, checkout the pin, apply patches for gz-sim10, build `gz_x500_mono_cam_down_clover_aruco`
5. `ws` — copy `src/` into `~/bumblebee_ws/src/`
6. `colcon` — `colcon build --merge-install`
7. `symlinks` — typesupport dylibs → conda env lib (SIP fix for Tahoe)
8. `cyclonedds` — places `cyclonedds_lo0.xml` into install/share
9. `smoke` — `gz sim --versions`, import rclpy, check `ros2 pkg prefix bumblebee_sim`

### Run a single step on its own

```bash
STEP=symlinks bash ~/bumblebee_install/install.sh   # after every colcon build
STEP=px4 bash ~/bumblebee_install/install.sh        # if you change PX4_COMMIT
STEP=smoke bash ~/bumblebee_install/install.sh      # check only
```

Available steps: `preflight brew conda px4 ws colcon symlinks cyclonedds smoke all`

---

## 2. Running the simulation

```bash
~/bumblebee_ws/install/share/bumblebee_sim/scripts/run_sim.sh
```

The script creates **5 tmux panes** in the `bumblebee_sim` session:

| Pane | What | Command inside |
|------|------|----------------|
| 0 | PX4 SITL + gz server + Gazebo GUI | `make px4_sitl gz_x500_mono_cam_down_clover_aruco` |
| 1 | ROS 2 launch (mavros, simple_offboard, aruco_detect, ros_gz_bridge) | `ros2 launch bumblebee_sim bumblebee_sim.launch.py` |
| 2 | VPE ground-truth bridge | `python3 vpe_groundtruth.py` |
| 3 | Flight shell (for user scripts) | `cd examples` + ready env |
| 4 | LED default static (front=green, rear=red, sides=cyan) | `python3 led_static.py` |

### Attach to the session

```bash
tmux attach -t bumblebee_sim
```

tmux navigation:
- `Ctrl+B`, then arrows → switch pane
- `Ctrl+B`, then `d` → detach (session keeps running)
- `Ctrl+B`, then `[` → enter copy mode (scroll up with arrows / `q` to exit)

### Stop everything

```bash
tmux kill-session -t bumblebee_sim
```

This kills PX4 + ROS + VPE + LED with one command. The Gazebo GUI closes together with pane 0.

---

## 3. Flying — flight scripts

### Preparation (prearm)

By default PX4 SITL won't arm without GPS/mag/heading guarantees. Before your first flight, run once:

```bash
~/bumblebee_ws/install/share/bumblebee_sim/scripts/sim_prearm.sh
```

What it does: loads the real drone parameters from `params/imb_real.txt`, then applies sim-specific overrides (EKF2_MAG_CHECK=0, COM_RC_IN_MODE=4, EKF2_EV_CTRL=15 — vision fusion, etc.). After ~5 s, pane 0 should show `INFO [commander] Ready for takeoff!`.

### Running a script

In **pane 2** (flight shell):

```bash
sim-run simple_flight.py    # takeoff + forward/back + land. The simplest.
sim-run flight.py           # 1 marker preflight → takeoff 0.8 m → hover 10 s → land
sim-run flight_marker.py    # tour 2 markers in a rectangle + land
sim-run navigate_wait.py    # minimal navigate test
sim-run led_strip.py        # 30 s of LED animation (police strobe + running light)
```

`sim-run` is a wrapper that injects the `drone_sim.py` shim. It mocks I2C calls (`set_led`, `set_servo_angle`) onto gz commands, so scripts from the real drone work in the sim without edits.

### What to do if the drone behaves oddly

- **`Drone disarmed unexpectedly`** in the log → `Accel #0 fail: TIMEOUT!` from pane 0 (PX4). This is a known sim flake; the gz bridge sometimes drops IMU data. The script recovers and usually manages to land.
- **`Navigate failed: State timeout, check mavros settings`** → the same IMU flake; mavros lost connection for a second.
- **EKF z drifts negative** on the ground → cosmetic, not critical. EKF will restore zero once the drone takes off.

---

## 4. Gazebo GUI — tips

### Enable first-person / follow camera

In the GUI: `Camera → Follow target`, select `x500_mono_cam_down_0`. This centers the view on the drone.

### If the Gazebo window didn't open

Check:
1. **Process alive:** `pgrep -f gz-sim-main`. There should be one with `-g`.
2. **Gazebo Sim is in the Dock** — the gray-cube icon. If it's there but there's no window → Application Not Responding. Most likely the gz server already died (see Troubleshooting below). Force Quit and rerun `run_sim.sh`.
3. **XQuartz DISPLAY leak:** if you have XQuartz installed, its launchd agent pushes `DISPLAY=...org.xquartz:0` into shell sessions. Qt sees DISPLAY and tries the xcb backend instead of Cocoa — the window won't open. Fix:
   ```bash
   unset DISPLAY
   export QT_QPA_PLATFORM=cocoa
   export PATH=/opt/homebrew/opt/ruby/bin:$PATH
   export GZ_IP=127.0.0.1
   gz sim -g
   ```

### Attach the GUI to a running gz server by hand

```bash
PATH=/opt/homebrew/opt/ruby/bin:$PATH GZ_IP=127.0.0.1 gz sim -g
```

(`GZ_IP=127.0.0.1` is mandatory — without it the gz CLI lands off loopback and can't see PX4's server.)

### Check that the server is actually alive

```bash
PATH=/opt/homebrew/opt/ruby/bin:$PATH GZ_IP=127.0.0.1 gz service -l | head
# You should see /world/clover_aruco/scene/info, /gazebo/worlds, etc.
# Empty → the server is dead, restart everything via run_sim.sh.
```

```bash
PATH=/opt/homebrew/opt/ruby/bin:$PATH GZ_IP=127.0.0.1 gz topic -l | head
# /world/clover_aruco/clock and sensor topics
```

### The `clover_aruco` world

In `~/bumblebee_ws/install/share/bumblebee_sim/worlds/clover_aruco.sdf`. Starting layout:

```
aruco_0:  (0.0, 0.0)   — landing pad
aruco_1:  (1.5, 0.0)
aruco_2:  (1.9, 0.0)
aruco_3:  (2.3, 0.0)
aruco_11: (1.5, 0.7)
aruco_12: (1.9, 0.7)
aruco_13: (2.3, 0.7)
```

All 0.2 × 0.2 m. The drone spawns at (0, 0, 0.3) — directly above `aruco_0`. If you edit the layout, remember to sync the map in `flight_marker.py` (`drone.set_aruco_map([...])`).

### Alternative world

```bash
PX4_GZ_WORLD=aruco_bumblebee ~/bumblebee_ws/install/share/bumblebee_sim/scripts/run_sim.sh
```

Available: `clover_aruco` (default), `aruco_bumblebee`.

---

## 5. Troubleshooting

### "It doesn't work" — 30-second diagnosis

```bash
# 1. Is the tmux session alive?
tmux ls

# 2. What's actually running?
ps -axo command | grep -E "px4|gz-sim|vpe_groundtruth|mavros_node" | grep -v grep

# 3. Is PX4 healthy?
tmux capture-pane -t bumblebee_sim:0.0 -p -S -20 | tail -20
# Look for "Ready for takeoff!" — normal. "Accel TIMEOUT" in a row > 30 s → gz server died.

# 4. Is the gz server responding?
PATH=/opt/homebrew/opt/ruby/bin:$PATH GZ_IP=127.0.0.1 gz service -l | head -5
# Empty → the server is dead.
```

### Sim in a "degraded state" (gz server died, PX4 runs without IMU)

Symptoms: repeated `Accel #0 fail: TIMEOUT!` in pane 0, `gz service -l` empty, GUI hangs. Most often after a long-running tmux session (several days).

**Fix:** restart the whole stack.
```bash
tmux kill-session -t bumblebee_sim
~/bumblebee_ws/install/share/bumblebee_sim/scripts/run_sim.sh
~/bumblebee_ws/install/share/bumblebee_sim/scripts/sim_prearm.sh
```

### ROS typesupport broke after `colcon build`

Symptom: a python node fails with `error creating node: error not set` or `type_support is null`.

**Cause:** SIP on Tahoe strips `DYLD_*` env vars on exec, and rmw_cyclonedds_cpp can't find our typesupport dylibs. `colcon build` reinstalls install/lib every time and removes the symlinks.

**Fix:**
```bash
STEP=symlinks bash ~/bumblebee_install/install.sh
```

(Or, in the scripts, `run_sim.sh` makes the symlinks itself at startup — but if you launch nodes manually via `ros2 run`, the symlinks are required.)

### `cyclonedds_lo0.xml not found`, or nodes can't see each other

Symptom: ROS nodes start, but pub/sub doesn't work and MAVROS isn't visible from python.

**Cause:** CycloneDDS by default tries to bind to en0 (Wi-Fi/Ethernet), but PX4 is on lo0 — discovery is lost. `cyclonedds_lo0.xml` forces loopback. `colcon build` periodically removes it.

**Fix:**
```bash
STEP=cyclonedds bash ~/bumblebee_install/install.sh
```

### `gz sim --versions` fails with "Library not loaded"

Brew Ruby isn't on PATH, and system Ruby (SIP-blocked from FFI) can't load the gz dylibs.

**Fix:** add to `~/.zshrc` (once):
```bash
export PATH="/opt/homebrew/opt/ruby/bin:$PATH"
```

### LED animation not visible in Gazebo

If you ran `sim-run led_strip.py` and nothing is flashing in the GUI:

1. **Check that workers are actually sending requests:**
   ```bash
   ps -axo command | grep "gz service -s /world/clover" | grep -v grep | wc -l
   # During the demo there should be 2–7 live processes at once.
   # 0 → subprocess.run timeout is killing each call; check
   # ~/bumblebee_ws/install/share/bumblebee_sim/python/drone_sim.py
   # it should have `timeout=5.0` in _send_led_color and `--timeout 3000` in the gz CLI.
   ```
2. **Check that the model has LED visuals:**
   ```bash
   grep -c '<visual name="led_' ~/bumblebee_ws/src/bumblebee_sim/models/x500_base/model.sdf
   # should be 6
   ```
3. **GUI repaint can lag.** Each gz CLI call takes ~1.5–2 s (Ruby + gz-transport discovery), and an animation at 100 ms/step reaches the GUI as ~1 Hz. That's the ceiling; you can't go faster without Python bindings into gz-transport.

### PX4 won't build

```
fatal error: 'gz/sim10/...' file not found
```

PX4 didn't find brew gz-sim10. Fix:
```bash
export gz_sim_DIR="$(brew --prefix gz-sim10)/lib/cmake/gz-sim10"
STEP=px4 bash ~/bumblebee_install/install.sh
```

```
genromfs: command not found
```

`brew install genromfs` (the Brewfile already includes it, but if you installed by hand — add it).

---

## 6. Useful commands

```bash
# All panes of the current session in one window
tmux attach -t bumblebee_sim

# Capture pane 0 (PX4) without attaching
tmux capture-pane -t bumblebee_sim:0.0 -p -S -50

# Send a pxh command to PX4 without attaching
tmux send-keys -t bumblebee_sim:0.0 "param show EKF2_EV_CTRL" Enter

# Run a flight script in the flight pane
tmux send-keys -t bumblebee_sim:0.2 "sim-run flight.py" Enter

# Force LED state (bypassing the shim queue)
PATH=/opt/homebrew/opt/ruby/bin:$PATH GZ_IP=127.0.0.1 \
  gz service -s /world/clover_aruco/visual_config \
  --reqtype gz.msgs.Visual --reptype gz.msgs.Boolean --timeout 2000 \
  --req 'name: "led_1", parent_name: "base_link", material { ambient { r: 0 g: 1 b: 0 a: 1 } diffuse { r: 0 g: 1 b: 0 a: 1 } emissive { r: 0 g: 1 b: 0 a: 1 } }'

# Restore the default LED pattern after manual commands
sim-run led_static.py
```

---

## 7. File structure

```
~/bumblebee_install/        ← bundle (unpacked once)
├── install.sh              ← run at install time
├── Brewfile
├── environment.yml
├── patches/px4-gz-sim10.patch
└── src/                    ← copied into ~/bumblebee_ws/src/

~/bumblebee_ws/             ← workspace
├── src/                    ← sources (editable)
└── install/                ← colcon build output (do not edit)

~/PX4-Autopilot/            ← PX4 clone patched for gz-sim10
└── build/px4_sitl_default/ ← px4 SITL binary

~/miniforge3/envs/bumblebee/ ← conda env with ROS 2 Jazzy
```

Canonical launch scripts live in:
```
~/bumblebee_ws/install/share/bumblebee_sim/scripts/
├── run_sim.sh      ← main launcher
├── sim_prearm.sh   ← prearm parameters
├── sim-run         ← wrapper for running flight scripts
└── load_real_params.sh
```

**Related**: [Simulator](Simulator) · [Gazebo Setup (Windows)](Gazebo‐Setup‐(Windows)) · [Drone Py API](Drone‐Py‐API) · [Code Examples](Code‐Examples)

---

◀ **Previous**: [Gazebo Setup (Windows)](Gazebo‐Setup‐(Windows)) · **Up**: [Home](Home) · **Next**: [System Architecture](System‐Architecture) ▶

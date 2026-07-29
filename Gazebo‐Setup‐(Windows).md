# Gazebo Setup (Windows)

Run the full Bumblebee simulator — Gazebo Harmonic + PX4 SITL + the ROS 2 Jazzy stack — on a Windows 10/11 PC. Everything runs inside a **WSL2** (Windows Subsystem for Linux) distro called `BumblebeeSim`; the Gazebo window shows up as a normal Windows window thanks to WSLg. Students use the same [`drone.py`](Drone‐Py‐API) API as on the real drone.

If you are on a Mac, see [Gazebo Setup (macOS)](Bumblebee‐Gazeba‐Setup‐(macOS)) instead.

## Contents

1. [Requirements](#1-requirements)
2. [Download](#2-download)
3. [Install](#3-install)
4. [Start the simulator](#4-start-the-simulator)
5. [Fly](#5-fly)
6. [LED in the simulator](#6-led-in-the-simulator)
7. [Self-test](#7-self-test)
8. [Rebuild after source changes](#8-rebuild-after-source-changes)
9. [Troubleshooting](#9-troubleshooting)
10. [For instructors — golden image workflow](#10-for-instructors--golden-image-workflow)
11. [Files in the bundle](#11-files-in-the-bundle)

## 1. Requirements

| Requirement | Minimum |
|---|---|
| Windows | Windows 10 21H2 (build 19044+) or Windows 11 |
| Virtualization | Intel VT-x / AMD-V **enabled in BIOS/UEFI** |
| RAM | 8 GB (16 GB recommended) |
| Free disk | ~40 GB |
| GPU driver | Up-to-date driver with WSL support (for the Gazebo window) |

## 2. Download

Download the Windows simulator bundle (~3.7 GB zip):

**[Download Bumblebee Sim for Windows](https://futurelab-uae.technology/s/fz3gBzbM4ENPH59)**

Unpack it anywhere (e.g. `C:\bumblebee`). Inside is a `win-fixed/` folder with the installer, launcher scripts and a pre-built WSL image `bumblebee-sim.tar` — no compilation needed on your machine.

## 3. Install

Open **PowerShell** in the unpacked `win-fixed` folder and run:

```powershell
powershell -ExecutionPolicy Bypass -File Install-BumblebeeSim.ps1
```

The installer finds `bumblebee-sim.tar` next to the script and imports it as the `BumblebeeSim` WSL distro in a few minutes.

> If WSL was **never installed** on this PC, run the installer the first time **as Administrator** — it enables WSL and asks for a reboot. After the reboot run the same command again (no admin needed).

Building from source instead of importing the image (30–60 min, uses `bumblebee_src.tar.gz`):

```powershell
powershell -ExecutionPolicy Bypass -File Install-BumblebeeSim.ps1 -Build
```

## 4. Start the simulator

Double-click **`run-sim.bat`**. Wait ~60 seconds — the Gazebo window opens: grass field, landing pad, ArUco markers, and the drone with its nav LEDs sitting on the pad.

- Dashboard (drone camera, telemetry): `http://localhost:8000/gcs.html`
- If the Gazebo window is missing or frozen: run **`show-gazebo.bat`**.

Under the hood `run-sim.bat` starts a tmux session inside WSL with three panes:

| Pane | Runs |
|---|---|
| PX4 | PX4 SITL + Gazebo Harmonic (`gz_x500_mono_cam_down` in the ArUco world) |
| ROS 2 | `bumblebee_sim.launch.py` — MAVROS, `simple_offboard`, ArUco detection, rosbridge |
| Shell | A prompt in `~/ros2_ws`, ready for `sim-run` commands |

Running `run-sim.bat` again kills the old session and starts a fresh one — this is also the standard "restart everything" move.

## 5. Fly

Open a terminal and enter the sim:

```powershell
wsl -d BumblebeeSim
```

then:

```bash
sim-run flight.py        # full flight: takeoff 1.5 m -> hover -> precision land
```

or one line without a file:

```bash
python3 -c "import drone_sim, drone; drone.takeoff(1.0); drone.safe_land()"
```

More examples: `~/ros2_ws/src/bumblebee/examples/flight/`. The API is the same as on the real drone — see [Drone Py API](Drone‐Py‐API) and [Code Examples](Code‐Examples).

> **Note:** the very first flight after starting the sim may fail with a service timeout — just run it again.

**Always launch scripts with `sim-run`** (it loads the sim bridge). Plain `python3` works only if the script does `import drone_sim` **before** `import drone`.

## 6. LED in the simulator

LED colors show up directly on the 3D drone model. Nav lights (green front, red rear, cyan sides) turn on automatically at startup.

```bash
sim-run led_strip.py     # demo: running fire + police blinker (30 s)
```

From your own script:

```python
import drone_sim, drone                                # drone_sim first!

drone.set_led(drone.STRIP_ALL, drone.LED_ALL, 255, 0, 0)   # all strips red
drone.set_led(drone.LED_3, 5, 0, 0, 100)                   # strip 3 blue
drone.led_off()                                            # all off
```

`set_led(strip, pixel, r, g, b)`: strip is `LED_1`..`LED_6` or `STRIP_ALL`; pixel is 0–10 or `LED_ALL` (ignored in sim — one color per strip); r, g, b 0–255. See [LED Strip](LED‐Strip) for the real-hardware details.

## 7. Self-test

With the simulator running, check the stack from a WSL shell:

```bash
bash selftest.sh         # checks nodes and topics
bash selftest.sh --fly   # + a short test flight (takeoff 1 m -> land)
```

## 8. Rebuild after source changes

```bash
wsl -d BumblebeeSim -- bash -lc "cd ~/ros2_ws && colcon build --symlink-install --packages-up-to aruco_pose bumblebee bumblebee_sim"
```

## 9. Troubleshooting

| Symptom | Fix |
|---|---|
| Sim extremely slow, flights time out | Check GPU memory on Windows: `nvidia-smi`. Local LLMs (Ollama, LM Studio) eat all VRAM and break the sim renderer. Unload them, then `wsl --shutdown` and start `run-sim.bat` again. |
| "No Bumblebee WSL distro found" | Run the installer first (`Install-BumblebeeSim.ps1`). Check with `wsl -l -v`. |
| Gazebo window empty, invisible, or shows only sky | `wsl --shutdown`, then `run-sim.bat`. |
| Gazebo window missing but sim runs | Run `show-gazebo.bat`. |
| Flight aborts with "EKF z below ground" / crazy altitude | Restart the sim (`run-sim.bat`): fresh estimator state. |
| WSL won't start at all | Enable virtualization in BIOS/UEFI; check Windows features *Virtual Machine Platform* and *Windows Subsystem for Linux*. |
| Dashboard won't open | Wait ~20 s after launch; make sure nothing else occupies port 8000. |
| Real-time factor far below 1 on a weak PC | Normal — the stack runs on sim-time, scripts just execute slower. |

## 10. For instructors — golden image workflow

The recommended classroom flow is: build once, export a "golden image", let students import it in minutes.

```powershell
# 1. (once, on a build machine) full build from source
powershell -ExecutionPolicy Bypass -File Install-BumblebeeSim.ps1 -Build

# 2. verify: run-sim.bat, then in WSL: bash selftest.sh --fly

# 3. export the provisioned distro as a golden image
powershell -ExecutionPolicy Bypass -File export-golden.ps1 -Out D:\bumblebee-sim.tar
```

Distribute the `win-fixed/` folder with the new `bumblebee-sim.tar` to students. The source seed itself (`bumblebee_src.tar.gz`) is produced from the `bumblebee_sim` repo on a Mac with `bash make_seed.sh`.

## 11. Files in the bundle

| File | Purpose |
|---|---|
| `Install-BumblebeeSim.ps1` | installer (image **or** `-Build` from source) |
| `bumblebee-sim.tar` | golden WSL image (all fixes included) |
| `bumblebee_src.tar.gz` | workspace sources (for `-Build`) |
| `run-sim.bat` | start the simulator (double-click) |
| `show-gazebo.bat` | reopen the Gazebo window |
| `selftest.sh` | stack check (`--fly` = test flight) |
| `export-golden.ps1` | export a new golden image after changes |
| `README_WIN11.md` | offline copy of this guide |

**Related**: [Simulator](Simulator) · [Gazebo Setup (macOS)](Bumblebee‐Gazeba‐Setup‐(macOS)) · [Drone Py API](Drone‐Py‐API) · [Code Examples](Code‐Examples)

---

◀ **Previous**: [Simulator](Simulator) · **Up**: [Home](Home) · **Next**: [Gazebo Setup (macOS)](Bumblebee‐Gazeba‐Setup‐(macOS)) ▶

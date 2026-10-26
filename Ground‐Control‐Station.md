# Ground Control Station

Bumblebee GCS is a native desktop app for **watching** the drone from your laptop: live telemetry, camera video, LED and sounds, and Wi-Fi setup, all in one dark-glass window. It sends **no flight commands**: arming, modes, takeoff and landing stay with the RC transmitter and with your own code (`drone.py`, see [Drone Py API](Drone‐Py‐API)). The current version is **1.1.0**. There are two builds with the same screens and features:

| Platform | Tech | Requirement |
|---|---|---|
| macOS | Swift / SwiftUI | macOS 14.0+, universal (Apple Silicon and Intel) |
| Windows | C# / WinUI 3, self-contained | Windows 10 or 11, x64 |

The GCS is optional. Everything it shows can also be reached from a browser and the CLI ([Video Stream](Video‐Stream), [Logs](Logs)), but it is the most convenient cockpit for lab sessions.

## What it does

- **Drone discovery**: drones on your Wi-Fi are listed automatically **by name** (`Bumblebee-XXXX`) through Bonjour/DNS-SD (`_bumblebee._tcp`), with a subnet scan on port `9090` as a fallback. You can also type a host by hand (`bumblebee-xxxx.local` or an IP).
- **Add drone**: sets up a new drone. The app joins the drone's own hotspot, gives it your Wi-Fi, and finds it again on your network (see [Wi-Fi Connection](Wi‐Fi‐Connection#setting-up-wi-fi-with-the-gcs-add-drone)).
- **Telemetry dashboard**: position (x, y, z), velocity, battery, flight mode, armed state. Battery shows **"—"** on the standard drone: see [Known limitations](#known-limitations).
- **Attitude indicator**: live pitch/roll/yaw visualization.
- **Charts**: battery drain, altitude, distance from home over time.
- **Position map**: 2D top-down view of the drone's trajectory.
- **Live video**: MJPEG stream from the downward camera, plus the ArUco views.
- **System metrics**: Pi 5 CPU load, RAM, temperature, throttling.
- **No flight control**: the app only watches. It cannot arm, change modes, take off, land or fly to a point; use the RC transmitter or code for that.
- **LED and sounds**: LED effects and buzzer tunes ("entertainment" screen). The macOS app also has the shows **Party, Siren, Alarm, Victory** (LED animation plus a melody; the melody is silent while the drone is armed) and the **Rainbow Theater** LED animation.
- **Wi-Fi settings**: saved networks, scan, and switching the drone between client and hotspot mode.

## How it connects

The laptop and the drone must be on the **same Wi-Fi network** (see [Wi-Fi Connection](Wi‐Fi‐Connection)), or the laptop is on the drone's own hotspot `Bumblebee-XXXX` (drone at `10.42.0.1`). The GCS then talks to the services the drone already runs:

| Port | Service | Used for |
|---|---|---|
| `:9090` | rosbridge WebSocket | telemetry topics (subscribe only) |
| `:8080` | MJPEG server | live camera video |
| `:8888` | sys_metrics HTTP | Pi 5 CPU / RAM / temperature |
| `:8765` | `wifi_manager.py` HTTP API | LED, sounds, Wi-Fi setup |

The drone's Bonjour record carries these ports in its TXT fields (`rosbridge`, `mjpeg`, `metrics`, `api`), together with `name`, `id` and `ros_domain`. No configuration is needed on the drone side: these services start with the stack ([System Services](System‐Services)).

## Download

Ready-to-run builds, nothing to compile: **[GitHub release gcs-v1.1.0](https://github.com/futureLabKezad/bumblebee-students/releases/tag/gcs-v1.1.0)**

| File | Platform |
|---|---|
| `BumblebeeGCS-1.1.0-mac.dmg` | macOS 14+, Apple Silicon and Intel |
| `BumblebeeGCS-1.1.0-windows-x64.zip` | Windows 10/11 x64, self-contained (no .NET needed) |

Both are built by `.github/workflows/ci.yml`, which also runs the drone unit tests on every push. Checksums and the matching drone SD image 1.0.1: [Release v1.0.1](Release‐v1.0.1). The apps are not signed with a paid Apple/Microsoft certificate, so the first launch shows a one-time system warning. Each download includes a short "How to open" note.

> **Before 1.1.0** the GCS was distributed as zips with source on Nextcloud ([Windows](https://futurelab-uae.technology/s/PNmQcA7yfLBAY3W), [macOS](https://futurelab-uae.technology/s/4gsYow9JBNACqcG), Apple Silicon only). Those older builds are listed on [Release v1.0.0](Release‐v1.0.0).

## Install on Windows

1. Unzip `BumblebeeGCS-1.1.0-windows-x64.zip` (right-click → **Extract All**).
2. Open the `BumblebeeGCS` folder and run `BumblebeeGcs.exe`.
3. If Windows shows "Windows protected your PC": **More info** → **Run anyway** (needed once).
4. Allow **Location** (Settings → Privacy & security → Location). Without it Windows hides Wi-Fi names from apps, and new drones (found by their `Bumblebee-XXXX` Wi-Fi) do not appear.

The build is **self-contained**: no .NET installation is required on the target machine.

For developers: the source is in `gcs/windows/` in the repository. With the .NET 10 SDK installed:

```powershell
# build
dotnet build src\BumblebeeGcs\BumblebeeGcs.csproj -c Release

# self-contained delivery (publish folder, no SDK needed on the target machine)
dotnet publish src\BumblebeeGcs\BumblebeeGcs.csproj -c Release -r win-x64 --self-contained true -p:Platform=x64 -o publish\BumblebeeGCS   # same as CI
```

### Testing without a drone: SimDrone

`gcs/windows/tools/SimDrone` is a mock drone on localhost: rosbridge telemetry (circular flight, battery drain), Pi metrics, LED/sounds/Wi-Fi API and a synthetic MJPEG stream.

```powershell
dotnet run --project tools\SimDrone
# then enter the host in the GCS:  localhost
```

Test hook: `BumblebeeGcs.exe --connect localhost` connects right away, skipping the selection screen.

`gcs/tools/mock_drone.py` is a second mock (for both apps) that runs the drone's real `wifi_manager.py` and `sys_metrics.py` with only the hardware faked: `pip install tornado bcrypt`, then `python3 gcs/tools/mock_drone.py`.

## Install on macOS

1. Open `BumblebeeGCS-1.1.0-mac.dmg` and drag **Bumblebee GCS** onto **Applications**.
2. Open it from Applications. If macOS says it cannot verify the developer: **System Settings → Privacy & Security → Open Anyway** at the bottom, then confirm (needed once).
3. Allow **Location** when asked. macOS only shows Wi-Fi names to apps that have it, and new drones are found by their Wi-Fi name.

The app is universal (Apple Silicon and Intel), needs macOS 14.0+, and has no third-party dependencies.

For developers: the Swift source is in `gcs/macos/` in the repository. Rebuild with:

```bash
cd gcs/macos
./build_app.sh                    # builds build/Bumblebee GCS.app (universal)
./make_dmg.sh                     # packages build/BumblebeeGCS-<ver>-mac.dmg
open "build/Bumblebee GCS.app"
```

## Hotkeys

| Windows | macOS | Action |
|---|---|---|
| `Ctrl+R` | `⌘R` | Reconnect |
| `Ctrl+K` | `⌘K` | Rescan for drones |
| `Ctrl+Shift+D` | `⌘⇧D` | Disconnect |

## Known limitations

- **Battery shows "—"**: PX4 battery measurement is off on the standard drone (`BAT1_SOURCE = -1` in `PX4_parameters/*.params`), so there is no battery value to show.
- **The ArUco map picture appears only when the drone is armed or in OFFBOARD**: `aruco_detect` only processes camera frames then (parameter `gate_by_flight_state`).
- **rviz / rqt / `ros2` on the laptop** do not go through the GCS. They need `export ROS_DOMAIN_ID=<n>` of that drone (see [Wi-Fi Connection](Wi‐Fi‐Connection#names-bonjour-and-several-drones-on-one-wi-fi)).

## Troubleshooting

| Symptom | Fix |
|---|---|
| Drone not found in the list | Make sure laptop and drone are on the same Wi-Fi; press `Ctrl+K` / `⌘K` to rescan; or enter `bumblebee-xxxx.local` or the IP manually (on the drone's hotspot: `10.42.0.1`). A new drone appears about 30 s after power-on. |
| New drone not offered by **Add drone** | Allow Location for the app (macOS and Windows). Check that the drone's hotspot `Bumblebee-XXXX` is visible. |
| **Add drone** fails | The app shows the drone's reason (wrong password, network not found, no IP address from DHCP). Fix it and try again. A 5 GHz-only network may not work: use one that also has 2.4 GHz. |
| Connects but no video | Check the stream in a browser first: `http://<drone>:8080/stream?topic=/main_camera/image_raw`. If that is also dead, see [Video Stream](Video‐Stream). |
| Telemetry frozen | The rosbridge on the drone may have restarted: `Ctrl+R` / `⌘R` to reconnect. Since 1.0.1 the drone restarts its ROS services by itself if they stop delivering data while disarmed ([Troubleshooting](Troubleshooting)). |
| Wi-Fi scan empty | Enable Location for the app (Windows settings / macOS System Settings). |

**Related**: [Wi-Fi Connection](Wi‐Fi‐Connection) · [Video Stream](Video‐Stream) · [Quick Start](Quick‐Start) · [System Services](System‐Services)

---

◀ **Previous**: [Safety](Safety) · **Up**: [Home](Home) · **Next**: [Hardware Overview](Hardware‐Overview) ▶

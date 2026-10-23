# Ground Control Station

Bumblebee GCS is a native desktop app for **watching** the drone from your laptop: live telemetry, camera video, LED and sounds, and Wi-Fi setup, all in one dark-glass window. It sends **no flight commands**: arming, modes, takeoff and landing stay with the RC transmitter and with your own code (`drone.py`, see [Drone Py API](Drone‐Py‐API)). The current version is **1.2.0**. There are two builds with the same screens and features:

| Platform | Tech | Requirement |
|---|---|---|
| macOS | Swift / SwiftUI | macOS 14.0+, universal (Apple Silicon and Intel) |
| Windows | C# / WinUI 3, self-contained | Windows 10 or 11, x64 |

The GCS is optional. Everything it shows can also be reached from a browser and the CLI ([Video Stream](Video‐Stream), [Logs](Logs)), but it is the most convenient cockpit for lab sessions. It works with drone software 1.0.1 and newer; a few things (show countdown, removing the network in use, the drone check in Settings) need the drone update **1.0.2** ([Release v1.0.2](Release‐v1.0.2)).

## What it does

- **Drone discovery**: drones on your Wi-Fi are listed automatically **by name** (`Bumblebee-XXXX`) through Bonjour/DNS-SD (`_bumblebee._tcp`), with a subnet scan on port `9090` as a fallback. A drone you used before is remembered by its hardware id, so it is recognised even after its address or name changes. A drone that is switched off leaves the list after about 30 s; other devices that answer on the network are listed apart, below the drones. You can also type a host by hand (`bumblebee-xxxx.local` or an IP): the app checks that a drone answers there before it connects.
- **Add drone**: sets up a new drone. The app joins the drone's own hotspot, gives it your Wi-Fi, and finds it again on your network (see [Wi-Fi Connection](Wi‐Fi‐Connection#setting-up-wi-fi-with-the-gcs-add-drone)). A drone that could not join your Wi-Fi is shown as **"lost Wi-Fi"**, and you can connect to its hotspot directly.
- **Link status**: one badge says how the connection is: **OK**, **No drone** (no connection to rosbridge), **FC not connected** (the Pi runs, the flight controller does not answer) or **Telemetry frozen** (connected, but no new data for more than 3 s). Values are shown as **"—"** until the first data arrives, and panels whose data is old are greyed out.
- **Telemetry dashboard**: position (x, y, z), velocity, battery, flight mode, armed state and who is in control (your program, the pilot, or PX4 itself, for example "PX4 landing"). An armed state that cannot be confirmed is shown as **UNKNOWN**, and as **"ARMED? link lost"** if the last known state was armed. When the flight controller stops answering, a red bar and a sound warn you. Battery shows **"Not measured"** on the standard drone: see [Known limitations](#known-limitations).
- **Attitude indicator**: live pitch/roll/yaw visualization.
- **Charts**: battery drain, altitude, distance from home over time.
- **Position map**: 2D top-down view of the drone's trajectory.
- **Live video**: MJPEG stream from the downward camera, plus the ArUco views. A dead stream shows **"Video lost"** instead of a frozen picture.
- **System metrics**: Pi 5 CPU load, RAM, temperature, throttling.
- **LED and sounds** (*Entertainment* tab): LED colours and animations, buzzer tunes and speech, and the shows **Party, Siren, Alarm, Victory** (an LED animation plus a melody) in both apps. The tab shows what really runs on the drone, with a **Stop** button and the time left: an animation or show stops by itself after **2 minutes**. Sounds are switched off while the drone is armed or its state is unknown.
- **Wi-Fi settings**: saved networks, scan, and switching the drone between client and hotspot mode. Before a change the app checks that it still talks to the same drone, and each confirmation names the drone. A new password is checked by the drone before it replaces the old one. After **Apply Now** the app finds the drone again on its new network by itself. Errors from the drone are shown in plain words (for example "the drone is armed").
- **Copy diagnostics**: one button copies a plain-text report (app and OS version, link, armed state and mode, the drone's name, id and software version, the Wi-Fi the laptop is on, the drones found, recent messages, the last crash; no passwords) for a message to your teacher or to support. Crashes of the app are recorded in `~/Library/Logs/BumblebeeGCS/` (macOS) or `%LOCALAPPDATA%\BumblebeeGCS\` (Windows).

## How it connects

The laptop and the drone must be on the **same Wi-Fi network** (see [Wi-Fi Connection](Wi‐Fi‐Connection)), or the laptop is on the drone's own hotspot `Bumblebee-XXXX` (drone at `10.42.0.1`). The GCS then talks to the services the drone already runs:

| Port | Service | Used for |
|---|---|---|
| `:9090` | rosbridge WebSocket | telemetry topics (subscribe only) |
| `:8080` | MJPEG server | live camera video |
| `:8888` | sys_metrics HTTP | Pi 5 CPU / RAM / temperature |
| `:8765` | `wifi_manager.py` HTTP API | LED, sounds, Wi-Fi setup |

The drone's Bonjour record carries these ports in its TXT fields (`rosbridge`, `mjpeg`, `metrics`, `api`), together with `name`, `id` and `ros_domain`. No configuration is needed on the drone side: these services start with the stack ([System Services](System‐Services)).

The app talks to the drone directly, bypassing any system proxy. Its rosbridge connection only subscribes to topics: it never publishes to a topic and never calls a service, and a check in CI (`gcs/tools/check_watch_only.py`) fails the build if code that would is added.

## Download

Ready-to-run builds, nothing to compile: **[GitHub release gcs-v1.2.0](https://github.com/futureLabKezad/bumblebee-students/releases/tag/gcs-v1.2.0)**

| File | Platform |
|---|---|
| `BumblebeeGCS-1.2.0-mac.dmg` | macOS 14+, Apple Silicon and Intel |
| `BumblebeeGCS-1.2.0-windows-x64.zip` | Windows 10/11 x64, self-contained (no .NET needed) |

Both are built by `.github/workflows/ci.yml`, which also runs the drone unit tests and the tests of both apps on every push. Checksums and the matching drone update 1.0.2: [Release v1.0.2](Release‐v1.0.2) (SD image 1.0.1: [Release v1.0.1](Release‐v1.0.1)). The apps are not signed with a paid Apple/Microsoft certificate, so the first launch shows a one-time system warning. Each download includes a short "How to open" note.

> **Before 1.1.0** the GCS was distributed as zips with source on Nextcloud ([Windows](https://futurelab-uae.technology/s/PNmQcA7yfLBAY3W), [macOS](https://futurelab-uae.technology/s/4gsYow9JBNACqcG), Apple Silicon only). Those older builds are listed on [Release v1.0.0](Release‐v1.0.0).

## Install on Windows

1. Unzip `BumblebeeGCS-1.2.0-windows-x64.zip` (right-click → **Extract All**).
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

`gcs/windows/tools/SimDrone` is a mock drone on localhost: rosbridge telemetry (circular flight, battery drain), Pi metrics, LED/sounds/Wi-Fi API and a synthetic MJPEG stream. It can also play the bad cases (armed, flight controller lost, frozen telemetry) through `http://localhost:8799/mock/set?fcu=...`.

```powershell
dotnet run --project tools\SimDrone
# then enter the host in the GCS:  localhost
```

Test hook: `BumblebeeGcs.exe --connect localhost` connects right away, skipping the selection screen.

`gcs/tools/mock_drone.py` is a second mock (for both apps) that runs the drone's real `wifi_manager.py` and `sys_metrics.py` with only the hardware faked: `pip install 'tornado==6.4' bcrypt`, then `python3 gcs/tools/mock_drone.py`.

## Install on macOS

1. Open `BumblebeeGCS-1.2.0-mac.dmg` and drag **Bumblebee GCS** onto **Applications**.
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

- **Battery shows "Not measured"**: PX4 battery measurement is off on the standard drone (`BAT1_SOURCE = -1` in `PX4_parameters/*.params`), so there is no battery value to show. Check the battery with a tester.
- **The ArUco map picture appears only when the drone is armed or in OFFBOARD**: `aruco_detect` only processes camera frames then (parameter `gate_by_flight_state`).
- **rviz / rqt / `ros2` on the laptop** do not go through the GCS. They need `export ROS_DOMAIN_ID=<n>` of that drone (see [Wi-Fi Connection](Wi‐Fi‐Connection#names-bonjour-and-several-drones-on-one-wi-fi)).

## Troubleshooting

| Symptom | Fix |
|---|---|
| Drone not found in the list | Make sure laptop and drone are on the same Wi-Fi; press `Ctrl+K` / `⌘K` to rescan; or enter `bumblebee-xxxx.local` or the IP manually (on the drone's hotspot: `10.42.0.1`). A new drone appears about 30 s after power-on. |
| New drone not offered by **Add drone** | Allow Location for the app (macOS and Windows). Check that the drone's hotspot `Bumblebee-XXXX` is visible. |
| **Add drone** fails | The app shows the drone's reason (wrong password, network not found, no IP address from DHCP). Fix it and try again. A 5 GHz-only network may not work: use one that also has 2.4 GHz. |
| Connects but no video | Check the stream in a browser first: `http://<drone>:8080/stream?topic=/main_camera/image_raw`. If that is also dead, see [Video Stream](Video‐Stream). |
| Link shows **Telemetry frozen** | The rosbridge on the drone may have restarted: `Ctrl+R` / `⌘R` to reconnect. Since 1.0.1 the drone restarts its ROS services by itself if they stop delivering data while disarmed ([Troubleshooting](Troubleshooting)). |
| Link shows **FC not connected** | The Pi answers but the flight controller does not: check its USB cable and power. Wi-Fi changes and sounds are refused until it answers (see [Wi-Fi Connection](Wi‐Fi‐Connection#safety-rules-of-the-api)). |
| Wi-Fi change or sound refused | The drone refuses them while it is armed or its state is unknown. Disarm, check the flight controller link, and try again. |
| Wi-Fi scan empty | Enable Location for the app (Windows settings / macOS System Settings). |
| Anything else | Press **Copy diagnostics** and paste the report into your message. |

**Related**: [Wi-Fi Connection](Wi‐Fi‐Connection) · [Video Stream](Video‐Stream) · [Quick Start](Quick‐Start) · [System Services](System‐Services)

---

◀ **Previous**: [Safety](Safety) · **Up**: [Home](Home) · **Next**: [Hardware Overview](Hardware‐Overview) ▶

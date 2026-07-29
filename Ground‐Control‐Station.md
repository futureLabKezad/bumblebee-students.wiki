# Ground Control Station

Bumblebee GCS is a native desktop app for watching and controlling the drone from your laptop: live telemetry, camera video, flight commands, and Wi-Fi provisioning — all in one dark-glass window. There are two builds with identical screens and features:

| Platform | Tech | Requirement |
|---|---|---|
| macOS | Swift / SwiftUI | macOS 14.0+, Apple Silicon (arm64) |
| Windows | C# / WinUI 3, self-contained | Windows 10 (build 22621) or Windows 11, x64 |

The GCS is optional — everything it shows is also reachable from a browser and the CLI ([Video Stream](Video‐Stream), [Logs](Logs)) — but it is the most convenient cockpit for lab sessions.

## What it does

- **Drone discovery** — finds drones automatically via Bonjour/DNS-SD (`_bumblebee._tcp`) plus a subnet scan on port `9090`; you can also type `<drone-ip>` by hand.
- **Telemetry dashboard** — position (x, y, z), velocity, battery, flight mode, armed state.
- **Attitude indicator** — live pitch/roll/yaw visualization.
- **Charts** — battery drain, altitude, distance from home over time.
- **Position map** — 2D top-down view of the drone's trajectory.
- **Live video** — MJPEG stream from the downward camera.
- **System metrics** — Pi 5 CPU load, RAM, temperature, throttling.
- **Flight control** — arm/disarm, mode selection (STABILIZED, POSCTL, OFFBOARD, AUTO.LAND), takeoff, land, go-to.
- **LED and sounds** — LED effects and buzzer tunes ("entertainment" screen).
- **Wi-Fi provisioning** — join the drone's setup hotspot, hand it your Wi-Fi credentials, and follow it onto the network.

## How it connects

The laptop and the drone must be on the **same Wi-Fi network** (see [Wi-Fi Connection](Wi‐Fi‐Connection)). The GCS then talks to the services the drone already runs:

| Port | Service | Used for |
|---|---|---|
| `:9090` | rosbridge WebSocket | telemetry topics and flight commands |
| `:8080` | MJPEG server | live camera video |
| `:8888` | sys_metrics HTTP | Pi 5 CPU / RAM / temperature |
| `:8765` | `wifi_manager.py` HTTP API | LED, sounds, Wi-Fi provisioning |

No configuration is needed on the drone side — these services start with the stack ([System Services](System‐Services)).

## Install on Windows

**[Download Bumblebee GCS for Windows](https://futurelab-uae.technology/s/PNmQcA7yfLBAY3W)** (~291 MB zip)

1. Unpack the zip.
2. Run `src\BumblebeeGcs\bin\x64\Release\net10.0-windows10.0.22621.0\win-x64\publish\BumblebeeGcs.exe`.

The `publish` build is **self-contained** — no .NET installation is required on the target machine.

> On Windows 11, Wi-Fi scanning (used by drone discovery and provisioning) requires **location services** to be enabled in Windows settings.

For developers — the zip contains the full source; with the .NET 10 SDK installed:

```powershell
# build
dotnet build src\BumblebeeGcs\BumblebeeGcs.csproj -c Release

# self-contained delivery (publish folder, no SDK needed on the target machine)
dotnet publish src\BumblebeeGcs\BumblebeeGcs.csproj -c Release -r win-x64
```

### Testing without a drone — SimDrone

The Windows bundle includes `tools\SimDrone`, a mock drone on localhost: rosbridge telemetry (circular flight, battery drain), Pi metrics, LED/sounds/Wi-Fi API and a synthetic MJPEG stream.

```powershell
dotnet run --project tools\SimDrone
# then enter the host in the GCS:  localhost
```

Test hook: `BumblebeeGcs.exe --connect localhost` connects right away, skipping the selection screen.

## Install on macOS

**[Download Bumblebee GCS for macOS](https://futurelab-uae.technology/s/4gsYow9JBNACqcG)** (~201 MB zip)

1. Unpack the zip.
2. Open `build/Bumblebee GCS.app` (double-click, or `open "build/Bumblebee GCS.app"`).

Requires macOS 14.0+ on Apple Silicon. The app has no third-party dependencies.

> If macOS blocks the first launch (Gatekeeper), right-click the app → **Open** → **Open** once; after that it opens normally.

For developers — the zip contains the Swift source; rebuild with:

```bash
./build_app.sh                    # builds into build/Bumblebee GCS.app
open "build/Bumblebee GCS.app"
```

## Hotkeys

| Keys | Action |
|---|---|
| `Ctrl+R` | Reconnect |
| `Ctrl+K` | Rescan for drones |
| `Ctrl+Shift+D` | Disconnect |

## Troubleshooting

| Symptom | Fix |
|---|---|
| Drone not found in the list | Make sure laptop and drone are on the same Wi-Fi; press `Ctrl+K` to rescan; or enter `<drone-ip>` manually (lab default `172.20.10.3`, AP fallback `192.168.11.1`). |
| Connects but no video | Check the stream in a browser first: `http://<drone-ip>:8080/stream?topic=/main_camera/image_raw` — if that is also dead, see [Video Stream](Video‐Stream). |
| Telemetry frozen | The rosbridge on the drone may have restarted — `Ctrl+R` to reconnect. |
| Wi-Fi scan empty on Windows 11 | Enable location services in Windows settings. |

**Related**: [Wi-Fi Connection](Wi‐Fi‐Connection) · [Video Stream](Video‐Stream) · [Quick Start](Quick‐Start) · [System Services](System‐Services)

---

◀ **Previous**: [Safety](Safety) · **Up**: [Home](Home) · **Next**: [Hardware Overview](Hardware‐Overview) ▶

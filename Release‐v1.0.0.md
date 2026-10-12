# Release v1.0.0 — 2026-07-29

> **Superseded by [Release v1.0.1](Release‐v1.0.1)** — drone SD image 1.0.1 (one image for every drone, several drones on one Wi-Fi) and Bumblebee GCS 1.1.0. The V1.0.0-beta builds below stay available for rollback; the Gazebo simulator for Windows below is still the current one.

First official release of the Bumblebee drone programming learning platform. Git tag: [`v1.0.0`](https://github.com/futureLabKezad/bumblebee-students/releases/tag/v1.0.0) · License: **Apache License 2.0**

## Summary

The complete platform in one release: on-board drone software, Gazebo simulator, Ground Control Station apps, flight examples with the `drone.py` API, lecture materials and this wiki.

## What's new

- `drone/` — on-board source code extracted from the official SD image `030726` (ROS 2 Jazzy workspace, systemd units, system scripts)
- `examples/` — `drone.py` flight API and flight/LED/misc example scripts
- `simulation/` — `bumblebee_sim` package with the `clover_aruco` Gazebo world (grass field, cable towers, landing pad, ArUco markers) + Windows installer scripts
- `gcs/` — GCS sources for macOS (SwiftUI) and Windows (WinUI 3), incl. the SimDrone mock
- `lectures/` — three lecture decks and the Lecture 1 Python notebook
- Wiki: [Gazebo Setup (Windows)](Gazebo‐Setup‐(Windows)), [Ground Control Station](Ground‐Control‐Station), [SD Card Image](SD‐Card‐Image)
- Licensing: Apache 2.0 (`LICENSE`, `NOTICE`), copyright headers in FutureLab sources

## Builds

| Artifact | Download | Size | SHA-256 |
|---|---|---|---|
| Gazebo simulator, Windows (`gazebo_win(V1_0_0_beta).zip`) | [Nextcloud](https://futurelab-uae.technology/s/fz3gBzbM4ENPH59) | ~3.7 GB | `00584ca514bbe49487dfe5f240b194d6794061c4cd59cc7a5f0459e890f94604` |
| GCS, Windows (`bumblebee_gcs_win(V1_0_0_beta).zip`) | [Nextcloud](https://futurelab-uae.technology/s/PNmQcA7yfLBAY3W) | ~291 MB | `b770cebc74feebfe27b11b1bbfa2a22411c9d3d30e8da22220e9e678905d6cf7` |
| GCS, macOS (`bumblebee_gcs_mac(V1_0_0_beta).zip`) | [Nextcloud](https://futurelab-uae.technology/s/4gsYow9JBNACqcG) | ~201 MB | `6180e77ec4288f73d7e5917fee3c6dc5c088d8edd94c6d09da9cf499cd7a16eb` |
| Drone SD-card image (`V1.0.0-beta.img.gz`) | [Nextcloud](https://futurelab-uae.technology/s/wXSZisHxTZE6zHg) | ~3.4 GB | `518d02daaea09926b92abf0dffb9d70841cc8da1fd07765800f2ce8f25440e17` |

Verify a download:

```bash
shasum -a 256 'gazebo_win(V1_0_0_beta).zip'     # macOS/Linux
certutil -hashfile "gazebo_win(V1_0_0_beta).zip" SHA256   # Windows
```

## Known issues and limitations

- The very first flight after starting the simulator may fail with a service timeout — run the script again ([Gazebo Setup (Windows)](Gazebo‐Setup‐(Windows))).
- Optical flow is disabled on the current build — positioning is ArUco-only ([Optical Flow](Optical‐Flow)).
- Artifact names do not yet follow the `<project>-<version>-<platform>` scheme; they will be renamed in the next release cycle.

## License

Apache License 2.0 — free to use, modify and redistribute; the FutureLab copyright and `NOTICE` file must be preserved. Components derived from the Clover project (Copter Express Technologies) keep their MIT license notices.

**Related**: [Home](Home) · [SD Card Image](SD‐Card‐Image) · [Ground Control Station](Ground‐Control‐Station) · [Gazebo Setup (Windows)](Gazebo‐Setup‐(Windows))

---

**Up**: [Home](Home)

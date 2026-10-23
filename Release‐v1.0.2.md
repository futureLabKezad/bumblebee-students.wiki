# Release v1.0.2

Drone update **1.0.2** (installed over drone software 1.0.1, no reflashing) and ground station **Bumblebee GCS 1.2.0**. Builds on [Release v1.0.1](Release‐v1.0.1): the SD image stays **1.0.1**. Git tags: [`v1.0.2`](https://github.com/futureLabKezad/bumblebee-students/releases/tag/v1.0.2) (drone update) · [`gcs-v1.2.0`](https://github.com/futureLabKezad/bumblebee-students/releases/tag/gcs-v1.2.0) (GCS apps) · License: **Apache License 2.0**

## Summary

The screen never misleads about safety, one click cannot take a drone out of class, and the app only watches. The drone refuses Wi-Fi changes and sounds while it is armed or its state is unknown, tests a new Wi-Fi password before it replaces a working one, and never flashes its LEDs faster than 3 times per second. The GCS shows honestly what it knows and what it does not, recognises each drone by its id, and runs the same features on Mac and Windows. Flight code and PX4 parameters are unchanged by this update.

## What's new compared to 1.0.1

**Drone: LED and sound**
- No animation, show or system alarm flashes more than 3 times per second (a faster flicker can trigger seizures in photosensitive people). The copies in `examples/animations/` match the drone's.
- The alarms "flight controller lost" and "low battery" are shown over a GCS colour, an animation or a show; the animation pauses and gets the LEDs back afterwards. The two alarms look different: a dim-bright red pulse versus a slow full blink. See [Sound and Notifications](Sound‐and‐Notifications#state-machine-notify_manager).
- Every animation and show stops by itself after 2 minutes; `GET /api/led/status` reports the seconds left (`remaining_s`).
- Buzzer tunes and speech from the GCS are refused while the drone is armed or its state is unknown.

**Drone: Wi-Fi**
- "Unknown = armed": Wi-Fi changes are refused while the drone is armed (`409`, `armed`) or its flight controller state is not fresh (`503`, `fc_unknown`). First-time setup over the drone's own hotspot still works.
- A new password is tried in a pending profile first. A typo no longer cuts the drone off its classroom network.
- Removing the network in use needs a confirmation (`confirm_active`). A double **Apply Now** no longer raises the hotspot over a working connection. The setup hotspot cannot be changed through the API.
- Every error reply carries a stable `code`; no reply or log line contains a Wi-Fi password.
- New `GET /api/info`: name, id, software version, ROS domain and API version.
- All rules: [Wi-Fi Connection › Safety rules of the API](Wi‐Fi‐Connection#safety-rules-of-the-api).

**Drone: video and version**
- The video server releases a camera's ROS subscription 10 s after its last viewer and drops a vanished viewer after 10 s.
- The installed version is the first line of `/etc/bumblebee_version` (a rollback restores the old one).

**Ground station: Bumblebee GCS 1.2.0**
- Watch-only: the app sends no flight commands, and CI checks that it never will.
- Link shows **OK**, **No drone**, **FC not connected** or **Telemetry frozen**; armed shows **ARMED**, **DISARMED**, **UNKNOWN** or **"ARMED? link lost"**. Values read "—" before data arrives and grey out when they are old. A red bar and a sound on the laptop warn when the flight controller link is lost.
- Who is in control (your program, the pilot, PX4); battery **"Not measured"** instead of a full icon; **"Video lost"** instead of a frozen picture.
- Connect screen: drones are remembered by their id; switched-off drones leave the list; other devices are listed apart; a drone that lost its Wi-Fi is labelled so, and you can connect to its hotspot directly; typed addresses are checked first.
- Settings: each change checks that the same drone still answers, confirmations name the drone, the drone is found again after **Apply Now**, errors are in plain words.
- Entertainment: what really runs on the drone, with **Stop** and a countdown; the shows are on Windows too.
- **Copy diagnostics** and a crash log in both apps.
- Windows: **Add drone** button, Location hint, window fits the screen at 150 % scaling, keyboard and Narrator access.

Full list: [`CHANGELOG.md`](https://github.com/futureLabKezad/bumblebee-students/blob/main/CHANGELOG.md).

## Downloads

| Artifact | Download | SHA-256 |
|---|---|---|
| Drone update (`bumblebee-update-1.0.2.tgz`, 115 KB) | [GitHub release v1.0.2](https://github.com/futureLabKezad/bumblebee-students/releases/tag/v1.0.2) | `89108136eecfa714c40176f4a225d0ca93a724671409bcc4a5402d044320cc53` |
| GCS 1.2.0, macOS (`BumblebeeGCS-1.2.0-mac.dmg`, 6.3 MB) | [GitHub release gcs-v1.2.0](https://github.com/futureLabKezad/bumblebee-students/releases/tag/gcs-v1.2.0) | `.sha256` file next to it on the release |
| GCS 1.2.0, Windows (`BumblebeeGCS-1.2.0-windows-x64.zip`, 73 MB) | [GitHub release gcs-v1.2.0](https://github.com/futureLabKezad/bumblebee-students/releases/tag/gcs-v1.2.0) | `.sha256` file next to it on the release |
| Drone SD image | unchanged: 1.0.1, see [Release v1.0.1](Release‐v1.0.1) | on the v1.0.1 page |

## Install the drone update

On the ground, with the propellers off and the drone **disarmed**. The drone must already run 1.0.1 (flash [Release v1.0.1](Release‐v1.0.1) first if not).

1. Copy the file to the drone: `scp bumblebee-update-1.0.2.tgz lb@bumblebee-xxxx.local:`
2. On the drone, as `lb`:
   ```bash
   tar -xzf bumblebee-update-1.0.2.tgz && bash bb-update/install_on_drone.sh
   ```
   It refuses while PX4 reports armed or unknown, or while Ubuntu is installing updates (wait and run it again), backs up everything it replaces and writes `~/.bumblebee-update/<timestamp>/rollback.sh`. The flight stack keeps running during the install.
3. Reboot the drone.
4. Check: `head -1 /etc/bumblebee_version` shows `Bumblebee 1.0.2 (repo v1.0.1-42-g264cf1f), update installed <time>`. The GCS shows the same version in **Copy diagnostics**.

To go back: `bash ~/.bumblebee-update/<timestamp>/rollback.sh`, then reboot.

## Install the GCS

Same as 1.1.0: [Ground Control Station › Install](Ground‐Control‐Station#install-on-windows). GCS 1.2.0 also works with drones still on 1.0.1; the show countdown, removing the network in use and the drone check in Settings need the 1.0.2 update.

## Known limitations

- Battery is not measured on the standard drone (`BAT1_SOURCE = -1`): check it with a tester.
- The GCS apps are not signed with a paid Apple or Microsoft certificate: the first launch shows a one-time system warning.
- The GCS does not show how many other laptops are connected to the same drone.

**Related**: [Release v1.0.1](Release‐v1.0.1) · [Ground Control Station](Ground‐Control‐Station) · [Wi-Fi Connection](Wi‐Fi‐Connection) · [LED Strip](LED‐Strip)

# SSH Access

All development on the Bumblebee happens by SSH-ing into the **Raspberry Pi 5** as user `lb`. This page covers the login flow, VS Code Remote-SSH, the deploy workflow, log access, and key-based auth.

## Quick Login

```bash
ssh lb@bumblebee-xxxx.local   # client mode — drone joins your Wi-Fi
# password: lb
```

`xxxx` is the last 4 hex digits of the drone's wlan0 MAC, the same as in its name `Bumblebee-XXXX` (shown in the GCS list and in its hotspot SSID). `ssh lb@<drone-ip>` works too. Below, `<drone-ip>` stands for either.

On the drone's own hotspot (`Bumblebee-XXXX`, password `12345678`) the drone is at `10.42.0.1`:

```bash
ssh lb@10.42.0.1
```

> **Before 1.0.1** this page gave the AP fallback address as `192.168.11.1`, and drones were named from their IP (`bumblebee-4`, …) or kept the hostname `lb`. Those names are retired.

If the connection times out, your workstation is almost certainly on a different Wi-Fi. See [Wi-Fi-Connection](Wi‐Fi‐Connection#common-errors).

### ROS 2 environment in SSH sessions

Each drone runs in its own ROS 2 domain (several drones can share one Wi-Fi). Login shells pick up this drone's `ROS_DOMAIN_ID` and `FASTDDS_BUILTIN_TRANSPORTS=UDPv4` from `/etc/bumblebee/ros.env` via `/etc/profile.d/bumblebee-ros.sh`, so `ros2 topic list` in an interactive SSH session sees this drone's nodes, and only this drone's. A one-off command (`ssh lb@<drone-ip> 'cmd'`) does not run the profile scripts: it only has what `/etc/environment` sets (`ROS_DOMAIN_ID` included) and no ROS setup. Source the files first:

```bash
ssh lb@<drone-ip> 'source /etc/profile.d/bumblebee-ros.sh; source /opt/ros/jazzy/setup.bash; ros2 topic list'
```

The same applies to scripts started by cron or other non-login ways.

## VS Code Remote-SSH

Add a stable host alias to `~/.ssh/config` on your workstation:

```text
Host bumblebee
  HostName bumblebee-xxxx.local
  User lb
```

Then open the workspace directly:

```bash
code --remote ssh-remote+bumblebee /home/lb/ros2_ws/src/bumblebee
```

VS Code will install its remote server in `~/.vscode-server/` on the drone the first time. The C/C++ extension picks up `compile_commands.json` from `~/ros2_ws/build/bumblebee/` after a `colcon build`.

> Tip: keep VS Code closed during a real flight test. The language server can spike CPU and slow the ROS graph.

## Deploying Code

Deploys go straight to `~/ros2_ws/install/bumblebee/`, so a `systemctl restart bumblebee` picks them up without a rebuild.

| File type | Destination | Rebuild needed? |
|---|---|---|
| Python script in `examples/` or `scripts/` | `~/ros2_ws/install/bumblebee/lib/bumblebee/<name>.py` | No |
| Launch file | **Both** `install/share/.../launch/` **and** `src/.../launch/` | No |
| C++ source (`simple_offboard.cpp`) | `~/ros2_ws/src/bumblebee/src/cpp/` | Yes, on the drone |
| Camera YAML calibration | `~/.ros/camera_info/` | No |

### Python script

```bash
sshpass -p lb scp myflight.py \
  lb@<drone-ip>:~/ros2_ws/install/bumblebee/lib/bumblebee/myflight.py
```

### Launch file (write to both copies)

The next `colcon build` regenerates `install/` from `src/`, so editing only `install/` will silently revert at build time. Always copy to both:

```bash
sshpass -p lb scp bumblebee.launch.py \
  lb@<drone-ip>:~/ros2_ws/install/bumblebee/share/bumblebee/launch/bumblebee.launch.py

sshpass -p lb scp bumblebee.launch.py \
  lb@<drone-ip>:~/ros2_ws/src/bumblebee/launch/bumblebee.launch.py
```

### C++ source (rebuild on drone)

```bash
sshpass -p lb scp simple_offboard.cpp \
  lb@<drone-ip>:~/ros2_ws/src/bumblebee/src/cpp/simple_offboard.cpp

sshpass -p lb ssh lb@<drone-ip> '
  source /opt/ros/jazzy/setup.bash
  cd ~/ros2_ws
  colcon build --packages-select bumblebee --cmake-args -DCMAKE_BUILD_TYPE=Release
'
```

A clean `simple_offboard` build takes ~10 minutes on the Pi 5. Cross-compilation from your workstation is not set up.

### Restart the stack

```bash
sshpass -p lb ssh lb@<drone-ip> "echo lb | sudo -S systemctl restart bumblebee"
```

Then watch the log:

```bash
sshpass -p lb ssh lb@<drone-ip> 'tail -f /tmp/bumblebee.log'
```

See [System-Services › bumblebee.service](System‐Services#bumblebeeservice) for the unit definition.

### Updating the drone's system software without reflashing

The system files that change between releases (the files listed in `drone/tools/MANIFEST`: Wi-Fi scripts, identity, systemd units, start script, launch file, …) can be brought up to the repository's version on a running drone:

```bash
# on your workstation, in the repository
drone/tools/make_bundle.sh                     # -> ./bumblebee-update.tgz
scp bumblebee-update.tgz lb@<drone-ip>:

# on the drone, as lb
tar -xzf bumblebee-update.tgz && bash bb-update/install_on_drone.sh
sudo reboot
```

`drone/tools/deploy.sh <drone-ip>` does the same from your workstation in one step. The installer:

- refuses to run if PX4 reports **armed**, or if its state is unknown. With the drone on the ground you can override that with `--force`;
- backs up every file it replaces and writes `~/.bumblebee-update/<timestamp>/rollback.sh`;
- does not restart `bumblebee.service` itself. On a drone coming from V1.0.0-beta, the `bumblebee-identity` run it triggers may restart the flight stack once to move it onto the drone's own ROS domain, only while PX4 reports disarmed. **Reboot afterwards**, and also after running a rollback.

`drone/tools/check_drone.sh` is a read-only health report (copy it to the drone and run `bash check_drone.sh` as `lb`).

## Reading Logs

For most debugging you do **not** need an interactive shell — the systemd unit appends all stdout/stderr to `/tmp/bumblebee.log`:

```bash
ssh lb@<drone-ip> 'tail -f /tmp/bumblebee.log'
```

Useful filters (each launch process gets a `[name-N]` prefix):

```bash
# Only the MAVROS node
ssh lb@<drone-ip> "grep -a '\[mavros_node-' /tmp/bumblebee.log | tail -100"

# Only simple_offboard
ssh lb@<drone-ip> "grep -a 'simple_offboard' /tmp/bumblebee.log | tail -100"
```

For deeper journal context (restarts, OOM, etc.):

```bash
ssh lb@<drone-ip> 'journalctl -u bumblebee -n 200 --no-pager'
```

## tmux / byobu for Live Sessions

If you need an interactive shell that survives a Wi-Fi drop (e.g. during a manual `ros2 launch` for debugging), use tmux:

```bash
ssh lb@<drone-ip>
tmux new -s dev          # start a session
# … run commands …
# Ctrl-b d                detach
# ssh again, then:
tmux attach -t dev
```

byobu (a tmux wrapper) is pre-installed; type `byobu` instead of `tmux` if you prefer the status bar.

## SSH Key Auth (Recommended)

Password auth works but gets tedious. To install your public key:

```bash
ssh-copy-id lb@<drone-ip>
# enter password 'lb' once
```

After that, `ssh lb@<drone-ip>` logs in without a password, and `sshpass -p lb …` in the deploy commands above becomes unnecessary.

To restrict to key-only auth (optional, only after you have verified your key works), edit `/etc/ssh/sshd_config.d/local.conf` on the drone:

```text
PasswordAuthentication no
```

…then `sudo systemctl reload ssh`.

## Common Errors

| Message | Cause | Fix |
|---|---|---|
| `Connection timed out` | Your workstation is on a different Wi-Fi than the drone | Join the same network the drone is configured for; see [Wi-Fi-Connection](Wi‐Fi‐Connection) |
| `Permission denied (publickey)` | Drone disabled password auth, your key is missing | Use `ssh-copy-id` or re-enable password auth |
| `Host key verification failed` | Re-flashed SD card → the drone generated new SSH host keys on its first boot | `ssh-keygen -R bumblebee-xxxx.local` (and `ssh-keygen -R <drone-ip>`), then reconnect |
| `Could not resolve hostname bumblebee-xxxx.local` | Not on the same Wi-Fi as the drone, or wrong `xxxx` | Check the name in the GCS list or the hotspot SSID; or use the IP |
| `kex_exchange_identification: ...` | sshd not up yet (drone still booting) | Wait 30 s after power-on |
| `sudo: a password is required` | `sudo` non-interactively | Use `echo lb | sudo -S <cmd>` (works because `lb` is in `sudo`) |

## What to Read Next

- Verify the stack is healthy: [System-Self-Check](System‐Self‐Check)
- View the camera in your browser: [Video-Stream](Video‐Stream)
- Understand the systemd boot order: [System-Services](System‐Services)

**Related**: [Wi Fi Connection](Wi‐Fi‐Connection) · [System Self Check](System‐Self‐Check) · [System Services](System‐Services) · [Troubleshooting](Troubleshooting)

---

◀ **Previous**: [Wi-Fi Connection](Wi‐Fi‐Connection) · **Up**: [Home](Home) · **Next**: [System Self-Check](System‐Self‐Check) ▶

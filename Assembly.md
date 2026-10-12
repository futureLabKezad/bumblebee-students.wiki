# Assembly - wiring guide

This chapter is a **cable-by-cable reference** for how the Bumblebee airframe is wired. We do not include build photos here; treat each entry as a checklist when verifying a freshly assembled (or repaired) drone.

> If you are dismantling a working drone to learn, label every connector with masking tape before you unplug it. Re-wiring from memory is how drones get bricked.

## Tools you will need

| Tool | Purpose |
|---|---|
| 1.5 mm / 2 mm hex driver | Frame screws |
| Phillips #0 | RPi mount screws |
| Soldering iron + lead-free solder | UART pigtails, BEC output |
| Heat-shrink tubing (3 mm, 6 mm) | Insulating solder joints |
| Multimeter | Continuity + voltage checks |
| Wire strippers / cutters | Self-explanatory |

## Cable inventory

| ID | Cable | From | To | Notes |
|---|---|---|---|---|
| C1 | CSI-2 ribbon (15-pin, 50 mm) | Main camera (OV5647) | RPi 5 **CAM0** | Downward-facing. Blue tab faces RPi Ethernet side. |
| C2 | CSI-2 ribbon (15-pin, 75 mm) | Second camera (OV5647) | RPi 5 **CAM1** | Forward-facing. |
| C3 | UART 4-wire (Dupont F-F or soldered) | FCU **TELEM2** | RPi 5 GPIO header | TX↔RX crossed, common GND, +5 V optional if not powering RPi from BEC. |
| C4 | I2C 3-wire (SDA / SCL / GND) | ATtiny board | RPi 5 GPIO header | SDA = GPIO 2 (pin 3), SCL = GPIO 3 (pin 5), GND = pin 6. |
| C5 | USB-C power | BEC 5 V/5 A output | RPi 5 USB-C input | Must be a high-current cable, not a charging cable. |
| C6 | RC servo cable (PPM / SBUS, 3-wire) | RC receiver | FCU **RC IN** port | Receiver is plugged into the FCU, NOT into the RPi. |
| C7 | XT60 main lead | Battery | PDB (power distribution board) | The single point that everything else draws from. |
| C8 | ESC signal pigtails × 4 | FCU **MAIN OUT 1-4** | ESC × 4 (one per motor) | Motor order: PX4 quad-X convention. |
| C9 | LED + servo + wheel harness | ATtiny board | LED strip / servo / DC motor | Pre-assembled on the ATtiny board. |

## C1 - Main camera ribbon (downward)

1. Power off the drone. Always.
2. On the RPi 5, gently lift the **CAM0** connector latch (the dark plastic tab nearest the Ethernet port).
3. Insert the ribbon with the **blue tab facing the Ethernet port** (contacts face the SD-card side).
4. Push the latch down evenly. The ribbon should not slide out when tugged gently.
5. At the camera end, the connector is the same orientation: blue tab faces the back of the sensor PCB.
6. Strain-relief: tape the ribbon to the airframe so the camera does not dangle on the cable.

After cabling: `/dev/main_camera` should exist on next boot. If not, see [Camera](Camera) → "udev rules".

## C2 - Second camera ribbon (forward)

Identical procedure to C1, but use **CAM1** on the RPi 5 (the connector further from the Ethernet port). `/dev/second_camera` should exist after reboot.

## C3 - UART to FCU

The FCU's `TELEM2` port speaks MAVLink at the baud set in PX4 (typical setting 921600). Since 1.0.1 the drone detects that baud automatically at every start (`fcu_detect.py`, a read-only probe), so nothing has to be changed on the Raspberry Pi side; before 1.0.1 MAVROS was fixed at 115200. We connect it to the RPi 5's hardware UART:

| FCU TELEM2 | Wire colour (typical) | RPi 5 GPIO pin |
|---|---|---|
| TX | green / yellow | GPIO 15 (pin 10) — **RXD** |
| RX | white / orange | GPIO 14 (pin 8) — **TXD** |
| GND | black | pin 6 (GND) |
| +5 V | red | **DO NOT CONNECT** (RPi 5 is powered from the BEC; double-feeding 5 V can damage it) |

Cross TX↔RX. Three wires connected, fourth left disconnected and insulated.

After cabling: `dmesg | grep ttyAMA0` should show the UART registered. After boot, `systemctl status bumblebee` should show MAVROS connected.

## C4 - I2C to ATtiny

| ATtiny pin | RPi 5 GPIO pin | Function |
|---|---|---|
| SDA | GPIO 2 (pin 3) | I2C data |
| SCL | GPIO 3 (pin 5) | I2C clock |
| GND | pin 6 | Common ground |

The ATtiny has its own power input (from the BEC or LiPo, depending on the board revision). Do not feed it from the RPi.

After cabling: `sudo i2cdetect -y 1` should show `30` at row 30, column 0.

## C5 - RPi 5 power

The RPi 5 needs a USB-C cable that can carry **5 V / 5 A** continuously. Many off-the-shelf USB-C cables are 3 A. A 3 A cable will brown out the Pi when the camera ISP spikes and the SD card writes — the Pi reboots mid-flight, the drone goes into PX4 failsafe.

Connect: BEC 5 V output → high-current USB-C cable → RPi 5 USB-C input.

Test before flight: `vcgencmd get_throttled` should print `throttled=0x0`. Anything non-zero indicates a brownout in history.

## C6 - RC receiver

The receiver plugs into the **FCU's RC IN** port (single 3-wire cable: signal / +5 V / GND). The RPi 5 never sees the RC channels directly — they come through MAVLink as `/mavros/mavros/rc/in`.

After cabling: with the RC transmitter on, you should see channel values change in:
```bash
ros2 topic echo /mavros/mavros/rc/in
```

## C7 - Battery lead

XT60 from the battery to the PDB. **Polarity matters** — XT60 is keyed but cheap connectors sometimes accept reverse insertion if forced. Verify with a multimeter once before first power-on, then trust the keying.

## C8 - ESC signal pigtails

PX4 quad-X motor order (looking down from above):

<img width="1692" height="930" alt="Image Jun 1, 2026 at 11_07_52 AM" src="https://github.com/user-attachments/assets/342a75cc-1e9a-4273-9c92-feb7408161fe" />


Always re-confirm motor order in QGroundControl's motor-test panel **before** putting props on.

## C9 - ATtiny peripheral harness

This is pre-assembled — students do not normally re-wire it. The harness has:

- 3-pin LED strip connector (5 V / DATA / GND) — typically a chain of WS2812 LEDs
- 3-pin servo connector (5 V / SIG / GND)
- 2-pin DC motor connector (wheel)

If a peripheral is dead, first check that the connector on the ATtiny board is fully seated.

## Post-assembly bring-up checklist

- [ ] Multimeter check: battery voltage at PDB (should be near 16.8 V for a full pack).
- [ ] Multimeter check: 5 V at RPi 5 USB-C connector.
- [ ] No props on the airframe yet.
- [ ] Power on. RPi 5 boots within 60 seconds; LED strip animates.
- [ ] SSH in: `ssh lb@<drone-ip>` works.
- [ ] `systemctl status bumblebee` is **active**.
- [ ] `ros2 topic echo /mavros/state -n 1` shows `connected: true`.
- [ ] `sudo i2cdetect -y 1` shows `30`.
- [ ] `ls /dev/main_camera /dev/second_camera` both exist.
- [ ] `ros2 topic echo /mavros/mavros/rc/in -n 1` reflects RC stick movement.

If all eight pass, props can go on and the drone is ready for [Quick Start](Quick‐Start).

## See also

- [Hardware Overview](Hardware‐Overview) — what each component does
- [Power Setup](Power‐Setup) — BEC sizing, brownouts
- [Camera](Camera) — camera pipeline software

**Related**: [Hardware Overview](Hardware‐Overview) · [Power Setup](Power‐Setup) · [Sensor Calibration](Sensor‐Calibration) · [Camera](Camera)

---

◀ **Previous**: [Hardware Overview](Hardware‐Overview) · **Up**: [Home](Home) · **Next**: [Power Setup](Power‐Setup) ▶

# Programming Introduction

Tools and interfaces for controlling Bumblebee

All Bumblebee programs are written in Python 3 and run on the onboard Raspberry Pi. Hardware interaction is handled through ROS (Robot Operating System) over the I2C bus.

## System Overview

The Bumblebee module has four controllable components:

| Component | Description |
| --- | --- |
| **Wheels** | Platform movement (wheel motors) |
| **Servo** | Gripper / clamp |
| **LED strips** | 2 strips, up to 4 LEDs each  |
| **Navigation lights** | 4 navigation lights next to each motor |

All commands are sent to the microcontroller via I2C at address `0x30`.

## Software Stack

| File | Purpose | Key Class |
| --- | --- | --- |
| `hardware.py` | Low-level I2C driver | `ShmelHardware` |
| `led_controller.py` | LED strip control | `LedController` |
| `bumblebee_start.py` | Main ROS node | `ShmelNode` |

## I2C Registers

| Constant | Value | Description |
| --- | --- | --- |
| `ADDR` | `0x30` | I2C device address |
| `REG_MOTOR` | `0x01` | Motor speed register |
| `REG_SERVO` | `0x02` | Servo position register |
| `REG_LED` | `0x04` | LED strips register |
| `STOP` | `128` | Motor / servo neutral |
| `ALL_LEDS` | `255` | All strips / all LEDs |

## Value Ranges

All commands use values in the range **0–255**:

**Motor (`set_motor`)**

| Value | Action |
| --- | --- |
| `0` | Full reverse |
| `128` | Stop (neutral) |
| `255` | Full forward |

**Servo (`set_servo`)**

| Value | Action |
| --- | --- |
| `0` | Open gripper |
| `128` | Center |
| `255` | Close gripper |

## Operating Modes

| Mode | Description | Launch |
| --- | --- | --- |
| `manual` | RC control via MAVROS channels. Default mode. | `_mode:=manual` |
| `auto` | Autonomous mission execution. | `_mode:=auto` |

## Launch Commands
```bash
# Manual mode (default)
rosrun bumblebee_bridge bumblebee_start.py

# Autonomous mode
rosrun bumblebee_bridge bumblebee_start.py _mode:=auto

# LED demo
rosrun bumblebee_bridge led_controller.py
```

## Prerequisites

- Python 3
- ROS (`rospy`, `mavros_msgs`, `std_msgs`)
- `smbus2` library: `pip install smbus2`
- Bumblebee module connected via I2C (bus 1)

## See Also

- [[ShmelRobot-API|ShmelRobot API]] — Full method reference
- [[LED-Strip|LED Strip]] — LED strip control
- [[Motion-Control|Motion Control]] — Motor and servo
- [[Code-Examples|Code Examples]] — Ready-to-run scripts
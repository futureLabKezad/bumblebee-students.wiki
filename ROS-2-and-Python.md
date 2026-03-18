# ROS 2 and Python

Basics of working with ROS on Bumblebee

## Key Concepts

| Concept | Description |
| --- | --- |
| **Node** | An executable program. One Python script = one node. |
| **Topic** | A named channel for asynchronous data transfer between nodes. |
| **Publisher** | A node that sends data to a topic. |
| **Subscriber** | A node subscribed to receive data from a topic. |
| **Message** | A structured data block passed through a topic. |

## Project Structure

| File | Purpose | Key Class |
| --- | --- | --- |
| `hardware.py` | Low-level I2C driver | `ShmelHardware` |
| `led_controller.py` | LED strip control | `LedController` |
| `bumblebee_start.py` | Main ROS node | `ShmelNode` |

## Main Node — bumblebee_start.py

`ShmelNode` is the ROS node that brings together all control logic. It supports two operating modes:

| Mode | Description | Launch |
| --- | --- | --- |
| `manual` | RC control via MAVROS channels. Default. | `_mode:=manual` |
| `auto` | Autonomous mission execution. | `_mode:=auto` |

## Manual Mode

In manual mode the node subscribes to `/mavros/rc/in` and reads RC channels:

| RC Channel | Index | Controls | Range |
| --- | --- | --- | --- |
| Channel 9 | `channels[8]` | Motor (wheels) | 1000–2000 |
| Channel 7 | `channels[6]` | Servo (gripper) | 1000–2000 |

> **💡 Dead zone:** RC values in the range `1450–1550` are treated as stop (`128`). This prevents drift when sticks are at neutral.

> **⚠️ FailSafe:** If no RC signal is received for more than 2 seconds, the node automatically stops the motor and servo.

## Autonomous Mode egor@

In auto mode the node executes `run_mission()` — a fixed sequence of actions:

1. Drive forward at speed `180` for 2 seconds
2. Stop (0.5 seconds)
3. Close gripper (`servo = 255`), pause 1 second
4. Open gripper (`servo = 0`), pause 1 second
5. Return servo to center (`128`)
6. Full stop (`stop_all`) 

> **💡 Tip:** In autonomous mode use `rate.sleep()` instead of `time.sleep()` for correct ROS timing.

## Value Mapping

`map_value()` converts RC input (1000–2000) to motor/servo commands (0–255):
```python
def map_value(self, x, in_min, in_max, out_min, out_max):
    x = max(in_min, min(in_max, x))
    return int((x - in_min) * (out_max - out_min)
               / (in_max - in_min) + out_min)
```

| RC Value | Result (0–255) | Action |
| --- | --- | --- |
| `1000` | `0` | Full reverse |
| `1250` | `64` | Half reverse |
| `1500` | `128` | Stop |
| `1750` | `191` | Half forward |
| `2000` | `255` | Full forward |

## Minimal ROS Node Template
```python
import rospy

class MyNode:
    def __init__(self):
        rospy.init_node('my_node')
        rospy.loginfo('Node started')

    def run(self):
        rate = rospy.Rate(10)  # 10 Hz
        while not rospy.is_shutdown():
            # your code here
            rate.sleep()

if __name__ == '__main__':
    node = MyNode()
    node.run()
```

## Launch Commands
```bash
# Manual mode (default)
rosrun bumblebee_bridge bumblebee_start.py

# Autonomous mode
rosrun bumblebee_bridge bumblebee_start.py _mode:=auto
```

## Common Errors

| Error | Solution |
| --- | --- |
| No I2C connection | Check SDA/SCL wiring. Run `i2cdetect -y 1` and verify address `0x30` is visible. |
| RC Signal Lost | Check MAVROS connection and RC transmitter. Ensure channels 7 and 9 are configured. |
| Motor drift at neutral | Adjust the dead zone in `rc_callback`. Current range: `1450–1550`. |

## See Also

- [[ShmelRobot-API|ShmelRobot API]] — Full method reference
- [[Motion-Control|Motion Control]] — Motor and servo values
- [[Code-Examples|Code Examples]] — Ready-to-run scripts
# Motion Control

Servo and drive motor

> **⚠️ Warning:**
>
> All values are in the range **0–255**, not degrees or percentages.

## Servo

| Value | Position |
| --- | --- |
| `0` | Full left |
| `128` | Center |
| `255` | Full right |

```python
robot.set_servo(0)    # turn left
time.sleep(1)
robot.set_servo(128)  # center
```

## Motor

| Value | Action |
| --- | --- |
| `0` | Full forward |
| `128` | Stop |
| `255` | Full reverse |

```python
robot.set_motor(0)    # forward
time.sleep(2)
robot.set_motor(128)  # stop
```

> **🔴 Important:**
>
> Always call `robot.release()` in a `finally` block. Without it, the motor will keep running after the script exits.

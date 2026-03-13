# ShmelRobot API

Python driver for controlling Bumblebee via I2C

> **💡 Note:** All commands are sent to the microcontroller via I2C at address `0x30`. Dependency: `pip install smbus2`

## Registers and Constants

| Constant | Value | Description |
| --- | --- | --- |
| `ADDR` | `0x30` | I2C device address |
| `REG_MOTOR` | `0x01` | Motor speed register |
| `REG_SERVO` | `0x02` | Servo position register |
| `REG_LED` | `0x04` | LED strips register |
| `STOP` | `128` | Motor / servo neutral position |
| `ALL_LEDS` | `255` | All strips / all LEDs |

## Methods

### set_motor(speed)

Sets the motor speed. Value range: 0–255.

| Value | Action |
| --- | --- |
| `0` | Full reverse |
| `128` | Stop (neutral) |
| `255` | Full forward |
```python
hw.set_motor(180)   # Drive forward
hw.set_motor(80)    # Drive reverse
hw.set_motor(128)   # Stop
```

### set_servo(angle)

Controls the servo (gripper). Value range: 0–255.

| Value | Action |
| --- | --- |
| `0` | Open gripper |
| `128` | Center |
| `255` | Close gripper |
```python
hw.set_servo(255)   # Close gripper
hw.set_servo(0)     # Open gripper
hw.set_servo(128)   # Center
```

### set_led(strip_id, r, g, b)

Sets the color of an LED. Sends a 5-byte block: `[strip_id, led_id, R, G, B]`. Values for R, G, B: 0–255.
```python
hw.set_led(0, 255, 0, 0)  # Red
hw.set_led(0, 0, 255, 0)  # Green
hw.set_led(0, 0, 0, 255)  # Blue
```

### stop_all()

Stops the motor, centers the servo, and turns off all LEDs.

> **🔴 Important:** Always call `stop_all()` when your program ends.
```python
try:
    hw.set_motor(180)
    time.sleep(2)
finally:
    hw.stop_all()
```

> **💡 Note:** `set_motor()` and `set_servo()` do not contain any `sleep()` calls — this is intentional so they do not block the main control loop.

## Common Errors

| Error | Solution |
| --- | --- |
| No I2C connection | Check SDA/SCL wiring. Run `i2cdetect -y 1` and verify address `0x30` is visible. |
| Motor not responding | Make sure the value is not `128` (stop). Check motor power supply. |
| LEDs not lighting up | Check strip number (0–5) and LED number. For a quick test use `fill_all(255, 255, 255)`. |

## See Also

- [[Motion-Control\|Motion Control]] — Motor and servo in detail
- [[LED-Strip\|LED Strip]] — LED strip control
- [[Code-Examples\|Code Examples]] — Ready-to-run scripts
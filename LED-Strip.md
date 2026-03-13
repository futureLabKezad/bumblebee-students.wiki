# LED Strip

Controlling Bumblebee's RGB LEDs

- **6 RGB LEDs** — controlled via I2C (ShmelRobot)
- **24 WS2812 LEDs** — controlled via SPI (rpi5\_ws2812)

## I2C LEDs

```python
# All LEDs green
robot.set_led(robot.ALL_LEDS, 0, 255, 0)
# LED #0 — purple
robot.set_led(0, 128, 0, 128)
# Turn all off
robot.set_led(robot.ALL_LEDS, 0, 0, 0)
```

## Built-in Effects

| Method | Description |
| --- | --- |
| `led_effect_police(duration=3)` | Red/blue flashing |
| `led_effect_rainbow_cycle(cycles=1)` | Smooth rainbow |
| `led_effect_fire(duration=3)` | Fire flicker |

## WS2812 Strip (SPI)

```
cd ~/ros2_ws/src/bumblebee/bumblebee && nano led.py
```

```python
from rpi5_ws2812.ws2812 import Color, WS2812SpiDriver
import time

driver = WS2812SpiDriver(spi_bus=0, spi_device=0, led_count=24)
strip  = driver.get_strip()

try:
    strip.set_all_pixels(Color(255,0,0)); strip.show(); time.sleep(2)
    strip.set_all_pixels(Color(0,255,0)); strip.show(); time.sleep(2)
    strip.set_all_pixels(Color(0,0,0));   strip.show()
except KeyboardInterrupt:
    strip.set_all_pixels(Color(0,0,0)); strip.show()
```

```
python3 led.py
```

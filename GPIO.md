# GPIO

General Purpose I/O pins on Raspberry Pi

## Digital Output

```python
import RPi.GPIO as GPIO, time

GPIO.setmode(GPIO.BCM)
GPIO.setup(17, GPIO.OUT)
GPIO.output(17, GPIO.HIGH); time.sleep(1)
GPIO.output(17, GPIO.LOW)
GPIO.cleanup()
```

## Digital Input

```python
GPIO.setup(18, GPIO.IN, pull_up_down=GPIO.PUD_UP)
state = GPIO.input(18)
print(state)
```

> **📝 TODO:**
>
> Add Bumblebee GPIO pinout, list of reserved pins, and sensor examples.

# Safety

Hardware safety rules for Bumblebee

> **🔴 Important:**
>
> **Required reading.** Violations may result in equipment damage or injury.

## Electrical Safety

- Do not connect or disconnect peripherals while the device is powered on.
- Observe polarity when connecting the power supply.
- Prevent short circuits on any contacts.
- Strictly observe the permitted voltage ranges.

## Software Safety

- Always stop the motor before ending your script — call `robot.release()`.
- Use a `try...finally` block to guarantee a safe stop.
- Do not run multiple control scripts simultaneously.

## Shutting Down

- Always shut down using `sudo shutdown now`.
- Do not physically disconnect power until the system has fully shut down.
- The indicator of a complete shutdown is the disappearance of the Bumblebee Wi-Fi network.

> **⚠️ Warning:**
>
> Forcibly cutting power without `shutdown` can corrupt the filesystem on the SD card.

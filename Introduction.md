# Introduction

Programming guide for the Bumblebee UAS

Bumblebee is an educational unmanned platform for learning the fundamentals of programming and embedded systems control. The core is a **Raspberry Pi 6** single-board computer running Ubuntu 24.04 LTS, with **ROS 2 Jazzy** as the middleware.

Students connect to Bumblebee over Wi-Fi and work remotely — via SSH or VS Code. No direct physical access to the board is required during operation.

## System Components

| Component | Description |
| --- | --- |
| `Raspberry Pi 6` | Onboard computer. Runs scripts, controls peripherals. |
| `Ubuntu 24.04 LTS` | Operating system. Python and ROS 2 runtime environment. |
| `ROS 2 Jazzy` | Middleware. Node structure and inter-process communication. |
| `Python 3.12` | Primary programming language. |
| `I2C (0x30)` | Control bus for servo, motor, and RGB LEDs. |
| `WS2812 (SPI)` | Addressable LED strip, 24 LEDs. |
| `Wi-Fi` | Wireless link between the drone and student's computer. |

## System Flow
```
Student's computer → Wi-Fi → Raspberry Pi 6 → ROS 2 → Python → I2C/SPI → Motor / Servo / LED
```

## Where to Start

- [[Wi-Fi-Connection|Wi-Fi Connection]] — Set up the wireless connection
- [[SSH-Access|SSH Access]] — Log in to the onboard computer
- [[ShmelRobot-API|ShmelRobot API]] — Control motor, servo, and LEDs
- [[Code-Examples|Code Examples]] — Ready-to-run scripts
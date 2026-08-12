# ESP32 RC Car

Remote control car project built with ESP32 — motor control, steering, and wireless communication.

## Overview

This project demonstrates controlling an RC car using an ESP32. It covers motor driver interfacing, servo control for steering, and wireless commands (WiFi/Bluetooth).

## Files

- `rc_car.ino` — Main sketch with motor control, steering, and command handling

## Hardware

- ESP32 development board
- Motor driver (e.g. L298N, TB6612)
- DC motors + wheels
- Servo for steering (optional)
- Battery pack

## Setup

1. Connect motors and servo to the ESP32 via the motor driver
2. Open `rc_car.ino` in Arduino IDE
3. Adjust pin numbers to match your wiring
4. Upload and control via serial, WiFi, or Bluetooth

## License

MIT License — see [LICENSE](LICENSE)

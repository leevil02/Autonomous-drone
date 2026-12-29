# Smart-Quadcopter

A 3-inch micro quadcopter built for experimental autonomous flight. It runs ArduPilot (ArduCopter) on an STM32F405 flight controller, with GPS and compass for navigation and an 868 MHz ExpressLRS radio link.

<img width="1300" height="1286" alt="WhatsApp Image 2026-12-29 at 22 25 53" src="https://github.com/user-attachments/assets/be0bc79b-0655-4052-917d-1a9569ded15f" />


## Status

The quadcopter is assembled, its wiring and sensor links are tested, and the initial ArduPilot configuration is done. It currently **drifts on takeoff**, and I am looking for the cause. Autonomous flight has not been tested yet.

## Hardware

| Part | Component |
|---|---|
| Frame | Darwin Baby Ape 3" (carbon fiber) |
| Flight controller | SpeedyBee F405 V4 (STM32F405, onboard barometer) |
| ESC | SpeedyBee BLS 55A 4-in-1 |
| Motors | 4 × Darwin 1104 4300KV |
| Propellers | Gemfan 3016 tri-blade |
| GPS / compass | Walksnail WS-M181 |
| Receiver | ELRS Nano RX, 868 MHz |
| Transmitter module | Micro TX V2, 868 MHz |
| Controller | RadioMaster Pocket (CC2500) |
| Battery | VP Flight 3S 1300 mAh LiPo, 30C |

## Wiring

| Device | Flight controller connection |
|---|---|
| ELRS receiver | UART2 (T2/R2), CRSF protocol |
| GPS | UART6 (T6/R6) |
| Compass | I2C (SDA/SCL) |

<img width="2586" height="3592" alt="Untitled build (1)" src="https://github.com/user-attachments/assets/269eb55c-0b10-4ae5-8ce7-7a9b36603ec9" />


## Software setup

- **Firmware:** ArduCopter, `SpeedyBeeF405v4` target, flashed and configured with Mission Planner
- **Receiver UART:** `SERIALn_PROTOCOL = 23` (RC input)
- **GPS UART:** `SERIALn_PROTOCOL = 5` (GPS)
- **Motor output:** DShot
- **Calibration:** accelerometer, compass and radio

`n` is the ArduPilot serial port number for that UART.

## Next steps

- [ ] Find and fix the takeoff drift
- [ ] Tune the PIDs for the low inertia of a 3-inch frame
- [ ] Test PosHold and Return-to-Launch
- [ ] Fly a multi-waypoint autonomous mission

## Documentation

The full build report is in [`main.tex`](main.tex).

## Author

Leevi Lehtinen

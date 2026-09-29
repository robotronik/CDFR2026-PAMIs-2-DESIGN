# 🤖 PAMI - Coupe de France de Robotique 2026 - Electronic Board (PCB)

![Status](https://img.shields.io/badge/Status-Finished-2ea44f)
![Version](https://img.shields.io/badge/Version-v2.0-blue)
![KiCad](https://img.shields.io/badge/KiCad-v9.0-5C5CFF?logo=kicad&logoColor=white)
![ESP32](https://img.shields.io/badge/ESP32-WROOM--32E-000000?logo=espressif&logoColor=white)

This repository contains the design files for the electronic motherboard of the PAMI robots built for the 2026 Coupe de France de Robotique.

The project includes the KiCad schematic, PCB layout, custom footprints, BOM, and manufacturing outputs for the robot control board.

---

## Overview

The design is centered around an ESP32-WROOM-32E microcontroller and integrates:

- power management and battery regulation
- motor control for the drive system
- connectivity for sensors and actuators
- user feedback indicators and debugging interfaces
- a compact board layout suitable for robotic integration

This is the second revision of the board and is marked as finished.

---

## Hardware specifications

### Control and processing

- Microcontroller: ESP32-WROOM-32E
- Programming / debug interface: USB-C connector
- Communication: UART connector for external devices
- Reset and boot configuration buttons available on the board

### Power management

- Main battery input with power protection and emergency-stop behavior
- 3.3 V and 5 V power rails generated from the board power system
- Switching regulators used in the design:
  - AP63203WU
  - AP63205WU
- Power indicator LEDs included for key rails and battery status

### Motor control

- 2 independent brushed DC motor channels
- Motor drivers used in the current design: DRV8871DDA
- Connectors provided for the left and right motor outputs
- dedicated headers for configurable motion-related interfaces

### Sensors and peripherals

- 2 servo headers
- LIDAR / obstacle-detection compatible interface
- Battery and status signal routing
- team color configuration interface

### Human-machine interface

- 1 user button
- 1 RGB LED for team indication
- 4 general status LEDs
- board-level visual indication for power, faults, and system state

### Mechanical integration

- mounting holes for mechanical assembly
- fiducial markers for PCB assembly and inspection
- compact PCB designed for integration in the robot chassis

---

## BOM summary

The current KiCad project and exported BOM include the following key components:

- ESP32-WROOM-32E: 1
- DRV8871DDA motor drivers: 2
- AP63203WU regulator: 1
- AP63205WU regulator: 1
- battery / power connector headers: included
- motor connectors: 2
- servo connectors: 2
- UART header: 1
- USB-C interface: 1
- status LEDs: 4
- RGB LED: 1
- reset / boot buttons: 2

---

## Repository structure

```text
.
├── README.md
├── .gitignore
├── pami_2026/                 # Main KiCad project
│   ├── pami_2026.kicad_pro
│   ├── pami_2026.kicad_sch
│   ├── pami_2026.kicad_pcb
│   ├── pami_2026.csv
│   ├── production/            # BOM, positions, assembly files, packaged outputs
│   ├── jlcpcb/                # JLCPCB-related project data
│   ├── logos/                 # Project branding assets
│   └── ...
├── hardware/                  # KiCad project mirror and backups
├── lib.pretty/                # Custom KiCad footprints and symbols
└── ...
```

---

## Design status

- Status: Finished
- Revision: Version 2
- Toolchain: KiCad 9.0
- Source files: included in this repository
- Production outputs: generated in the `pami_2026/production` folder

---

## Notes

This README was updated to reflect the current KiCad project state and the latest BOM information. The design is intended as the validated version for the 2026 robot platform.

For fabrication details, assembly files, or revision history, see the files under `pami_2026/production` and the KiCad project folder.

# ESP32-S3 Mini Development Board

A compact, USB Type-C powered **ESP32-S3 Mini Development Board** designed in **KiCad 9** for embedded systems development, IoT prototyping, and firmware testing. The board exposes all essential GPIOs through standard 2.54 mm headers while integrating onboard USB programming, 3.3V regulation, Boot/Reset circuitry, and crystal oscillator.

> Designed from scratch as a custom PCB to gain hands-on experience in PCB design, high-speed USB routing, power distribution, and ESP32 hardware design.

---

## Project Preview

### PCB Top View

![PCB Top](Images/ESP32-s3-TestBoard_TOP_1.png)

### PCB Bottom View

![PCB Bottom](Images/ESP32-s3-TestBoard_BOTTOM.png)

### 3D Front View

![3D Front](Images/ESP32-s3-TestBoard.png)

### Schematic

![Schematic](Images/ESP32-s3-TestBoard_Schematic_2.png)

---

# Features

- ESP32-S3-WROOM-1-N16R8 Module
- USB Type-C Interface
- USB-to-UART Programming
- 3.3V LDO Power Supply
- Boot Button
- Reset (EN) Button
- External Crystal Oscillator
- All GPIOs Broken Out
- Standard 2.54 mm Pin Headers
- Mounting Holes
- Compact Form Factor
- Designed using KiCad 9

---

# Hardware Specifications

| Specification | Value |
|--------------|-------|
| MCU | ESP32-S3-WROOM-1 |
| Flash | 16 MB |
| PSRAM | 8 MB |
| USB | USB Type-C |
| Input Voltage | 5V |
| Operating Voltage | 3.3V |
| Voltage Regulator | AP2112K-3.3 |
| Programming | USB-UART |
| PCB Layers | 2 Layer |
| Header Pitch | 2.54 mm |

---

# PCB Highlights

- Clean component placement
- Short power traces
- Dedicated USB section
- Proper Boot/Reset circuit
- Decoupling capacitors placed close to ICs
- Ground plane for reduced noise
- Compact routing with minimal vias

---

# Schematic Blocks

The design is divided into independent functional blocks:

## ESP32 & Crystal
- ESP32-S3 module
- External crystal
- Decoupling network

## Input Power & USB-C
- USB Type-C connector
- USB protection
- USB-UART interface

## Boot & Reset
- EN push button
- BOOT push button
- Required pull-up and RC network

## 3.3V LDO
- AP2112K-3.3 regulator
- Input/output filtering capacitors

## Pin Headers
- Complete GPIO breakout
- Power pins
- Ground pins

---

# Repository Structure

```
ESP32-S3-Mini/
├── Hardware/
│  ├── BlockDiagram.kicad_sch
│  ├── ESP32-s3-TestBoard.kicad_pcb
│  ├── ESP32-s3-TestBoard.kicad_pro
│  ├── ESP32-s3-TestBoard.kicad_sch
│  ├── ESP32C3Mini.kicad_sch
│  └── fp-info-cache
├── Images/
│  ├── ESP32-s3-TestBoard.png
│  ├── ESP32-s3-TestBoard_BOTTOM.png
│  ├── ESP32-s3-TestBoard_Schematic_1.png
│  ├── ESP32-s3-TestBoard_Schematic_2.png
│  ├── ESP32-s3-TestBoard_TOP.jpg
│  ├── ESP32-s3-TestBoard_TOP.png
│  ├── ESP32_Layout.png
│  ├── ESP32_Layout_BackLayer.png
│  ├── ESP32_Layout_FrontLayer.png
│  ├── ESP32_Layout_FrontLayer_1.png
│  ├── ESP32_Layout_Layer_2.png
│  └── ESP32_Layout_Layer_3.png
└── Manufacturing/
   ├── BOM.csv
   ├── Drills/
   │  ├── ESP32-s3-TestBoard-NPTH.drl
   │  └── ESP32-s3-TestBoard-PTH.drl
   ├── ESP32-s3-TestBoard-bottom.pos
   ├── ESP32-s3-TestBoard-top.pos
   └── Geebers/
      ├── ESP32-s3-TestBoard-B_Cu.gbr
      ├── ESP32-s3-TestBoard-B_Mask.gbr
      ├── ESP32-s3-TestBoard-B_Paste.gbr
      ├── ESP32-s3-TestBoard-B_Silkscreen.gbr
      ├── ESP32-s3-TestBoard-Edge_Cuts.gbr
      ├── ESP32-s3-TestBoard-F_Cu.gbr
      ├── ESP32-s3-TestBoard-F_Mask.gbr
      ├── ESP32-s3-TestBoard-F_Paste.gbr
      ├── ESP32-s3-TestBoard-F_Silkscreen.gbr
      ├── ESP32-s3-TestBoard-In1_Cu.gbr
      ├── ESP32-s3-TestBoard-In2_Cu.gbr
      └── ESP32-s3-TestBoard-job.gbrjob

```

---

# Design Software

- KiCad 9
- PCBNew
- Schematic Editor
- 3D Viewer

---

# Manufacturing Files

The repository includes:

- Gerber Files
- Drill Files
- PCB Source
- Schematic
- BOM

Ready for fabrication at manufacturers such as:

- JLCPCB
- PCBWay
- Seeed Fusion

---

# Applications

- Embedded Systems
- IoT Projects
- ESP-IDF Development
- Arduino IDE Development
- Sensor Interfaces
- Robotics
- Wireless Communication
- Rapid Prototyping

---

# Learning Outcomes

This project provided practical experience with:

- PCB Design Workflow
- ESP32 Hardware Design
- USB Interface Design
- Power Supply Design
- PCB Routing
- Component Placement
- Design Rule Checks (DRC)
- Gerber Generation
- Manufacturing Preparation

---

# Future Improvements

- Native USB support
- ESD protection for USB
- Power LED
- User LED
- Battery charging circuit
- Li-Ion connector
- Qwiic / STEMMA QT connector
- SWD/JTAG debugging header

---

⭐ If you found this project useful, consider starring the repository.

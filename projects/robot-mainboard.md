# Robot mainboard

**Status: design complete. Not built yet.**

![3D view](../images/robot-mainboard-3d.jpg)

## Purpose

The main board of an autonomous ground-survey robot. It protects and distributes battery power, connects the computer, LiDAR and sensors, and handles the real-time work. Motor current stays off this board.

## The board

| | |
|---|---|
| Size and layers | 160 × 100 mm, 4 layers |
| Footprints | 331 |
| Vias | 867 |
| Processor | STM32H723 (144 pins) |
| Network | KSZ8795 Ethernet switch, 10/100, four RJ45 ports plus the processor |
| Buses | 2 × CAN FD, RS-422 output, USB-C |
| Power | 8-cell LiFePO4 input through a TPS26631 eFuse; 12 V, 5 V and 3.3 V rails |
| Outputs | Separately switched and monitored supplies for the computer, LiDAR and sensors |

![Top and bottom copper](../images/robot-mainboard-copper.jpg)

## Design points

- **Emergency stop in hardware.** The stop button, the radio link and the processor are in series in the contactor circuit. The processor can open the circuit but cannot hold it closed on its own.
- **Connectors.** Power and bus connectors are locking types, because the robot drives over rough ground.
- **Heat.** Parts were chosen for a 65 °C enclosure.

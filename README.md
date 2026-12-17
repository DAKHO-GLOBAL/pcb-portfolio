# PCB design portfolio

I design sensor and IoT boards in KiCad, from the requirements to files a manufacturer can build.
I am a data scientist by training. I learned PCB design through online courses (Udemy), then by taking my own boards through design, ordering and bring-up.

![Assembled ESP32-S3 sensor node](images/node-assembled-front.jpg)

*Acoustic sensor node, fabricated and assembled by JLCPCB. Four units built.*

## Projects

| Project | Main parts | Board | Status |
|---|---|---|---|
| [Acoustic sensor node (TDoA)](projects/acoustic-sensor-node.md) | ESP32-S3, NEO-M8T GNSS, LoRa, 4 MEMS microphones, solar charger | 4 layers, 80 × 80 mm | **Built by JLCPCB, 4 units, brought up** |
| [Capacitive fuel-level probe](projects/fuel-level-probe.md) | STM32G0, FDC2214, isolated RS-485 | 4 layers, Ø 44 mm, two-sided | Design complete, not built yet |
| [Robot mainboard](projects/robot-mainboard.md) | STM32H723, 5-port Ethernet switch, 2 × CAN FD | 4 layers, 160 × 100 mm | Design complete, not built yet |
| [Resistivity measurement node](projects/resistivity-node.md) | STM32G0, 24-bit ADC, 400 V relay section | 4 layers, 130 × 70 mm | Design complete, not built yet |

All four layouts are fully routed and pass KiCad's design rule check with 0 errors and 0 unconnected items. The remaining warnings are mostly about silkscreen and library footprints.

## What I deliver

- KiCad project: schematic, layout, symbols and footprints
- Gerber and drill files
- BOM with LCSC part numbers, and a pick-and-place file for JLCPCB assembly
- STEP model for the enclosure
- A bring-up procedure: what to measure first, and the values to expect
- Test firmware for ESP32 or STM32, when the project needs it

## How I work

1. **Requirements.** Power sources, environment, interfaces and size are written down with numbers before the schematic starts.
2. **Parts.** Pinouts and ratings are checked against the manufacturer's datasheet, and stock is checked before layout.
3. **Layout.** Placement and power paths come first. I use an autorouter where it makes sense and finish by hand.
4. **Checks.** ERC and DRC, schematic against layout, trace current capacity, then part rotation in the assembly preview.
5. **Bring-up.** Resistance to ground, first power-up, each rail, then each peripheral.

I use scripts and AI-assisted tools to speed up datasheet review, BOM cross-checks and firmware. I review the results and remain responsible for the design.

## About the files

These are my own projects, so this repository shows images and design notes rather than full sources. In the 3D renders, parts without a library model, mainly connectors, appear as plain blocks.

© Dakho Jean Thibaut Sanou. All rights reserved.

# Resistivity measurement node

**Status: design complete, manufacturing files ready. Not built yet.**

![3D view](../images/resistivity-node-3d.jpg)

## Purpose

One electrode module of a system that maps the ground by measuring its electrical resistance. Modules are chained along a cable. Each one can connect its electrode to a high-voltage injection line or measure microvolt-level signals.

## The board

| | |
|---|---|
| Size and layers | 130 × 70 mm, 4 layers |
| Footprints | 175 |
| Processor | STM32G0B1 |
| Measurement | ADS131M02 24-bit ADC, INA188 instrumentation amplifiers, switched input ranges |
| High voltage | Two reed relays on lines designed for 400 V |
| Interface | CAN with extended common-mode range, plus a wired synchronisation line |
| Memory | 4 MB flash for raw waveforms |

![Top and bottom copper](../images/resistivity-node-copper.jpg)

## Design points

- **High voltage next to microvolts.** The relay section sits at one end of the board with wide clearances, and the ground copper is pulled back from it. KiCad rules written for each pair of nets enforce the distances.
- **Long cable.** The supply, bus and synchronisation levels were calculated for 64 modules on one cable.

The high-voltage section has not been tested. It needs an insulation test before any use.

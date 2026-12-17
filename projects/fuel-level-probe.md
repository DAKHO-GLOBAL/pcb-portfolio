# Capacitive fuel-level probe

**Status: design complete, manufacturing files ready. Not built yet.**

| Top | Bottom |
|---|---|
| ![Top](../images/fuel-probe-3d.jpg) | ![Bottom](../images/fuel-probe-3d-bottom.jpg) |

## Purpose

The electronics for the head of a fuel-level probe on generators, trucks and storage tanks. The board measures the capacitance between two electrodes, calculates the fuel level and sends it over RS-485.

## The board

| | |
|---|---|
| Size and layers | 44 mm disc, 4 layers, parts on both sides |
| Footprints | 78 |
| Measurement | FDC2214 capacitance converter with a fixed on-board reference channel |
| Processor | STM32G031 |
| Interface | Isolated RS-485 (CA-IS3082W), Modbus RTU and LLS protocols |
| Supply | Designed for 9 to 36 V from a vehicle, with reverse polarity and surge protection |
| Temperature | TMP117 on the board, DS18B20 in the fuel |

![Top and bottom copper](../images/fuel-probe-copper.jpg)

## Design points

- **Isolation.** A copper-free band runs across the whole board between the vehicle side and the tank side. Only the isolated transceiver and the isolated DC/DC converter cross it.
- **Drift.** The fixed reference channel lets the firmware correct for changes in the electronics with temperature.
- **Firmware.** The measurement code and both protocols are written, with 116 automated checks passing on a PC. The code has not run on the real board yet.

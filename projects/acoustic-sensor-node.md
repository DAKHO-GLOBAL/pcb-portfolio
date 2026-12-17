# Acoustic sensor node (TDoA)

**Status: revision A fabricated and assembled by JLCPCB. Four units built and brought up.**

| Front | Back |
|---|---|
| ![Front](../images/node-assembled-front.jpg) | ![Back](../images/node-assembled-back.jpg) |

## Purpose

A battery and solar powered node that records sound on four microphones. Several nodes sharing a precise clock can locate a source from the difference in arrival times (TDoA, time difference of arrival).

## The board

| | |
|---|---|
| Size and layers | 80 × 80 mm, 4 layers |
| Footprints | 131 |
| Processor | ESP32-S3-WROOM-1 (16 MB flash, 8 MB PSRAM) |
| Timing | u-blox NEO-M8T GNSS with a pulse-per-second output |
| Radio | RFM95 LoRa module, 868 MHz |
| Sensors | 4 × ICS-43434 I²S microphones, BNO085 IMU, SHT45 temperature and humidity |
| Storage | microSD |
| Power | Solar charger (CN3791), boost converter, two TPS54331 buck converters for 3.3 V and 5 V, USB-C |

![Top and bottom copper](../images/node-copper.jpg)

*Top copper (red) and bottom copper (blue).*

## What works on revision A

- All four boards start. The ESP32-S3, I²C sensors, GNSS module, LoRa module, LEDs and buttons respond.
- The test firmware (ESP-IDF) reads the four microphone channels at the same time.
- Writing to and reading from a microSD card works. This was measured on one board.
- Two boards synchronised over Wi-Fi to better than one millisecond.
- The boards recorded outdoor test sessions into their own flash memory, without a computer.

## What revision A taught me

- **Microphones.** Only 5 of the 16 microphones worked reliably. The failures were spread at random over positions and boards, which points away from the schematic and footprint. Contamination of the sound ports during assembly or handling is the likely cause, but it is not proven. Revision B will move to a sealed microphone and give the assembler explicit "no wash, no air blow" instructions.
- **GNSS antenna.** Revision A has no supply for an active antenna, so it needs a passive one. Revision B adds the bias circuit.

## Not validated yet

LoRa range, solar charging, and clock accuracy from the GNSS pulse.

# LoRa Dev Board

Custom LoRa development board based on the Microchip RN2903 915MHz transceiver module.

![LoRa Dev Board](/pictures/1.png)
![LoRa Schematic](/pictures/2.png)

## Overview

This minimal solution exposes the RN2903 pins, adds an SMA antenna connector, provides power switching to the module, and includes a LiPo battery charger with charge socket. Perfect for LoRa communication projects in 915MHz band.

### Features

| Feature | Specification |
|---------|---------------|
| Transceiver | Microchip RN2903 (915MHz) |
| Interface | UART + GPIO passthrough |
| Antenna | SMA connector with PCB-trace routing |
| Power | 3.3V logic with LiPo charge support |

## Design Tools

- **DipTrace** — Designed and exported using DipTrace open-source EDA suite

![LoRa Dev Board](/pictures/2.png)

## License

Released under the Creative Commons Attribution 3.0 Unported License: https://creativecommons.org/licenses/by/3.0/

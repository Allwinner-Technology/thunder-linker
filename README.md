# ThunderLinker: An Open-Source Hardware Hub for Embedded Debugging

**English** | [简体中文](README.zh-CN.md)

ThunderLinker is the control peripheral for ThunderWorkbench. ThunderWorkbench sits between the AI orchestration entry point and desktop development boards, wrapping multiple serial ports, ADB, flashing, and power control into a unified interface. Its software layer already covers serial interaction and command dispatch, but power-cycle recovery after a system deadlock, power measurement, and multi-port serial wiring still require physical access. ThunderLinker integrates multiple serial ports, controlled power relays, real-time power monitoring, and USB expansion onto a single open-source board. It connects to the host through a single Type-C cable and is coordinated by ThunderWorkbench and AI agents.

[![License: CERN-OHL-P-2.0](https://img.shields.io/badge/License-CERN--OHL--P--2.0-blue.svg)](LICENSE)&emsp;![MCU: Allwinner F101](https://img.shields.io/badge/MCU-Allwinner%20F101-orange)&emsp;![PCB: 4-layer](https://img.shields.io/badge/PCB-4--layer-green)&emsp;![EDA: EasyEDA Pro](https://img.shields.io/badge/EDA-EasyEDA%20Pro-1e88e5)

![image-20261208112401076](figures/image-20261208112401076.png)

## Overview

ThunderLinker is a USB power and link-control board built around the **Allwinner F101**. On-board DC-DC converters step 12 V down into multiple rails, a CH334P USB 2.0 hub provides one upstream and three downstream ports, and the board integrates relays, a load switch, INA226 voltage/current monitoring, plus UART and SPI NOR expansion interfaces.

This repository releases the complete, manufacturing-ready design as open hardware: schematics, EDA project, Gerber files, BOM, pick-and-place data, 3D enclosure, and a firmware image — ready to study, modify, prototype, and produce in small batches.

## Key Features

- **12 V DC input**; TPS54531 steps down to 5 V, and three SY8089 regulators generate the 3.3 V rails
- **5 V rail designed for 5 V / 4 A** (about 20 W) of downstream load
- **USB 2.0 hub (CH334P)**: 1 Type-C upstream + 3 USB-A downstream ports, with the F101 itself attached as a fourth downstream device
- **INA226 power monitoring**: voltage/current metering on the USB-DEVICE port over I2C
- **Dual relays (K1/K2) + 5 V load switch** for switching external devices; K2 selects between two KF301 terminal connections
- **Expansion**: DSI display + capacitive-touch FPC, 32 Mbit SPI NOR, 3 UARTs, buttons, and status LEDs
- **4-layer PCB** (59.3 × 53.7 mm) + **3D-printable bottom enclosure** (STL)
- **Ready-to-flash firmware image** (3.3 MiB, for the on-board 4 MB SPI NOR)

## System Diagram

```mermaid
flowchart LR
    subgraph PWR["Power"]
        DC["PDC1 · 12 V DC input"] --> TPS["TPS54531<br/>12 V → 5 V"]
        TPS --> SY["3 × SY8089<br/>3.3 V / 3.3 V-RELAY / VDD-SYS"]
        TPS --> L5["5 V power<br/>5 V / 4 A"]
    end

    subgraph USB["USB"]
        TC["USB1 · Type-C upstream"] --> HUB["CH334P<br/>USB 2.0 hub"]
        HUB --> A2["USB2 · USB-A"]
        HUB --> A3["USB3 · USB-A"]
        HUB --> A4["USB4 · USB-DEVICE"]
        HUB --> SOC
        A4 --> INA["INA226<br/>V / I monitoring"]
    end

    SOC["Allwinner F101<br/>main controller"] --> REL["K1 / K2 relays<br/>U13 load switch"]
    SOC --> NOR["SPI NOR 32 Mbit"]
    SOC --> IO["DSI + CTP FPC<br/>UART / buttons / LEDs"]
    REL --> OUT["PDC2 · 12 V<br/>RELAY-5V-OUT<br/>KF301 terminal"]
    L5 -.-> HUB
    SY -.-> SOC
```

## Hardware Specifications

| Item | Specification |
| --- | --- |
| MCU | Allwinner F101 |
| Input | 12 V DC (PDC1, DC-005 jack) |
| Power conversion | TPS54531 (12 V → 5 V) + 3 × SY8089 (VCC-3V3 / VCC-3V3-RELAY / VDD-SYS) |
| 5 V output capability | 5 V / 4 A, about 20 W total |
| USB hub | CH334P, USB 2.0; 1 upstream + 3 USB-A downstream ports |
| Power monitoring | INA226 (I2C) on the USB-DEVICE port |
| Relays | K1, K2 (HFD4/3-SR), driven by Q1/Q2 (S8050), with D1/D2 flyback diodes |
| Load switch | U13 |
| Terminal block | KF301-5.0-3P (U6) |
| Storage | U5, 32 Mbit SPI NOR (PY25Q32HB-SUH-IR) |
| Crystals | 12 MHz / 24 MHz |
| Display interface | FPC2, 0.5 mm 18-pin, DSI + capacitive touch (not enabled in firmware by default; reserved) |
| Serial ports | UART1 / UART2 / UART3 via U8 / U9 / U10 (XH2.54-5P); DEBUG-UART |
| PCB | 4 layers, 59.3 × 53.7 mm, layout name PCB3 |
| Enclosure | Bottom tray, approx. 63.9 × 58.4 × 13.0 mm |
| Firmware | H1.1 / S1.4, approx. 3.3 MiB |

## Repository Structure

```text
ThunderLinker/
├── 01_SCH/        Schematics (PDF, 3 pages)
├── 02_PROJ/       EasyEDA Pro project (schematic + PCB)
├── 03_GERBER/     Gerber and drill files, plus ordering notes
├── 04_BOM/        BOM and pick-and-place data
├── 05_3D_SHELL/   3D enclosure model (STL)
├── 06_FIRMWARE/   Firmware image (SPI NOR)
├── LICENSE        CERN-OHL-P v2
└── README.md      This file
```

| Deliverable | File | Size | Notes |
| --- | --- | --- | --- |
| Schematic | [`01_SCH/SCH_ThunderLinker_2026-12-04.pdf`](01_SCH/SCH_ThunderLinker_2026-12-04.pdf) | 0.33 MB | 3 pages, any PDF viewer |
| EDA project | [`02_PROJ/ProDoc_ThunderLinker_2026-12-04.epro2`](02_PROJ/ProDoc_ThunderLinker_2026-12-04.epro2) | 1.19 MB | EasyEDA Pro ≥ 4.1 |
| Gerber | [`03_GERBER/Gerber_PCB3_2026-12-04.zip`](03_GERBER/Gerber_PCB3_2026-12-04.zip) | 0.40 MB | 4-layer, includes drill and test data |
| BOM | [`04_BOM/BOM_ThunderLinker_PCB3_2026-12-04.xlsx`](04_BOM/BOM_ThunderLinker_PCB3_2026-12-04.xlsx) | 10 KB | Bill of materials |
| Pick & place | [`04_BOM/PickAndPlace_PCB3_2026_12_04.xlsx`](04_BOM/PickAndPlace_PCB3_2026_12_04.xlsx) | 20 KB | 137 components, units in mm |
| 3D enclosure | [`05_3D_SHELL/3DShell_PCB3.zip`](05_3D_SHELL/3DShell_PCB3.zip) | 40 KB | ASCII STL, slicer-ready |
| Firmware | [`06_FIRMWARE/ThunderLinker_H1.1_S1.4.img`](06_FIRMWARE/ThunderLinker_H1.1_S1.4.img) | 3.30 MB | ThunderLinker firmware image |

### Opening / Editing the Project

1. Install **EasyEDA Pro** (JLCEDA Pro, version ≥ 4.1): <https://pro.lceda.cn/>
2. Choose **File → Open** and select `02_PROJ/ProDoc_ThunderLinker_2026-12-04.epro2`
3. You can view/edit the schematic and PCB, and export the BOM, pick-and-place file, or Gerber from within the tool

## 3D Enclosure

- File: `05_3D_SHELL/3DShell_PCB3.zip`, which extracts to `3DShell_3DShell_PCB3_B.stl`;
- A **bottom** enclosure for PCB3, open at the top, tray-style;
- Approx. **63.9 × 58.4 × 13.0 mm**, matching the 59.3 × 53.7 mm PCB;
- ASCII STL in mm; import directly into Cura, PrusaSlicer, OrcaSlicer, etc.;
- Confirm orientation, supports, and opening positions before printing; re-export the enclosure after any structural or component change.

## Firmware and Flashing

- File: `06_FIRMWARE/ThunderLinker_H1.1_S1.4.img` (H1.1 / S1.4 are the hardware/software version identifiers);
- An Allwinner firmware image, about **3.3 MiB**, sized for the on-board **32 Mbit (4 MB) SPI NOR**;
- Published as a binary only — firmware source and build project are not included.

Flashing steps:

1. Disconnect external loads;
2. Hold the **FEL button** and connect the Type-C upstream port to a PC so the board enters FEL/flashing mode;
3. Use **PhoenixSuit** to flash the `.img` (download: <https://developers.allwinnertech.com/downloads?detail=yht-tool-98>);
4. Power-cycle after flashing and verify the version and functions.

## FAQ

<details>
<summary><b>The project won't open?</b></summary>
Make sure you are using **EasyEDA Pro** version ≥ 4.1. The standard edition cannot open Pro projects.
</details>

<details>
<summary><b>Missing Gerber layers / the fab reports the wrong layer count?</b></summary>
This board is **4-layer**. You must select 4 layers when ordering, and verify the G1 / G2 inner-layer files.
</details>

<details>
<summary><b>No 5 V on the USB4 port?</b></summary>
USB4 power is controlled by K1 and U13. Check the state of the `USB-DRVBUS` control signal.
</details>

<details>
<summary><b>What does R28 marked NC mean?</b></summary>
NC means the part is not populated. It is a reserved design element and does not affect normal operation. If an eFuse is not needed, R28 can be populated with a 0 Ω resistor and U13 left unpopulated.
</details>

## Contributing

Issues and pull requests are welcome:

- **Bug reports**: include the design version you used and steps to reproduce;
- **Design improvements**: after changing the schematic/PCB, also update the Gerber, BOM, pick-and-place data, and version date, and describe the changes in your PR;
- **Documentation**: corrections, test records, and fabrication/usage experience are all appreciated.

Please search existing issues first to avoid duplicates. For hardware revisions, opening an issue to discuss the approach first is recommended.

## License

The hardware design files in this repository (schematics, PCB, BOM, 3D models, etc., unless otherwise noted) are licensed under the **CERN Open Hardware Licence Version 2 – Permissive (CERN-OHL-P-2.0)**. See [LICENSE](LICENSE) for the full terms.

The firmware image is provided in binary form.

## Disclaimer

This is an open-source hardware design provided "as is". The authors accept no liability for any direct or indirect loss arising from the use of this design, manufactured products, or firmware. PCB fabrication, assembly, power-up, and connecting external loads all carry risk — assess them yourself and seek professional help when needed.

---

If you find this project useful, please consider giving it a ⭐.

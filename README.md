# NexCore — ESP32-S3 Motion Black Box PCB (USB Layout Revision)

[![Hardware](https://img.shields.io/badge/Hardware-2--Layer%20PCB-D71920?style=flat-square)](./docs/pcb-2d-layout.png)
[![EDA](https://img.shields.io/badge/EDA-EasyEDA%20Pro-1C1B19?style=flat-square)](https://pro.easyeda.com/)
[![MCU](https://img.shields.io/badge/MCU-ESP32--S3--WROOM--1-10100F?style=flat-square)](https://www.espressif.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-75080E?style=flat-square)](./LICENSE)

**Designed & Documented by:** [Ojas Ranjan](https://ojasranjan.vercel.app)

![NexCore ESP32-S3 Motion Black Box PCB Showcase](./docs/nexcore-showcase-mockup.png)

---

## Overview

**NexCore (ESP32-S3 Motion Black Box — USB Layout Revision)** is a compact, single-sided SMD 2-layer embedded telemetry and flight/motion data-logging PCB built around the **ESP32-S3-WROOM-1-N8** microcontroller.

It integrates a high-precision **TDK InvenSense ICM-42688-P** 6-axis IMU, **Bosch BMP581** barometric pressure/altitude sensor, **DS3231SN#** temperature-compensated Real-Time Clock with **CR1220** battery backup, **MicroSD (TF)** card slot for autonomous black-box logging, ESD-protected **USB Type-C** native USB interface, dual **JST-SH 4-pin I²C** expansion ports, tactile control buttons (`REC`, `BOOT`, `RESET`), and status indicator LEDs.

---

## Board Specifications (`PCB2` — USB Layout Revision)

| Parameter | Value |
| --- | --- |
| **Dimensions** | `70.866 mm × 65.659 mm` (`4,649.52 mm²`) |
| **Layer Stackup** | 2-Layer FR-4 (`1.6 mm` thickness, Blue Solder Mask) |
| **Components** | `44` total (`21` unique BOM items, `15` footprints) |
| **Assembly Side** | `100%` Top-Side SMD (`44` Top / `0` Bottom) — single-pass SMT friendly |
| **Routing & Vias** | `25` nets (`0` unrouted), `53` through vias, `1,814.52 mm` total track length |
| **Pads & Holes** | `211` pads (`207` SMD top, `4` metallized holes), `4` slot regions |
| **Copper Utilization** | Top copper pour `662.00 mm²` (`14.24%`) + solid bottom GND reference plane |

Raw EasyEDA Pro metrics are included in [`fabrication/Info_PCB_PCB2.txt`](./fabrication/Info_PCB_PCB2.txt).

---

## System Architecture & Pin Mapping

All pin connections verified directly from [`docs/schematic-p1.png`](./docs/schematic-p1.png) (`Board1 / Schematic1 / P1 V1.0`):

### ESP32-S3-WROOM-1-N8 (`U1`) Pinout

| Signal | ESP32-S3 Pin | Connected Hardware | Notes |
| --- | --- | --- | --- |
| `USB_DM` | `IO19` | `USBC1` (DN1/DN2), `D3` | Native USB Full-Speed D- with `LESD5D5.0CT1G` ESD diode |
| `USB_DP` | `IO20` | `USBC1` (DP1/DP2), `D2` | Native USB Full-Speed D+ with `LESD5D5.0CT1G` ESD diode |
| `SDA` | `IO4` | `U3`, `U4`, `U6`, `CN1`, `CN2` | Shared I²C data line (`R9` 10kΩ pull-up to `3V3`) |
| `SCL` | `IO5` | `U3`, `U4`, `U6`, `CN1`, `CN2` | Shared I²C clock line (`R10` 10kΩ pull-up to `3V3`) |
| `SD_CS` | `IO10` | `CARD1` Pin 2 (`CD/DAT3`) | SPI MicroSD Chip Select (`R4` 10kΩ pull-up) |
| `SD_MOSI` | `IO11` | `CARD1` Pin 3 (`CMD/DI`) | SPI MicroSD MOSI (`R5` 10kΩ pull-up) |
| `SD_CLK` | `IO12` | `CARD1` Pin 5 (`CLK`) | SPI MicroSD Clock |
| `SD_MISO` | `IO13` | `CARD1` Pin 7 (`DAT0/DO`) | SPI MicroSD MISO (`R1` 10kΩ pull-up; `R2`/`R3` pull up `DAT1`/`DAT2`) |
| `REC_BTN` | `IO6` | `SW1` | Tactile record/event trigger button to `GND` |
| `IMU_INT` | `IO7` | `U3` (`INT1/INT`) | Hardware motion / data-ready interrupt from `ICM-42688-P` |
| `LED_REC` | `IO15` | `R11` (`1kΩ`) → `LED1` | Red 0603 recording indicator LED |
| `LED_STATUS` | `IO16` | `R12` (`1kΩ`) → `LED2` | Red 0603 system status indicator LED |
| `BOOT_IO` | `IO0` | `SW2`, `R13` (`10kΩ`) | Bootloader strap switch to `GND` |
| `CHIP_PU` | `EN` | `SW3`, `R6` (`10kΩ`), `C4` (`1µF`) | Hardware reset switch with RC power-on delay |

### Power & USB-C Path
- **USB-C Receptacle (`USBC1`):** 16-pin `TYPE-C-31-M-12` with `R7`/`R8` (`5.1kΩ`) CC1/CC2 pulldowns for standard 5V UFP sink negotiation.
- **Protection:** `D1`, `D2`, `D3` (`LESD5D5.0CT1G`) bidirectional ESD diodes on `VBUS`, `DP`, `DM`, followed by `D4` (`1N5819HW-7-F` Schottky diode) feeding `5V_IN`.
- **3.3V Regulation (`U2`):** `SGM2212-3.3XKC3G/TR` (SOT-223 LDO) converting `5V_IN` → `3V3` with `C3` (`10µF`) input and `C2` (`10µF`) output decoupling.
- **RTC Battery Backup (`BT1`):** `MY-1220-03` CR1220 coin cell holder powering `DS3231SN#` `VBAT` for uninterrupted UTC timestamps.
- **Expansion (`CN1`, `CN2`):** Dual 4-pin `1.0mm` JST-SH connectors carrying `GND`, `3V3`, `SDA`, `SCL` (compatible with Qwiic / STEMMA QT ecosystems).

---

## Pre-Fabrication Hardware Review Notes

Before ordering boards for production assembly, review these schematic findings verified from `P1.Schematic1`:

1. **I²C Address Overlap (`0x68`) — Action Recommended:** Both `ICM-42688-P` (`U3`, with `AP_SDO/AP_AD0` tied to `GND`) and `DS3231SN#` (`U6`, fixed address) share I²C address **`0x68`**. Tie `U3` pin `AP_SDO/AP_AD0` to **`3V3`** in EasyEDA Pro to move the IMU cleanly to **`0x69`** (no conflict with `BMP581` at `0x46` or `DS3231SN#` at `0x68`).
2. **I²C Pull-Up Strength (`R9`, `R10`):** Currently `10kΩ` (`0603`). For reliable `400 kHz` Fast-Mode I²C across three onboard ICs plus external JST-SH cables, swapping `R9`/`R10` to **`2.2kΩ`–`4.7kΩ`** is recommended during assembly.
3. **`REC_BTN` (`SW1` on `IO6`):** Connected directly to `GND` without an external pull-up resistor — enable `INPUT_PULLUP` on `GPIO6` in firmware.
4. **USB-C Mechanical Anchor / Clearance:** Confirm final `USBC1` overhang & mounting-hole clearance before running final DRC in EasyEDA Pro.

---

## Bill of Materials (21 Unique Parts / 44 Total Components)

Full CSV available in [`fabrication/BOM_PCB2.csv`](./fabrication/BOM_PCB2.csv) and exact Pick & Place CPL coordinates in [`fabrication/PickAndPlace_PCB2.csv`](./fabrication/PickAndPlace_PCB2.csv).

| Designator(s) | Qty | Value / Part | Footprint | Manufacturer | LCSC |
| --- | :-: | --- | --- | --- | --- |
| `U1` | 1 | `ESP32-S3-WROOM-1-N8` | `WIFIM-SMD_ESP32-S3-WROOM-1-N8` | Espressif | `C2913198` |
| `U2` | 1 | `SGM2212-3.3XKC3G/TR` (3.3V LDO) | `SOT-223-3` | SGMICRO | `C3294699` |
| `U3` | 1 | `ICM-42688-P` (6-Axis IMU) | `LGA-14 (3.0×2.5)` | TDK InvenSense | `C1850418` |
| `U4` | 1 | `BMP581` (Barometer) | `LGA-10 (2.0×2.0)` | Bosch | `C5362283` |
| `U6` | 1 | `DS3231SN#` (TCXO RTC) | `SOIC-16` | ADI / Maxim | `C722469` |
| `USBC1` | 1 | `TYPE-C-31-M-12` (USB-C) | `USB-C SMD 16P` | Korean Hroparts | `C165948` |
| `CARD1` | 1 | `TF-01A` (MicroSD Slot) | `TF-SMD` | XUNPU | `C91145` |
| `BT1` | 1 | `MY-1220-03` (CR1220 Holder) | `BAT-SMD` | MYOUNG | `C964818` |
| `CN1, CN2` | 2 | `SM04B-SRSS-TB(LF)(SN)` (JST-SH 4P) | `CONN-SMD 4P 1.0mm` | JST | `C160404` |
| `SW1–SW3` | 3 | `TS-1187A-B-A-B` (Tactile Switch) | `SW-SMD 5.1×5.1` | XKB | `C318884` |
| `LED1, LED2` | 2 | `KT-0603R` (Red LED) | `0603` | KENTO | `C2286` |
| `D1–D3` | 3 | `LESD5D5.0CT1G` (5V ESD) | `SOD-523` | LRC | `C383211` |
| `D4` | 1 | `1N5819HW-7-F` (Schottky) | `SOD-123` | Diodes Inc. | `C82544` |
| `C1, C6, C8–C11` | 6 | `100nF` (`CC0603KRX7R9BB104`) | `C0603` | YAGEO | `C14663` |
| `C2, C3, C12` | 3 | `10µF` (`CL10A106KP8NNNC`) | `C0603` | Samsung | `C19702` |
| `C4` | 1 | `1µF` (`CL10A105KB8NNNC`) | `C0603` | Samsung | `C15849` |
| `C5` | 1 | `10nF` (`0603B103K500NT`) | `C0603` | FH | `C57112` |
| `C7` | 1 | `2.2µF` (`CL10A225KO8NNNC`) | `C0603` | Samsung | `C23630` |
| `R1–R6, R9, R10, R13` | 9 | `10kΩ` (`0603WAF1002T5E`) | `R0603` | UNI-ROYAL | `C25804` |
| `R7, R8` | 2 | `5.1kΩ` (`0603WAF5101T5E`) | `R0603` | UNI-ROYAL | `C23186` |
| `R11, R12` | 2 | `1kΩ` (`0603WAF1001T5E`) | `R0603` | UNI-ROYAL | `C21190` |

---

## Visual Documentation

### 3D PCB Render (`PCB2`)
![3D PCB Render](./docs/pcb-3d-render.png)

### 2D Copper & Silkscreen Layout (`PCB2`)
![2D PCB Layout](./docs/pcb-2d-layout.png)

### Full Schematic (`Schematic1 / P1`)
![Full Schematic](./docs/schematic-p1.png)

---

## Repository Structure

```text
nexcore-esp32s3-pcb/
├── docs/
│   ├── nexcore-showcase-mockup.png   # Studio hardware presentation mockup
│   ├── pcb-3d-render.png             # EasyEDA Pro 3D board render
│   ├── pcb-2d-layout.png             # 2-layer copper & silkscreen layout
│   └── schematic-p1.png              # Complete A4 schematic capture
├── fabrication/
│   ├── BOM_PCB2.csv                  # Full 21-item Bill of Materials (with LCSC IDs)
│   ├── Info_PCB_PCB2.txt             # EasyEDA Pro PCB2 board & routing statistics
│   └── PickAndPlace_PCB2.csv         # Exact SMD placement coordinates (44 parts)
├── LICENSE
└── README.md
```

*Note: Binary EasyEDA Pro archive (`.epro2`) and Gerber fabrication `.zip` can be exported directly from EasyEDA Pro (`File -> Save as (Local)` and `Export -> PCB Fabrication File (Gerber)`) after applying the `U3` I²C address review tweak above.*

---

## License

Released under the [MIT License](./LICENSE).

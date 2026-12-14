# PandaKB Lily58 RGB

A 58-key split keyboard based on [Naoki Katahira's Lily58 Pro](https://github.com/kata0510/Lily58). This repository covers the PandaKB MX V2 and Choc V2 PCBs. V2 is the PCB revision.

## PCB models

| PCB variant | Left STEP | Right STEP |
| --- | --- | --- |
| MX V2 | [Lily58-RGB-MX-V2-left](hardware/mx/lily58-rgb-mx-v2-left-pcb.step) | [Lily58-RGB-MX-V2-right](hardware/mx/lily58-rgb-mx-v2-right-pcb.step) |
| Choc V2 | [Lily58-RGB-Choc-V2-left](hardware/choc/lily58-rgb-choc-v2-left-pcb.step) | [Lily58-RGB-Choc-V2-right](hardware/choc/lily58-rgb-choc-v2-right-pcb.step) |

The STEP models show the 1.6 mm bare-board outline, cutouts and drilled holes for mechanical design.

## Switch plates

MX V2 and Choc V2 share the standard Lily58 Pro switch plates. The DXFs are 1:1 in millimetres.

| Left DXF | Right DXF |
| --- | --- |
| [Left plate](hardware/plates/lily58-switch-plate-left.dxf) | [Right plate](hardware/plates/lily58-switch-plate-right.dxf) |

## Schematic

[Download the V2 connector-level schematic (PDF)](hardware/lily58-rgb-v2-schematic.pdf). It covers the Pro Micro-format controller headers, split and display connections, and other key interfaces on the MX and Choc boards.

## Firmware

| Controller / setup | PandaKB source |
| --- | --- |
| RP2040 / wired | [QMK / Vial](https://github.com/PandaKBLab/QMK-firmware-for-keyboards/tree/main/lily58) |
| nice!nano v2 / wireless | [ZMK](https://github.com/PandaKBLab/zmk-for-PandaKB/tree/PandaKB_Lily58) |

These are existing PandaKB Lily58 firmware projects. V2 flashing tests are pending. The current QMK RGB configuration expects 35 LEDs per half, while Choc V2 has 34 footprint positions per half.

## Cases

See the [case directory](cases/) for printable models.

Original Lily58 design by Naoki Katahira. [Build guide](https://github.com/kata0510/Lily58/blob/master/Pro/Doc/buildguide_en.md) · [Plate source and attribution](hardware/UPSTREAM-NOTICE.txt)

# 8x8 Multiplexer (Semi-Custom IC Flow)

## Overview

Semi-custom design implementation of an 8x8 multiplexer covering schematic capture, physical layout, verification checks, and GDSII generation.

## Synthesis Results (Cadence Genus, 90nm)

Eight 8-bit inputs, a 3-bit select and an 8-bit output (75 pins). Slow corner (0.9 V, 125 °C), 2.0 ns delay target.

| Metric | Result |
|---|---|
| Standard cells | 53 |
| Total cell area | 286.847 µm² |
| Total power | 11.249 µW |
| Critical path delay | 1.092 ns |
| Setup slack | +908 ps |

Full write-up: [8x8_Multiplexer_Genus_Synthesis_Report.pdf](8x8_Multiplexer_Genus_Synthesis_Report.pdf)

## Physical Layout (Cadence Innovus 21.15)

Routed layout with VDD/VSS power rings.

![8x8 multiplexer layout in Cadence Innovus](8x8_mux_innovus_layout.jpg)

## Design Flow & Tools

- **Schematic & Layout:** Cadence tools (semi-custom design flow from schematic to physical layout and GDSII)
- **Synthesis:** Cadence Genus
- **Verification & Supporting Skills:** Physical/design verification checks, digital logic design, and CMOS circuit fundamentals

## Key Highlights

- End-to-end semi-custom flow from schematic through layout to GDSII
- Modular multiplexing structure organized for clear routing and verification

## Repository Notes

Proprietary foundry PDK files, encrypted model decks, and restricted library cells are excluded from this repository.

## Author

B. Dileep Reddy, B.Tech ECE (VLSI), QIS College of Engineering and Technology

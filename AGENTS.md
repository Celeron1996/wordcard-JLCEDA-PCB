# WordCard hardware repo rules

- LCEDA Pro PCB defaults for all future projects: unit **mm**, resistors/capacitors/inductors **0603**, **2-layer** PCB.
- **No via-in-pad (禁止盘中孔)**: never place a via inside or overlapping any component pad, including QFN exposed/thermal pads. Route out of the pad first, then place the via outside pad copper. Verify 0 via-pad copper overlaps before finishing. V1 current state: 110 vias, all outside pads (no via-in-pad); do not restore U1's removed thermal vias or any old in-pad vias. V1 EPD boost inductor L4 is an intentional power-inductor exception to the 0603 default: TDK BCL322520RT-470M-D (LCSC C3223615, 47 uH, 780 mA, Isat 800 mA, DCR 1.05 ohm, 3.2x2.5 mm) per SSD1680 application requirements; do not revert it to the old 0603 100 mA/12 ohm part.
- Preserve user-refined silkscreen designator positions; all 64 designators stay visible (top 62 on layer 3, SW1/SW2 on layer 4).
- Keep the live LCEDA project and repo `WordCard-Hardware-V1` in sync; verify DRC 0 on a fresh copy after changes.
- Do not generate Gerber/CPL/BOM manufacturing files unless requested.
- See `README.md` for full mechanical/electrical/antenna constraints.

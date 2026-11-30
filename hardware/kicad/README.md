# Hardware redesign

Create a new KiCad project named LogicAnalyzer here. Do not overwrite or treat the legacy Altium board as the new design.

Suggested sequence:
1. Define requirements, channel voltage range, sample rate, capture depth and power inputs.
2. Review RP2350B power, clock, SWD, boot and QSPI reference design.
3. Design input protection, level shifting and 24-channel pin map.
4. Design USB, flash, PSRAM, LCD and power tree.
5. ERC, footprint verification, stackup and routing constraints.
6. Placement, layout, DRC, fabrication outputs and bring-up plan.

Record reasons for changes relative to R49. No hardware design changes have been made yet.

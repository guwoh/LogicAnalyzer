# Architecture and implementation plan

Status: proposed, pre-implementation. PCB redesign is owned by the project owner. Pin assignments below are provisional and must not be treated as the new PCB contract.

## Firmware

Use C/C++ and Pico SDK on RP2350. Begin with a finite capture into aligned SRAM, PIO parallel sampling and DMA. Keep capture configuration, board pin map and transport separate. Start with raw 32-bit words containing 24 input bits, a configurable sample count and edge triggering. Report timeouts and overflow rather than silently losing data. Avoid continuous USB streaming claims: 24 channels at 50 MS/s require 150 MB/s packed or 200 MB/s with 32-bit words.

## Host

Proposed initial implementation: Python, a serial transport, a command-line capture tool, a device simulator and a Qt-based desktop waveform viewer. Keep protocol parsing and waveform storage independent of GUI. Linux first; Windows compatibility is a target, not a test result.

## Shared protocol

Define a versioned binary frame, explicit byte order, message types, request IDs, payload lengths, bounded parsing, sample format, trigger position and error reporting before implementing either end. First verify framing and capture reconstruction against simulated devices, then validate against hardware.

## Milestones

1. Shared specification and host/firmware protocol tests.
2. RP2350 finite capture and simulated host transport.
3. Waveform viewer, CSV/VCD export and edge trigger.
4. Hardware integration and measured timing.
5. Optional PSRAM, adaptive compression, protocol decoders and LCD.

No source implementation or build results are included in the baseline snapshot.

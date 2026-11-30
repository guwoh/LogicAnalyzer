# LogicAnalyzer

A programmable, RP2350-based digital logic analyzer for embedded development and custom bus debugging.

[Tiếng Việt](docs/README.vi.md) · [Architecture](docs/architecture.md) · [Hardware baseline](docs/baseline.md)

**Status: early development — not a released instrument.**

LogicAnalyzer is a personal redesign of an earlier coursework prototype. It aims to combine deterministic GPIO capture, hardware triggering, and a cross-platform waveform viewer with support for custom protocols.

## Design targets

| Feature | Target |
| --- | --- |
| MCU | RP2350B |
| Digital inputs | 24 channels |
| Sampling | Up to 50 MS/s, subject to validation |
| Capture | Triggered finite acquisition first |
| Storage | On-chip SRAM; optional external PSRAM |
| Host | USB, Linux and Windows |
| Display | Optional onboard LCD |

These are design goals, not measured performance. The earlier physical prototype operated according to the owner; the recovered Altium R49 baseline is approximately 70% complete and its exact fabrication revision is unconfirmed.

## Architecture

```mermaid
flowchart LR
    A[Digital inputs] --> B[Input protection / level shifting]
    B --> C[RP2350 PIO]
    C --> D[DMA capture buffer]
    D --> E[Trigger and encoding]
    E --> F[USB transport]
    F --> G[Host waveform viewer]
    G --> H[Protocol decoders]
```

## Repository

| Directory | Purpose |
| --- | --- |
| [hardware](hardware/kicad/README.md) | KiCad redesign by the project owner |
| [firmware](firmware/README.md) | RP2350 capture firmware |
| [software](software/README.md) | Host application and protocol tooling |
| [docs](docs/architecture.md) | Technical design and verification |

Historical coursework, third-party snapshots and vendor PDFs remain local under references/ and docs/. They are not part of the initial Git snapshot.

## Roadmap

- [x] Recover and document the legacy PCB baseline
- [ ] Implement and test the shared capture protocol
- [ ] Implement PIO/DMA finite capture and edge triggering
- [ ] Build a host simulator, CLI and waveform viewer
- [ ] Redesign PCB in KiCad
- [ ] Validate on hardware; add PSRAM, compression and protocol decoders

## Getting started

This snapshot contains planning documents only. No buildable new firmware or installable host application is available yet. Build and usage instructions will accompany tested implementations.

## Licensing

No license has been selected for the new project. Legacy coursework and third-party code are not relicensed by this repository.

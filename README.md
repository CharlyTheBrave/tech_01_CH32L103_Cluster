# CH32L103 Cluster

A low-cost RISC-V compute cluster: **24 CH32L103 workers per board**, any number of identical worker
boards chained together, and an **ESP32-S3 master** with Wi-Fi and a touch display.

> **Status: concept / specification.** No hardware or firmware exists yet. The full design is in
> [docs/specification.md](docs/specification.md).

This project builds on the ideas of [rmingon/risc-cluster](https://github.com/rmingon/risc-cluster)
(a CH32V307 master with 24 CH32V006 workers on I²C). It also draws on bitluni's CH32V003 cluster
work and the [ch32fun](https://github.com/cnlohr/ch32fun) framework. It is an independent redesign,
not a fork. It uses a stronger worker MCU, much faster interconnects and fully automatic flashing.

---

## Architecture

```
 ┌────────────┐  2×17  ┌──────────────────────┐  2×17  ┌──────────────────────┐
 │  MASTER    │═══════►│  WORKER BOARD #1     │═══════►│  WORKER BOARD #2     │ ─► … ─► [terminator]
 │  ESP32-S3  │  OUT   │IN  24× CH32L103   OUT│        │IN  24× CH32L103   OUT│
 │  display   │        │                      │        │                      │
 │  USB-C/PSU │        │                      │        │                      │
 └────────────┘        └──────────────────────┘        └──────────────────────┘
```

- **Master board** (≈ 45 × 70 mm):
  - ESP32-S3 (N16R8) with Wi-Fi/BLE;
  - SPI touch display header;
  - USB-C for power, console and flashing;
  - buck regulator.
- **Worker board** (≈ 100 × 70 mm, 4 layers):
  - 24× CH32L103F8U6, each with its own power switch, status LED and SWD mux channel;
  - local 5 V → 3.3 V buck;
  - all parts on the top side (JLCPCB Economic PCBA).
- Boards are linked by **1:1 flat cables** (2×17 IDC). The worker boards are identical, and the
  workers number themselves by their position in the chain.

## Key features

| Area | Feature |
|---|---|
| Compute | CH32L103: 96 MHz RV32IMAC, 1-cycle multiply, HW divide, 64 KB flash, 20 KB RAM. Roughly 3–5× the per-node speed of a CH32V006 *(est.)* |
| Master ↔ workers | **Shared UART bus, 4 Mbaud** (~40× the 100 kHz I²C of v1). Buffered across boards. |
| Worker ↔ worker | **Bidirectional UART ring**, full duplex, 4 Mbaud per link (6 Mbaud possible). Optional return path to the master for a closed, fault-tolerant ring. |
| Synchronisation | Hardware **SYNC** (broadcast) and **DONE** (global barrier) lines |
| Power control | Per-worker **high-side power switch** via a 74HC595 chain. Default all ON. Glitch-free latching with verify-before-latch. |
| Flashing | **In-system initial flashing** of every worker from the master, so there is no per-chip programming and no programmer board. Updates go through a bootloader over the bus. |
| Recovery | Per-worker hard reset and unbrick (power cycle + SWD halt). This replaces the NRST pin the QFN20 lacks. |
| Debugging | **SWD multiplexer**: debug one worker while all others keep running. WCH-LinkE header on every board. |
| Scaling | 24, 48, 72, … workers with identical boards. 5 V distribution with local regulation. |
| Cost | ≈ 24–28 USD per assembled worker board at 10 pcs, i.e. ≈ 1 USD per worker *(rough, unverified)* |

## Example applications

- **Bus only:** Mandelbrot / Julia, ray tracing, Monte Carlo and other embarrassingly parallel work.
- **Ring:** Game of Life and cellular automata (halo exchange), stencils and heat equation, N-body
  (ring pass), systolic matrix multiply, odd-even sorting, pipeline processing.
- **Fault injection and distributed-systems teaching**, using the per-worker power switches.

See section 11 of the specification for details.

## Documentation

| Document | Content |
|---|---|
| [docs/specification.md](docs/specification.md) | Complete hardware specification. It covers goals, architecture, worker MCU and pin assignment, bus and ring design, inter-board connector, power switching, flashing and debug, fault handling, board floor plans, BOM, power budget, applications, software outline, a comparison with existing clusters, open points and a cost estimate. |

## Planned repository structure

```
docs/          specification and design notes
hardware/      KiCad projects: master-board/, worker-board/
firmware/      worker/ (bootloader + application), master/ (ESP-IDF)
tools/         host-side tools
```

## Roadmap

1. Finish the specification. Resolve the open points (specification §15), many of them with small
   prototypes.
2. Prototype a worker board v0.1 (KiCad) and master board v0.1.: a few CH32L103s on a breadboard or adapter. Verify back-feeding, bus edges at 4 Mbaud,
   SWD power-cycle unbrick and 595 switching.
4. Worker firmware (bootloader, bus, ring) and master firmware (ESP-IDF).
5. Demo applications: Mandelbrot, Game of Life on the display.

## Credits

- [rmingon/risc-cluster](https://github.com/rmingon/risc-cluster): original 24-node CH32V006
  cluster and inspiration for this project.
- bitluni: CH32V003 Supercluster, a reference for multi-board clusters and flashing.
- [cnlohr/ch32fun](https://github.com/cnlohr/ch32fun) (formerly ch32v003fun): CH32 software
  framework and the minichlink programmer.
- WCH: CH32L103 datasheet.

## License

To be defined. A typical open-hardware split would be:
- documentation under CC BY 4.0;
- hardware under CERN-OHL-P or CERN-OHL-S;
- firmware under MIT.

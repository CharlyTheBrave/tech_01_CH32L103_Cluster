# RISC Cluster v2 – Hardware Specification (Draft)

Status: **concept / draft**, result of a design discussion. Nothing in this document has been
prototyped or measured yet. Values marked *(est.)* are estimates; items in
[Open points](#15-open-points--to-verify) must be verified before layout freeze.

Base project: [rmingon/risc-cluster](https://github.com/rmingon/risc-cluster) (v1: CH32V307 master,
24× CH32V006 workers on a shared 100 kHz I²C bus).

---

## 1. Goals

| Goal | v1 | v2 |
|---|---|---|
| Worker MCU | CH32V006 (48 MHz, 8 KB RAM) | **CH32L103F8U6** (96 MHz, RV32IMAC, 20 KB RAM) |
| Master MCU | CH32V307 (Ethernet) | **ESP32-S3** (Wi-Fi/BLE, PSRAM, display, USB) |
| Master ↔ worker link | I²C, 100 kHz | **Shared UART bus, 4 Mbaud** |
| Worker ↔ worker link | none | **Bidirectional UART ring** (daisy chain), 4 Mbaud full duplex per link |
| Initial flashing | WCH-LinkE on every chip | **Automatic** from the master (per-worker power switch + SWD mux) |
| Address assignment | option byte, per chip | **Automatic** by ring position, persisted in flash/option byte |
| Hard reset of a single worker | not possible (shared 3V3) | **Per-worker power switch** |
| Scaling | one board | **Identical, chainable worker boards** (24, 48, 72, … workers) |
| Synchronisation | – | **SYNC** (broadcast) and **DONE** (global wired-AND barrier) lines |

I²C is **dropped** in v2 (see §4.5).

---

## 2. System architecture

The system is split into separate PCBs:

```
 ┌────────────┐  2×17  ┌──────────────────────┐  2×17  ┌──────────────────────┐
 │  MASTER    │═══════►│  WORKER BOARD #1     │═══════►│  WORKER BOARD #2     │ ─► … ─► [terminator]
 │  ESP32-S3  │  OUT   │IN  24× CH32L103   OUT│        │IN  24× CH32L103   OUT│
 │  display   │        │                      │        │                      │
 │  USB-C/PSU │        │                      │        │                      │
 └────────────┘        └──────────────────────┘        └──────────────────────┘
```

Why separate boards:
- **All worker boards are identical.** A worker board needs no configuration jumpers, because its
  position follows from the chain.
- A design change requires re-ordering only the affected board (smaller, cheaper).
- **The worker board uses JLCPCB "Economic" assembly**: single-sided, all parts on top. The master
  board carries the ESP32 module and needs Standard assembly.

Mechanics:
- The master sits on the left. It has the same height as the worker boards and is much narrower.
- All boards share a common height and mounting hole pattern, so they can sit on one base plate.

### 2.1 Key features

**Compute and scaling**
- 24 workers per board, any number of identical worker boards chained with 1:1 flat cables.
- Automatic numbering of all workers by ring position. The ID is persisted, so no per-chip setup is
  needed.

**Communication**
- Shared UART bus master ↔ all workers, 4 Mbaud (~40× the v1 I²C).
- Bidirectional UART ring worker ↔ worker, full duplex, 4 Mbaud (6 Mbaud possible).
- Optional ring return to the master: closed ring, fault tolerant.
- Hardware SYNC (broadcast) and DONE (global barrier) lines.

**Power control**
- Per-worker power **on/off** under software control. The default is all workers ON, so the system
  works even without master firmware.
- Per-worker **hard reset** by power cycle. This replaces the NRST pin, which the QFN20 lacks.
- Each board regulates its own 3.3 V from a 5 V distribution.

**Flashing and debugging**
- **In-system initial flashing** of every worker from the master. No WCH-LinkE and no programmer
  board are needed.
- **In-system updates** through the worker bootloader over the bus.
- **Unbrick** of any worker: power cycle plus SWD halt during the reset delay.
- **Live debug** of one selected worker through the SWD multiplexer while all others keep running.
- A WCH-LinkE header on every worker board, plus one status LED per worker.

**Master**
- Wi-Fi/BLE and a web UI.
- SPI display with touch.
- USB-C for power, console and flashing.

---

## 3. Worker MCU: CH32L103F8U6

### 3.1 Comparison

| | CH32V006 (v1) | CH32L103F8U6 (v2) |
|---|---|---|
| Core | QingKe V2C, RV32EC, 48 MHz | QingKe V4C, RV32IMAC, 96 MHz, 1-cycle multiply, HW divide |
| Flash / SRAM | 62 KB / 8 KB | 64 KB / 20 KB |
| USART / I²C / SPI | 1 / 1 / 1 | 4 / 2 / 2 |
| DMA | yes | 8 channels |
| Debug | 1-wire SWIO | **2-wire SWD** (SWDIO + SWCLK) |
| NRST / BOOT0 pins | NRST on PD7 | **none on QFN20** (BOOT0 tied to VSS internally) |
| Supply | 2.0–5.5 V | 1.8–3.6 V (abs. max 4.0 V) |
| Run current @ 96 MHz | – | 4.8 mA (peripherals off) … 7.34 mA (all on), from datasheet |
| HSI accuracy | – | ±1.8 % (0–70 °C) |
| Package | TSSOP-20 | QFN20 3×3 mm, 0.4 mm pitch (TSSOP-20 variant: F8P6) |
| Price (LCSC/JLC, approx.) | ~0.28 USD | ~0.54 USD (JLC C22467836) |

Expected Mandelbrot performance: **~3–5× per worker** *(est.)*.

Sources: WCH CH32L103 datasheet V1.1; JLCPCB part C22467836.

### 3.2 QFN20 constraints

- Five pins carry **two bonded GPIOs**: PB1/PB10, PB6/PB13, PA12/PA14, PA11/PA13 and PA10/PB7.
  **Never configure both GPIOs of a pair as output.**
- There is **no NRST pin**. A worker can only be reset by software, through SWD, or by power cycling
  (see §6).
- The SWD pins share bonding with USB D−/D+ (PA11/PA12). USB is not used.

### 3.3 Pin assignment

| Function | Pin | GPIO / peripheral | 5 V tolerant (FT) | Notes |
|---|---|---|---|---|
| Bus TX → master | 15 | PA9 / USART1_TX | yes | 33 Ω series; high-Z except while transmitting |
| Bus RX ← master | 18 | PA10 / USART1_RX | yes | PB7 (same pin) stays input |
| Ring left TX | 9 | PB10 / USART3_TX | **no** | 1 kΩ series; PB1 (same pin) stays input |
| Ring left RX | 10 | PB11 / USART3_RX | yes | |
| Ring right TX | 3 | PA2 / USART2_TX | **no** | 1 kΩ series |
| Ring right RX | 4 | PA3 / USART2_RX | **no** | |
| SYNC (in, EXTI) | 12 | PB14 | yes | |
| DONE (open drain) | 13 | PB15 | yes | |
| LED | 14 | PA8 | yes | LED anode to **VDD_n** (switched rail) |
| SWCLK | 16 | PA14 | yes | |
| SWDIO | 17 | PA13 | yes | |
| VDD / VSS | 19 / 0 (EP) | | | VDD = switched rail VDD_n |
| Spare | 1, 2, 5, 6, 7, 8, 20 | PA0, PA1, PA4, PA5, PA7, PB0, PA6 | | e.g. SPI1 (PA4–PA7) |

DMA: 3 USARTs × RX/TX = 6 of 8 channels. Mapping assumed as on CH32V20x / STM32F1; verify for the L103.

### 3.4 Mandatory firmware rules (worker)

1. **Never** configure PA11–PA14 as output, and never disable SDI/SWD.
2. After reset, all ring pins (PA2, PA3, PB10, PB11) are **analog inputs**: no drive, no pull-up.
   They become USART pins only after the master sends *enable link left/right*. The master sends it
   only when the neighbour on that side is powered.
3. The bus TX pin (PA9) is a high-Z input. It is switched to push-pull only while the worker
   transmits, and released in the USART TC interrupt.
4. The bootloader occupies the first 8 KB and is write-protected. It never touches PA11–PA14 and
   waits in a SWD/bus window after reset.
5. An independent watchdog is enabled in the application.

---

## 4. Communication

### 4.1 Shared UART bus (master ↔ all workers)

```
                       ┌──────────── worker board ─────────────────────────────┐
ESP32 UART1 TX ─► IN ─►│ 74LVC244 ─┬─► W0 PA10 (RX)                             │─► OUT BUS_TX
                       │           ├─► W1 PA10 …  W23 PA10                      │
                       │           └─► (buffered on to the next board)          │
                       │                                                        │
ESP32 UART1 RX ◄─ IN ◄─│ 74LVC2G08 (AND) ◄─┬─ local BUS_RX ◄─┬─ 33 Ω ─ W0 PA9    │
                       │                   │   (10 kΩ ↑)     ├─ 33 Ω ─ W1 PA9 …  │
                       │                   │                 └─ 33 Ω ─ W23 PA9   │
                       │                   └─ BUS_RX from next board (10 kΩ ↑) ◄─│◄─ OUT BUS_RX
                       └────────────────────────────────────────────────────────┘
```

- **BUS_TX** (master → workers) is a broadcast, buffered on every worker board.
- **BUS_RX** (workers → master) is driven by only one worker at a time.
  - Each worker drives it push-pull through a 33 Ω series resistor, and only while transmitting.
  - A 10 kΩ pull-up keeps the line high when idle.
  - Per board, the local BUS_RX is AND-combined with the BUS_RX coming from the next board. Idle is
    high, so AND works as a combiner, with push-pull outputs and a few ns delay per board.
- Speed: **4 Mbaud**. ESP32-S3 UART is specified up to 5 Mbaud, and 4 Mbaud divides exactly on both
  sides. A passive open-drain bus would be limited to ~1 Mbaud by RC rise time.
- Addressing: Modbus-like frames. The L103 USART multiprocessor (address-mark / mute) mode keeps
  non-addressed workers free of interrupts.
- Clock tolerance: the workers run on HSI (±1.8 %). Optionally, the master sends a LIN-style
  calibration character that workers measure to trim HSI or the baud rate register.

### 4.2 Bidirectional ring (daisy chain)

```
master port A ⇄ W0 ⇄ W1 ⇄ … ⇄ W23 ⇄ (next board) W24 ⇄ … ⇄ Wlast ⇄ terminator ⇄ RET ⇄ master port B
```

One link between worker n and worker n+1:

```
        worker n                                   worker n+1
  right TX  PA2 ──[1 kΩ]──────────────────────────► PB11  left RX
  right RX  PA3 ◄──────────────────────────[1 kΩ]── PB10  left TX
  (USART2)                                          (USART3)
```

- Each link is a **full-duplex UART pair**: left TX/RX on USART3, right TX/RX on USART2.
- **Speed:** for simplicity, **all links run at 4 Mbaud**, the same as the master links. A frame
  then travels master → worker → worker → … → master return with no rate change anywhere. Each link
  is a separate USART, so worker ↔ worker links can be raised to **6 Mbaud** (96 MHz / 16) if an
  application needs more local bandwidth.
- Every ring TX has a **1 kΩ series resistor**. It limits injection into a powered-off neighbour
  (§6.4). With ~10 pF, τ ≈ 10 ns, which is fine even at 6 Mbaud.
- Return path (RET_TX/RET_RX) is optional but recommended. It runs through all boards (buffered),
  and the terminator on the last board closes the ring. Uses:
  - check that a command has travelled the whole chain;
  - automatic numbering across all boards;
  - **fault tolerance**: if a worker fails, the master reaches the rest of the chain from the
    other side.
- Latency: ~3–6 µs per hop at 4 Mbaud with byte-wise cut-through *(est.)*, so 0.3–0.6 ms for
  96 workers.

### 4.3 Groups

Worker groups (e.g. 1–4, 5–8, …) are **software only**. The master configures a per-link
*group boundary / do not forward* flag over the bus.

2D cellular automata (e.g. Game of Life) use a **strip decomposition**. Every worker owns a band of
rows, so its "up" and "down" neighbours are its ring neighbours. No 2D mesh wiring is needed. The halo
exchange also synchronises neighbours implicitly.

### 4.4 SYNC and DONE

```
ESP32 SYNC ─► IN ─► 74LVC244 ─┬─► W0…W23 PB14 (EXTI)                    ─► OUT SYNC
                              └─► (buffered on to the next board)

ESP32 DONE ◄─ IN ◄─ 74LVC2G08 (AND) ◄─┬─ local DONE ◄── W0…W23 PB15 (open drain), 10 kΩ ↑
                                      └─ DONE from next board (10 kΩ ↑)  ◄─ OUT DONE
```

| Line | Direction | Purpose |
|---|---|---|
| **SYNC** | master → all | common start pulse, display snapshot, timer alignment / common time base |
| **DONE** | all → master | global barrier: line goes high when all workers are done. One interrupt at the master. |

Powered-off workers do not pull DONE low.

### 4.5 I²C – removed

I²C is not part of v2, for three reasons:
- **The UART bus replaces it** with much higher speed: 4 Mbaud versus 100–400 kHz.
- **It would not scale across worker boards.** With ~5 pF per pin plus traces, the 400 pF bus
  capacitance limit is reached at roughly 30–40 workers. Such a bus would have to end within the
  first worker board.
- **No use case is in sight** that benefits from an additional, relatively slow I²C bus.

Dropping it frees PB10/PB11 for the third USART (ring left).

---

## 5. Inter-board connector

**2×17 (34-pin) IDC box header, 2.54 mm**. The IN connector sits on the left edge, OUT on the right
edge, and both have identical pinout. Boards are linked with a standard 1:1 flat cable, with both
headers in the same orientation (key on the same side). In flat-cable order, every fast signal has a
GND conductor next to it.

| Pin | Signal | Pin | Signal |
|---|---|---|---|
| 1 | +5V | 2 | +5V |
| 3 | +5V | 4 | GND |
| 5 | GND | 6 | GND |
| 7 | BUS_TX | 8 | GND |
| 9 | BUS_RX | 10 | GND |
| 11 | D_R (ring, rightwards) | 12 | GND |
| 13 | D_L (ring, leftwards) | 14 | GND |
| 15 | RET_TX (master → chain end) | 16 | GND |
| 17 | RET_RX (chain end → master) | 18 | GND |
| 19 | SRCLK | 20 | GND |
| 21 | SER | 22 | RCLK |
| 23 | GND | 24 | SWCLK_C |
| 25 | GND | 26 | SWDIO_C |
| 27 | GND | 28 | SYNC |
| 29 | GND | 30 | OE |
| 31 | DONE | 32 | GND |
| 33 | SER_RET (595 chain loop-back, §6.1) | 34 | RES (reserve) |

Totals: 3× +5V, 15× GND, 15 signals, 1 reserve.

### 5.1 Buffering and pass-through on a worker board

```
 IN connector                       worker board                          OUT connector
 ─────────────                                                             ─────────────
 BUS_TX  ──►┐                                                          ┌──► BUS_TX
 SRCLK   ──►│                                                          ├──► SRCLK
 RCLK    ──►│   74LVC244  ──► local taps (workers / 595s)              ├──► RCLK
 OE(10k↑)──►│   (7 of 8 channels used)                                 ├──► OE
 SYNC    ──►│                                                          ├──► SYNC
 RET_TX  ──►│                                                          ├──► RET_TX
 RET_RX  ◄──┘◄─────────────────────────────────────────────────────────┴─── RET_RX (10k↑)

 BUS_RX  ◄── AND ◄── local BUS_RX + BUS_RX from OUT (10k↑)    (74LVC2G08 gate A)
 DONE    ◄── AND ◄── local DONE   + DONE   from OUT (10k↑)    (74LVC2G08 gate B)

 SER     ──► SR1 ─► SR2 ─► SR3 ─► SR4 ──────────────────────────────────────► SER
 D_R     ──► W0 … ring … W23 ───────────────────────────────────────────────► D_R
 D_L     ◄── W0 … ring … W23 ◄─────────────────────────────────────────────── D_L
 SWDIO_C, SWCLK_C, SER_RET, RES, +5V, GND  ════════ direct pass-through ═════════
```

| Signal | Direction | Handling |
|---|---|---|
| +5V, GND | – | pass-through; tap to the board's 3V3 buck (§8.3) |
| BUS_TX | IN → OUT | 74LVC244; tap to all worker USART1_RX |
| BUS_RX | OUT → IN | 74LVC2G08: local BUS_RX AND next board; 10 kΩ pull-up on the OUT side |
| D_R | IN → OUT | IN → W0 left RX; W23 right TX (1 kΩ) → OUT |
| D_L | OUT → IN | OUT → W23 right RX; W0 left TX (1 kΩ) → IN |
| RET_TX | IN → OUT | 74LVC244, pass-through only |
| RET_RX | OUT → IN | 74LVC244, pass-through only; pull-up on the OUT side |
| SER | IN → OUT | 595 chain: IN → first 74HC595 SER … last Q7' → OUT |
| SRCLK, RCLK | IN → OUT | 74LVC244; tap to the 595s |
| OE | IN → OUT | 74LVC244; tap to the 595s; **10 kΩ pull-up at IN** (default = outputs disabled) |
| SWDIO_C, SWCLK_C | – | direct pass-through; tap to the 74HC4051 commons and the debug header (not buffered: bidirectional) |
| SYNC | IN → OUT | 74LVC244; tap to all worker PB14 |
| DONE | OUT → IN | 74LVC2G08: local DONE AND next board; pull-up on the OUT side |
| SER_RET | OUT → IN | direct pass-through (loop-back of the last SER output, §6.1) |
| RES | – | direct pass-through |

The 74LVC244 enable inputs are tied low.

**Terminator (last board, OUT connector):** connect
- D_R ↔ RET_RX and RET_TX ↔ D_L (closes the ring);
- SER ↔ SER_RET (closes the 595 chain loop-back).

Without the terminator, the ring and the loop-back are simply open.

SWD limit: each board adds 6 mux common capacitances. With 4 or more boards, reduce the SWD clock to
≤ 1 MHz.

---

## 6. Power switching, flashing, debug and recovery

### 6.1 Per-worker high-side switch (mandatory)

```
                 3V3 ─────────────┬──────────── S ┐
                                  │               │ AO3401A (P-MOSFET, SOT-23)
                                  │             D ┴──► VDD_n ──┬── 100 nF ── GND
 74HC595 Qn ──[4.7 kΩ]──┬─────────┼──────────── G              ├── 1 µF ──── GND
 (HIGH = OFF)           │         │                            └──► worker n VDD
                     [100 kΩ]     │
                        │       10 µF (group bulk, 1 per 8 workers)
                       GND        │
                                 GND
```

- Control: 3× 74HC595 for 24 workers, plus a 4th 74HC595 for mux control (§6.2). All 595s are
  cascaded through all boards.
- Default state:
  - OE is pulled high, so the 595 outputs are high-Z and the 100 kΩ resistors pull all gates low.
    **All workers are ON**, even without master firmware.
  - The mux enables are pulled up, so **all muxes are OFF**.
- Each board adds 4 bytes to the chain. Shift order on a board:
  SER_IN → SR1 (W0–W7) → SR2 (W8–W15) → SR3 (W16–W23) → SR4 (mux control) → SER_OUT.
  The master shifts the data for the last board first.
- SR4 bits: S0, S1, S2 (shared mux address), /E_A, /E_B, /E_C (group mux enables, active low), and
  2 spare bits (e.g. a board LED).
- The switch provides:
  1. single-worker power for initial flashing and address assignment;
  2. **hard reset** as a replacement for the missing NRST;
  3. **unbrick**: power off, issue SWD halts continuously, power on. The CPU is caught during the
     internal reset delay (t_RSTTEMPO ≈ 6–30 ms), before the firmware runs.

#### Timing: shifting does not disturb running workers

- **Glitch-free.** The 74HC595 has a separate shift register and output (storage) register.
  Clocking bits in with SRCLK **does not change the outputs**. All outputs change together, and only
  on the rising edge of **RCLK** (latch). Bits whose value does not change do not toggle at all, so
  a running worker never sees its supply flicker while the chain is being shifted.
- **Shadow state.** The master keeps a shadow copy of the whole chain and always shifts the complete
  chain (32 bits per board), changing only the intended bits.
- **Chain length and speed:** SRCLK ≤ 5 MHz across cables and buffers *(est.)*. 4 boards are
  128 bits ≈ 26 µs per update. RCLK reaches all boards within a few ns of buffer delay.
- **Verify before latch (SER_RET loop-back).** A noise pulse on SRCLK could shift a wrong pattern,
  and latching it would switch off running workers. Through the terminator, the last SER output
  returns to the master on SER_RET. The master shifts the new frame, then shifts it a second time
  while reading SER_RET, which returns exactly the frame sitting in the chain. Only if both match
  does the master pulse RCLK. This costs ≈ 50 µs for 4 boards.
- **Safe fallback.** Setting OE high returns every board to the default: all workers ON, all muxes
  OFF.
- **Soft start.** The 4.7 kΩ gate resistor and the MOSFET gate capacitance ramp the gate over a few
  µs, which limits inrush into the 1.1 µF of a worker.
  - When OFF, the divider puts the gate at ≈ 3.15 V (V_GS ≈ −0.15 V), safely below |V_GS(th)|.
  - With one 10 µF bulk cap per group and the 3V3 plane, the dip seen by running neighbours stays
    in the 0.1–0.2 V range *(est.)*. That is uncritical, since the L103 runs from 1.8 V.
  - The master switches workers on **one at a time**, ≥ 1 ms apart.
- **Off time for a clean reset.** After switching off, VDD_n decays through the worker's own load,
  about 1 ms at ~5 mA, but much slower if the worker sleeps. Keep a worker off for **≥ 50 ms**
  before switching it on again *(est., verify on prototype)*.

### 6.2 SWD multiplexer (debug comfort)

```
                     SR4 (74HC595): S0 S1 S2 ──────────────► S0–S2 of all six 4051
                                    /E_A /E_B /E_C (10 kΩ ↑) ► /E of the group's two 4051

 SWDIO_C ──┬── 74HC4051 A  COM ── Y0…Y7 ─► SWDIO_0…7    (each: 10 kΩ ↑ to its VDD_n)
           ├── 74HC4051 B  COM ── Y0…Y7 ─► SWDIO_8…15
           └── 74HC4051 C  COM ── Y0…Y7 ─► SWDIO_16…23

 SWCLK_C ──┬── 74HC4051 A' COM ── Y0…Y7 ─► SWCLK_0…7    (each: 10 kΩ ↓ to GND, optional)
           ├── 74HC4051 B' COM ── Y0…Y7 ─► SWCLK_8…15
           └── 74HC4051 C' COM ── Y0…Y7 ─► SWCLK_16…23

 SWDIO_C / SWCLK_C ─► master (bit-banged SWD) and the WCH-LinkE header on every board
```

- To select worker n, the master sets S0–S2 = n mod 8 and pulls the matching /E_x low. All other
  /E stay high, on all boards.
- The SWDIO_n pull-ups go to **VDD_n** (not 3V3), to avoid back-feeding.
- Benefit: you can debug **one worker while all others keep running**.
- Untested option: share SWCLK and mux only SWDIO. It is not documented whether WCH's 2-wire debug
  interface tolerates this. Provide both options on the prototype.

### 6.3 Using the WCH-LinkE

1. The master selects the worker: it switches on only that worker, or selects its mux channel while
   all keep running.
2. The master sets its own SWD pins to high-Z.
3. Connect only SWDIO, SWCLK and GND of the LinkE. **Do not connect the LinkE's 3V3 output.**

If the master is absent or not yet flashed, all workers are on and all muxes are off. Flash the
master first.

### 6.4 Back-feeding into powered-off workers

| Connection to an OFF worker | Pin | FT | Risk |
|---|---|---|---|
| Bus RX / TX | PA10 / PA9 | yes | none |
| SWD (via mux) | PA13 / PA14 | yes | none |
| SYNC / DONE | PB14 / PB15 | yes | none |
| LED, SWDIO pull-up | VDD_n | – | none |
| Left RX ← neighbour TX | PB11 | yes | none |
| Right RX ← neighbour TX | PA3 | **no** | back-feed if the neighbour drives (UART idle = high) |
| Left / right TX → neighbour RX | PB10 / PA2 | **no** | back-feed via the neighbour's RX pull-up |

The L103 runs from 1.8 V, so a back-fed worker may half-start. Mitigations:
- firmware rule 3.4.2 (ring pins stay analog until the link is enabled);
- 1 kΩ series resistors in every ring TX;
- the hard-reset handshake (§7).

### 6.5 Initial flashing flow

```
 master                        595 chain                 SWD (via mux)           worker n
 ──────                        ─────────                 ─────────────           ────────
 1. shift "only n ON",  ─────► latch (RCLK)  ─────────────────────────────────► powered, blank
    mux = channel n
 2. SWD connect / halt  ──────────────────────────────► SWDIO_n / SWCLK_n ────► halted
 3. erase, write bootloader (0x0000–0x1FFF) + app (0x2000…), write-protect BL
 4. optional: write ID / option byte
 5. verify, next n …
 6. OE high (or shift "all ON")  ─────► all workers boot ─► ring enumeration ─► IDs persisted
```

- The master holds the firmware images in its flash or PSRAM.
- With the mux fitted, step 1 can keep the other workers powered. With power switching only, it
  switches everything else off and uses the shared SWD lines.
- The same flow serves **unbrick**: power off n, start continuous SWD halt requests, power on n.

---

## 7. Fault handling

- **Detection:** the master runs a heartbeat over the bus. Neighbours can also detect a failure by a
  link-level timeout. The line level alone cannot show it, because an off neighbour looks idle.
- **Hard-reset handshake for worker n:**
  1. The master tells n−1 and n+1 over the bus to release their link to n (pins analog).
  2. The master powers n off, waits ≥ 50 ms, and powers it on.
  3. n boots with its ring pins high-Z and announces itself on the bus.
  4. The master re-enables the links n−1↔n and n↔n+1.
- **Rerouting:** while n is down, the master reaches W0…n−1 through port A and n+1…last through
  port B (the return path). Workers forward by the rule "destination < own ID → left, else right".
  A segment between two failed workers is reachable only over the bus.
- **IDs after reset:** the ID is persisted (option byte or flash) at first enumeration.
  Alternatively, the left neighbour tells n its ID over the re-enabled link.
- **Protocol:** sequence numbers and acknowledgements (or timeout and retry), because frames in
  flight are lost when a worker fails.

---

## 8. Worker board

### 8.1 Floor plan (≈ 100 × 65–70 mm, 4 layers) *(est.)*

```
┌───────────────────────────────────────────────────────────────────────┐
│IN  BUFFER   CONTROL                                                OUT│
│ ║  74LVC244 SR1  4051×2   A: W0  ─► W1  ─► … ─► W7                  ║ │
│ ║  74LVC2G08                                     │                  ║ │
│ ║  BUCK     SR2  4051×2   B: W15 ◄─ … ◄─ W9 ◄─ W8                  ║ │
│ ║  3V3                     │                                        ║ │
│ ║  [SWD]    SR3  4051×2   C: W16 ─► W17 ─► … ─► W23 ───────────────►║ │
│ ○  [5V inj] SR4                                                     ○ │
└───────────────────────────────────────────────────────────────────────┘
```

- **Rows:** 3 rows × 8 workers, one group per row. The ring runs as a serpentine, entering at the IN
  edge and leaving at the OUT edge.
- **Cell:** ≈ 9 × 11 mm, holding the MCU, MOSFET, 2 caps, LED and resistors in 0402.
- **Control column:** next to the rows. GATE_n, SWDIO_n and SWCLK_n run horizontally into their row.
- **Assembly:** all parts on the top side (Economic PCBA). Target ≤ 100 × 100 mm for the cheaper JLC
  price tier (check for 4 layers).

### 8.2 Stack-up

1. **Top:** components, local nets, control → row connections.
2. **GND:** solid plane.
3. **3V3:** plane, with a 5 V area near the regulator. VDD_n are short traces on top.
4. **Bottom:** long nets (buses between rows, vertical control lines, ring return).

### 8.3 Power supply

```
 IN +5V (3 pins) ══╦══════════════════════════════════════════════════════ OUT +5V (3 pins)
                   ║
 [5V inj] ═════════╣  (optional screw terminal / 2-pin header, DNP: power injection for long chains)
                   ║
                 [PTC 0.5–1 A, optional]
                   ║
            22 µF ═╬═ sync. buck 5 V → 3.3 V, ~1–2 A class (e.g. SY8089A type, SOT-23-5)
                   ║        2.2 µH shielded inductor
                   ║
 3V3 plane ════════╩══ 2× 22 µF ── per group 10 µF bulk ── 24× AO3401A ── VDD_n (100 nF + 1 µF)
```

- **5 V distribution** runs through all boards via 3 connector pins each for +5V and GND (GND has
  15 pins). Each board takes ≈ 0.17 A from 5 V (§10).
- **Local regulation: synchronous buck** instead of a linear regulator:
  - Efficiency ≈ 85–90 %, so ≈ 0.1 W loss instead of ≈ 0.36 W for an AMS1117.
  - **No dropout problem.** With several boards in a chain, 5 V can sag. An AMS1117 needs ≥ ~4.5 V
    at the input, while a buck keeps regulating down to ~3.6 V.
  - An AMS1117 is acceptable for a 1–2 board system.
- **Placement:** buck at the IN edge, away from the worker rows, with a short loop and a solid GND
  return.
- **3V3 plane** on layer 3 feeds all 24 high-side switches. Each group of 8 has a 10 µF bulk cap close
  to its MOSFETs, against the inrush when a worker is switched on (§6.1).
- **Optional power injection:** a DNP 5 V terminal on every worker board. For chains beyond the
  connector current limit (§10), 5 V can be fed in again at a later board.
- **Optional PTC fuse** in the 5 V tap protects the cable chain from a shorted board.
- The 74LVC244, 74LVC2G08, 74HC595 and 74HC4051 run from the board's own 3V3, so they are always
  powered, independent of the worker switches.

### 8.4 BOM (per worker board)

| Qty | Part | Function |
|---|---|---|
| 24 | CH32L103F8U6 | worker |
| 24 + 24 | 100 nF + 1 µF (0402) | decoupling on VDD_n |
| 24 | AO3401A | high-side switch |
| 24 | 100 kΩ | gate pull-down (default ON) |
| 24 | 4.7 kΩ | gate series (soft start) |
| 24 | 10 kΩ | SWDIO_n pull-up to VDD_n |
| 24 | 10 kΩ (optional) | SWCLK_n pull-down |
| 24 | 33 Ω | bus TX series |
| 48 | 1 kΩ | ring TX series |
| 24 + 24 | LED + 1 kΩ | status LED (anode to VDD_n) |
| 4 + 4 | 74HC595 + 100 nF | power / mux control |
| 6 + 6 | 74HC4051 + 100 nF | SWD mux (SWDIO, SWCLK per group) |
| 3 | 10 kΩ | /E pull-ups (muxes default off) |
| 3 | 10 µF | group bulk caps (inrush) |
| 1 + 1 | 74LVC244 + 100 nF | signal buffer |
| 1 + 1 | 74LVC2G08 + 100 nF | BUS_RX / DONE combiner |
| ~5 | 10 kΩ | pull-ups: OE (IN), BUS_RX/RET_RX/DONE (OUT side), local BUS_RX, local DONE |
| 1 + 1 + 3 | buck IC + 2.2 µH + 22 µF (1 in, 2 out) + feedback divider | board 3V3 |
| 1 (opt.) | PTC 0.5–1 A | 5 V protection |
| 2 | 2×17 IDC box header | IN / OUT |
| 1 | 1×3 or 2×5 header | SWD debug (SWDIO_C, SWCLK_C, GND) |
| 1 (DNP) | 2-pin terminal / header | 5 V injection |

Totals: ≈ 400 parts, of which 36 are ICs *(est.)*.

### 8.5 Net count *(est.)*

| Kind | Nets | Length |
|---|---|---|
| VDD_n | 24 | local |
| Gate (595 → resistor → gate) | 48 | local |
| SWDIO_n, SWCLK_n | 48 | local |
| LED_n | 24 | local |
| Bus TX after 33 Ω | 24 | local |
| Ring links (incl. series resistor nodes) | ~100 | neighbour-to-neighbour |
| 595 cascade | ~4 | between groups |
| Board-wide: BUS_TX, BUS_RX, SYNC, DONE, SWDIO_C, SWCLK_C, S0–S2, /E_A–/E_C, SRCLK, RCLK, OE, RET_TX, RET_RX, SER_RET | ~18 | long |

Total ≈ 290 nets, of which only ≈ 18 are long. Routing on 4 layers is comfortable; the board area is
set by part count, not by routing.

---

## 9. Master board

### 9.1 Floor plan (≈ 45 × 65–70 mm) *(est.)*

```
┌──────────────┐
│░ antenna    ░│  ESP32-S3-WROOM-1 (N16R8); antenna overhangs the top edge,
│┌────────────┐│  copper keep-out on all layers (or use the WROOM-1U with an external antenna)
││ ESP32-S3   ││
│└────────────┘│
│[BOOT][RESET] │  status LED
│DISPLAY       │  14-pin TFT header on the left edge
│header (SPI)  ├══ OUT 2×17 (right edge)
│[USB-C][BUCK] │  optional 5 V screw terminal
└──────────────┘
```

### 9.2 ESP32-S3 resources

| Function | Peripheral / pins |
|---|---|
| Shared bus | UART1, 4 Mbaud |
| Ring port A (D_R / D_L) | UART2, 4 Mbaud |
| Ring port B (RET_TX / RET_RX) | UART0, 4 Mbaud (optional) |
| Console / flashing | **USB-Serial-JTAG** on GPIO19/20 (`CONFIG_ESP_CONSOLE_USB_SERIAL_JTAG`), so no UART is used and the CH340C is dropped |
| Display | SPI2 on GPIO10–13 (IO_MUX), plus DC, RST, backlight (PWM via transistor), touch |
| Cluster control | SER, SRCLK, RCLK, OE, SER_RET (input), SWDIO, SWCLK, SYNC, DONE (interrupt input) |

The cluster needs **15 GPIOs**.

Pins to avoid:
- GPIO26–32 (flash) and GPIO33–37 (octal PSRAM on N16R8);
- **GPIO43/44**: the ROM bootloader logs on U0TXD at boot;
- strapping pins GPIO0, 3, 45 and 46 where possible.

DMA: the S3 has, as far as known, one UHCI, so DMA serves only one UART. The other two use FIFO and
interrupts, about 4 k interrupts/s each at 4 Mbaud, which is uncritical.

### 9.3 Display header

Use the common **14-pin SPI TFT module pinout** (e.g. 2.8" ILI9341 with XPT2046 touch):

VCC, GND, CS, RESET, DC, MOSI, SCK, LED, MISO, T_CLK, T_CS, T_DIN, T_DO, T_IRQ.

### 9.4 Power

- **USB-C:** 5 V input with 5.1 kΩ on CC1 and CC2. It also carries the ESP32 native USB.
  - Optional: route CC1/CC2 to ADC pins, so the ESP32 can read the advertised source current
    (default, 1.5 A or 3 A) and limit the number of active boards.
- **Optional 5 V screw terminal** for several worker boards, OR-ed with USB using diodes or an ideal
  diode.
- **Buck 5 V → 3.3 V, 2–3 A**, for the ESP32 and display only. It sits next to the module because of
  the Wi-Fi peaks, and away from the antenna. Use a shielded inductor.
- 5 V is passed to the worker boards through the connector. Each worker board regulates its own 3V3.

---

## 10. Power budget *(est.)*

### 10.1 Worker board

| Consumer | 3.3 V current |
|---|---|
| 24× CH32L103 @ 96 MHz, all peripherals on (7.34 mA each) | 176 mA |
| 24× LED @ ~1.3 mA (if all on) | 31 mA |
| 74HC595 ×4, 74HC4051 ×6, 74LVC244, 74LVC2G08 (static + switching) | < 5 mA |
| Pull-ups, gate dividers | < 1 mA |
| **Total @ 3.3 V** | **≈ 210 mA (≈ 0.7 W)** |
| From 5 V with buck (η ≈ 85 %) | **≈ 165 mA (≈ 0.82 W)** |
| From 5 V with AMS1117 (for comparison) | 210 mA (1.05 W), of which 0.36 W is heat in the regulator |

With peripherals off or idle workers, the current drops to ≈ 120 mA @ 3.3 V.

### 10.2 Master board

| Consumer | 3.3 V current |
|---|---|
| ESP32-S3, Wi-Fi active | ~100–150 mA average, 350–500 mA peaks |
| 2.8" TFT incl. backlight | ~50–80 mA |
| **Total @ 3.3 V** | ~0.25 A average, ~0.6 A peak |
| From 5 V (buck) | ~0.2 A average, ~0.45 A peak |

### 10.3 System totals at 5 V

| Worker boards | Workers | Average | Peak | Suitable source |
|---|---|---|---|---|
| 1 | 24 | ~0.4 A | ~0.6 A | USB-C supply ≥ 1.5 A (a USB 2.0 PC port at 0.5 A is too tight) |
| 2 | 48 | ~0.55 A | ~0.8 A | USB-C supply ≥ 1.5 A |
| 4 | 96 | ~0.9 A | ~1.1 A | USB-C supply 3 A |
| 8 | 192 | ~1.5 A | ~1.8 A | 5 V terminal (≥ 3 A supply) |

### 10.4 Distribution limits

- **Connector and cable:** 3 contacts × ~1 A for +5V. The design limit is **≈ 2 A per segment**,
  i.e. about 8–10 worker boards on one feed. Beyond that, inject 5 V at a later board (§8.3).
- **Voltage drop per hop:** 10 cm 28 AWG flat cable (3 conductors in parallel for +5V, many for GND)
  plus connector contacts give ≈ 25 mΩ round trip, so ≈ 25 mV at 1 A. With a buck per board, the
  accumulated drop over 8 boards is uncritical.
- **Inrush at power-up:** all workers default ON. That is 24 × 1.1 µF + 3 × 10 µF + buck output caps
  per board, about 100 µF per board, charged through the soft start of the board buck. With many
  boards, the master supply should tolerate the combined inrush, or boards can be staggered with the
  buck enable (open point).

---

## 11. Applications – bus vs. ring

Rule of thumb:
- the **bus** distributes tasks, code and parameters, and collects results;
- the **ring** moves data between neighbours (halo exchange, pipelines, systolic algorithms);
- **SYNC/DONE** pace steps.

| Application | Bus | Ring | SYNC / DONE | Notes |
|---|---|---|---|---|
| **Mandelbrot / Julia** | task (row, region, max iterations) out, pixel row back | – | optional frame sync | Embarrassingly parallel. A v1 row (112 B) takes ~12 ms on 100 kHz I²C but ~0.3 ms at 4 Mbaud, so the bus is no longer the bottleneck. |
| **Ray tracing / rendering tiles** | scene + tile assignment, tile back | – | frame sync | Like Mandelbrot. Scene size is limited by 20 KB RAM. |
| **Monte Carlo** (π, option pricing, simulations) | seed + parameters out, partial sums back | optional reduction along the ring | DONE as end of a batch | Trivially parallel. Very little bus traffic. |
| **Game of Life / cellular automata** | initial state, readout for the display | **halo rows each step** | SYNC = step, DONE = barrier | Strip decomposition. Example: 240×320 grid ≈ 13 rows per worker; halo ≈ 30 B per link ≈ 90 µs at 4 Mbaud; full readout 9.6 KB ≈ 24 ms, so up to ~40 fps on the display. |
| **Heat equation / stencils / fluid (lattice Boltzmann)** | parameters, periodic snapshots | halo exchange | SYNC/DONE per time step | Same pattern as CA, more bytes per cell. |
| **N-body** | initial bodies, results | **ring pass** (systolic: blocks travel around the ring, each worker accumulates forces) | DONE per step | Classic ring algorithm, O(N²) work spread evenly. |
| **Matrix multiply (1D systolic / Cannon)** | matrix blocks in, result out | blocks circulate | SYNC per round | Good showcase for the ring bandwidth. |
| **Sorting** (odd-even transposition, merge along the ring) | data in/out | neighbour compare-exchange | DONE when sorted | Visual demo: one value per worker LED. |
| **Prime sieve pipeline** | start / collect primes | numbers flow through a chain of filter workers | – | Classic pipeline demo. |
| **Signal / image pipeline** (filter stages, FFT stages, small NN layers) | input stream in, output stream out | each worker = one stage | SYNC as sample/frame clock | Pipeline parallelism. Ring bandwidth is the stage interconnect. |
| **Hash search / brute force** (e.g. proof-of-work demo) | key range out, hit back | – | – | Trivially parallel. |
| **Distributed systems teaching** (token ring, leader election, consensus, fault injection) | monitoring | message passing | – | The hard-reset and reroute features make fault-injection experiments easy. |

---

## 12. Software

### 12.1 Worker firmware

- **Bootloader:** occupies 0x0000–0x1FFF and is write-protected. It opens a bus/SWD window after
  reset and handles updates over the bus.
- **Application:**
  - 3 USARTs over DMA;
  - ring forwarding with group-boundary flags;
  - heartbeat and SYNC/DONE handling;
  - persisted ID.
- **Base:** either the WCH CH32L103 SDK, or **ch32fun** (§12.3). The v1 firmware uses the WCH SDK
  project structure. The CH32L103 flash page size is 256 B.

### 12.2 Master firmware (ESP-IDF)

- Port of the bus protocol and scheduler from the v1 `mandelbrot/master`.
- Bit-banged SWD programmer, the 595 chain driver with verify-before-latch, ring enumeration and
  fault handling.
- Display UI and a Wi-Fi / web interface.

### 12.3 ch32fun (formerly ch32v003fun) and minichlink

**ch32fun** ([cnlohr/ch32fun](https://github.com/cnlohr/ch32fun)) is not a board. It is the
open-source **software framework** that practically all of these cheap CH32 cluster projects build
on:
- minimal headers and startup code, a Makefile build and very small binaries;
- support for a growing list of WCH RISC-V chips;
- **minichlink**, a command-line programmer/debugger. It works with the WCH-LinkE and with
  alternative programmers, including ESP32-based ones.

Relevance for v2:
1. **Worker firmware base.** A lean alternative to the WCH SDK, which matters for a 8 KB bootloader.
   *Check CH32L103 support.*
2. **Development flashing.** Use minichlink with a WCH-LinkE on the per-board debug header.
3. **In-system programmer on the ESP32-S3.** Its programmer sources are the reference for the WCH
   debug protocol. They need adapting for 2-wire SWD on the L103 and for the mux/power-switch
   sequencing (§6.5).

---

## 13. Design decisions (summary)

| Topic | Decision |
|---|---|
| Worker MCU | CH32L103F8U6, QFN20 |
| Master MCU | ESP32-S3 N16R8 module |
| Board split | master board + identical, chainable worker boards |
| Master ↔ workers | shared UART bus, 4 Mbaud, TX active only while transmitting, AND-combined between boards |
| Worker ↔ worker | bidirectional UART ring, 4 Mbaud (6 Mbaud optional), optional return to master |
| I²C | dropped (§4.5) |
| Groups | software (link flags), strip decomposition for 2D |
| Sync | SYNC broadcast + DONE wired-AND barrier |
| Flash / reset | per-worker P-MOSFET switch with soft start (mandatory), 595 chain with verify-before-latch |
| Debug | SWD mux 74HC4051 (luxury option, recommended) |
| Inter-board connector | 2×17 IDC, 1:1 flat cable, terminator on last board |
| Power distribution | 5 V between boards, local buck per worker board, buck on master, optional 5 V injection |

---

## 14. Comparison: bitluni Supercluster vs. risc-cluster v1 vs. v2

"bitluni" here refers to bitluni's CH32V003 Supercluster (ClusterCard / ClusterBase /
ClusterProgrammer schematics); only the points reviewed are listed.

| Topic | bitluni Supercluster | risc-cluster v1 (rmingon) | v2 solution |
|---|---|---|---|
| **Per-node power control** | **Low-side (ground) switching** with ULN2803 Darlington arrays. Each node has its own switched ground (GND_00…GND_15). The Darlington saturation (~0.7–1 V) lifts the node ground above system ground, and signals shared with other nodes see this offset. | None: all workers share one 3V3 rail. | **High-side P-MOSFET** per worker (≈ 0.1 Ω, negligible drop), with soft start. One solid GND plane for everything. |
| **Shared I/O between nodes** | All 16 nodes share PD0–PD7 (incl. SWIO and NRST) on one bus. Individual access is only possible by powering a single node. | Only I²C shared. SWIO goes to a test point per chip. | Dedicated buses (bus UART, ring, SYNC/DONE), SWD per worker through a mux. Back-feed handled by FT pins and firmware rules. |
| **Initial flashing** | Separate **programmer board** (ClusterProgrammer) switching nodes one by one over the shared SWIO. | **WCH-LinkE on every chip** by hand, then I²C bootloader updates. | **In-system** from the master: power switch and/or SWD mux. No extra board, no manual step. |
| **Reset of a single node** | Via the ground switch. | Not possible (NRST only to a test point, shared 3V3). | Power cycle per worker + SWD reset + watchdog. |
| **Unbrick** | Via the programmer board. | Manual with a LinkE. | Automatic: power cycle + SWD halt in the reset window. |
| **Master ↔ node bandwidth** | The bus is the bottleneck (noted by bitluni himself). | I²C at **100 kHz** (`I2C_Bus_Init(100000)`). | **UART bus 4 Mbaud** (~40× v1). |
| **Node ↔ node** | – | none | Bidirectional ring, 4 Mbaud full duplex per link (6 Mbaud optional). |
| **Address assignment** | – | Option byte Data0 per chip. Blank chips all answer on 0x10, and they cannot be addressed one by one on the shared rail. | Automatic by ring position, persisted. |
| **Scaling** | Cards on a base board (several board types). | Single board. I²C limits it to ~30–40 nodes anyway. | Identical worker boards, chained with 1:1 flat cables. Buffered signals, AND-combined return lines. |
| **Master** | (not reviewed) | CH32V307, 64 KB RAM: the 18 KB image is already tight. Ethernet only. | ESP32-S3 with MBs of PSRAM, Wi-Fi/BLE, display + touch, USB-C. |
| **Debugging** | Shared SWIO: one node at a time, others powered down. | Test point per chip, LinkE by hand. | SWD mux: debug one worker **while the others run**. LinkE header on every board. |
| **Synchronisation** | – | Polling over I²C. | Hardware SYNC + DONE barrier. |
| **Power supply** | (not reviewed) | One AMS1117 linear regulator for everything. | Buck on the master + buck per worker board, 5 V distribution, optional injection. |
| **Documentation** | Published schematics. | Many part values missing in the schematic. The symbol says CH32V003, but CH32V006 is fitted. Suspicious values (C55 = 10 pF, C1/C2). BOOT0/1 floating. | This specification. All values defined. |
| **Manufacturing** | Several board types. | One cheap board. | Two board types. The worker board uses Economic PCBA (single-sided). |

---

## 15. Open points / to verify

1. **FT pins:** confirm on a prototype that 5 V-tolerant pins (PA8–PA14, PB11, PB14, PB15) do not
   back-feed VDD. Measure VDD_n of an off worker with driven and undriven neighbours.
2. **Bus edges** with TX active only while transmitting: verify 4 Mbaud on the scope. Check whether
   6 Mbaud would be feasible at ~200 pF bus load.
3. **Shared SWCLK:** does WCH 2-wire SWD tolerate clocks while SWDIO is not connected?
4. **Unbrick timing** with the P-MOSFET switch: is the halt fast enough within t_RSTTEMPO?
5. **Soft start / inrush:** check the 4.7 kΩ gate resistor with the AO3401A V_GS(th) and Ciss, the
   3V3 dip on neighbours, and the minimum off time for a clean reset.
6. **595 chain:** maximum reliable SRCLK across several boards; verify-before-latch implementation.
7. **DMA channel mapping** of USART1/2/3 on the L103: check for conflicts.
8. **ESP32-S3 UART DMA** (UHCI count) and achievable sustained throughput on three UARTs.
9. **HSI accuracy:** decide whether LIN-style calibration is needed.
10. **USART multiprocessor (address-mark) mode** on the L103: confirm details in the reference manual.
11. **ch32fun support** for the CH32L103 (startup, peripherals, minichlink 2-wire SWD).
12. **Worker board buck:** choose the part (JLC availability, Economic eligibility), and check
    inrush with many boards (staggered enable?).
13. **JLCPCB Economic PCBA:** confirm eligibility of all worker-board parts (QFN20, 74HC4051,
    74LVC244, 74LVC2G08) and the THT box headers (otherwise use hand-soldered or SMD headers).
14. **Software jump** into the WCH system bootloader on the L103 (BOOT0 not bonded): is it possible?
15. **Board size and price tier** at JLC for 4 layers ≤ 100 × 100 mm.
16. **SWD clock** over several boards (mux capacitance): find the maximum usable frequency.

---

## Appendix A – Notes on v1 (reference)

Suggested values for the unlabelled v1 parts (see upstream issue #2):

- **Per worker:**
  - VDD caps: 100 nF + 1 µF;
  - LED resistor: 1 kΩ (red/yellow/green), or 330–470 Ω for blue/white;
  - NRST pull-up: 10 kΩ, optional (probably unpopulated, since the README BOM lists 29 resistors).
- **I²C pull-ups (R31/R32):** 2.2 kΩ at 100 kHz, or 1.2–1.5 kΩ at 400 kHz.
- **Power and master:**
  - C3 10 µF;
  - C5 10–22 µF;
  - C4/C6 100 nF;
  - R28/R29 470 Ω – 1 kΩ.
- **Suspicious parts:**
  - C55 (10 pF, 3V3–GND at the RJ45) is probably meant to be 100 nF;
  - C1/C2 (10 pF) depend on the crystal's CL (typically 18–33 pF);
  - BOOT0/BOOT1 float without jumpers, so add 10 kΩ pull-downs.

---

## Appendix B – Worker board cost estimate *(rough, unverified)*

Assumptions:
- JLCPCB, **4-layer, ~100 × 70 mm**, Economic PCBA (top side only), USD.
- Part prices are approximate LCSC/JLC unit prices at small quantities.
- Shipping, customs and VAT are not included.
- Check every figure with the JLC quote tool before ordering.

### B.1 Parts per board

| Item | Qty | Unit (USD) | Total (USD) |
|---|---|---|---|
| CH32L103F8U6 | 24 | 0.54 | 12.96 |
| AO3401A | 24 | 0.02 | 0.48 |
| 74HC595 (TSSOP-16) | 4 | 0.07 | 0.28 |
| 74HC4051 (TSSOP-16) | 6 | 0.10 | 0.60 |
| 74LVC244 | 1 | 0.15 | 0.15 |
| 74LVC2G08 | 1 | 0.08 | 0.08 |
| Buck IC + 2.2 µH inductor | 1 | 0.15 | 0.15 |
| LEDs 0402 | 24 | 0.005 | 0.12 |
| Passives (≈ 330 resistors / caps, 0402) | ~330 | ~0.002 | 0.66 |
| 2×17 IDC box headers | 2 | 0.20 | 0.40 |
| SWD header, misc. | – | – | 0.05 |
| **Parts subtotal** | | | **≈ 16.0** |

The 24 workers are ≈ 80 % of the parts cost. Using the L103 instead of the V006 adds ≈ 6.2 USD per
board.

### B.2 Assembly and PCB

| Item | Basis | Per order (USD) | Per board @ 10 pcs | Per board @ 50 pcs |
|---|---|---|---|---|
| PCB, 4 layers, 100 × 70 mm | qty-dependent | 25–40 (10 pcs) / 60–90 (50 pcs) | 2.5–4.0 | 1.2–1.8 |
| Assembly setup + stencil | per order | ~10–25 | 1.0–2.5 | 0.2–0.5 |
| Extended-part fees | ~3 USD × ~6 extended parts | ~18 | 1.8 | 0.4 |
| SMD joints | ~1 480 joints × ~0.0016 | – | ~2.4 | ~2.4 |
| THT box headers | hand-solder (or ~1.2 USD if assembled) | – | 0–1.2 | 0–1.2 |

### B.3 Total per worker board

| Quantity | Per board (USD) | Per worker (USD) |
|---|---|---|
| 10 boards | **≈ 24–28** | ≈ 1.0–1.2 |
| 50 boards | **≈ 20–22** | ≈ 0.85–0.9 |

Add per system:
- flat cables (≈ 0.5 USD each) and one terminator plug;
- the master board: ESP32-S3-WROOM-1-N16R8 ≈ 3.5–4.5 USD, plus buck, USB-C and connectors, with
  Standard assembly;
- the display module (≈ 5–10 USD).

---
tags: [embedded, embedded/comms, dma, uart, spi, i2c, watchdog, eeprom, moc]
aliases: [Section 6, Communication Protocols and DMA, Serial Communication, UART SPI I2C]
course: "06 - Communication Protocols & DMA"
source: "Embedded Systems · OS & FreeRTOS & ARM Study Guide — Part 4 (Topics 1–10)"
---

# 06 · Communication Protocols & DMA

How microcontrollers talk to sensors, memories, and other ECUs — from serial fundamentals and UART framing to zero-CPU DMA transfers, polymorphic `HSerial` driver abstraction, SPI/QSPI, Watchdog timers, I²C bus mechanics, non-blocking EEPROM drivers, and the full C build pipeline and hardware test benches.

[← Home](../README.md)

## Notes

| # | Note | In one line |
|---|---|---|
| 01 | [Communication Fundamentals & UART](01-Communication-Fundamentals-and-UART.md) | Analog/PWM/Digital protocols, Async vs Sync, Duplex, UART frame, shadow `DR`, flags, NRZ vs Manchester, fractional `BRR` |
| 02 | [DMA & HSerial Abstraction](02-DMA-and-HSerial-Abstraction.md) | DMA AHB master/slave, 8 streams × 8 channels, arbiter, double-buffering, circular/FIFO/burst, UART+DMA layers, C polymorphism (`HSerial`) |
| 03 | [SPI & Watchdog Timer](03-SPI-and-Watchdog-Timer.md) | SPI full-duplex shift registers, `CPOL`/`CPHA` modes, QSPI, `NSS` bus contention, IWDG vs WWDG vs external WDT |
| 04 | [I²C & EEPROM Driver Design](04-I2C-and-EEPROM-Driver-Design.md) | I²C open-drain wired-AND, START/STOP/ACK, clock stretching, arbitration, reserved addresses, EEPROM page write, ACK polling, non-blocking driver |
| 05 | [Detailed Build Process & Test Bench](05-Detailed-Build-Process-and-Test-Bench.md) | White-box vs black-box test benches, Preprocessor/Compiler/Assembler/Linker stages, static vs dynamic libs, ELF & Intel Hex |

**Suggested order:** 01 → 02 → 03 → 04 → 05. Notes 01–04 follow the communication & peripheral progression; Note 05 rounds out the toolchain and verification workflow.

## PDF topics → notes

<details>
<summary>Which PDF topic is covered where</summary>

| PDF Topic (Part 4) | Note |
|---|---|
| 1. Communication Fundamentals | [01 - Communication Fundamentals & UART](01-Communication-Fundamentals-and-UART.md) |
| 2. UART from Scratch | [01 - Communication Fundamentals & UART](01-Communication-Fundamentals-and-UART.md) |
| 3. DMA & How It Reduces CPU Load | [02 - DMA & HSerial Abstraction](02-DMA-and-HSerial-Abstraction.md) |
| 4. HSerial — Abstraction Layer over UART/SPI | [02 - DMA & HSerial Abstraction](02-DMA-and-HSerial-Abstraction.md) |
| 5. Test Bench (White Box / Black Box) | [05 - Detailed Build Process & Test Bench](05-Detailed-Build-Process-and-Test-Bench.md) |
| 6. Detailed Build Process (Preprocessor → Compiler → Linker) | [05 - Detailed Build Process & Test Bench](05-Detailed-Build-Process-and-Test-Bench.md) |
| 7. SPI | [03 - SPI & Watchdog Timer](03-SPI-and-Watchdog-Timer.md) |
| 8. Watchdog Timer | [03 - SPI & Watchdog Timer](03-SPI-and-Watchdog-Timer.md) |
| 9. I²C | [04 - I²C & EEPROM Driver Design](04-I2C-and-EEPROM-Driver-Design.md) |
| 10. EEPROM & Driver Design | [04 - I²C & EEPROM Driver Design](04-I2C-and-EEPROM-Driver-Design.md) |

</details>

## Protocol comparison at a glance

```
┌──────────────┬─────────────────────────┬─────────────────────────┬─────────────────────────┐
│   Feature    │          UART           │           SPI           │           I²C           │
├──────────────┼─────────────────────────┼─────────────────────────┼─────────────────────────┤
│ Clocking     │ Asynchronous (baud)     │ Synchronous (SCLK)      │ Synchronous (SCL)       │
│ Wires (+GND) │ 2 (TX, RX)              │ 3 + N (SCK,MOSI,MISO,SS)│ 2 (SDA, SCL + pull-ups) │
│ Duplex       │ Full-duplex             │ Full-duplex             │ Half-duplex             │
│ Topology     │ Point-to-point (1-to-1) │ 1 Master / Multi-Slave  │ Multi-Master/Multi-Slave│
│ Driver stage │ Push-pull (TTL)         │ Push-pull               │ Open-drain (wired-AND)  │
│ Addressing   │ None                    │ Dedicated SS/CS pin     │ 7-bit (or 10-bit) addr  │
│ HW ACK       │ No (optional parity)    │ No                      │ Yes (ACK/NACK per byte) │
│ Efficiency   │ 8/10 = 80% (Start+Stop) │ 8/8 = 100% (no framing) │ Variable (9 bits/byte+) │
└──────────────┴─────────────────────────┴─────────────────────────┴─────────────────────────┘
```

## Quick revision

<details>
<summary>The whole section on one screen</summary>

- **Communication basics**: Analog (voltage = value), Digital PWM (duty cycle = data, low speed/cost), Digital Protocol (bits + contract: speed, start, fixed data size, end). **Async** (no clock wire, agreed baud: UART) vs **Sync** (shared CLK edge: SPI, I²C). **UART is not a physical standard** — RS-232/RS-485 define voltages and wiring.
- **UART**: `Start(0) | 8-bit Data (LSB first) | Parity | Stop(1)`. `DR` is a **shadow register** (`TDR` on write, `RDR` on read) backed by TX/RX shift registers. Flags: `TXE` (`TDR` empty), `TC` (frame shifted out completely), `RXNE` (byte ready to read). Fractional baud: $\text{Baud} = f_{\text{CK}} / (8 \times (2 - \text{OVER8}) \times \text{USARTDIV})$, `BRR = (mantissa << 4) | fraction`.
- **DMA**: AHB bus master (transfers) + slave (config). 8 streams × 8 channels (one active per stream; arbiter uses SW priority then lower stream #). **Double buffering + Circular mode** lets CPU process Buffer 1 while DMA fills Buffer 2 via `HT`/`TC` IRQs. On UART+DMA: **TX waits for UART `TC`**, **RX waits for DMA `TC`**.
- **HSerial**: C polymorphism via a `struct` of function pointers (`sendByte`, `recvByte`, `sendBuf`, `recvBuf`) so upper sensor drivers work unchanged over UART or SPI.
- **SPI**: Synchronous full-duplex shift registers; reading requires sending dummy bytes to generate clocks; 100% payload efficiency; 4 modes via `CPOL` (idle level) and `CPHA` (1st vs 2nd edge). Never assert two `NSS` lines simultaneously (MISO short circuit / data corruption). **QSPI** uses 4 data lines (`D0`–`D3`, half-duplex, ~100 MHz) for external Flash/RAM.
- **Watchdog**: Down-counter that resets the MCU on reaching 0. **IWDG** runs on independent `LSI` clock; **WWDG** resets if fed too early or too late; **External WDT** (`WDI`/`WDO`) serves safety-critical systems. Feed from a periodic runnable (period < timeout), never from a timer ISR.
- **I²C**: 2 open-drain wires (`SDA`, `SCL`) with pull-ups → **wired-AND** (`0` dominates `1`). `START`: `SDA↓` while `SCL=1`; `STOP`: `SDA↑` while `SCL=1`. Supports **clock stretching** (slave holds `SCL` low) and **multi-master arbitration** (sending `1` while reading `0` loses). Max ~40 cm; 16 reserved 7-bit addresses (`0000xxx`, `1111xxx`).
- **EEPROM**: Floating-gate non-volatile memory organized in pages/blocks. Writing = **erase page (all `1`s) → program `0`s** (~10 ms). Exceeding page size wraps and overwrites the same page. Use **ACK polling** (`Start + Addr` until `ACK`), **Write & Verify**, and a non-blocking **Runnable state machine**.
- **Test Bench & Build**: **White-box** (debugger + internal code) vs **Black-box** (external FPGA/MCU injecting signals, controlled from PC via UART/gRPC/protobuf). Build pipeline: **Preprocessor** (encoding, EOL, comments, maximal-munch tokens, directives) → **Compiler** (front-end AST, middle-end opt, back-end asm) → **Assembler** (`.o`) → **Linker** (symbol resolution, physical addresses, `.elf` + `.map`).

</details>

---
tags: [embedded, embedded/fundamentals, moc]
aliases: [Section 1, Embedded Systems Fundamentals, Hardware Foundations]
course: "01 - Embedded Systems Fundamentals"
source: "ARM_Cortex-M4_STM32_Notes.pdf — Part 1 (Topics 1–8)"
---

# 01 · Embedded Systems Fundamentals

The hardware building blocks behind every microcontroller: how a microprocessor executes instructions, how pipelines speed it up (and where they stall), how AMBA buses connect components, how memory and peripherals work internally, and how the CPU addresses everything via memory-mapped vs. port-mapped I/O.

[← Home](../README.md)

## Notes

| # | Note | In one line |
|---|---|---|
| 01 | [Big Picture & Microprocessor Internals](01-Big-Picture-and-Microprocessor-Internals.md) | 4 core blocks, MP vs MCU, ALU/GPR/CU/IR/PC, Fetch-Decode-Execute cycle |
| 02 | [Instruction Set, Opcode & Pipeline](02-Instruction-Set-Opcode-and-Pipeline.md) | opcode width, RISC vs CISC, 3-stage pipeline, structural/data/control hazards |
| 03 | [Bus & AMBA Architecture](03-Bus-and-AMBA-Architecture.md) | Master-Slave vs Peer-to-Peer, AHB/APB/AXI, Bus Matrix, Harvard vs Von Neumann |
| 04 | [Memory, Peripherals & Memory vs Port Map](04-Memory-Peripherals-and-Memory-vs-Port-Map.md) | SRAM/DRAM/Flash/EEPROM, peripheral hardware logic, shadow registers, MMIO vs PMIO |

**Suggested order:** 01 → 02 → 03 → 04. Each note builds directly on the previous one.

## PDF topics → notes

<details>
<summary>Which PDF topic is covered where</summary>

| PDF Topic (Part 1) | Note |
|---|---|
| 1. Big Picture: What Makes Up Any System? | [01 - Big Picture & Microprocessor Internals](01-Big-Picture-and-Microprocessor-Internals.md) |
| 2. Inside the Microprocessor | [01 - Big Picture & Microprocessor Internals](01-Big-Picture-and-Microprocessor-Internals.md) |
| 3. Instruction Set & Opcode | [02 - Instruction Set, Opcode & Pipeline](02-Instruction-Set-Opcode-and-Pipeline.md) |
| 4. The Pipeline & Its Hazards | [02 - Instruction Set, Opcode & Pipeline](02-Instruction-Set-Opcode-and-Pipeline.md) |
| 5. Bus & AMBA Architecture | [03 - Bus & AMBA Architecture](03-Bus-and-AMBA-Architecture.md) |
| 6. Memory & Its Types | [04 - Memory, Peripherals & Memory vs Port Map](04-Memory-Peripherals-and-Memory-vs-Port-Map.md) |
| 7. Peripherals & Hardware Logic | [04 - Memory, Peripherals & Memory vs Port Map](04-Memory-Peripherals-and-Memory-vs-Port-Map.md) |
| 8. Memory Design: Memory Map vs Port Map | [04 - Memory, Peripherals & Memory vs Port Map](04-Memory-Peripherals-and-Memory-vs-Port-Map.md) |

</details>

## System overview

```
  ┌──────────────────┐         ③ System Bus (AMBA: AHB / APB)         ┌──────────────────┐
  │  Microprocessor  │◄──────────────────────────────────────────────►│     Memory       │
  │  ① processing    │  Address Bus + Data Bus + Control Bus          │  ② storage       │
  │  ALU, GPR, CU,   │                        │                       │  Flash (code)    │
  │  IR, PC          │                        │                       │  SRAM  (data)    │
  └──────────────────┘                        ▼                       └──────────────────┘
                                   ┌────────────────────┐
                                   │    Peripherals     │
                                   │  ④ outside world   │
                                   │  Registers + Logic │──► Pins (PA0, PA1, ...)
                                   └────────────────────┘
```

## Quick revision

<details>
<summary>The whole section on one screen</summary>

- Every embedded system has **4 parts**: Microprocessor (processing), Memory (storage), Bus (interconnect), Peripherals (I/O). **MCU** = all four on a single chip (e.g., STM32F401 with an ARM Cortex-M4 core).
- Inside the CPU: **ALU** (math/logic), **GPR** (programmer-accessible fast storage), **CU + Decoder** (control), **IR** (current instruction), **PC** (next instruction address). Forever loop: **Fetch → Decode → Execute**.
- An $n$-bit opcode supports at most $2^n$ instructions. **RISC** (ARM) uses simple, mostly single-cycle instructions and load/store memory access.
- **3-stage pipeline** (Fetch, Decode, Execute) finishes ~1 instruction/cycle, but faces **Structural** (shared bus → fixed by Harvard), **Data** (RAW dependency → fixed by forwarding/stall), and **Control** (branching → pipeline flush) hazards.
- **AMBA**: **AHB** (fast: memory, DMA, GPIO), **APB** (slow, low-power: UART, I2C, Timers), **AXI4 / AXI-Lite / AXI-Stream** (Cortex-A, FPGA). Connected via a **Bus Matrix** and **AHB-to-APB bridge**.
- **Cortex-M4 is Modified Harvard**: separate I-bus and D-bus, but both share a single 4 GB address space.
- **Volatile**: SRAM (fast, 6 transistors/bit, no refresh, used in MCUs/cache) vs DRAM (capacitor + transistor, cheaper/denser, needs refresh; evolved Async → EDO → SDRAM → DDR → DDR3/4/5). **Non-volatile**: ROM, EEPROM (byte-erasable), Flash (sector/page-erasable). STM32F401CC has 256 KB Flash, 64 KB SRAM, no real EEPROM.
- **Peripheral** = Interface Registers (`CR`, `SR`, `DR`) + **Hardware Logic** (runs Bus Process + Action Process on clock edges). **Shadow registers** map one address (e.g., `UART_DR`) to two physical registers (TX on write, RX on read).
- To use any STM32 peripheral: **(1)** enable its clock via RCC, **(2)** configure/enable its registers.
- **Memory-mapped I/O** (ARM): Flash, RAM, and peripherals share one 32-bit (4 GB) address space; accessed with the same `LDR`/`STR`. **Port-mapped I/O** (x86 I/O ports): separate address spaces starting at `0x0000`, accessed with dedicated `IN`/`OUT` instructions.

</details>

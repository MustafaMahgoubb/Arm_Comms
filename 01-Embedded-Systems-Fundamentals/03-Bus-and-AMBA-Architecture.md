---
tags: [embedded, embedded/fundamentals, bus, amba, harvard, von-neumann]
aliases: [AMBA, AHB, APB, AXI, System Bus, Bus Matrix, Bus Interconnect, Harvard vs Von Neumann, Modified Harvard]
course: "01 - Embedded Systems Fundamentals"
source: "ARM_Cortex-M4_STM32_Notes.pdf — Part 1, Topic 5"
---

# Bus & AMBA Architecture

> [!TIP]
> **TL;DR**: A **Bus** is the communication protocol connecting CPU, memory, and peripherals via **Address**, **Data**, and **Control** lines. ARM standardizes on-chip buses with **AMBA** (**AHB** for high-speed memory/DMA/GPIO, **APB** for low-power peripherals via an AHB-to-APB bridge, **AXI** for high-end Cortex-A/FPGA). Cortex-M4 uses a **Modified Harvard** design: separate `I-bus` and `D-bus` sharing one 4 GB address space.

| Architecture | Buses | Simultaneous Fetch + Execute? | Cost / Wiring |
|---|---|---|---|
| **Von Neumann** | 1 shared bus (instructions + data) | No — must wait for each other | Simpler, fewer wires |
| **Harvard** | Separate `I-bus` (instructions) + `D-bus` (data) | Yes — solves pipeline structural hazard | More wires, higher complexity |
| **Modified Harvard** (Cortex-M4) | Separate `I-bus` + `D-bus`, unified 4 GB address space | Yes | Best of both worlds |

**Contents**
1. What Is a Bus? (Master–Slave vs. Peer-to-Peer)
2. AMBA — Advanced Microcontroller Bus Architecture
3. The System Bus (Address, Data, Control)
4. Bus Interconnect (Bus Matrix) & AHB-to-APB Bridge
5. Von Neumann vs. Harvard (and Modified Harvard)

---

## Part 1: What Is a Bus?

A **Bus** is a **communication protocol** — an agreement defining how on-chip components send and receive data.

There are two bus relationship models:
- **Master–Slave**: One side (the **Master** — typically the `CPU` or `DMA`) initiates every transaction, and the **Slave** (memory or peripheral) only responds.
- **Peer-to-Peer**: Both sides are equal; either side can initiate communication.

---

## Part 2: AMBA — Advanced Microcontroller Bus Architecture

**AMBA** is ARM's industry standard for designing on-chip buses inside microcontrollers and SoCs. Its main bus families are:

| Bus | Full Name & Characteristics | Where It Is Used |
|---|---|---|
| **AHB** | **Advanced High-performance Bus** — high speed | Memory (Flash/SRAM), DMA, GPIO in STM32 |
| **APB** | **Advanced Peripheral Bus** — slower, simpler, cheaper, lower power | Slower peripherals: UART, I2C, Timers |
| **AXI4** | **Advanced eXtensible Interface** — very high performance | FPGAs and ARM Cortex-A SoCs |
| **AXI-Lite** | Simplified AXI variant for simple register read/write | FPGAs (control/status registers) |
| **AXI-Stream** | Continuous, high-bandwidth streaming data (no addresses) | Video streams, DSP pipelines |

> [!NOTE]
> **FPGA Note**: FPGAs are programmed using **Hardware Description Languages (HDLs)** such as **Verilog** and **VHDL** — you describe hardware circuits rather than writing sequential software. **Xilinx** (the most famous FPGA vendor) is now part of **AMD**.

---

## Part 3: The System Bus

A system bus is logically divided into three groups of signals:

| Bus Part | Direction | What It Carries |
|---|---|---|
| **Address Bus** | Master → Slave | The target memory/register address the master wants to access |
| **Data Bus** | Bidirectional (Master ↔ Slave) | The actual data being read or written |
| **Control Bus** | Master ↔ Slave | Control signals and flags: `Reset`, `R/W` (read vs. write), `Exception` flags (bus error), and `Clock` |

---

## Part 4: Bus Interconnect (Bus Matrix) & AHB-to-APB Bridge

```
                    ┌──────────────────────────────┐
┌────────┐  I-bus   │                              │         ┌───────────────────┐
│        │─────────►│                              │   AHB   │   Memory          │
│   MP   │ (always  │       Bus Interconnect       │◄───────►│   (Flash / SRAM)  │
│  (CPU) │ fetching)│        (AHB Matrix)          │  fast   │   on AHB          │
│        │          │                              │         └───────────────────┘
│        │  D-bus   │                              │
│        │◄────────►│                              │
└────────┘ (read /  └──────────────┬───────────────┘
            write)                 │ AHB
                                   ▼
                        ┌─────────────────────┐
                        │  AHB → APB Bridge   │
                        └──────────┬──────────┘
                                   │ APB (slow, cheap, low power)
                          ┌────────┴────────┐
                          ▼                 ▼
                     ┌────────┐        ┌────────┐
                     │  GPIO* │        │  UART  │
                     └────────┘        └────────┘
```

*(Note: on STM32F401 specifically, GPIO ports sit directly on AHB1 for fast toggling, while UART/I2C/Timers sit on APB1/APB2.)*

- **Bus Interconnect (Bus Matrix)**: acts as the *"traffic controller."* All buses of the same type connect to it; it routes requests to the right slave and **arbitrates conflicts** when multiple masters (e.g., CPU and DMA) request the same slave simultaneously.
- **AHB-to-APB Bridge**: because low-speed peripherals sit on the simpler, lower-power **APB**, an **AHB-to-APB bridge** acts as an adapter translating high-speed AHB transactions into APB transactions.

---

## Part 5: Von Neumann vs. Harvard (and Modified Harvard)

| Feature | Von Neumann | Harvard |
|---|---|---|
| Number of buses | 1 bus for both instructions and data | Separate `I-bus` (instructions) + `D-bus` (data) |
| Simultaneous Fetch + Execute | **No** — must wait for each other | **Yes** — solves the pipeline structural hazard |
| Wiring & Cost | Simpler | More wires / higher complexity |

> [!NOTE]
> **ARM Cortex-M4 is Modified Harvard**:
> It has separate **I-bus** and **D-bus** interfaces (like Harvard) so instruction fetches and data accesses happen in parallel, **but** both buses view the **same unified 4 GB address space** (like Von Neumann). We will inspect this exact layout in the ARM Memory Map section.

---

## Pitfalls

| Pitfall | Fix |
|---|---|
| Connecting slow peripherals directly to a high-speed AHB bus | Slow peripherals belong on **APB** behind an **AHB-to-APB bridge** to save silicon area, complexity, and power. |
| Assuming Cortex-M4 has separate address spaces for code and data (pure Harvard) | Cortex-M4 is **Modified Harvard**: separate buses (`I-bus`, `D-bus`, `S-bus`) for performance, but a **single unified 4 GB address space** so pointers work uniformly across Flash, SRAM, and peripherals. |
| Forgetting that `DMA` is also a bus master | Both CPU and DMA can be masters on the **Bus Matrix**; the matrix arbitrates if both target the same slave (e.g., SRAM) on the same cycle. |

---

## Summary

- A **bus** is a hardware communication protocol (Master–Slave or Peer-to-Peer) made of **Address**, **Data**, and **Control** buses.
- **AMBA** defines **AHB** (high speed), **APB** (low power/cost peripherals), and **AXI4 / AXI-Lite / AXI-Stream** (high-performance SoCs/FPGAs).
- The **Bus Matrix** routes and arbitrates multiple masters/slaves; the **AHB-to-APB bridge** adapts fast AHB to slow APB.
- **Harvard** fixes the pipeline structural hazard; Cortex-M4 uses **Modified Harvard** (separate buses + single 4 GB address space).

---

## Check yourself

<details>
<summary>1. Why does an STM32 use both AHB and APB instead of putting everything on AHB?</summary>

**AHB** is fast but uses more hardware complexity and power, making it ideal for Flash, SRAM, DMA, and fast GPIO. **APB** is simpler, cheaper, and lower power, which is all that slower peripherals like UART, I2C, and basic timers need. An **AHB-to-APB bridge** connects the two.

</details>

<details>
<summary>2. What is the role of the Bus Interconnect (Bus Matrix)?</summary>

It routes transactions from masters to the correct slave based on address ranges and **arbitrates conflicts** when multiple masters (such as the CPU and DMA) try to access the same slave at the same time.

</details>

<details>
<summary>3. Why is Cortex-M4 called "Modified Harvard" instead of pure Harvard?</summary>

Because it has **separate instruction and data buses** (Harvard) to allow simultaneous instruction fetch and data access, yet both buses share a **single unified 4 GB address space** (Von Neumann).

</details>

---

## Interview questions

<details>
<summary>1. Explain the difference between AHB, APB, and AXI in AMBA.</summary>

- **AHB (Advanced High-performance Bus)**: High-speed single-clock-edge bus for memory, DMA, and high-speed peripherals in MCUs (e.g., Cortex-M).
- **APB (Advanced Peripheral Bus)**: Low-power, low-complexity bus for slower peripherals (UART, I2C, timers), connected to AHB via an AHB-to-APB bridge.
- **AXI (Advanced eXtensible Interface)**: High-bandwidth, out-of-order, burst-capable bus used in Cortex-A SoCs and FPGAs (`AXI4` full, `AXI-Lite` for simple registers, `AXI-Stream` for continuous addressless streams like video).

</details>

<details>
<summary>2. Compare Von Neumann and Harvard architectures. Which one does ARM Cortex-M4 use?</summary>

**Von Neumann** shares a single bus for instructions and data — simpler hardware, but suffers from the structural bottleneck (cannot fetch an instruction and read/write data in the same cycle). **Harvard** uses separate instruction and data buses, allowing simultaneous fetch and data access. **Cortex-M4** uses **Modified Harvard**: separate buses (`I-bus`, `D-bus`, `S-bus`) over a single unified 4 GB address space.

</details>

<details>
<summary>3. What are the three sub-buses inside a System Bus and their directions?</summary>

1. **Address Bus** (Master → Slave): specifies the target address.
2. **Data Bus** (Bidirectional): transfers data to/from the slave.
3. **Control Bus** (Master ↔ Slave): carries R/W direction, clock, reset, and error/exception flags.

</details>

<details>
<summary>4. Can two bus masters talk to two different slaves at the same time through a Bus Matrix?</summary>

Yes. Unlike a single shared bus, a **Bus Matrix** provides parallel interconnect paths — for example, the CPU can fetch code from Flash while DMA transfers data between a peripheral and SRAM simultaneously, stalling only if both target the exact same slave on the same cycle.

</details>

---

## Related

- [Section 01 Index](README.md)
- [01 - Big Picture & Microprocessor Internals](01-Big-Picture-and-Microprocessor-Internals.md)
- [02 - Instruction Set, Opcode & Pipeline](02-Instruction-Set-Opcode-and-Pipeline.md)
- [04 - Memory, Peripherals & Memory vs Port Map](04-Memory-Peripherals-and-Memory-vs-Port-Map.md)

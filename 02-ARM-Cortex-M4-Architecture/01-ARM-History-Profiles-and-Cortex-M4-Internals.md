---
tags: [embedded, arm, cortex-m4, architecture, nvic, mpu, systick, fpu]
aliases: [ARM History, ARM Profiles, Cortex-M4 Internals, PPB Addresses, Core Peripherals]
course: "02 - ARM Cortex-M4 Architecture"
source: "ARM_Cortex-M4_STM32_Notes.pdf — Part 2, Topics 9–10"
---

# ARM History, Profiles & Cortex-M4 Internals

> [!TIP]
> **TL;DR**: **ARM** designs and licenses processor cores rather than manufacturing chips, which is why ST, TI, and NXP all ship the same **Cortex-M4** core (`ARMv7E-M`: Cortex-M3 + DSP + optional FPU) wrapped in different vendor peripherals. Inside every Cortex-M4 sit core blocks — **Processor Core + FPU**, **NVIC**, **SysTick**, **MPU**, **Debug/Trace units**, and the **Bus Matrix** — whose control registers live at **fixed PPB addresses** identical across every silicon vendor.

| Core Peripheral | Fixed Base Address (PPB) | Purpose |
|---|---|---|
| **SysTick** | `0xE000_E010` | 24-bit system tick down-counter (RTOS tick / delays) |
| **NVIC** | `0xE000_E100` | Nested Vectored Interrupt Controller |
| **SCB** | `0xE000_ED00` | System Control Block |
| **MPU** | `0xE000_ED90` | Memory Protection Unit |

**Contents**
1. ARM History & Business Model
2. Architecture Versions & Cortex Profiles
3. The Cortex-M Family
4. Inside the Cortex-M4 Core
5. Core Peripherals & Fixed Static Addresses

---

## Part 1: ARM History & Business Model

**ARM** stands for **Advanced RISC Machine** (originally **Acorn RISC Machine**). The company was founded in **November 1990** as a joint-venture startup by three companies:

- **Apple**
- **Acorn**
- **VLSI Technology**

> [!NOTE]
> **Why This Matters**: ARM does **not** manufacture silicon chips! Instead, ARM designs the processor core and sells the **IP license**. Silicon vendors such as **ST** (STM32), **TI** (Tiva C), and **NXP** license the Cortex-M4 core and surround it with their own memory, clock trees, and peripherals. That is why the **CPU core is identical** across vendors while the **peripherals differ** from one vendor to another.

> [!IMPORTANT]
> **Correction on original notes**: The original lecture notes wrote `1991` and `"ARCon"`. ARM was actually founded in **November 1990**, and the company name is **Acorn** (not `ARCon`).

---

## Part 2: Architecture Versions & Cortex Profiles

ARM's instruction-set architecture evolved through versions **ARMv4, ARMv5, ARMv6, ARMv7, ARMv8, ARMv9**. Starting with **ARMv7**, ARM split its architecture into **three distinct profiles** (the **Cortex** families):

| Profile | Goal | Typical Use Cases |
|---|---|---|
| **Application — Cortex-A** | High performance + runs a full OS (Linux, Android) | Smartphones, automotive infotainment |
| **Real-Time — Cortex-R** | Guaranteed deterministic response time & high safety | Military machinery, automotive ADAS, hard disk controllers |
| **Microcontroller — Cortex-M** | Low power, low cost, easy to program | Automotive motors/lights, IoT, home appliances |

---

## Part 3: The Cortex-M Family

Within the **Cortex-M** profile, each core targets a different performance/cost tier:

| Core | Architecture | Notes |
|---|---|---|
| **Cortex-M0 / M0+** | `ARMv6-M` | Simplest and lowest cost |
| **Cortex-M1** | `ARMv6-M` | Designed specifically for FPGAs |
| **Cortex-M3** | `ARMv7-M` | First widely popular Cortex-M core |
| **Cortex-M4** | `ARMv7E-M` | `M3` + **DSP instructions** + optional **FPU** ← used in **STM32F401** |

---

## Part 4: Inside the Cortex-M4 Core

The Cortex-M4 is more than just an ALU and registers — it integrates interrupt handling, memory protection, timing, debugging, and a multi-bus matrix inside the core itself:

```
┌────────────────────────────────────────────────────────────────────────────┐
│                             Cortex-M4 Core                                 │
│                                                                            │
│  ┌──────────────────┐   ┌────────────────────┐   ┌──────────────────────┐  │
│  │       NVIC       │   │   Processor Core   │   │   Breakpoint Unit    │  │
│  │    interrupt     │   │  (ALU + Registers) │   │        (FPB)         │  │
│  │    controller    │   │       + FPU        │   └──────────────────────┘  │
│  └──────────────────┘   └────────────────────┘   ┌──────────────────────┐  │
│  ┌──────────────────┐   ┌────────────────────┐   │      Watchpoint      │  │
│  │       MPU        │   │      SysTick       │   │        (DWT)         │  │
│  │ memory protection│   │    24-bit timer    │   └──────────────────────┘  │
│  └──────────────────┘   └────────────────────┘   ┌──────────────────────┐  │
│                         ┌────────────────────┐   │   Trace (ITM / ETM)  │  │
│                         │  Debug Port        │   └──────────────────────┘  │
│                         │  (SWJ-DP)          │─────────────────────────────┼──► to debugger:
│                         └────────────────────┘                             │    SWD / JTAG / cJTAG
│                                   │                                        │
│  ┌────────────────────────────────┴─────────────────────────────────────┐  │
│  │                              Bus Matrix                              │  │
│  └────────┬────────────────────┬────────────────────┬───────────────────┘  │
└───────────┼────────────────────┼────────────────────┼──────────────────────┘
            ▼                    ▼                    ▼                  ▼
        I-Code               D-Code                System               PPB
        (AHB)                (AHB)               (AHB-Lite)          (private)
```

*`NVIC`, `SysTick`, and `MPU` have static (fixed) addresses across every Cortex-M4 chip.*

| Block | Role |
|---|---|
| **Processor Core + FPU** | Contains the ALU, register bank, and pipeline. The **FPU** (Floating Point Unit) executes `float` operations directly in hardware instead of slow software emulation (significantly faster). |
| **MPU (Memory Protection Unit)** | Protects specified memory regions from unauthorized read/write (`R/W`) access, preventing the processor from corrupting data at protected addresses. Guards against **hackers** and **teammates' bugs** (another piece of code accidentally overwriting your data). With an **RTOS**, it confines each task to its own memory region. |
| **Debug Port (SWJ-DP)** | Enables the microprocessor to communicate with an external programmer/debugger via **SWD**, **JTAG**, or **cJTAG**. |
| **Breakpoint Unit (FPB)** | Halts code execution at a specific line/instruction address during a debugging session. |
| **Watchpoint (DWT)** | Monitors a chosen variable/address during debugging and halts execution whenever it is read or written. |
| **Trace (ITM / ETM)** | Allows `printf`-like logging and telemetry during debugging **without halting** the program. |
| **SysTick Timer** | A highly accurate **24-bit down-counter** timer — used especially by an **RTOS** to generate the periodic **"tick"** that switches between tasks, or for bare-metal delays. |
| **NVIC (Nested Vectored Interrupt Controller)** | Controls all interrupts: enable/disable, priority assignment, and **nesting** (a higher-priority interrupt preempts a lower-priority one). The RTOS relies heavily on it. |
| **Bus Matrix** | Distributes transactions across four core buses: **I-Code bus** (instruction fetches from Code space), **D-Code bus** (data/constants from Code space), **System bus** (SRAM and peripherals), and **PPB** (Private Peripheral Bus for `NVIC`, `SysTick`, `MPU`, `SCB`, …). |

> [!IMPORTANT]
> **Correction on original notes**: The original notes labeled the `System bus` as `APB`. In reality, the Cortex-M4 **System bus** is **AHB-Lite**, and silicon vendors like ST attach **AHB-to-APB bridges** downstream to connect slower peripherals on `APB1` and `APB2`.

---

## Part 5: Core Peripherals & Fixed Static Addresses

The label **"static address"** next to `NVIC`, `SysTick`, and `MPU` means their register addresses are **identical on every Cortex-M4 microcontroller regardless of the manufacturer** (ST, TI, NXP, etc.) — because they are part of the ARM **core**, not ST's vendor peripherals.

> [!NOTE]
> **Fixed Core Peripheral Addresses You Will Need**:
>
> | Core Peripheral | Static Base Address |
> |---|---|
> | **SysTick** | `0xE000_E010` |
> | **NVIC** | `0xE000_E100` |
> | **SCB** (System Control Block) | `0xE000_ED00` |
> | **MPU** | `0xE000_ED90` |

---

## Pitfalls

| Pitfall | Fix |
|---|---|
| Assuming Cortex-M4 drivers for GPIO/UART are portable between STM32 and Tiva C | Only **core peripheral** drivers (`SysTick`, `NVIC`, `MPU`, `SCB`) share fixed addresses across vendors; vendor peripherals (`GPIO`, `RCC`, `UART`) differ in address and register layout. |
| Thinking the Cortex-M4 System bus is `APB` | The core's System bus is **AHB-Lite**; `APB1`/`APB2` sit behind ST's AHB-to-APB bridges. |
| Assuming every Cortex-M4 chip has an FPU or MPU | Both the FPU (making it Cortex-M4F) and MPU are optional IP blocks chosen by the silicon vendor; the **STM32F401CC** includes both. |
| Confusing Breakpoints (FPB) with Watchpoints (DWT) | **Breakpoints** halt when `PC` reaches a code address; **Watchpoints** halt when data at a memory address is read or written. |

---

## Summary

- **ARM** (founded Nov 1990 by Apple, Acorn, VLSI) licenses CPU cores; vendors like ST, TI, and NXP build full MCUs around them.
- Three Cortex profiles: **Cortex-A** (Application/OS), **Cortex-R** (Real-time/safety), **Cortex-M** (Microcontrollers).
- **Cortex-M4** (`ARMv7E-M`) = Cortex-M3 + DSP instructions + optional FPU (present on STM32F401).
- Core internal blocks: **Processor Core + FPU**, **NVIC**, **MPU**, **SysTick** (24-bit down-counter), **Debug Port (SWJ-DP)**, **FPB**, **DWT**, **ITM/ETM**, and **Bus Matrix** (`I-Code`, `D-Code`, `System` AHB-Lite, `PPB`).
- Core peripherals live at fixed PPB addresses (`SysTick 0xE000_E010`, `NVIC 0xE000_E100`, `SCB 0xE000_ED00`, `MPU 0xE000_ED90`) on every Cortex-M4 chip.

---

## Check yourself

<details>
<summary>1. Why do STM32F401 and TI Tiva C have identical NVIC and SysTick registers, yet completely different GPIO registers?</summary>

Because **ARM** licenses the **Cortex-M4 core** (which includes `NVIC`, `SysTick`, `SCB`, and `MPU` at fixed PPB addresses), while each silicon vendor (ST, TI, NXP) designs and attaches its own vendor peripherals (`GPIO`, `UART`, `RCC`, timers) around that core.

</details>

<details>
<summary>2. What is the architectural difference between Cortex-M3 and Cortex-M4?</summary>

Cortex-M3 implements `ARMv7-M`. Cortex-M4 implements `ARMv7E-M`, which adds **DSP instructions** and an optional **hardware Floating Point Unit (FPU)** on top of Cortex-M3.

</details>

<details>
<summary>3. What is the difference between a Breakpoint (FPB), a Watchpoint (DWT), and Trace (ITM/ETM)?</summary>

- **Breakpoint (FPB)**: halts execution when the CPU reaches a specific instruction address.
- **Watchpoint (DWT)**: halts execution when a specific variable/memory address is read or written.
- **Trace (ITM/ETM)**: streams diagnostic data (like `printf`) to the debugger **without halting** the CPU.

</details>

---

## Interview questions

<details>
<summary>1. Compare Cortex-A, Cortex-R, and Cortex-M profiles and give an example application for each.</summary>

- **Cortex-A (Application)**: high throughput, MMU for virtual memory, runs full OSes (Linux/Android) — e.g., smartphones, automotive infotainment.
- **Cortex-R (Real-time)**: deterministic low-latency response and safety/reliability features — e.g., automotive ADAS, military systems, hard-disk controllers.
- **Cortex-M (Microcontroller)**: low power, low cost, deterministic interrupts via NVIC, easy to program in C — e.g., IoT nodes, home appliances, automotive motor/lighting ECUs.

</details>

<details>
<summary>2. What problem does the MPU solve in an embedded system or RTOS?</summary>

The **Memory Protection Unit (MPU)** enforces hardware read/write/execute permissions on defined memory regions. In bare-metal systems it protects critical data from accidental corruption (bugs/stack overflow) or tampering; in an RTOS it isolates tasks so one misbehaving task cannot corrupt another task's or the kernel's memory.

</details>

<details>
<summary>3. How does the Cortex-M4 Bus Matrix improve performance, and what are its four buses?</summary>

The Bus Matrix lets multiple buses operate concurrently:
1. **I-Code (AHB)**: fetches instructions from the Code region.
2. **D-Code (AHB)**: reads/writes data and constants in the Code region.
3. **System (AHB-Lite)**: accesses SRAM and peripherals (with vendor bridges to APB1/APB2).
4. **PPB (Private Peripheral Bus)**: accesses internal core peripherals (`NVIC`, `SysTick`, `SCB`, `MPU`).

</details>

<details>
<summary>4. Why is SysTick built into the Cortex-M4 core instead of being a vendor peripheral?</summary>

Having a standard 24-bit down-counter at a fixed address (`0xE000_E010`) guarantees that **RTOS kernels** (like FreeRTOS) can generate their periodic scheduler tick identically on *any* Cortex-M microcontroller without rewriting the tick timer driver for each vendor.

</details>

---

## Related

- [Section 02 Index](README.md)
- [02 - ARM Memory Map, Alignment & Endianness](02-ARM-Memory-Map-Alignment-and-Endianness.md)
- [03 - Processor States, Modes & Instruction Sets](03-Processor-States-Modes-and-Instruction-Sets.md)
- [06 - Debugging & STM32F401CC Documents](06-Debugging-and-STM32F401CC-Documents.md)
- [Section 01 · Bus & AMBA Architecture](../01-Embedded-Systems-Fundamentals/03-Bus-and-AMBA-Architecture.md)

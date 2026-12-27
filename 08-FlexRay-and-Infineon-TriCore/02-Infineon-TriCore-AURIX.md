---
tags: [embedded, embedded/automotive, tricore, aurix, infineon, csa, safety, architecture]
aliases: [Infineon TriCore, AURIX, TriCore CSA, TC397x, Upper Lower Context, PCXI FCX LCX]
course: "08 - FlexRay & Infineon TriCore (AURIX)"
source: "Embedded Systems · OS & FreeRTOS & ARM Study Guide — Part 6, Topic 2"
---

# Infineon TriCore (AURIX)

> [!TIP]
> **TL;DR**: **Infineon TriCore (AURIX, e.g., `TC397x`)** is a 32-bit automotive microcontroller family engineered for **deterministic, ASIL-D safety-critical** control by uniting **RISC + hardware DSP + internal peripherals** on one chip. Each core features **32 GPRs** (`A0–A15` address + `D0–D15` data), **I/D-Cache + Scratchpad RAM (SPRAM)**, **ECC on every memory path**, segmented cached/non-cached addressing, and **hardware Context Switching** via a 64-byte **CSA (Context Save Area)** linked list (`PCXI`, `FCX`, `LCX`).

| Architecture | GPR Configuration | Context Switching |
|---|---|---|
| **AVR** | `32 × 8-bit` | Software stack push/pop |
| **STM32 (ARM Cortex-M)** | `16 × 32-bit` | Hardware stacks 8 regs (`R0–R3, R12, LR, PC, xPSR`); SW stacks rest |
| **Infineon TriCore** | **`32 × 32-bit`** (`16 Address + 16 Data`) | **Hardware CSA linked list** (`64 B` Upper auto-saved, `64 B` Lower in 1 instr) |

**Contents**
1. Why TriCore? The Three-in-One Automotive Architecture
2. ISA Highlights & Safety Capabilities
3. Register File Architecture
4. Per-Core Memory Hierarchy & ECC
5. Memory Segments, Caching & Near vs. Far Access
6. Hardware Context Switching (CSA, `PCXI`, `FCX`, `LCX`)
7. Privilege Modes & Interrupt Nesting
8. Pros & Cons

---

## Part 1: Why TriCore? The Three-in-One Automotive Architecture

Infineon designed the **TriCore** architecture (**AURIX** family, such as the **TC397x**) specifically for demanding automotive ECUs (powertrain, braking, ADAS) that require **parallel DSP math** (`x += y * z` with zero delay), strict **determinism**, **functional safety**, and **high speed**.

As its name implies, **TriCore** integrates **three worlds** into one unified architecture:
1. **DSP** — single-cycle multiply-accumulate (`MAC`) and bit manipulation in hardware.
2. **Internal Peripherals** — Timers, GPIO, CAN, UART, ADC, and Interrupt Controller (`ICU`) integrated tightly inside the processor for faster, deterministic access.
3. **RISC Processor + Memories** — 32-bit RISC core paired with dual Flash banks, Boot ROM, and shared Local Memory (`LMU`).

```
  ┌────────────────────────────────────────────────────────────────────────────┐
  │                       TriCore (AURIX) Per-Core View                        │
  │                                                                            │
  │   ┌───────────────────────────┐         ┌───────────────────────────────┐  │
  │   │            CPU            │         │  PMU0: PFlash · DFlash ·      │  │
  │   │  A0–A15 (Address regs)    │         │        BootROM                │  │
  │   │  D0–D15 (Data regs)       │         │  PMU1: PFlash                 │  │
  │   └──────┬──────────────┬─────┘         └───────────────────────────────┘  │
  │          ▼              ▼                                                  │
  │   ┌─────────────┐ ┌─────────────┐       ┌───────────────────────────────┐  │
  │   │ I-Cache 32KB│ │D-Cache 128KB│       │  LMU (Shared RAM)             │  │
  │   │ + Code SPRAM│ │+ Data SPRAM │       │  Slower · Inter-core comms    │  │
  │   │   (16 KB)   │ │   (16 KB)   │       └───────────────────────────────┘  │
  │   └─────────────┘ └─────────────┘                                          │
  │   * ECC on every memory path · 16 segments × 256 MB = 4 GB                 │
  │   * Cached seg 0x8 / 0x9 · Non-cached mirror 0xA / 0xB · Peripherals 0xF   │
  └────────────────────────────────────────────────────────────────────────────┘
```

---

## Part 2: ISA Highlights & Safety Capabilities

- **32-bit RISC**, **4 GB** address space; most instructions execute in **1 clock cycle**.
- Mixed **16-bit and 32-bit** instruction widths for compact code density.
- Hardware **DSP (accumulate)** instructions and **single-cycle bit handling**.
- **Ultra-low interrupt latency** with flexible hardware priority management via the **ICU** (Interrupt Control Unit).
- Optional **FPU**, dedicated **debug registers**, **MMU & MPU**, and functional safety certified from **ASIL-B up to ASIL-D**.

---

## Part 3: Register File Architecture

TriCore separates **Address** and **Data** registers so memory addressing and ALU math can proceed cleanly in parallel:

| Group | Registers | Role |
|---|---|---|
| **Address** | `A[0]` … `A[15]` | Connected to the **memory / bus** unit |
| **Data** | `D[0]` … `D[15]` | Connected to the **ALU** |
| **Special** | `A10`, `A11` | **`A10` = Stack Pointer (`SP`)**, **`A11` = Return Address** (equivalent to ARM `LR`) |
| **Global** | `A0`, `A1`, `A8`, `A9` | Constant **base addresses** (small data areas) — **NOT saved** during context switches |
| **Implicit** | `A15`, `D15` | Used **implicitly by the CPU** for compact 16-bit instructions (**do not clobber manually**) |
| **Core** | `ISP`, `PC`, Trap/Exception | **`ISP`** (Interrupt Stack Pointer), Program Counter, Trap/Exception registers |
| **System** | `PSW`, `PCXI` | **`PSW`** (Program Status Word), **`PCXI`** (Previous Context Information) |

- **GPR comparison**: `STM32 = 16 × 32-bit`, `AVR = 32 × 8-bit`, **`TriCore = 32 × 32-bit` (`16 address + 16 data`)**.

---

## Part 4: Per-Core Memory Hierarchy & ECC

- **Instruction side**: **`32 KB` I-Cache** + **`16 KB` Code Scratchpad RAM (`SPRAM`)** — the fastest deterministic code memory.
- **Data side**: **`128 KB` D-Cache** + **`16 KB` Data Scratchpad RAM** — preferred for RTOS kernel/stack structures.
- **`PMU0` / `PMU1` (Program Memory Unit)**:
  - **`PFlash`**: Application code.
  - **`DFlash`**: Non-volatile data / emulated EEPROM.
  - **`Boot ROM`**: Used strictly for booting.
- **`LMU` (Local Memory Unit)**: Shared RAM accessible across cores — slower than local SPRAM, used for **inter-core communication**.
- **ECC everywhere**: Error-Correcting Code (**ECC**) protects **every memory path** for automotive functional safety.

---

## Part 5: Memory Segments, Caching & Near vs. Far Access

The **4 GB** address space is divided into **16 segments × 256 MB** (`Seg 0` → `Seg 15`). Caching is optional and controlled by which **segment alias** software accesses:

| Segment | Cached? | Purpose |
|---|---|---|
| **`0x8`** | **Yes** | Cached memory (without LMU) |
| **`0x9`** | **Yes** | Cached memory (with LMU) |
| **`0xA`** | **No** | Non-cached mirror of `0x8` (without LMU) |
| **`0xB`** | **No** | Non-cached mirror of `0x9` (with LMU) |
| **`0xF`** | **No** | **Peripherals** |

- **I-Cache rule**: You must explicitly **enable I-Cache** and verify that **cache bypass is disabled**.
- **Near / Absolute access**: The **first `16 KB` of any segment** (`0x?000_0000`–`0x?000_3FFF`) can be accessed in **1 cycle** (**deterministic**).
- **Far access**: Accessing addresses beyond the first `16 KB` requires multiple instructions (load upper address + offset), making access **non-deterministic** / slower.
- **CSA address encoding**: Every CSA is **64-byte aligned**:
  $$\text{CSA Address} = (\text{Segment} \ll 28) \mid (\text{offset} \ll 6)$$

---

## Part 6: Hardware Context Switching (CSA, `PCXI`, `FCX`, `LCX`)

Unlike architectures that push registers onto a stack in software, TriCore saves CPU contexts in **hardware** into a pre-allocated linked list of **64-byte (16-word) Context Save Areas (CSAs)**.

| Context | Registers Saved (16 words = 64 bytes) | How It Is Saved |
|---|---|---|
| **Upper Context** | `A10–A15`, `D8–D15`, `PCXI`, `PSW` | **Saved automatically by hardware** on function call / interrupt / trap |
| **Lower Context** | `A2–A7`, `D0–D7`, `PCXI`, `PSW` | Saved by **hardware in 1 single instruction** (`SVLCX`) when requested by software |

```
  Saved Context Chain (PCXI)                     Free Context List (FCX)
  ┌──────────────┐   ┌──────────────┐            ┌──────────────┐   ┌──────────────┐
  │ Last Saved   │──►│ Prev Saved   │──► ...     │ First Free   │──►│ Next Free    │──► LCX (Limit)
  │ CSA (64 B)   │   │ CSA (64 B)   │            │ CSA (64 B)   │   │ CSA (64 B)   │
  └──────────────┘   └──────────────┘            └──────────────┘   └──────────────┘
         ▲                                              ▲
       PCXI                                            FCX
```

- **`FCX` (Free Context List Head)**: Points to the first available free CSA.
- **`PCXI` (Previous Context Info)**: Points to the most recently saved context CSA (forming a linked list back through nested calls/ISRs).
- **`LCX` (Free Context List Limit)**: Safety threshold for the free list — if `FCX` **reaches `LCX`**, hardware triggers a **warning trap**; if `FCX` **passes `LCX`**, it triggers a fatal **context exhaustion failure**.

---

## Part 7: Privilege Modes & Interrupt Nesting

| Privilege Mode | Access Rights |
|---|---|
| **User-0** | Most restricted — **no peripheral access** (except external peripherals) |
| **User-1** | Permitted to handle specific **interrupts**, but **no peripheral register access** |
| **Supervisor** | **Full unrestricted access** to everything |

### Interrupt Entry & Nesting Rule
- On interrupt entry, TriCore hardware **automatically saves the Upper Context** into a CSA and **disables global interrupts** (blocking nested interrupts by default).
- To **enable interrupt nesting** safely, your ISR must perform two steps **in order** at the start of the handler:
  1. **Clear the peripheral interrupt flag** first.
  2. **Re-enable global interrupts**.

> [!WARNING]
> **Infinite-Loop Trap**: If you re-enable global interrupts *before* clearing the interrupt flag, the same pending interrupt immediately fires again, recursively exhausting CSAs until `FCX` hits `LCX`!

---

## Part 8: Pros & Cons

| Pros | Cons |
|---|---|
| Highly **deterministic** execution | **Complex hardware** architecture |
| Very **fast** (RISC + HW DSP + HW CSA context switch) | **Higher chip cost** |
| **ASIL-D** functional safety (ECC everywhere, MPU/MMU) | Steep **development complexity** |
| Purpose-built for demanding **automotive** ECUs | Requires specialized commercial toolchains: compilers (**GreenHills, Tasking, HighTec, GCC**) and debuggers (**Lauterbach, UDE**) |

---

## Pitfalls

| Pitfall | Fix |
|---|---|
| Modifying `A15` or `D15` freely in hand-written assembly | `A15` and `D15` are **implicit registers** used internally by compact 16-bit TriCore instructions — never clobber them unexpectedly. |
| Re-enabling global interrupts at the top of an ISR before clearing the interrupt flag | Always **(1) clear the interrupt flag**, then **(2) re-enable global interrupts**, or the same ISR will immediately re-enter in an infinite loop. |
| Expecting `A0`, `A1`, `A8`, `A9` to be saved in a CSA context switch | Those four are constant **global base address** registers and are intentionally excluded from both Upper and Lower contexts. |
| Accessing peripheral registers through a cached segment (`0x8`/`0x9`) | Peripherals live in non-cached segment **`0xF`** (and DMA/shared buffers should use non-cached mirrors **`0xA`/`0xB`**) so stale cache lines never hide hardware changes. |

---

## Summary

- **Infineon TriCore (AURIX, e.g., `TC397x`)** combines **RISC + hardware DSP + internal peripherals** with **ASIL-B to ASIL-D** safety and **ECC on every memory path**.
- **32 GPRs**: `A0–A15` (address, `A10=SP`, `A11=RA`, `A0/A1/A8/A9` global bases, `A15` implicit) and `D0–D15` (data, `D15` implicit).
- **Memory**: `32 KB` I-Cache + `16 KB` code SPRAM, `128 KB` D-Cache + `16 KB` data SPRAM, `PMU0/1` (`PFlash`, `DFlash`, `BootROM`), `LMU` shared RAM. `4 GB = 16 × 256 MB` segments (`0x8`/`0x9` cached, `0xA`/`0xB` non-cached mirrors, `0xF` peripherals); first `16 KB` of any segment = 1-cycle deterministic Near access.
- **Hardware Context Switch**: `64-byte` CSAs in a linked list (`FCX` free head, `PCXI` last saved, `LCX` limit). **Upper context** saved automatically; **Lower context** saved in 1 instruction on demand.
- **Privilege modes**: `User-0`, `User-1`, `Supervisor`. Interrupts auto-save Upper context and disable global IRQs; clear flag before re-enabling IRQs for nesting.

---

## Check yourself

<details>
<summary>1. Which TriCore registers are saved automatically by hardware in the Upper Context vs. saved on demand in the Lower Context?</summary>

- **Upper Context (saved automatically by hardware)**: `A10–A15`, `D8–D15`, `PCXI`, `PSW` (16 words = 64 bytes).
- **Lower Context (saved by hardware via 1 instruction when software requests it)**: `A2–A7`, `D0–D7`, `PCXI`, `PSW` (64 bytes).
- Note: Global base registers `A0, A1, A8, A9` are constant and never saved.

</details>

<details>
<summary>2. Why does TriCore map the same physical memory into both cached (0x8/0x9) and non-cached (0xA/0xB) segments?</summary>

So software can choose **per access** whether to use the cache (`0x8`/`0x9` for speed) or bypass the cache (`0xA`/`0xB` mirrors) when sharing data with DMA, peripherals, or other cores without risking stale cache lines.

</details>

<details>
<summary>3. What happens if FCX reaches LCX during deeply nested function calls or interrupts?</summary>

When `FCX` **reaches `LCX`**, hardware raises a **warning trap** so software knows the free CSA pool is nearly exhausted. If `FCX` **exceeds `LCX`**, a fatal **context-list exhaustion failure** occurs.

</details>

---

## Interview questions

<details>
<summary>1. How does TriCore save context in hardware? (CSA, upper/lower context, PCXI, FCX)</summary>

TriCore stores CPU contexts in a hardware-managed linked list of **64-byte (16-word) Context Save Areas (CSAs)** aligned to 64 bytes (`(Segment << 28) | (offset << 6)`):
- **`FCX`** points to the head of the **Free Context list**; **`LCX`** marks the safety limit (reaching it triggers a warning trap, exceeding it triggers a failure).
- **`PCXI`** points to the most recently saved context CSA.
- On a call, trap, or interrupt, hardware **automatically** pops a free CSA from `FCX`, saves the **Upper Context** (`A10–A15`, `D8–D15`, `PCXI`, `PSW`), and links it into `PCXI`.
- If a routine or OS context switch also needs the remaining registers, software executes a **single hardware instruction** to save the **Lower Context** (`A2–A7`, `D0–D7`, `PCXI`, `PSW`) into another 64-byte CSA.

</details>

<details>
<summary>2. Why is TriCore called "TriCore", and why is it widely used in ASIL-D automotive ECUs?</summary>

It fuses **three domains** into one deterministic chip: (1) a **32-bit RISC CPU**, (2) a **hardware DSP** (1-cycle multiply-accumulate and bit operations), and (3) tightly integrated **internal peripherals** (`ICU`, timers, CAN, ADC). Combined with **ECC on every memory path**, MPU/MMU, local **Scratchpad RAM (SPRAM)**, 1-cycle Near access, and hardware CSA context switching, it meets strict **ASIL-D** safety and real-time determinism requirements.

</details>

<details>
<summary>3. How does interrupt nesting work on TriCore, and what bug happens if you do it in the wrong order?</summary>

On interrupt entry, TriCore automatically saves the Upper Context and **disables global interrupts** to prevent nesting. To permit higher-priority interrupts to nest, the ISR must **(1) clear its own interrupt flag first**, and only then **(2) re-enable global interrupts**. Re-enabling interrupts before clearing the flag causes the same interrupt to fire repeatedly in an infinite loop, draining the CSA pool.

</details>

<details>
<summary>4. Compare TriCore's register file with ARM Cortex-M (STM32) and AVR.</summary>

- **AVR**: `32 × 8-bit` GPRs.
- **STM32 (ARM Cortex-M)**: `16 × 32-bit` unified registers (`R0–R15`).
- **TriCore**: **`32 × 32-bit` split GPRs** — `16 Address registers (A0–A15)` wired to the memory/bus unit (`A10=SP`, `A11=RA`, `A0/A1/A8/A9` global small-data bases, `A15` implicit) and `16 Data registers (D0–D15)` wired to the ALU (`D15` implicit).

</details>

---

## Related

- [Section 08 Index](README.md)
- [01 - FlexRay Protocol](01-FlexRay-Protocol.md)
- [06 - ARM Cortex-M Exceptions](../07-Automotive-Networks-ADC-and-Exceptions/06-Cortex-M-Exceptions.md)
- [01 - Big Picture & Microprocessor Internals](../01-Embedded-Systems-Fundamentals/01-Big-Picture-and-Microprocessor-Internals.md)

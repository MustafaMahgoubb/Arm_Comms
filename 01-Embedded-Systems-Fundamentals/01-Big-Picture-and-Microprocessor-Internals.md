---
tags: [embedded, embedded/fundamentals, cpu, microprocessor]
aliases: [Big Picture, Microprocessor Internals, Fetch Decode Execute, ALU, Control Unit, MCU vs MP]
course: "01 - Embedded Systems Fundamentals"
source: "ARM_Cortex-M4_STM32_Notes.pdf — Part 1, Topics 1–2"
---

# Big Picture & Microprocessor Internals

> [!TIP]
> **TL;DR**: Every embedded system consists of four core blocks: **Microprocessor** (processing), **Memory** (storage), **Bus** (communication path), and **Peripherals** (interface to the outside world). Inside the microprocessor, the **ALU**, **GPRs**, **Control Unit (with Decoder)**, **IR**, and **PC** continuously repeat the **Fetch → Decode → Execute** cycle as long as the MCU is powered.

| Term | What is on the chip | Example |
|---|---|---|
| **Microprocessor (MP / CPU)** | Processor core only; memory & peripherals are external | Laptop/desktop CPU |
| **Microcontroller (MCU)** | CPU + Memory (Flash, SRAM) + Peripherals on a single chip | STM32F401 (contains an ARM Cortex-M4 CPU) |

**Contents**
1. The Big Picture: What Makes Up Any Embedded System?
2. Microprocessor vs. Microcontroller
3. Inside the Microprocessor
4. General Purpose vs. Private Registers
5. The Instruction Execution Cycle (Fetch → Decode → Execute)

---

## Part 1: The Big Picture — What Makes Up Any Embedded System?

Any embedded system (such as the STM32 we will work with) is built from **4 fundamental components**:

```
┌──────────────────┐                                       ┌──────────────────┐
│  Microprocessor  │             ③ System Bus              │     Memory       │
│      (MP)        │◄─────────────────────────────────────►│   ② storage      │
│  ① processing    │                   │                   │  Flash (code)    │
└──────────────────┘                   │                   │  SRAM  (data)    │
                                       ▼                   └──────────────────┘
                             ┌───────────────────┐
                             │    Peripherals    │
                             │ ④ talk to the     │
                             │   outside world   │
                             └───────────────────┘
```

1. **Microprocessor (MP)** — the brain that executes instructions.
2. **Memory** — stores code (**Flash**) and runtime data (**RAM**).
3. **Bus** — the road/wiring connecting the components and defining *"who talks to whom, and how."*
4. **Peripherals** — the hardware blocks that interact with the outside world (`GPIO`, `UART`, `Timers`, `ADC`, etc.).

---

## Part 2: Microprocessor vs. Microcontroller

> [!NOTE]
> **Microprocessor vs. Microcontroller**:
> - A **Microprocessor (MP)** is the **CPU alone** (like in a laptop or PC), where memory and peripherals sit outside the chip.
> - A **Microcontroller (MCU)** integrates **CPU + Memory + Peripherals** all on a single chip.
> - The **STM32F401** is a **Microcontroller**, and the CPU core inside it is the **ARM Cortex-M4**.

---

## Part 3: Inside the Microprocessor

Inside the microprocessor, each internal block has a specific responsibility:

```
┌─────────────────────────────────────────────────────────────────────────┐
│                            Microprocessor                               │
│                                                                         │
│   Operand 1 ──┐                             ┌───────────────────────┐   │
│               ▼                             │ GPR — General Purpose │   │
│           ┌───────┐                         │       Registers       │   │
│           │  ALU  │─── result ─────────────►│  R0                   │   │
│           └───────┘                         │  R1                   │   │
│               ▲                             │  R2                   │   │
│   Operand 2 ──┘                             │  ...                  │   │
│                                             └───────────────────────┘   │
│                                                                         │
│   ┌─────────────────────────────────────────────────────────────────┐   │
│   │  CU — Control Unit (contains the Decoder)                       │   │
│   └─────────────────────────────────────────────────────────────────┘   │
│   ┌─────────────────────────────────┐  ┌────────────────────────────┐   │
│   │  PC — Program Counter           │  │  IR — Instruction Register │   │
│   │  (address of next instruction)  │  │  (holds current opcode)    │   │
│   └─────────────────────────────────┘  └────────────────────────────┘   │
│        * CU, IR, PC = private / hardware-managed registers              │
└─────────────────────────────────────────────────────────────────────────┘
```

| Block | Role |
|---|---|
| **ALU** (Arithmetic Logic Unit) | Takes 2 operands (`op1`, `op2`), performs an arithmetic/logic operation (`ADD`, `SUB`, `AND`, `OR`, …), and writes the result to a register. Often drawn in a `V` shape in schematics. |
| **GPR** (General Purpose Registers) | Registers directly available to the programmer / compiler to hold active working data. The **fastest storage** in the system. |
| **CU** (Control Unit) | Orchestrates the entire execution process. Contains the **Decoder circuit** that interprets each instruction. |
| **IR** (Instruction Register) | Holds the currently fetched instruction (`opcode` + `operands`). |
| **PC** (Program Counter) | Holds the memory address of the **next** instruction to fetch. Increments automatically after every fetch. |

---

## Part 4: General Purpose vs. Private Registers

Registers inside the CPU fall into two categories:

- **General Purpose Registers (GPRs)**: Accessible to the programmer and compiler (`R0`, `R1`, `R2`, …) for holding operands, intermediate values, and function arguments.
- **Private / Internal Registers**: Used directly by the CPU hardware rather than normal user arithmetic — for example, the **IR** and **CU** internal state.

> [!NOTE]
> On ARM Cortex-M4, `PC` (`R15`) is technically part of the register bank and can be read (and modified via branches), while `IR` and internal `CU` latches are strictly hidden from software.

---

## Part 5: The Instruction Execution Cycle

Every instruction goes through three sequential stages:

| Stage | What Happens |
|---|---|
| **1. Fetch** | Read the instruction from memory at the address held in **PC**, load it into **IR**, and increment **PC** to point to the next instruction. |
| **2. Decode** | The **Decoder** (inside the **CU**) reads the opcode from **IR** and determines what operation to perform and which registers/addresses are involved. |
| **3. Execute** | The **ALU** (or memory/branch unit) performs the operation, and the result is written back to a register or memory. |

```
  ┌─────────┐       ┌──────────┐       ┌───────────┐
  │  Fetch  │──────►│  Decode  │──────►│  Execute  │
  │ PC → IR │       │ CU reads │       │ ALU runs, │
  │ PC++    │       │  opcode  │       │ writes res│
  └─────────┘       └──────────┘       └───────────┘
       ▲                                     │
       └─────────────────────────────────────┘
               repeats forever while powered
```

> [!TIP]
> **Key Takeaway**: **Fetch → Decode → Execute** repeats endlessly for as long as the MCU is running.

---

## Pitfalls

| Pitfall | Fix |
|---|---|
| Calling the STM32F401 a "microprocessor" or calling Cortex-M4 a "microcontroller" | **Cortex-M4** is the CPU core (microprocessor); **STM32F401** is the microcontroller (MCU) integrating Cortex-M4 + Flash + SRAM + peripherals. |
| Thinking `PC` points to the instruction *currently executing* | After Fetch, `PC` is already incremented to the *next* instruction (and with a 3-stage pipeline on ARM, `PC` reads ahead — covered in Section 02). |
| Confusing `IR` with `GPR` | Software cannot read or write `IR` directly; it is strictly a private hardware register loaded during Fetch. |

---

## Summary

- An embedded system = **Microprocessor + Memory + Bus + Peripherals**.
- **MCU** integrates all four on one chip; **MP** is just the CPU core.
- Core CPU internals: **ALU** (compute), **GPR** (fast programmer storage), **CU/Decoder** (control), **IR** (current instruction), **PC** (next instruction address).
- Execution follows the infinite loop: **Fetch → Decode → Execute**.

---

## Check yourself

<details>
<summary>1. What is the difference between a Microprocessor and a Microcontroller, and where does STM32F401 fit?</summary>

A **microprocessor** is only the CPU core (memory and peripherals are external chips). A **microcontroller (MCU)** integrates the CPU core, memory (Flash + SRAM), and peripherals on a single silicon chip. The **STM32F401** is an MCU whose internal CPU core is the **ARM Cortex-M4**.

</details>

<details>
<summary>2. Which internal CPU block holds the fetched instruction, and which block figures out what it means?</summary>

The **Instruction Register (IR)** holds the fetched instruction (`opcode` + `operands`). The **Decoder** inside the **Control Unit (CU)** reads the opcode from `IR` and decodes what operation and registers are required.

</details>

<details>
<summary>3. Why are General Purpose Registers faster than SRAM?</summary>

GPRs sit directly inside the CPU core right next to the ALU (no bus transaction, no address decoding, single-cycle direct access), whereas SRAM must be accessed over the system bus.

</details>

---

## Interview questions

<details>
<summary>1. Walk through what happens inside a CPU from the moment an instruction is fetched until its result is stored.</summary>

1. **Fetch**: The CPU places the address in `PC` onto the bus, reads the instruction from Flash/memory into the `IR`, and increments `PC` to the next instruction.
2. **Decode**: The `Control Unit`'s decoder inspects the opcode in `IR`, identifies the operation and source/destination registers, and generates internal control signals.
3. **Execute**: The `ALU` takes the operands from the `GPR`s (or memory), computes the result, and writes it back to the destination register (or memory).

</details>

<details>
<summary>2. What is the difference between a Microprocessor-based system and a Microcontroller-based system in terms of cost, power, and use cases?</summary>

A **microcontroller (MCU)** puts CPU, Flash, SRAM, and peripherals on one chip — lower BOM cost, lower power consumption, smaller PCB footprint, deterministic real-time behavior, ideal for automotive ECUs, sensors, and motor control. A **microprocessor (MPU)** relies on external DRAM/Flash/peripherals — higher compute throughput and memory capacity, higher power and PCB complexity, ideal for Linux/infotainment/desktop systems.

</details>

<details>
<summary>3. What is the role of the Program Counter (PC), and when does it change non-sequentially?</summary>

`PC` holds the address of the next instruction to fetch. Normally it increments sequentially after each fetch. It changes non-sequentially during **branches/jumps**, **function calls/returns**, and **exceptions/interrupts** (which load a handler address from the vector table).

</details>

<details>
<summary>4. Why are registers divided into General Purpose Registers and Private/Special Registers?</summary>

**GPRs** give the compiler/programmer fast scratchpad storage for variables, pointers, and ALU operands. **Private/special registers** (`IR`, `CU` latches, status/control registers) manage CPU state and instruction sequencing; exposing them as normal data registers would corrupt execution flow.

</details>

---

## Related

- [Section 01 Index](README.md)
- [02 - Instruction Set, Opcode & Pipeline](02-Instruction-Set-Opcode-and-Pipeline.md)
- [03 - Bus & AMBA Architecture](03-Bus-and-AMBA-Architecture.md)
- [04 - Memory, Peripherals & Memory vs Port Map](04-Memory-Peripherals-and-Memory-vs-Port-Map.md)

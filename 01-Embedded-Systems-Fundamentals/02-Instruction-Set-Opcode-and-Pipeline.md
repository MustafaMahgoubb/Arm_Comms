---
tags: [embedded, embedded/fundamentals, isa, opcode, pipeline, risc]
aliases: [Instruction Set, Opcode, RISC vs CISC, Pipeline, Pipeline Hazards, Structural Hazard, Data Hazard, Control Hazard]
course: "01 - Embedded Systems Fundamentals"
source: "ARM_Cortex-M4_STM32_Notes.pdf — Part 1, Topics 3–4"
---

# Instruction Set, Opcode & Pipeline

> [!TIP]
> **TL;DR**: An **Instruction Set** is the CPU's dictionary of supported instructions, where each instruction consists of an **Opcode** (operation ID) and **Operands** (inputs/targets). A **Pipeline** overlaps Fetch, Decode, and Execute across consecutive instructions so ~1 instruction finishes per clock cycle — at the cost of three classic hazards: **Structural**, **Data**, and **Control**.

| Hazard Type | Cause | Classic Fix |
|---|---|---|
| **Structural** | Two pipeline stages need the same hardware/bus at the same time | Separate instruction & data buses (**Harvard architecture**) |
| **Data** | An instruction needs the output of a previous instruction not finished yet | Hardware **forwarding** or **stall** cycles |
| **Control** | A branch/jump changes `PC`, invalidating already-fetched instructions | **Flush** the pipeline (and mitigate with **branch speculation**) |

**Contents**
1. Instruction Set & Opcode
2. RISC vs. CISC
3. The 3-Stage Pipeline
4. Pipeline Hazards (Structural, Data, Control)

---

## Part 1: Instruction Set & Opcode

The **Instruction Set** (ISA) is the processor's *"dictionary"* — the complete set of commands the hardware understands.

Every machine instruction is split into two parts:
- **Opcode**: a binary number identifying *which operation* to perform.
- **Operands**: *what* to perform the operation on (registers, memory addresses, or immediate constants).

```
┌──────────────┬───────────────┬───────────────┐
│    Opcode    │   Operand 1   │   Operand 2   │
└──────────────┴───────────────┴───────────────┘
```

Example (illustrative encoding from the notes):

| Instruction | Opcode | Operand 1 | Operand 2 |
|---|---|---|---|
| `Load` | `0001` | `Address` | — |
| `Add` | `0011` | `Reg` | `Reg` |

### Key rules
- **Opcode width determines the maximum instruction set size**: if the opcode is $n$ bits wide, the processor can encode at most:

$$\text{Max instructions} = 2^n$$

  For example, a 4-bit opcode supports at most $2^4 = 16$ distinct instructions.
- The **Decoder circuit** inside the **Control Unit (CU)** is the hardware block that reads the opcode and decodes it into control signals.

---

## Part 2: RISC vs. CISC

> [!NOTE]
> **RISC vs. CISC**:
> - **ARM is RISC** (*Reduced Instruction Set Computer*): a smaller set of simple, mostly fixed-length instructions where most instructions complete in **1 clock cycle**. Arithmetic/logic instructions operate **only on registers** (load/store architecture — you must use `LDR` to bring data from memory into a register first, then compute, then `STR` back).
> - **x86 is CISC** (*Complex Instruction Set Computer*): many complex, variable-length instructions that can directly operate on memory operands.
> - RISC's simplicity is what makes the **pipeline** simple, fast, and low-power.

| Property | RISC (e.g., ARM Cortex-M4) | CISC (e.g., x86) |
|---|---|---|
| Instruction complexity | Simple, small set | Many complex instructions |
| Instruction length | Mostly fixed (16/32-bit Thumb-2) | Variable |
| Memory access | Load/Store only (`LDR`/`STR`) | Arithmetic instructions can access memory directly |
| Typical execution time | Mostly 1 cycle | Multi-cycle |
| Pipeline & power | Simpler, faster, lower power | More complex decode, higher power |

---

## Part 3: The 3-Stage Pipeline

### The problem without pipelining
If the CPU waits for instruction `I0` to finish all 3 stages (`Fetch → Decode → Execute`) before starting `I1`, each instruction takes **3 cycles**, and 2 out of the 3 hardware stages sit idle every cycle.

### How pipelining solves it
With a **3-stage pipeline**, each stage works on a *different* instruction simultaneously. While executing `I0`, the CPU is decoding `I1` and fetching `I2`:

```
         Cycle 1     Cycle 2     Cycle 3     Cycle 4     Cycle 5
       ┌───────────┬───────────┬───────────┬───────────┬───────────┐
  I0   │   Fetch   │  Decode   │  Execute  │           │           │
       ├───────────┼───────────┼───────────┼───────────┼───────────┤
  I1   │           │   Fetch   │  Decode   │  Execute  │           │
       ├───────────┼───────────┼───────────┼───────────┼───────────┤
  I2   │           │           │   Fetch   │  Decode   │  Execute  │
       └───────────┴───────────┴───────────┴───────────┴───────────┘
                                     ▲
              I2.Fetch and I0.Execute both need the bus at the same time!
```

- **Throughput**: Once the pipeline is full (from Cycle 3 onward), **~1 instruction completes every clock cycle** (instead of 1 every 3 cycles).
- **Latency**: A single instruction still takes 3 cycles from start to finish, but overall throughput triples.

> [!NOTE]
> The **ARM Cortex-M4** has a **3-stage pipeline** (`Fetch`, `Decode`, `Execute`) just like the diagram above, plus lightweight **branch speculation** to reduce the cycle penalty on branches.

---

## Part 4: Pipeline Hazards

Overlapping instructions introduces three classic problems called **hazards**:

| Hazard | What Goes Wrong | Solution |
|---|---|---|
| **Structural Hazard** (two stages need the same bus) | `Fetch` reads the next instruction from memory while `Execute` (e.g., `LDR`/`STR`) wants to read/write memory at the exact same cycle over the same bus (`memory ×2`). | **Harvard architecture**: separate bus for instructions (`I-bus`) and separate bus for data (`D-bus`). |
| **Data Hazard** (dependency between instructions) | An instruction's input is the output of a previous instruction that hasn't finished yet. Example: `ADD r3, r1, r2` immediately followed by `SUB r4, r3, #1`. | Hardware **forwarding** (bypassing the ALU output directly to the next instruction) or inserting a **stall** (bubble). |
| **Control Hazard** (branching) | Normal execution is sequential (`PC` increments). A `branch`/`jump` manually changes `PC`, so instructions already fetched after the branch are wrong. | **Flush** the pipeline and restart fetching from the new target address (wastes clock cycles). |

> [!IMPORTANT]
> **Clarification on the original notes**: The lecture notes explicitly listed two pipeline hazards and noted *"Sequential vs Branching"* beside the diagram — that third point is indeed the classic **Control Hazard**.

---

## Pitfalls

| Pitfall | Fix |
|---|---|
| Thinking pipelining makes a *single* instruction execute faster | Pipelining improves **throughput** (instructions/cycle), not single-instruction **latency**. |
| Ignoring branch penalties in tight embedded loops | Every taken branch causes a **pipeline flush** (control hazard). Unrolling tiny hot loops or letting the compiler optimize reduces flush overhead. |
| Assuming all instructions are 1 cycle on ARM | Most ALU instructions are 1 cycle, but memory loads/stores (`LDR`/`STR`) with wait states, divides, and taken branches take extra cycles. |

---

## Summary

- **Instruction** = `Opcode` + `Operands`. An $n$-bit opcode encodes at most $2^n$ operations.
- **ARM is RISC** (load/store, simple instructions, pipeline-friendly, low power).
- **3-stage pipeline** (`Fetch`, `Decode`, `Execute`) overlaps 3 instructions at once to achieve ~1 instruction/cycle throughput.
- Three hazards: **Structural** (shared bus → Harvard), **Data** (dependency → forwarding/stall), **Control** (branch → flush).

---

## Check yourself

<details>
<summary>1. If a CPU uses a 6-bit opcode field, what is the maximum number of distinct instructions it can support?</summary>

$2^6 = 64$ instructions.

</details>

<details>
<summary>2. In a 3-stage pipeline on a Von Neumann machine, why do Cycle 3's `I0.Execute` and `I2.Fetch` collide?</summary>

If `I0` is a memory access (`LDR`/`STR`), both `I0.Execute` (reading/writing data) and `I2.Fetch` (fetching the next instruction) need the single shared memory bus in the same clock cycle — a **Structural Hazard**.

</details>

<details>
<summary>3. Identify the hazard in this sequence: `ADD R3, R1, R2` followed immediately by `SUB R4, R3, #1`.</summary>

**Data Hazard** (Read-After-Write / RAW): `SUB` needs `R3` before `ADD` has finished writing it back. Solved by hardware forwarding or stalling.

</details>

---

## Interview questions

<details>
<summary>1. What is pipelining, and what are the three types of pipeline hazards?</summary>

**Pipelining** overlaps the execution stages (e.g., Fetch, Decode, Execute) of multiple instructions so the CPU completes ~1 instruction per cycle instead of waiting for each instruction to finish completely. The three hazards are:
1. **Structural hazard**: two stages compete for the same hardware resource (e.g., single memory bus) → solved by Harvard architecture (separate I-bus and D-bus).
2. **Data hazard**: an instruction depends on the result of a prior in-flight instruction → solved by forwarding or stalls.
3. **Control hazard**: a branch changes `PC`, invalidating already-fetched instructions → solved by flushing the pipeline (and mitigated with branch prediction/speculation).

</details>

<details>
<summary>2. Why is ARM (RISC) preferred over x86 (CISC) in microcontrollers?</summary>

RISC uses simple, regular instructions and a load/store architecture. That makes the decoder small, the pipeline straightforward, silicon area smaller, power consumption much lower, and interrupt latency more predictable — all critical in battery-powered and real-time embedded systems.

</details>

<details>
<summary>3. Does a 3-stage pipeline reduce the latency of a single instruction?</summary>

No. A single instruction still takes 3 clock cycles to pass through Fetch, Decode, and Execute. Pipelining increases **throughput** (instructions completed per second) by keeping all 3 stages busy simultaneously.

</details>

<details>
<summary>4. What happens to the pipeline when a conditional branch is taken on Cortex-M4?</summary>

The instructions that were speculatively fetched sequentially after the branch are no longer valid, so the pipeline is **flushed** and fetching restarts at the branch target address, costing extra clock cycles.

</details>

---

## Related

- [Section 01 Index](README.md)
- [01 - Big Picture & Microprocessor Internals](01-Big-Picture-and-Microprocessor-Internals.md)
- [03 - Bus & AMBA Architecture](03-Bus-and-AMBA-Architecture.md)
- [04 - Memory, Peripherals & Memory vs Port Map](04-Memory-Peripherals-and-Memory-vs-Port-Map.md)

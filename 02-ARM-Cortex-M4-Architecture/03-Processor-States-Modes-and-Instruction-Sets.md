---
tags: [embedded, arm, cortex-m4, modes, privilege, thumb-2, svc]
aliases: [Processor States, Thread Mode, Handler Mode, Privileged vs Unprivileged, Thumb-2]
course: "02 - ARM Cortex-M4 Architecture"
source: "ARM_Cortex-M4_STM32_Notes.pdf — Part 2, Topics 12, 13 (Instruction Set States)"
---

# Processor States, Modes & Instruction Sets

> [!TIP]
> **TL;DR**: Cortex-M4 has two **processor states** (**Thumb state** for normal execution, **Debug state** when halted) and two **operating modes** inside Thumb state: **Thread mode** (normal code, Privileged or Unprivileged, `MSP` or `PSP`) and **Handler mode** (ISRs/exceptions, always Privileged, always `MSP`). Cortex-M4 executes **Thumb-2 only** (16 + 32-bit mixed) — never ARM state — so `EPSR.T` must stay `1` and vector table addresses are always odd.

| Mode | When Active | Privilege | Stack Pointer |
|---|---|---|---|
| **Thread mode** | Normal sequential execution (`main`, functions, tasks) | Privileged **or** Unprivileged | `MSP` **or** `PSP` |
| **Handler mode** | Interrupts, system exceptions, faults | **Always Privileged** | **Always `MSP`** |

**Contents**
1. Processor States: Thumb State vs. Debug State
2. Operating Modes: Thread Mode vs. Handler Mode
3. Privilege Levels & Transitions (`SVC`)
4. ARM Instruction Set States (ARM vs. Thumb vs. Thumb-2)

---

## Part 1: Processor States — Thumb State vs. Debug State

The Cortex-M4 processor has **two states**:

```
┌──────────────────────────────────────────────┐
│         Thumb state (normal running)         │
│                                              │
│  ┌────────────────┐       ┌───────────────┐  │          ┌──────────────────────┐
│  │  Thread mode   │──exc─►│ Handler mode  │  │   Halt   │     Debug state      │
│  │  normal code   │       │ ISR / except. │  │─────────►│ core halted —        │
│  │ (priv/unpriv)  │◄─ret──│ (always priv) │  │◄─────────│ debugger can R/W     │
│  └────────────────┘       └───────────────┘  │   Run    │ anything             │
└──────────────────────────────────────────────┘          └──────────────────────┘
```

- **Thumb state**: normal execution (fetching and executing Thumb/Thumb-2 instructions). Contains two operating modes: **Thread** and **Handler**.
- **Debug state**: entered when the debugger issues a **Halt / Pause**. The core stops executing instructions, and the debugger can freely read or write any register or memory address. Issuing **Run** returns the core to **Thumb state**.

---

## Part 2: Operating Modes — Thread Mode vs. Handler Mode

| Aspect | Thread Mode | Handler Mode |
|---|---|---|
| **When** | Normal sequential execution (`main` and application functions) | When an interrupt, system interrupt, or exception/fault occurs |
| **Privilege** | Privileged **or** Unprivileged | **Always** Privileged |
| **Stack** | `MSP` **or** `PSP` | **Always** `MSP` |

---

## Part 3: Privilege Levels & Transitions

### Privileged vs. Unprivileged Access

| Aspect | Unprivileged Access | Privileged Access |
|---|---|---|
| **What it can access** | External peripheral registers (`GPIO`, `UART`, …) and normal memory/code | Everything Unprivileged can access **plus** core internal registers: `MPU`, `SysTick`, `NVIC`, `SCB`, `CONTROL` |
| **Who uses it** | Application code / RTOS tasks | The **OS / Kernel** (must be privileged to manage the entire system) |

### Transitioning Between Privilege Levels

```
              ┌───────────────────────┐     interrupt      ┌───────────────────────┐
  Reset ─────►│     Thread mode       │───────────────────►│     Handler mode      │
              │      Privileged       │◄───────────────────│      Privileged       │
              └───────────┬───────────┘       return       └───────────▲───────────┘
                          │                                            │
                  write CONTROL.nPRIV = 1                       interrupt / SVC
                          │                                            │
                          ▼                                            │
              ┌───────────────────────┐                                │
              │     Thread mode       │────────────────────────────────┘
              │     Unprivileged      │
              └───────────────────────┘
       unpriv → priv is IMPOSSIBLE directly; only a Handler can clear CONTROL.nPRIV
```

- After **Reset**, the MCU starts in **Thread mode + Privileged**.
- **Privileged → Unprivileged**: easy — software simply writes `1` to `CONTROL.nPRIV`.
- **Unprivileged → Privileged**: **impossible directly** (otherwise any untrusted code could escalate its own privileges!). Software must trigger an exception/interrupt — typically via the **`SVC` (Supervisor Call)** instruction — which enters **Handler mode (Privileged)**, where the OS handler can inspect the request and modify `CONTROL`.

> [!TIP]
> **Key Takeaway**: In an RTOS-based system, the **OS kernel** runs in **Handler mode (Privileged)** while **application tasks/functions** run in **Thread mode (Unprivileged)**. Whenever an application needs a privileged operation, it requests it from the OS using **`SVC`**.

---

## Part 4: Instruction Set States (ARM vs. Thumb vs. Thumb-2)

Recall that `Instruction = Opcode + Operands`. Across the ARM ecosystem, there are three instruction set encodings:

```
┌───────────────────────────────────────────────────────────┐
│  ARM (A32) — 32-bit, powerful (Cortex-A / R only)         │
│  ┌─────────────────────────────────────────────────────┐  │
│  │  Thumb-2 — 16 + 32-bit mixed (what Cortex-M4 runs)  │  │
│  │  ┌───────────────────────────────────────────────┐  │  │
│  │  │  Thumb — 16-bit only, compact                 │  │  │
│  │  └───────────────────────────────────────────────┘  │  │
│  └─────────────────────────────────────────────────────┘  │
└───────────────────────────────────────────────────────────┘
```

| State | Instruction Size | Notes |
|---|---|---|
| **ARM state** | `32-bit` | Powerful, every instruction is 4 bytes — larger code footprint |
| **Thumb-2** | `16-bit + 32-bit` | Thumb + a subset of ARM — combines compact code density with 32-bit power ← **Cortex-M4** |
| **Thumb** | `16-bit` | Compact code, but too limited on its own |

> [!IMPORTANT]
> **Correction on original notes**: **Cortex-M does NOT support ARM state at all** — it executes **Thumb / Thumb-2 exclusively**. That is why the **`T` bit in `EPSR`** must always stay `1` (attempting to switch to ARM state immediately triggers a **`HardFault`**), and why every function/handler address in the **Vector Table** is **odd** (bit 0 = `1` signals Thumb state).

---

## Pitfalls

| Pitfall | Fix |
|---|---|
| Trying to clear `CONTROL.nPRIV` directly from unprivileged Thread mode | Writes to `CONTROL` from unprivileged mode are silently ignored; use **`SVC`** to enter Handler mode and let the OS change privilege. |
| Jumping to an even function address (bit 0 = `0`) via a manually constructed function pointer or vector table entry | Bit 0 = `0` tells the CPU to switch to ARM state, which Cortex-M4 does not support — causing an immediate **`HardFault`**. |
| Thinking Cortex-M4 switches between ARM and Thumb states dynamically | Only Cortex-A/R support ARM state; Cortex-M4 is strictly **Thumb / Thumb-2**. |

---

## Summary

- **Two Processor States**: **Thumb state** (normal execution) and **Debug state** (halted for debugger R/W).
- **Two Modes** (inside Thumb state): **Thread mode** (normal code; Priv/Unpriv; `MSP`/`PSP`) and **Handler mode** (ISRs/exceptions; always Privileged; always `MSP`).
- **Privilege**: Reset starts Privileged; dropping to Unprivileged is a single write (`CONTROL.nPRIV = 1`), but regaining Privilege requires an exception (`SVC` → Handler mode).
- **ISA**: Cortex-M4 runs **Thumb-2** (16 + 32-bit mixed) exclusively; `EPSR.T` must remain `1` (odd vector addresses) or `HardFault`.

---

## Check yourself

<details>
<summary>1. After a hardware reset, what state, mode, privilege level, and stack pointer does the Cortex-M4 start in?</summary>

**Thumb state**, **Thread mode**, **Privileged**, using **`MSP`**.

</details>

<details>
<summary>2. Why can't unprivileged code clear `CONTROL.nPRIV` back to `0`?</summary>

If unprivileged code could promote itself directly, hardware privilege isolation would be meaningless. Escalation is only permitted via a controlled exception (such as **`SVC`**) that enters **Handler mode** (always Privileged), where trusted OS code decides whether to grant the request.

</details>

<details>
<summary>3. Why are all handler addresses stored in the Cortex-M4 Vector Table odd numbers (e.g., `0x0800_0195`)?</summary>

Because Cortex-M4 only supports **Thumb/Thumb-2** execution. Bit 0 of a branch/vector target address loads into `EPSR.T`: bit 0 = `1` keeps the core in Thumb state, whereas bit 0 = `0` attempts to enter ARM state and triggers a **`HardFault`**.

</details>

---

## Interview questions

<details>
<summary>1. Explain the difference between Thread mode and Handler mode in ARM Cortex-M4.</summary>

**Thread mode** executes normal application code (`main`, RTOS tasks), can be either Privileged or Unprivileged, and can use either `MSP` or `PSP`. **Handler mode** executes interrupts and system exceptions, is **always Privileged**, and **always uses `MSP`**.

</details>

<details>
<summary>2. How does an unprivileged RTOS task request a privileged operation (like configuring a system timer or yielding)?</summary>

The task executes the **`SVC` (Supervisor Call)** instruction. This triggers a synchronous exception that transitions the core into **Handler mode (Privileged)**, where the OS's `SVC_Handler` validates the request and performs the privileged action before returning to unprivileged Thread mode.

</details>

<details>
<summary>3. Why did ARM create Thumb-2 for Cortex-M instead of using pure ARM (32-bit) or pure Thumb (16-bit)?</summary>

Pure **ARM** (32-bit) delivers high performance but consumes too much Flash memory for cost-sensitive MCUs. Pure **Thumb** (16-bit) saves Flash but lacks powerful instructions (often needing multiple instructions per operation). **Thumb-2** mixes 16-bit and 32-bit instructions in the same stream, achieving near-Thumb code density with near-ARM performance — without mode-switching overhead.

</details>

<details>
<summary>4. What happens if you cast an even Flash address to a function pointer and call it on Cortex-M4?</summary>

The branch loads bit 0 (`0`) into `EPSR.T`, attempting to enter ARM state. Because Cortex-M4 only implements Thumb/Thumb-2, this raises a **UsageFault (`INVSTATE`)**, which escalates to a **`HardFault`** if UsageFault is not enabled.

</details>

---

## Related

- [Section 02 Index](README.md)
- [01 - ARM History, Profiles & Cortex-M4 Internals](01-ARM-History-Profiles-and-Cortex-M4-Internals.md)
- [02 - ARM Memory Map, Alignment & Endianness](02-ARM-Memory-Map-Alignment-and-Endianness.md)
- [04 - Register Bank, Stack & Special Registers](04-Register-Bank-Stack-and-Special-Registers.md)

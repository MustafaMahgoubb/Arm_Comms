---
tags: [embedded, embedded/arm, cortex-m, exceptions, faults, rtos, pendsv, svcall, systick]
aliases: [Cortex-M Exceptions, HardFault, MemManage, BusFault, UsageFault, SVCall, PendSV, SysTick]
course: "07 - Automotive Networks, ADC & Exceptions"
source: "Embedded Systems · OS & FreeRTOS & ARM Study Guide — Part 5, Topic 8"
---

# ARM Cortex-M Exceptions

> [!TIP]
> **TL;DR**: On ARM Cortex-M, **Exceptions** originate *inside* the processor core (faults, `SysTick`, `SVCall`, `PendSV`), whereas **Interrupts (IRQs)** come from *external* peripherals (`UART`, `DMA`, `WDT`). System faults (`MemManage`, `BusFault`, `UsageFault`) escalate to the fixed-priority **`HardFault`** if unhandled, while RTOSes rely on the OS trio: **`SVCall`** (synchronous OS service request), **`PendSV`** (lowest-priority context switch), and **`SysTick`** (periodic OS tick).

| Mask Register | What It Blocks |
|---|---|
| **`PRIMASK`** | Disables all configurable-priority exceptions & IRQs (keeps `Reset`, `NMI`, `HardFault`) |
| **`FAULTMASK`** | Disables all exceptions & faults **except `NMI`** (even masks `HardFault`) |
| **`BASEPRI`** | Blocks all interrupts/exceptions with priority **`≥ N`** (numerically lower-urgency); lets higher-priority IRQs run |

**Contents**
1. Exceptions vs. Interrupts
2. Complete Cortex-M System Exceptions Table
3. Fault Exceptions & Escalation
4. The RTOS Trio: `SVCall`, `PendSV` & `SysTick`
5. Exception Mask Registers

---

## Part 1: Exceptions vs. Interrupts

```
  ┌─────────────────────────────────────────────────────────────────────────┐
  │                         ARM Cortex-M Core                               │
  │                                                                         │
  │   Core Exceptions (internal)                 Peripheral Interrupts      │
  │   ┌──────────────────────────┐               ┌───────────────────────┐  │
  │   │  Reset · NMI · HardFault │               │  UART · DMA · WDT ·   │  │
  │   │  MemManage · BusFault    │               │  Timers · CAN · ADC   │  │
  │   │  UsageFault              │               │  (External IRQs)      │  │
  │   │  SVCall · PendSV · SysTick               └───────────────────────┘  │
  │   └──────────────────────────┘                                          │
  │                                                                         │
  │   Masks: PRIMASK (all IRQ) · FAULTMASK (all but NMI) · BASEPRI (≥ N)    │
  └─────────────────────────────────────────────────────────────────────────┘
```

- **Interrupts (IRQs)**: Requests originating **outside the CPU core** — peripherals such as `UART`, `DMA`, and `WDT`.
- **Exceptions**: Events originating **inside the processor core** — `SysTick`, `MPU` violations, core faults, and supervisor calls.

---

## Part 2: Complete Cortex-M System Exceptions Table

| Exception | Cause / Role |
|---|---|
| **Reset** | Entry point where the processor begins execution (triggered by hardware or software reset). |
| **NMI** | **Non-Maskable Interrupt** — highest-priority interrupt after Reset; **cannot be disabled** by software. |
| **HardFault** | Catch-all fault for any unhandled/escalated fault, corrupted stack, or illegal instruction. Has **fixed priority** and **cannot be disabled**. |
| **MemManage** *(Mem Fault)* | Accessing non-existent/illegal memory or violating an **MPU** (Memory Protection Unit) rule. |
| **BusFault** | Negative/error response on the system bus (invalid address, unaligned/faulty bus access, etc.). |
| **UsageFault** | Illegal/undefined instruction, **divide by zero**, or other improper CPU usage. |
| **SVCall** | **Supervisor Call** — used by an OS for syscalls (`OS_pend`, `OS_delay`, `OS_xCreate`, `OS_Start`) to enter **privileged mode** and invoke the scheduler. |
| **PendSV** | **Pendable Supervisor Call** — configured at the **lowest priority** to perform safe **context switching**. |
| **SysTick** | Dedicated 24-bit core timer generating the periodic **OS tick**. |

---

## Part 3: Fault Exceptions & Escalation

- `MemManage`, `BusFault`, and `UsageFault` are **configurable faults**. If a configurable fault is disabled or another fault occurs while already inside a fault handler, Cortex-M automatically **escalates** it to **`HardFault`**.
- Because **`HardFault`** has fixed negative priority (`-1`) and cannot be disabled, it guarantees that severe errors (corrupted stacks, illegal opcodes, bus errors) are always trapped rather than silently executing garbage.

---

## Part 4: The RTOS Trio — `SVCall`, `PendSV` & `SysTick`

> [!TIP]
> **Key Takeaway**:
> - **`SVCall`** = **Synchronous** request for an OS service (transitions into privileged mode for `OS_pend`, `OS_delay`, `OS_xCreate`, `OS_Start`).
> - **`PendSV`** = **Task context switching** (set to the **lowest** interrupt priority so it never preempts time-critical hardware ISRs).
> - **`SysTick`** = Periodic **OS tick** timer driving time-slicing and delays.

---

## Part 5: Exception Mask Registers

Cortex-M provides three core registers to mask exceptions cleanly without touching individual peripheral NVIC enables:

| Register | Effect | Typical Use |
|---|---|---|
| **`PRIMASK`** | Blocks **all** configurable interrupts and exceptions (`CPSID i`). | Short bare-metal critical sections. |
| **`FAULTMASK`** | Blocks **all** interrupts and faults **except `NMI`** (`CPSID f`). | Severe fault recovery routines. |
| **`BASEPRI`** | Blocks only interrupts with priority **number `≥ N`** (equal or lower urgency); higher-priority interrupts still fire. | RTOS critical sections (e.g., FreeRTOS `configMAX_SYSCALL_INTERRUPT_PRIORITY`), keeping ultra-fast real-time ISRs unblocked. |

---

## Pitfalls

| Pitfall | Fix |
|---|---|
| Giving `PendSV` a high priority in an RTOS | Always set `PendSV` to the **lowest** priority so context switches wait until all active hardware ISRs finish. |
| Leaving `MemManage`, `BusFault`, and `UsageFault` disabled | While disabled, all of them escalate into `HardFault`, making root-cause debugging harder. Enable them during development to isolate exact fault classes immediately. |
| Using `PRIMASK` for long RTOS critical sections | `PRIMASK` blocks *every* peripheral IRQ; prefer **`BASEPRI`** so high-priority hardware ISRs stay responsive while OS-managed IRQs are masked. |
| Assuming `HardFault` or `NMI` can be masked with `PRIMASK` | `PRIMASK` only masks configurable-priority exceptions; `Reset`, `NMI`, and `HardFault` always have fixed negative priorities. |

---

## Summary

- **Exceptions** come from inside the Cortex-M core (`Reset`, `NMI`, faults, `SVCall`, `PendSV`, `SysTick`); **Interrupts** come from external peripherals (`UART`, `DMA`, `WDT`).
- **Faults**: `MemManage` (MPU/memory), `BusFault` (bus error response), `UsageFault` (illegal instruction, divide-by-zero), and **`HardFault`** (fixed priority, un-disableable catch-all).
- **OS Trio**: **`SVCall`** (synchronous OS service call into privileged mode), **`PendSV`** (lowest-priority context switch), **`SysTick`** (OS tick).
- **Masks**: **`PRIMASK`** (all configurable IRQs), **`FAULTMASK`** (all except `NMI`), **`BASEPRI`** (blocks priority `≥ N`).

---

## Check yourself

<details>
<summary>1. What is the difference between a Cortex-M Exception and an Interrupt?</summary>

An **Exception** is generated **inside the CPU core** (such as `Reset`, `NMI`, `HardFault`, `MemManage`, `BusFault`, `UsageFault`, `SVCall`, `PendSV`, `SysTick`). An **Interrupt (IRQ)** is a hardware request generated **outside the core** by peripherals like `UART`, `DMA`, or `WDT`.

</details>

<details>
<summary>2. Which fault exception triggers on a divide-by-zero or undefined instruction?</summary>

**`UsageFault`** (which escalates to **`HardFault`** if `UsageFault` is not enabled).

</details>

<details>
<summary>3. How do PRIMASK, FAULTMASK, and BASEPRI differ?</summary>

- **`PRIMASK`** disables all configurable-priority IRQs/exceptions (keeping `Reset`, `NMI`, `HardFault`).
- **`FAULTMASK`** disables all exceptions and faults **except `NMI`**.
- **`BASEPRI`** selectively masks only exceptions with priority number **`≥ N`**, allowing higher-urgency interrupts to continue firing.

</details>

---

## Interview questions

<details>
<summary>1. Explain the roles of SVCall, PendSV, and SysTick in an ARM Cortex-M RTOS.</summary>

- **`SVCall` (Supervisor Call)**: Triggered synchronously by the `SVC` instruction when an unprivileged task calls an OS API (`OS_Start`, `OS_delay`, `OS_pend`, `OS_xCreate`), cleanly switching the CPU into privileged Handler mode to execute kernel code.
- **`PendSV` (Pendable SV)**: Configured at the **lowest interrupt priority** and pended whenever a reschedule is needed, ensuring the actual **context switch** happens only after all higher-priority hardware ISRs have completed.
- **`SysTick`**: Dedicated core timer that generates the periodic **OS tick** for time-slicing and software delays.

</details>

<details>
<summary>2. Compare HardFault, MemManage, BusFault, and UsageFault.</summary>

- **`MemManage`**: Triggered by MPU permission violations or illegal memory region accesses.
- **`BusFault`**: Triggered by an error response on the system bus (bad peripheral/memory address, unaligned bus fault).
- **`UsageFault`**: Triggered by execution errors such as undefined instructions or divide-by-zero.
- **`HardFault`**: Fixed-priority, un-disableable catch-all fault triggered by corrupted stacks, severe system errors, or any configurable fault (`MemManage`/`BusFault`/`UsageFault`) that is disabled or occurs while handling another fault.

</details>

<details>
<summary>3. Why do RTOSes prefer BASEPRI over PRIMASK for critical sections on Cortex-M4?</summary>

`PRIMASK` globally disables *all* configurable interrupts, adding latency to ultra-high-priority real-time peripherals (e.g., motor control PWM). **`BASEPRI`** masks only interrupts with priority **`≥ N`** (those allowed to call OS APIs), leaving higher-priority hardware interrupts completely unblocked with zero jitter.

</details>

<details>
<summary>4. What happens if a MemManage fault occurs when MemManage is disabled?</summary>

It immediately **escalates to `HardFault`**, because `HardFault` cannot be disabled and acts as the fallback handler for all unhandled configurable faults.

</details>

---

## Related

- [Section 07 Index](README.md)
- [05 - ADC (Analog-to-Digital Converter)](05-ADC-Analog-to-Digital-Converter.md)
- [06 - Interrupts, NVIC & SysTick Timer](../05-Cortex-M-GPIO-Memory-Startup-and-Interrupts/06-Interrupts-NVIC-and-SysTick-Timer.md)
- [02 - Infineon TriCore (AURIX)](../08-FlexRay-and-Infineon-TriCore/02-Infineon-TriCore-AURIX.md)

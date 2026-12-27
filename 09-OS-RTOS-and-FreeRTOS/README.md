---
tags: [embedded, embedded/os, rtos, freertos, moc]
aliases: [Section 9, OS, RTOS, FreeRTOS, Embedded OS]
course: "09 - OS, RTOS & FreeRTOS"
source: "Embedded Systems · OS & FreeRTOS & ARM Study Guide — Part 1 (Topics 1–14)"
---

# 09 · OS, RTOS & FreeRTOS

How an embedded Operating System turns a single CPU core into a deterministic multi-tasking platform: from Bare Metal vs. RTOS and private task stacks/TCBs, through Cortex-M context switching (`SysTick`, `SVCall`, `PendSV`), task states, scheduling policies, priority inversion, re-entrancy, IPC primitives (Semaphore, Mutex, Mailbox, Queue), deadlock, tick/CPU load budgeting, OS file architecture, building a MicroC/OS-style kernel from scratch, and mapping every concept directly onto FreeRTOS.

[← Home](../README.md)

## Notes

| # | Note | In one line |
|---|---|---|
| 01 | [Bare Metal vs. OS & System Types](01-Bare-Metal-vs-OS-and-System-Types.md) | Why we need an OS, 4 core OS roles, Foreground/Background vs. Multi-Tasking, critical sections |
| 02 | [Tasks, Stacks, TCB & Context Switching](02-Tasks-Stacks-TCB-and-Context-Switching.md) | Private task stacks (static vs. dynamic), TCB fields, Cortex-M hardware/software context switch (PSP vs. MSP) |
| 03 | [Task States, Scheduler, Kernel & Preemption](03-Task-States-Scheduler-Kernel-and-Preemption.md) | 5 task states, Priority vs. Round-Robin scheduler, Kernel services, Idle task, Preemptive vs. Cooperative |
| 04 | [Priority Inversion, Shared Resources & Re-entrancy](04-Priority-Inversion-Shared-Resources-and-Reentrancy.md) | Priority inversion, Priority Inheritance vs. Priority Ceiling, re-entrant vs. non-re-entrant functions, 4 protection methods |
| 05 | [IPC: Semaphore, Mutex, Mailbox, Queue & Deadlock](05-IPC-Semaphore-Mutex-Mailbox-Queue-and-Deadlock.md) | Binary/counting semaphores, Mutex vs. Semaphore, ISR-to-Task signaling, Mailbox vs. Queue, Deadlock & Coffman conditions |
| 06 | [Tick Time, CPU Load, RTOS Classes & OS Architecture](06-Tick-Time-CPU-Load-RTOS-Classes-and-OS-Architecture.md) | Tick period, CPU load formulas, Hard/Firm/Soft RTOS, Rate Monotonic bound, Core/Cfg/Porting file layers |
| 07 | [Building a Simple OS & FreeRTOS Practical Map](07-Building-a-Simple-OS-and-FreeRTOS-Practical-Map.md) | Custom TCB & stack sizing, MicroC/OS tables & O(1) bitmap/CLZ lookup, starvation, FreeRTOS API map, `heap_1..5`, `SysTick`/`SVCall`/`PendSV` |

**Suggested order:** 01 → 02 → 03 → 04 → 05 → 06 → 07. Each note builds on the mechanics of the previous one.

## PDF topics → notes

<details>
<summary>Which PDF topic is covered where</summary>

| PDF Topic (Part 1) | Note |
|---|---|
| 1. Why Do We Need an OS? (Bare Metal vs. OS) | [01 - Bare Metal vs. OS & System Types](01-Bare-Metal-vs-OS-and-System-Types.md) |
| 2. System Types: Foreground/Background & Multi-Tasking | [01 - Bare Metal vs. OS & System Types](01-Bare-Metal-vs-OS-and-System-Types.md) |
| 3. The Task & Its Stack | [02 - Tasks, Stacks, TCB & Context Switching](02-Tasks-Stacks-TCB-and-Context-Switching.md) |
| 4. Context Switching & The TCB (Heart of the OS) | [02 - Tasks, Stacks, TCB & Context Switching](02-Tasks-Stacks-TCB-and-Context-Switching.md) |
| 5. Task States, Scheduler, Kernel & Idle Task | [03 - Task States, Scheduler, Kernel & Preemption](03-Task-States-Scheduler-Kernel-and-Preemption.md) |
| 6. OS Types: Non-preemptive vs. Preemptive (& Schedule Types) | [03 - Task States, Scheduler, Kernel & Preemption](03-Task-States-Scheduler-Kernel-and-Preemption.md) |
| 7. Priority Inversion & Its Solutions | [04 - Priority Inversion, Shared Resources & Re-entrancy](04-Priority-Inversion-Shared-Resources-and-Reentrancy.md) |
| 8. Shared Resources & Re-entrancy | [04 - Priority Inversion, Shared Resources & Re-entrancy](04-Priority-Inversion-Shared-Resources-and-Reentrancy.md) |
| 9. Semaphore, Mutex, Mailbox & Queue | [05 - IPC: Semaphore, Mutex, Mailbox, Queue & Deadlock](05-IPC-Semaphore-Mutex-Mailbox-Queue-and-Deadlock.md) |
| 10. Deadlock | [05 - IPC: Semaphore, Mutex, Mailbox, Queue & Deadlock](05-IPC-Semaphore-Mutex-Mailbox-Queue-and-Deadlock.md) |
| 11. Tick Time, CPU Load & RTOS Classes | [06 - Tick Time, CPU Load, RTOS Classes & OS Architecture](06-Tick-Time-CPU-Load-RTOS-Classes-and-OS-Architecture.md) |
| 12. OS File Architecture: Core / Cfg / Porting | [06 - Tick Time, CPU Load, RTOS Classes & OS Architecture](06-Tick-Time-CPU-Load-RTOS-Classes-and-OS-Architecture.md) |
| 13. How to Build a Simple OS: TCB, Task Creation, Stack & Data Structures | [07 - Building a Simple OS & FreeRTOS Practical Map](07-Building-a-Simple-OS-and-FreeRTOS-Practical-Map.md) |
| 14. FreeRTOS — The Practical Map | [07 - Building a Simple OS & FreeRTOS Practical Map](07-Building-a-Simple-OS-and-FreeRTOS-Practical-Map.md) |

</details>

## RTOS architecture & task lifecycle

```
  ┌──────────────────────────────────────────────────────────────────────┐
  │                       OS Layered Architecture                        │
  │  ┌──────────┐  ┌──────────┐  ┌──────────┐       ┌────────────────┐   │
  │  │  Task 1  │  │  Task 2  │  │  Task N  │       │   Cfg Files    │   │
  │  │ (PSP #1) │  │ (PSP #2) │  │ (PSP #N) │       │FreeRTOSConfig.h│   │
  │  └────┬─────┘  └────┬─────┘  └────┬─────┘       └───────┬────────┘   │
  │       └─────────────┴──────┬──────┘                     │            │
  │                            ▼                            ▼            │
  │  ┌───────────────────────────────────────────────────────────────┐   │
  │  │   Core Kernel (target-independent): Scheduler · TCBs · IPC    │   │
  │  ├───────────────────────────────────────────────────────────────┤   │
  │  │   Porting Layer (CPU/compiler): SysTick · SVCall · PendSV     │   │
  │  └──────────────────────────────┬────────────────────────────────┘   │
  │                                 ▼                                    │
  │                        Hardware (Cortex-M / MSP)                     │
  └──────────────────────────────────────────────────────────────────────┘

                         create                 scheduler
  ┌──────────────┐ ───────────────► ┌───────┐ ─────────────► ┌─────────┐
  │ Stop/Dormant │                  │ Ready │                │ Running │
  └──────────────┘ ◄─────────────── └───────┘ ◄───────────── └────┬────┘
                        cancel         ▲      preempt / slice     │
                                       │                          │
                          timeout /    │   ┌─────────┐  OS_delay()│
                          OS_Post()    └───┤ Waiting │◄─OS_Pend()─┘
                                           │(Blocked)│
                                           └─────────┘
```

## Quick revision

<details>
<summary>The whole section on one screen</summary>

- **Why an OS**: Sits between Applications and Drivers to **(1)** organize multiple tasks on one CPU, **(2)** handle shared resources safely, **(3)** provide ready-made services (delays, queues, timers, memory), and **(4)** enable team modularity.
- **Foreground/Background (Bare Metal)** runs returning *Runnables* inside `while(1)` (one shared stack, interrupted by ISRs); **Multi-Tasking (RTOS)** runs non-returning `while(1)` *Tasks*, each with a **private stack** and a **TCB** switched by the kernel.
- **Critical sections** must **save and restore the previous interrupt state** on exit — never blindly re-enable interrupts — to remain safe when nested.
- **Cortex-M Context Switch**: Hardware automatically stacks `R0–R3, R12, LR, PC, xPSR` onto the task's `PSP`; OS software pushes `R4–R11`, saves `PSP` into the current `TCB`, loads the next task's `PSP`, pops `R4–R11`, and returns from exception (`MSP` is used by OS/ISRs).
- **Task states**: `Stop/Dormant`, `Ready`, `Running` (1 per core), `Waiting/Blocked`, plus `ISR`. The **Idle Task** has the lowest priority and is always `Ready` (used for CPU load counting, sleep/low-power mode, or doing nothing).
- **Preemptive vs. Cooperative**: Cooperative tasks only yield on `OS_delay()`/`OS_Pend()`; Preemptive kernels switch immediately when a higher-priority task becomes `Ready`. Round-Robin time-slices tasks of **equal** highest priority.
- **Priority Inversion**: High-priority `TH` blocks on a resource held by low-priority `TL`, while unrelated medium-priority `TM` preempts `TL`. Fixed by **Priority Inheritance** (`TL` temporarily inherits `TH`'s priority) or **Priority Ceiling** (resource raises holder to the highest priority of any task that can use it).
- **Re-entrancy**: A function using only local (stack) variables is **re-entrant**; using globals/shared hardware makes it **non-re-entrant** and requires protection (Disable IRQ, Test-and-Set, Disable Scheduler, or Semaphore/Mutex).
- **Mutex vs. Semaphore**: **Mutex** has ownership, supports priority inheritance, and cannot be used in ISRs (for mutual exclusion). **Binary/Counting Semaphore** has no ownership, no priority inheritance, and **can** be posted from an ISR (`xSemaphoreGiveFromISR`) for ISR→Task signaling. **Mailbox** shares 1 variable; **Queue** shares a FIFO buffer.
- **Deadlock** requires all 4 **Coffman conditions** (Mutual Exclusion, Hold & Wait, No Preemption, Circular Wait). Break it by acquiring resources in a **fixed global order** (releasing in reverse), using **timeouts**, or (last resort) a **watchdog reset**.
- **Tick & CPU Load**: Tick is the periodic OS timer interrupt (e.g. 1 ms). `CPU_load = (Tick − Idle_ticks) / Tick`. **Hard RTOS** forbids deadline misses; **Firm** discards late results; **Soft** degrades quality. Rate Monotonic bound: $U = \sum C_i / T_i \le n(2^{1/n}-1) \approx 69\%$.
- **OS Files**: **Core** (target-independent), **Cfg** (`FreeRTOSConfig.h`, mandatory `#error` vs. optional default), **Porting** (CPU/compiler assembly; exclude unused targets from build).
- **MicroC/OS-style Kernel**: Static `TCB_Table[64]`, `Free_List`, `TCB_Priority_Table[64]`, and $O(1)$ highest-priority lookup via `ReadyGRP` + `GRP[8]` + 256-entry `LookupTable` (or ARM `CLZ`).
- **FreeRTOS on Cortex-M**: Uses `SysTick` (tick counter + pend switch), `SVCall` (start first task / syscalls), and **`PendSV` at lowest priority** so context switches happen only after all hardware ISRs finish. Heap schemes: `heap_1`..`heap_5` (`heap_4` coalesces free blocks).

</details>

---
tags: [embedded, embedded/os, rtos, task-states, scheduler, kernel, idle-task, preemption, round-robin]
aliases: [Task States, Scheduler, Kernel, Idle Task, Preemptive vs Cooperative, Round-Robin]
course: "09 - OS, RTOS & FreeRTOS"
source: "Embedded Systems · OS & FreeRTOS & ARM Study Guide — Part 1, Topics 5–6"
---

# Task States, Scheduler, Kernel & Preemption

> [!TIP]
> **TL;DR**: Every task moves through five states—**Stop/Dormant**, **Ready**, **Running** (one per core), **Waiting (Blocked)**, and **ISR**. The **Scheduler** (inside the **Kernel**) picks which `Ready` task runs next using **Priority** and/or **Time Slicing (Round-Robin)**, while the lowest-priority **Idle Task** guarantees the CPU always has a `Ready` task. In a **Non-preemptive (Cooperative)** OS, a running task keeps the CPU until it voluntarily yields; in a **Preemptive** OS, a newly `Ready` higher-priority task interrupts it immediately.

**Contents**
1. Task States & State Transitions
2. The Scheduler & Kernel Architecture
3. The Idle Task
4. Non-Preemptive (Cooperative) vs. Preemptive Scheduling
5. Scheduling Policies: Preemptive, Cooperative & Round-Robin

---

## Part 1: Task States & State Transitions

At any moment, a task exists in one of **5 states**:

```
                                                          interrupt
                        create                 scheduler      │
  ┌──────────────┐ ───────────────► ┌───────┐ ─────────────► ┌┴────────┐     ┌─────┐
  │ Stop/Dormant │                  │ Ready │                │ Running │────►│ ISR │
  │  (no TCB)    │ ◄─────────────── │(TCB)  │ ◄───────────── │(1/core) │◄────│     │
  └──────────────┘      cancel      └───▲───┘ preempt/slice  └────┬────┘     └─────┘
                                        │                         │
                           timeout /    │   ┌───────────┐         │ OS_delay()
                           OS_Post()    └───┤  Waiting  │◄────────┘ OS_Pend()
                                            │ (Blocked) │
                                            └───────────┘
```

| State | Meaning |
|---|---|
| **Running** | Currently executing on the CPU — strictly **one task per core**. |
| **Ready** | Able to run (has a valid **TCB**), waiting for the scheduler to give it the CPU. |
| **Waiting (Blocked)** | Waiting for a **resource** (`Pending` via `OS_Pend()`) or **time** (`Delay` via `OS_delay(20)`). Moves back to `Ready` when the time expires (`timeout`) or another task/ISR calls `OS_Post()`. |
| **ISR** | Handling a hardware or OS interrupt — either an OS-internal ISR (such as `SysTick` / `SVC`) or a regular peripheral ISR. |
| **Stop / Dormant** | The OS knows nothing about this task (**no TCB**). A task transitions here when cancelled via `OS_Cancel_Task()`. |

---

## Part 2: The Scheduler & Kernel Architecture

### The Scheduler

The **Scheduler** decides which `Ready` task transitions to `Running`. It relies on two primary criteria:

| Policy | Idea | OS Type |
|---|---|---|
| **1. Priority** | Always run the **highest-priority** `Ready` task. | Priority-based OS |
| **2. Time slicing** | Distribute CPU time equally (each task gets a fixed **time slice**). | Time-based OS (Round-Robin) |

### The Kernel (Core)

The **Kernel** is the core engine of the OS and comprises three pillars:

- **Scheduler**: Part of the kernel that selects the next `Ready` task.
- **Context Switching (`CXK`)**: Performs the actual state transition between tasks.
- **Services**: Manages hardware/OS facilities (timers, memory, IPC, delays, etc.).

---

## Part 3: The Idle Task

The **Idle Task** runs whenever there are **no other `Ready` or `Running` tasks** (i.e., when the CPU is free). It typically performs one of three roles:

1. **Counter**: Increments a counter so the system can measure **CPU load**.
2. **Low-power mode**: Puts the MCU into `sleep` (e.g., `WFI` on ARM) to save energy until the next interrupt.
3. **Nothing**: Spins in an empty loop.

> [!TIP]
> **Key Takeaway**: The **Idle Task** must **always remain `Ready`** (at the **lowest priority** in the entire system) so the scheduler is guaranteed to always have at least one task to run. Never call a blocking API (like `vTaskDelay()` or `OS_Pend()`) inside the Idle Task!

---

## Part 4: Non-Preemptive (Cooperative) vs. Preemptive Scheduling

```
  Non-Preemptive (Cooperative)
  ─────────────────────────────────────────────────────────────────────────
  TH │                   (TH becomes ready,       ┌───────────┐
     │                    must wait!)             │  TH runs  │
  TL │ ┌─────────────────────────────────────────┐└───────────┘
     │ │          TL running (keeps CPU)         │
     │ └─────────────────────────────────────────┘
     └───────────────────▲───────────────────────▲───────────────────────► time
                    TH ready          TL calls OS_delay() / OS_Pend()
                                      ──► OS switches to TH

  Preemptive
  ─────────────────────────────────────────────────────────────────────────
  TH │                   ┌─────────────┐
     │                   │   TH runs   │
  TL │ ┌────────────────┐└─────────────┘┌──────────────┐
     │ │   TL running   │               │ TL continues │
     │ └────────────────┘               └──────────────┘
     └───────────────────▲─────────────▲─────────────────────────────────► time
                    TH ready ──►     TH finishes / blocks
                    preempts (CXK)   ──► TL resumes
```

| Criterion | Non-Preemptive (Cooperative) | Preemptive |
|---|---|---|
| **Running task** | Keeps running until **it voluntarily calls** `OS_Pend()` or `OS_delay()`. | Can be **interrupted at any moment** when a higher-priority task becomes `Ready` (via ISR/OS + `CXK`). |
| **Switch point** | **Deterministic / known** (you know exactly where switches can happen). | **Any point** (on any tick or asynchronous event). |
| **Round-Robin** | Not supported. | Possible (among tasks of **equal** priority). |
| **Complexity** | Simpler — far fewer shared-data race conditions. | Higher — must manage synchronization, shared resources, and **Priority Inversion**. |
| **Response time** | Can be **slow** (a long low-priority task delays a high-priority task). | **Fastest** response time for high-priority tasks. |

---

## Part 5: Scheduling Policies (Summary)

| Type | Description |
|---|---|
| **Preemptive** | Higher-priority tasks immediately preempt lower-priority ones. **Drawback**: requires explicit synchronization for shared resources. |
| **Cooperative / Non-preemptive** | A task never releases the processor until it explicitly yields (`OS_delay()` / `OS_Pend()`). |
| **Round-Robin** | Based on **time slicing**. Generally, an RTOS only applies Round-Robin when **two or more `Ready` tasks share the exact same highest priority**. |

> [!NOTE]
> **FreeRTOS Configuration**:
> - `configUSE_PREEMPTION = 1` selects **Preemptive** scheduling; `0` selects **Cooperative**.
> - `configUSE_TIME_SLICING = 1` enables **Round-Robin** time slicing among equal-priority `Ready` tasks.
> - **Priority numbering**: In FreeRTOS, a **higher number = higher priority** — the **exact opposite** of ARM Cortex-M **NVIC** hardware interrupt priorities (where `0` is highest)!

---

## Pitfalls

| Pitfall | Fix |
|---|---|
| Blocking inside the Idle Task (e.g., calling `vTaskDelay()` in `vApplicationIdleHook()`) | The Idle Task must **always be `Ready`**; never call any blocking API from it. |
| Mixing up FreeRTOS task priority numbers with ARM NVIC interrupt priority numbers | In FreeRTOS, **larger number = higher priority** (`0` is Idle). In ARM NVIC, **smaller number = higher priority** (`0` is highest). |
| Assuming Round-Robin runs every task equally in an RTOS | In a priority-based RTOS, Round-Robin only time-slices tasks that share the **same highest `Ready` priority**; lower-priority tasks still wait until all higher-priority tasks block. |
| Using cooperative scheduling with a CPU-heavy low-priority task | A long loop without a yield point starves high-priority tasks and breaks real-time deadlines; break work into chunks or use preemptive scheduling. |

---

## Summary

- The **5 task states** are `Stop/Dormant`, `Ready`, `Running` (1/core), `Waiting (Blocked)`, and `ISR`.
- **Kernel** = **Scheduler** (Priority / Time-slicing) + **Context Switching (`CXK`)** + **OS Services**.
- The **Idle Task** is always `Ready` at the lowest priority (CPU load counter, low-power sleep, or empty).
- **Preemptive** scheduling gives fast high-priority response but requires shared-resource synchronization; **Cooperative** scheduling is simpler and deterministic at yield points but risks slow response times.
- In FreeRTOS: `configUSE_PREEMPTION`, `configUSE_TIME_SLICING`, and **higher number = higher priority**.

---

## Check yourself

<details>
<summary>1. What causes a task to move from Running to Waiting, and what moves it back to Ready?</summary>

Calling a blocking OS service such as `OS_delay()` (waiting for time) or `OS_Pend()` (waiting for a resource/event) moves a task from **Running** to **Waiting (Blocked)**. It moves back to **Ready** (not directly to Running) when the delay/timeout expires or another task/ISR calls `OS_Post()`.

</details>

<details>
<summary>2. Why can a Ready task NOT jump straight from Waiting to Running in every case?</summary>

Because only **one task per core** can be `Running`. When a `Waiting` task's event arrives, it becomes `Ready`, and the **Scheduler** decides whether it preempts the currently running task (if its priority is higher) or waits in the `Ready` queue.

</details>

<details>
<summary>3. What are the three typical things an Idle Task does?</summary>

1. Increment a counter to measure **CPU load**.
2. Enter a **low-power / sleep mode** to save energy.
3. Do **nothing** (spin safely so the scheduler always has a `Ready` task).

</details>

---

## Interview questions

<details>
<summary>1. What is the difference between preemptive and cooperative scheduling? When would you pick cooperative?</summary>

In **preemptive** scheduling, the kernel immediately switches the CPU away from a running task whenever a higher-priority task becomes `Ready` (e.g., via a tick or peripheral ISR). In **cooperative (non-preemptive)** scheduling, a running task retains the CPU until it voluntarily yields via `OS_delay()` or `OS_Pend()`.

You might pick **cooperative** scheduling in resource-constrained or simple systems where:
- Predictable switch points simplify shared-data safety (fewer race conditions and less synchronization overhead),
- All tasks are short and well-behaved, and
- Hard microsecond-level preemption latency is not required (or urgent work is handled in ISRs).

</details>

<details>
<summary>2. How does Round-Robin scheduling work inside a priority-based RTOS like FreeRTOS?</summary>

In a priority-based RTOS with `configUSE_TIME_SLICING = 1`, Round-Robin only applies among **`Ready` tasks that share the same highest priority**. Each task runs for one tick (time slice), after which the scheduler rotates to the next equal-priority `Ready` task. Lower-priority tasks do not receive time slices until all higher-priority tasks enter the `Waiting` state.

</details>

<details>
<summary>3. What happens if a FreeRTOS Idle Hook calls vTaskDelay()?</summary>

The Idle Task would attempt to enter the `Blocked`/`Waiting` state, violating the fundamental RTOS invariant that **at least one task must always be `Ready`** for the scheduler to run. In FreeRTOS, this leads to undefined behavior or an assertion/crash when no other tasks are ready.

</details>

<details>
<summary>4. How does FreeRTOS task priority numbering compare to ARM Cortex-M NVIC interrupt priority numbering?</summary>

They are **inverted**: in FreeRTOS, a **higher numeric value means higher priority** (`0` is the Idle task, lowest). In ARM Cortex-M NVIC, a **lower numeric value means higher priority** (`0` is the highest programmable interrupt priority). Confusing the two is a classic source of `configMAX_SYSCALL_INTERRUPT_PRIORITY` bugs.

</details>

---

## Related

- [Section 09 Index](README.md)
- [02 - Tasks, Stacks, TCB & Context Switching](02-Tasks-Stacks-TCB-and-Context-Switching.md)
- [04 - Priority Inversion, Shared Resources & Re-entrancy](04-Priority-Inversion-Shared-Resources-and-Reentrancy.md)
- [06 - Tick Time, CPU Load, RTOS Classes & OS Architecture](06-Tick-Time-CPU-Load-RTOS-Classes-and-OS-Architecture.md)

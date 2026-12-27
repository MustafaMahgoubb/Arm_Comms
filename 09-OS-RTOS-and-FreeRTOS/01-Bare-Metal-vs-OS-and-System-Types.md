---
tags: [embedded, embedded/os, rtos, bare-metal, multi-tasking, critical-section]
aliases: [Bare Metal vs OS, Foreground Background, Multi-Tasking, Runnables, Critical Section]
course: "09 - OS, RTOS & FreeRTOS"
source: "Embedded Systems · OS & FreeRTOS & ARM Study Guide — Part 1, Topics 1–2"
---

# Bare Metal vs. OS & System Types

> [!TIP]
> **TL;DR**: An **Operating System (OS)** is a software layer placed between applications and drivers so multiple independent programs (**Tasks**) can share a single CPU and its resources in an organized way. Unlike **Foreground/Background (Bare Metal)** systems—which run returning functions (*Runnables*) sequentially inside one `while(1)` loop on a single shared stack—a **Multi-Tasking** OS runs non-returning `while(1)` tasks, each with its own **private stack**, switching between them via the kernel.

**Contents**
1. Why Do We Need an OS? (Bare Metal vs. OS)
2. Four Core Roles of an Embedded OS
3. System Type 1: Foreground / Background (Bare Metal)
4. Critical Sections & Interrupt Latency
5. System Type 2: Multi-Tasking Systems
6. Foreground/Background vs. Multi-Tasking Comparison

---

## Part 1: Why Do We Need an OS? (Bare Metal vs. OS)

Up to this point, embedded firmware is typically written in **Bare Metal** style: a single application (`APP`) sitting on top of modules, drivers, and hardware—meaning **only one application per CPU core**.

As a project grows (for example, an automotive ECU that must run both **Motor Control** as `APP1` and an **Infotainment / Info System** as `APP2`), cramming everything into a single `main()` loop becomes unmanageable, and it is impractical for one team to write and tightly couple every subsystem.

```
         Bare Metal                               With an OS
  ┌──────────────────────┐         ┌──────────┐  ┌──────────┐  ┌──────────┐
  │         APP          │         │   APP1   │  │   APP2   │  │   APP3   │
  ├──────────────────────┤         ├──────────┴──┴──────────┴──┴──────────┤
  │        Module        │         │                Modules               │
  ├──────────────────────┤         ├──────────────────────────────────────┤
  │        Driver        │         │                Drivers               │
  ├──────────────────────┤         ├──────────────────────────────────────┤
  │       Hardware       │         │   OS (kernel + scheduler + services) │
  └──────────────────────┘         ├──────────────────────────────────────┤
   only ONE app per core           │               Hardware               │
                                   └──────────────────────────────────────┘
                                     Multiple APPs share the same modules,
                                     drivers, and CPU core cleanly
```

---

## Part 2: Four Core Roles of an Embedded OS

An OS sits between the applications and the underlying drivers/hardware and serves **4 core purposes**:

| Purpose | Meaning |
|---|---|
| **Organize the system** | Coordinates execution of multiple `APP`s / `Task`s on the same CPU core. |
| **Handle shared resources** | Arbitrates access when two tasks need the same peripheral (e.g., `UART`) or shared variable, using primitives such as **Semaphores** and **Mutexes**. |
| **Services** | Provides ready-made OS services out of the box: delays, queues, software timers, memory allocation, and more. |
| **Modularity** | Lets separate teams develop independent applications (e.g., a *Motor Management* team and an *Info System* team) without stepping on each other's code. |

> [!TIP]
> **Key Takeaway**: An **OS** is an abstraction layer that allows multiple independent programs (**Tasks**) to share the same **CPU** and **hardware resources** in an organized, deterministic way.

---

## Part 3: System Type 1 — Foreground / Background (Bare Metal)

A **Foreground / Background** system is the classic bare-metal architecture:

- **Background**: Normal functions—called **Runnables** (e.g., `MotorRun()`, `MotorCalcSpeed()`)—called sequentially inside `while(1)`. Every runnable has a clear **exit / return point** (it finishes its work and returns to the loop).
- **Foreground**: **Interrupt Service Routines (ISRs)**—the "urgent" events that fire asynchronously when a hardware interrupt occurs and preempt the `main` loop.

```
  Foreground / Background System (Bare Metal)
  ─────────────────────────────────────────────────────────────────────────
  Foreground │                        ┌─────┐
  (ISR)      │                        │ ISR │
             │                        └──┬──┘
  Background │ ┌──────────┐ ┌────────┐▲  │  ┌────────┐ ┌──────────┐
  (while(1)  │ │ MotorRun │ │MotorCal├┘  └─►│CalcSpd │ │ MotorRun │ ...
  Runnables) │ └──────────┘ └────────┘      └────────┘ └──────────┘
             └────────────────────────▲──────────────────────────────────► time
                                  interrupt

  Critical Section Protection:
    Enter_Critical_Section() ──► disable interrupts
       ... access shared data ...
    Exit_Critical_Section()  ──► restore the OLD interrupt state (NOT blind enable!)

    ⚠ While interrupts are disabled, if 2 interrupts arrive, only 1 is handled
      (interrupt latency grows and events can be missed).
```

---

## Part 4: Critical Sections & Interrupt Latency

In a Foreground/Background system, when the background loop must safely update **shared data** also accessed by an ISR, it wraps the access in a **critical section**:

1. `Enter_Critical_Section()` — saves the current interrupt-enable state and disables interrupts.
2. Accesses the shared variable atomically.
3. `Exit_Critical_Section()` — **restores the previous interrupt state** (rather than unconditionally re-enabling interrupts).

While interrupts are disabled, if two interrupts of the same source arrive, the hardware only latches one pending flag—so **only one is serviced**, and **interrupt latency increases** by the duration of the critical section.

> [!WARNING]
> `Exit_Critical_Section()` must **always restore the interrupt state that existed before entering** (not unconditionally call `enable_interrupts()`). Otherwise, if critical sections are **nested** (Function A enters a critical section and calls Function B, which also enters and exits one), Function B would prematurely re-enable interrupts while Function A is still inside its critical section!

---

## Part 5: System Type 2 — Multi-Tasking Systems

In a **Multi-Tasking** system, each **Task** contains its own infinite `while(1)` loop—it **never returns** (has no exit point). Because tasks never voluntarily return to a super-loop, an **OS Kernel** is required to switch between them forcefully (triggered by a tick interrupt, hardware ISR, or `SVC`/system call) via **Context Switching**.

Each task is given its own **private stack in RAM** so its local variables, call chain, and saved CPU registers remain isolated from every other task.

```
  Multi-Tasking System Execution Timeline
  ─────────────────────────────────────────────────────────────────────────
  CPU: ┌────┐┌──┐┌────┐┌──┐┌────┐┌──┐┌────┐┌──┐┌────┐
       │ T1 ││OS││ T2 ││OS││ T1 ││OS││ T3 ││OS││ T2 │  ...
       └────┘└──┘└────┘└──┘└────┘└──┘└────┘└──┘└────┘
             ▲               ▲
         ISR / tick      ISR / tick                              time ──►

  Tasks never return (while(1)) ──► OS switches between them;
  each task has its own private stack in RAM:

  ┌──────────────────┐  ┌──────────────────┐  ┌──────────────────┐
  │     Task1()      │  │     Task2()      │  │     Task3()      │
  │ while(1) { ... } │  │ while(1) { ... } │  │ while(1) { ... } │
  └────────┬─────────┘  └────────┬─────────┘  └────────┬─────────┘
           ▼                     ▼                     ▼
  ┌──────────────────────────────────────────────────────────────┐
  │  RAM:  [ private stack 1 ] [ private stack 2 ] [ private 3 ] │
  └──────────────────────────────────────────────────────────────┘
```

---

## Part 6: Foreground/Background vs. Multi-Tasking Comparison

| Dimension | Foreground / Background (Bare Metal) | Multi-Tasking (OS / RTOS) |
|---|---|---|
| **Unit of work** | **Runnable** (function that runs and returns) | **Task** (`while(1)` loop, never returns) |
| **Who switches?** | Nobody — sequential execution in `main` loop | **OS Kernel** (via context switching) |
| **Stack** | One **shared stack** | **Private stack** per task |
| **Protect shared data** | Disable interrupts (critical sections) | Semaphore / Mutex / Queue / critical sections |

---

## Pitfalls

| Pitfall | Fix |
|---|---|
| Implementing `Exit_Critical_Section()` as a blind `Enable_Interrupts()` | Save the prior interrupt mask (e.g., `PRIMASK` on ARM) in `Enter_Critical_Section()` and restore that exact state on exit so nested critical sections stay atomic. |
| Keeping a critical section too long in bare-metal code | Keep interrupt-disabled regions to a few instructions; long critical sections inflate **interrupt latency** and can drop back-to-back interrupts from the same peripheral. |
| Letting an RTOS task function return (`return;` out of the task body) | RTOS tasks are infinite `while(1)` loops (or must explicitly delete themselves via `vTaskDelete(NULL)` in FreeRTOS); returning off the end of a task corrupts execution or triggers a fault. |

---

## Summary

- **Bare Metal** supports one tightly coupled application per core; an **OS** lets multiple independent applications/tasks share one CPU and its peripherals cleanly.
- The OS provides **4 pillars**: system organization, shared-resource management, ready-made services, and team modularity.
- **Foreground/Background** = ISRs (foreground) interrupting returning Runnables in `while(1)` (background) on a single shared stack.
- **Multi-Tasking** = non-returning `while(1)` Tasks, each with a private RAM stack, switched by an OS kernel.
- Always **save and restore** interrupt state across critical sections to survive nesting.

---

## Check yourself

<details>
<summary>1. What are the four main reasons to introduce an OS in a growing embedded project?</summary>

1. **Organize the system** — schedule multiple applications/tasks on one CPU core.
2. **Handle shared resources** — arbitrate access to shared peripherals (e.g., `UART`) or variables via semaphores/mutexes.
3. **Ready-made services** — delays, queues, software timers, and memory management.
4. **Modularity** — independent teams can build and maintain separate tasks without colliding in a single super-loop.

</details>

<details>
<summary>2. What is the fundamental difference between a Runnable and a Task?</summary>

A **Runnable** (used in Foreground/Background bare-metal loops) is a normal function with an exit/return point—it runs to completion and returns to `while(1)`. A **Task** (used in a Multi-Tasking OS) contains its own infinite `while(1)` loop and never returns; the OS kernel switches execution away from it and back to it via context switching.

</details>

<details>
<summary>3. Why can two interrupts occurring during a critical section cause missed events?</summary>

Interrupt hardware typically latches only a single pending bit per interrupt source. While interrupts are disabled inside a critical section, if the same interrupt fires twice, only one pending event is recorded and handled once interrupts are restored, increasing interrupt latency and dropping the second event.

</details>

---

## Interview questions

<details>
<summary>1. Compare Foreground/Background (Bare Metal) architecture with a Multi-Tasking RTOS architecture.</summary>

- **Execution unit**: Bare metal runs sequential returning **Runnables** in `while(1)` preempted only by ISRs; an RTOS runs infinite `while(1)` **Tasks** preempted by both ISRs and higher-priority tasks.
- **Stack**: Bare metal uses **one shared stack**; an RTOS allocates a **private stack per task**.
- **Switching**: Bare metal has no context switcher; an RTOS kernel performs hardware/software context switching.
- **Synchronization**: Bare metal relies on disabling interrupts; an RTOS adds semaphores, mutexes, queues, and mailboxes.
- **Use case**: Bare metal excels for simple, ultra-low-RAM, single-purpose MCUs; an RTOS excels for complex, multi-team, real-time systems with many concurrent deadlines.

</details>

<details>
<summary>2. Why must Exit_Critical_Section() restore the previous interrupt state instead of simply enabling interrupts?</summary>

Because critical sections can be **nested** (for example, an outer function disables interrupts, then calls a helper driver function that also enters and exits a critical section). If the inner `Exit_Critical_Section()` unconditionally re-enabled interrupts, the remainder of the outer critical section would run unprotected with interrupts enabled, causing a race condition. Saving and restoring the prior interrupt mask (or maintaining a nesting depth counter) prevents this bug.

</details>

<details>
<summary>3. Why does every task in a multi-tasking OS need its own private stack in RAM?</summary>

Because a task can be preempted at any point in its call tree and resumed later. Each task needs its own stack to preserve its local variables, function call frames, return addresses, and saved CPU register context without being overwritten by another task that runs while it is suspended.

</details>

<details>
<summary>4. When is Bare Metal actually a better choice than an RTOS?</summary>

When the system has very tight RAM/Flash budgets (each RTOS task requires its own private stack and TCB), a simple single-function control loop with predictable execution time, ultra-low power/boot-time requirements, or no need for concurrent independent subsystems or blocking IPC services.

</details>

---

## Related

- [Section 09 Index](README.md)
- [02 - Tasks, Stacks, TCB & Context Switching](02-Tasks-Stacks-TCB-and-Context-Switching.md)
- [03 - Task States, Scheduler, Kernel & Preemption](03-Task-States-Scheduler-Kernel-and-Preemption.md)
- [04 - Priority Inversion, Shared Resources & Re-entrancy](04-Priority-Inversion-Shared-Resources-and-Reentrancy.md)

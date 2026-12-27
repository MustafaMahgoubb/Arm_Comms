---
tags: [embedded, embedded/zephyr, rtos, freertos, scheduler, isr]
aliases: [Zephyr Overview, Zephyr vs FreeRTOS, Zephyr Kernel Services, Virtuoso Rocket Zephyr]
course: "10 - Zephyr OS"
source: "Embedded_OS_FreeRTOS_ARM_Notes.pdf — Part 2, Topics 1–2"
---

# Zephyr Overview, FreeRTOS Comparison & Kernel Services

> [!TIP]
> **TL;DR**: **Zephyr** is an open-source, Linux-Foundation RTOS designed as a **complete operating system** (kernel + scheduler + built-in drivers + `CMake`/`west` build system) with a tiny ~2 KB minimum kernel footprint, whereas **FreeRTOS** is a **kernel only** where you supply your own drivers or vendor HAL. Zephyr supports preemptive/cooperative scheduling, multiple ready-queue structures, EDF, heap reuse, VFS, and strict deferred-ISR design to minimize interrupt latency.

| Dimension | Zephyr OS | FreeRTOS |
|---|---|---|
| **What you get** | Complete OS: kernel + services + drivers + build system | Kernel + scheduler + core IPC services only |
| **Configuration** | Kconfig (`prj.conf`) + Device Tree + Overlay | `FreeRTOSConfig.h` |
| **Build system** | `CMake` + `west` | Any build system |
| **Feel** | Linux-like architecture, real-time & memory-constrained | Simple and lightweight |

**Contents**
1. What Is Zephyr OS? (Positioning, Footprint & History)
2. Zephyr vs. FreeRTOS
3. Zephyr Kernel Services & Scheduler
4. The Golden Rule of ISRs

---

## Part 1: What Is Zephyr OS? (Positioning, Footprint & History)

**Zephyr** is an open-source **Real-Time Operating System (RTOS)** hosted by the **Linux Foundation**.

Key characteristics highlighted in the course notes:

- **Real-time positioning**: In the notes, Zephyr is described as a **"Firm Real-Time OS"** — it is **not** typically used as the primary OS in safety-critical automotive ECUs (where certified Hard RTOS / AUTOSAR OS stacks dominate), but it is widely adopted across **IoT** and connected embedded devices.
  - *Hard vs. Firm Real-Time context*: Missing a deadline in a **Hard** real-time system is catastrophic (e.g., airbag deployment, ABS braking). In a **Firm** real-time system, an occasional missed deadline does not cause catastrophe, but the late result has **zero value** and is discarded (e.g., a dropped telemetry frame or sensor packet).
- **Footprint**: Very small and memory-constrained — the core kernel starts at roughly **2 KB** minimum footprint and scales up only as you enable additional subsystems and drivers.

### History of Zephyr

```
  ┌──────────────┐       ┌──────────────┐       ┌────────────────────────┐       ┌────────────────────────┐
  │     2001     │──────►│     2015     │──────►│          2016          │──────►│          2021          │
  │   Virtuoso   │       │    Rocket    │       │   Linux Foundation     │       │  "First Zephyr OS      │
  │     RTOS     │       │     RTOS     │       │  adopts it → Zephyr    │       │   release" (per notes) │
  └──────────────┘       └──────────────┘       └────────────────────────┘       └────────────────────────┘
```

| Year | Event |
|---|---|
| **2001** | **Virtuoso RTOS** |
| **2015** | **Rocket RTOS** |
| **2016** | **Linux Foundation** adopts it → **Zephyr Project** |
| **2021** | First Zephyr OS release *(as listed in the course notes)* |

> [!IMPORTANT]
> **Correction / Clarification on the Notes**: Zephyr was officially announced in **2016**, and its first stable release (**v1.0**) was also released in **2016**. The `"2021"` date mentioned in the lecture notes likely refers to a specific later release (such as a major LTS release). For interviews, knowing the lineage **Virtuoso → Rocket → Zephyr** under the **Linux Foundation** is sufficient.

---

## Part 2: Zephyr vs. FreeRTOS

While both are popular open-source RTOSes for microcontrollers, they occupy very different scopes:

| Aspect | Zephyr | FreeRTOS |
|---|---|---|
| **Scope** | **Whole project**: Kernel + scheduler + services + **Drivers** (MCAL + some HAL) managed via Device Tree | **Kernel + scheduler + services** (Queue, Semaphore, Mutex, etc.) **only** |
| **Drivers** | **Provided** out of the box (controlled via Kconfig + Device Tree) | **User implements them** (or integrates a vendor HAL like STM32 HAL) |
| **Configuration** | **Kconfig** (`prj.conf`) + **Device Tree** (`.dts`) + **Overlay** (`.overlay`) | Single C header: **`FreeRTOSConfig.h`** |
| **Build system** | **`CMake` + `west`** | **Any** build system (Make, CMake, IDE project, etc.) |
| **Feel / Philosophy** | **Linux-like** workflow and driver model, yet real-time and memory-constrained | **Simple and lightweight** |

> [!TIP]
> **Key Takeaway**: **Zephyr = a complete OS** (kernel + drivers + build system). **FreeRTOS = a kernel only** — the drivers are on you.

---

## Part 3: Zephyr Kernel Services & Scheduler

### 1. The Scheduler

Zephyr's scheduler is highly configurable at compile time via Kconfig:

- **Scheduling modes**: Supports both **Preemptive** and **Cooperative (non-preemptive)** threads.
- **Round-Robin time slicing**: Available for threads running at the **same priority** level.
- **Configurable Ready Queue implementations** (trade off RAM/code size vs. lookup speed):
  1. **Simple linked list** — smallest footprint, best when thread count is very small.
  2. **Red-Black tree** — balanced tree for scalable lookup when many threads are ready.
  3. **Traditional multi-queue** — one ready queue per priority level (just like **FreeRTOS**).
- **Earliest Deadline First (EDF)**: Available as a scheduling option among threads sharing the same priority.

```
  Zephyr Scheduler Options (selected via Kconfig)
  ┌─────────────────────────────────────────────────────────────────────┐
  │  Policy      : Preemptive  │  Cooperative (non-preemptive)          │
  │  Same-Prio   : Round-Robin time slicing  │  EDF (Deadline-First)    │
  │  Ready Queue : Simple Linked List │ Red-Black Tree │ Multi-Queue    │
  └─────────────────────────────────────────────────────────────────────┘
```

### 2. Other Core Kernel Services

- **Concurrency & IPC**: **Threads**, **Timers**, **Semaphores**, **Mutexes**, **Queues** (and related kernel primitives).
- **Interrupt services**: Hardware interrupt management — **enable / disable interrupts**, locking critical sections, and binding ISRs.
- **Dynamic memory allocation (heap)**: Heap allocator that **reuses freed memory blocks** (analogous to **`heap_4`** in FreeRTOS, which coalesces adjacent free blocks to fight fragmentation).
- **Virtual File System (VFS)**: Built-in filesystem abstraction supporting **FAT** (and other embedded filesystems).

---

## Part 4: The Golden Rule of ISRs

From the course notes, one rule applies across Zephyr (and every RTOS):

> **Keep the ISR as short as possible** — for example, only **set a flag**, give a semaphore, or enqueue a work item — and let a **Thread / Task** (or work queue) execute the heavy processing afterward.

Why? Because while an ISR is executing, it **blocks lower-priority interrupts and all threads**, directly increasing **interrupt latency** and jitter across the system.

```
  BAD: Heavy work inside ISR
  ┌─────────┐    ┌──────────────────────────────────────────┐    ┌────────────┐
  │ IRQ hit │───►│ ISR: parse UART + run CRC + update LCD   │───►│ Other IRQs │
  └─────────┘    │      (blocks other interrupts → high     │    │  delayed!  │
                 │       interrupt latency)                 │    └────────────┘
                 └──────────────────────────────────────────┘

  GOOD: Deferred processing (Golden Rule)
  ┌─────────┐    ┌──────────────────┐    ┌────────────────────────────────────┐
  │ IRQ hit │───►│ ISR: set flag /  │───►│ Thread / Work Queue:               │
  └─────────┘    │ signal sem (fast)│    │ runs heavy logic in thread context │
                 └──────────────────┘    └────────────────────────────────────┘
```

---

## Pitfalls

| Pitfall | Fix |
|---|---|
| Saying Zephyr's first release was in 2021 in an interview | Zephyr was announced and released its **v1.0 in 2016** under the Linux Foundation (lineage: Virtuoso 2001 → Rocket 2015 → Zephyr 2016). |
| Treating Zephyr like FreeRTOS and writing raw register-level drivers from scratch | Check Zephyr's built-in drivers first — enable them via **Kconfig** (`prj.conf`) and configure hardware via **Device Tree / overlay**. |
| Doing heavy computation, blocking calls, or slow I/O inside an ISR | Follow the golden rule: keep the ISR minimal (set a flag / give a semaphore / submit work) and defer heavy work to a **thread or work queue**. |
| Assuming Zephyr only has one ready-queue structure | Remember Zephyr lets you choose between a **simple linked list**, **Red-Black tree**, or **traditional multi-queue** depending on RAM vs. scalability needs. |

---

## Summary

- **Zephyr OS** is an open-source, Linux-Foundation RTOS (~2 KB minimum kernel) with lineage **Virtuoso (2001) → Rocket (2015) → Zephyr (2016, v1.0 in 2016)**; positioned in the notes as a Firm Real-Time OS widely used in IoT.
- **Zephyr vs. FreeRTOS**: Zephyr is a **full OS** (kernel + drivers + `CMake`/`west` + Kconfig/DTS); FreeRTOS is a **kernel only** (`FreeRTOSConfig.h` + bring your own drivers).
- **Kernel services**: Preemptive/cooperative scheduler, Round-Robin, EDF, selectable ready-queue structures (linked list, RB-tree, multi-queue), threads/timers/semaphores/mutexes/queues, interrupt services, coalescing heap (like FreeRTOS `heap_4`), and VFS (FAT).
- **ISR golden rule**: Keep ISRs tiny to minimize interrupt latency; defer heavy work to a thread or work queue.

---

## Check yourself

<details>
<summary>1. What is the fundamental scope difference between Zephyr OS and FreeRTOS?</summary>

**Zephyr** is a **complete OS** that bundles the kernel, scheduler, IPC services, built-in hardware drivers (MCAL + HAL configured via Kconfig and Device Tree), and its own `CMake` + `west` build system. **FreeRTOS** is a **kernel only** (scheduler + queues/semaphores/mutexes configured via `FreeRTOSConfig.h`), leaving drivers and the build system up to the developer or silicon vendor HAL.

</details>

<details>
<summary>2. What three ready-queue data structures can Zephyr's scheduler use, and which one matches FreeRTOS?</summary>

Zephyr supports: (1) a **simple linked list** (minimal footprint), (2) a **Red-Black tree** (scalable for many threads), and (3) a **traditional multi-queue** (one queue per priority level) — the **traditional multi-queue** is the one that matches FreeRTOS.

</details>

<details>
<summary>3. What is the lineage of Zephyr OS, and what correction should you keep in mind about its release year?</summary>

Lineage: **Virtuoso RTOS (2001) → Rocket RTOS (2015) → Zephyr Project (2016)** under the **Linux Foundation**. Although the lecture notes list `"2021"` as the first release, Zephyr was both announced and released its **v1.0 in 2016** (`2021` likely refers to a later milestone/LTS release).

</details>

---

## Interview questions

<details>
<summary>1. Why should you keep ISRs short in an RTOS like Zephyr or FreeRTOS?</summary>

Because while an ISR runs, it preempts all threads and blocks equal- or lower-priority interrupts, directly increasing **interrupt latency** and risking missed hardware events or real-time deadlines. The standard pattern is **deferred interrupt processing**: the ISR does the bare minimum (read a status/data register, set a flag, give a semaphore, or submit a work-queue item) and exits immediately so a **thread / work queue** handles the heavy logic in normal thread context.

</details>

<details>
<summary>2. When would you choose Zephyr OS over FreeRTOS (and vice versa)?</summary>

Choose **Zephyr** when you want a unified, portable ecosystem with built-in drivers, networking/BLE/IoT stacks, Device Tree hardware separation, and Linux-like Kconfig/CMake tooling — especially when targeting multiple MCU families. Choose **FreeRTOS** when you want the smallest conceptual overhead, already have a vendor HAL or custom drivers, need to integrate into an existing custom build system, or only need a lightweight task scheduler and IPC primitives.

</details>

<details>
<summary>3. How does Zephyr's scheduler handle multiple threads at the same priority level?</summary>

Zephyr supports **Round-Robin time slicing** so equal-priority preemptive threads share CPU time fairly, and it also offers **Earliest Deadline First (EDF)** as a scheduling option among equal-priority threads when deadline ordering is required.

</details>

<details>
<summary>4. How does Zephyr's heap memory allocation compare to FreeRTOS?</summary>

Zephyr's heap allocator dynamically allocates blocks and **reuses/coalesces freed memory regions**, making its behavior similar to **`heap_4`** in FreeRTOS (reducing external fragmentation compared to simple bump allocators).

</details>

---

## Related

- [Section 10 Index](README.md)
- [02 - Kconfig, Device Tree & Overlays](02-Kconfig-Device-Tree-and-Overlays.md)
- [03 - Application Structure & Writing Drivers](03-Application-Structure-and-Writing-Drivers.md)
- [04 - Build & Boot Story and HIL Test Bench](04-Build-Boot-Story-and-HIL-Test-Bench.md)
- [05 · Layered Architecture: MCAL, HAL & AUTOSAR](../05-Cortex-M-GPIO-Memory-Startup-and-Interrupts/02-Layered-Architecture-MCAL-HAL-AUTOSAR.md)

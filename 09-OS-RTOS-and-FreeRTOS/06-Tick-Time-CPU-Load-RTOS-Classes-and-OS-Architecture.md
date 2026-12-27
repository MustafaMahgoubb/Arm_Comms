---
tags: [embedded, embedded/os, rtos, tick-time, cpu-load, hard-rtos, rate-monotonic, os-architecture, porting]
aliases: [Tick Time, CPU Load, Hard Firm Soft RTOS, Rate Monotonic, Core Cfg Porting]
course: "09 - OS, RTOS & FreeRTOS"
source: "Embedded Systems · OS & FreeRTOS & ARM Study Guide — Part 1, Topics 11–12"
---

# Tick Time, CPU Load, RTOS Classes & OS Architecture

> [!TIP]
> **TL;DR**: The **Tick Time** is the periodic OS timer interrupt (e.g., `1 ms`) that defines the kernel's time base for delays and timeouts, while **CPU Load** is measured from task execution time or the **Idle Task** (`CPU_load = (Tick − Idle_ticks) / Tick`). Real-time systems are classified by deadline strictness into **Hard**, **Firm**, and **Soft RTOS**. Structurally, any portable OS separates its source tree into three layers: **Core** (target-independent), **Cfg** (user configuration), and **Porting** (CPU/compiler-specific assembly).

**Contents**
1. Tick Time & CPU Load Calculation
2. RTOS Classes (Hard, Firm, Soft) & Rate Monotonic Bound
3. OS File Architecture: Core / Cfg / Porting
4. Mandatory vs. Optional Configuration Macros
5. The Multiple Porting Files Build Pitfall

---

## Part 1: Tick Time & CPU Load Calculation

The **Tick Time** is the fixed period at which the OS generates a periodic timer interrupt (for example, `#define Tick_Time 1000 // us = 1 ms`). Every time-based service in the OS is measured in **ticks**—such as `OS_delay(N)` and `OS_semaphore_pend(R1, N)`, where `N` is a number of ticks.

```
                   Tick Time, Tasks & the Idle Task
  ─────────────────────────────────────────────────────────────────────────
  CPU: ┌───────┐┌────┐┌─────┐┌───────┐┌────┐┌─────┐┌────┐┌────────┐
       │ tasks ││Idle││tasks││ tasks ││Idle││tasks││Idle││  Idle  │ ...
       └───────┘└────┘└─────┘└───────┘└────┘└─────┘└────┘└────────┘
       ▲        ▲     ▲      ▲        ▲     ▲      ▲     ▲
       └────────┴─────┴──────┴────────┴─────┴──────┴─────┴───► time
       each arrow = Tick interrupt (OS_delay / timeouts counted in ticks)

  CPU_load = (Tick − Idle_ticks) / Tick
           = (1000 − 200) / 1000 = 80%

  Idle task = lowest priority, always Ready
    roles: counter (CPU load) · low-power mode · nothing
```

### Measuring CPU Load

| Method | Formula & Example |
|---|---|
| **Non-preemptive / Rate-Monotonic style** | $\text{CPU\_load} = \dfrac{R_1 + R_2 + R_3\ \text{execution time}}{\text{TickTime}} = \dfrac{0.8\text{ ms}}{1\text{ ms}} = 80\%$ |
| **With Idle Task (sampled every 1 s)** | $\text{CPU\_load} = \dfrac{\text{TickTime} - \text{IdleTask ticks}}{\text{TickTime}} = \dfrac{1000 - 200}{1000} = 80\%$ |

Because the **Idle Task** has the lowest priority in the system and is **always `Ready`**, any CPU time not consumed by application tasks automatically flows to the Idle Task—making it a direct meter of spare CPU capacity.

---

## Part 2: RTOS Classes (Hard, Firm, Soft) & Rate Monotonic Bound

Real-time operating systems are classified by the consequence of missing a **deadline**:

| Type | Consequence of a Deadline Miss | Examples |
|---|---|---|
| **Hard RTOS** | **Forbidden** (safety-critical failure) — response time must be strictly bounded and deterministic. | QNX, Zephyr *(hard-RT capable)*, Vector OS |
| **Firm RTOS** | **Occasionally tolerable** (e.g., manufacturing/telemetry) — a late result has zero value and is discarded. | — |
| **Soft RTOS** | Delays merely **degrade quality** (e.g., dropped audio/video frames), without catastrophic failure. | Linux / general-purpose OSes |

> [!WARNING]
> **Note on Zephyr's Classification**: In this section of the course notes, **Zephyr** is listed under **Hard RTOS** (*hard-RT capable*), while in the dedicated Zephyr section it is described as a **Firm RTOS**. In practice, whether a system is Hard or Firm depends on the **configuration and application**—interviews almost always test whether you know the **conceptual difference between Hard, Firm, and Soft** rather than memorizing a label for one OS.

> [!NOTE]
> **Rate Monotonic Scheduling (RMS)**:
> Under **Rate Monotonic** priority assignment, tasks with a **shorter period ($T_i$)** receive **higher priority**. The classic Liu & Layland schedulability bound guarantees all periodic tasks meet their deadlines if total CPU utilization satisfies:
>
> $$U = \sum_{i=1}^{n} \frac{C_i}{T_i} \le n\left(2^{1/n} - 1\right) \approx 69\% \text{ as } n \to \infty$$
>
> where $C_i$ is worst-case execution time and $T_i$ is period.

---

## Part 3: OS File Architecture — Core / Cfg / Porting

A well-designed RTOS splits its codebase into **3 cleanly separated groups of files** so it can run on dozens of MCUs and compilers without rewriting the kernel:

```
  ┌──────────────────────────────────────────────────────────────────────┐
  │                            Core Files                                │
  │     Kernel · Tasks · Scheduler · Services  (target-independent)      │
  └──────────────────────────▲───────────────────────────▲───────────────┘
                             │                           │
  ┌──────────────────────────┴───────────┐   ┌───────────┴───────────────┐
  │            Cfg Files                 │   │       Porting Files       │
  │  FreeRTOSConfig.h (user edits)       │   │  processor & compiler     │
  │  e.g. #define RR_Enable 1            │   │  dependent (ARM, AVR,     │
  └──────────────────────────────────────┘   │  TriCore · gcc/Keil/IAR)  │
                                             │  asm("MSR PSP, R0")       │
                                             │  asm("MOV SP, R0")        │
                                             └─────────────┬─────────────┘
                                                           ▼
                                                       Hardware
```

| File Group | Role | Example |
|---|---|---|
| **Core files** | Core logic of Kernel, Tasks, Scheduler, and Services — **target-independent**. | `OS_Kernel.c` |
| **Cfg files** | User-editable configuration options that customize Core behavior at compile time. | `FreeRTOSConfig.h`: `#define RR_Enable 1` |
| **Porting files** | Low-level code dependent on the **processor architecture** and **compiler** (`gcc`, `Keil`, `IAR`). | `OS_MP.c`: `asm("MSR PSP, R0")` (ARM) / `asm("MOV SP, R0")` (AVR) |

> [!TIP]
> **Key Takeaway**: **Kernel (Core)** = processor-independent. **Porting** = processor/compiler-dependent. **Cfg** = user customization.

---

## Part 4: Mandatory vs. Optional Configuration Macros

OS core headers validate user configuration macros in two patterns:

```c
/* Mandatory config: fail compilation if user forgot to define it */
#ifndef RR_Enable
    #error "RR_Enable must be defined in the config file"
#endif

/* Optional config: silently fall back to a safe default value */
#ifndef RR_Enable
    #define RR_Enable 0
#endif
```

---

## Part 5: The Multiple Porting Files Build Pitfall

An RTOS distribution ships with porting files for many architectures (for example, `CM4/OS_MP.c` and `AVR/OS_MP.c`):

- If both files sit in the **same directory** (same filename) → **compilation / path collision error**.
- If they sit in **different directories** (`CM4/` and `AVR/`) and your build system compiles **both** → **linking error (`multiple definition`)**, because both define the same porting symbols!
- **Fix**: **Exclude** all porting files that do not match your target MCU/compiler from the build.

---

## Pitfalls

| Pitfall | Fix |
|---|---|
| Setting `Tick_Time` too small (e.g., 10 µs) for "better resolution" | A very high tick frequency causes excessive `SysTick` interrupt and context-switch overhead, eating CPU bandwidth; `1 ms` (`1000 Hz`) is a typical sweet spot. |
| Compiling every folder in an RTOS source tree (including unused `portable/` targets) | Exclude all non-target porting directories from your IDE/CMake/Makefile build to avoid `multiple definition` linker errors. |
| Assuming "Hard RTOS" means "fastest CPU throughput" | **Hard Real-Time** means **deterministic, bounded worst-case response time**—never missing a deadline—not highest average speed. |
| Pushing periodic task CPU load to 95% without schedulability analysis | Use the Rate Monotonic bound ($\approx 69\%$ for large $n$) as a safe baseline, or perform exact response-time analysis if running above 69%. |

---

## Summary

- **Tick Time** is the periodic OS timer interrupt (e.g., `1 ms`); all `OS_delay(N)` and timeouts are measured in ticks.
- **CPU Load** = `(Tick − Idle_ticks) / Tick` (or sum of task execution times / `TickTime`).
- **Hard RTOS** = zero deadline misses allowed; **Firm RTOS** = late results discarded; **Soft RTOS** = late results degrade quality.
- **Rate Monotonic** assigns higher priority to shorter-period tasks, with utilization bound $U = \sum C_i/T_i \le n(2^{1/n}-1) \approx 69\%$.
- **OS File Architecture**: **Core** (portable C) + **Cfg** (user macros: mandatory `#error` vs. optional default) + **Porting** (MCU/compiler assembly; exclude unused ports from the build).

---

## Check yourself

<details>
<summary>1. If an OS tick is 1 ms and the Idle Task ran for 200 ticks out of a 1000-tick window, what is the CPU load?</summary>

$$\text{CPU\_load} = \frac{1000 - 200}{1000} = 80\%$$

</details>

<details>
<summary>2. What is the difference between a Hard RTOS, a Firm RTOS, and a Soft RTOS?</summary>

- **Hard RTOS**: Missing a deadline is a catastrophic/safety failure (unacceptable; e.g., airbag ECU).
- **Firm RTOS**: Missing an occasional deadline is tolerable, but the late result is useless and discarded (e.g., industrial sorting line).
- **Soft RTOS**: Missing a deadline degrades quality of service without system failure (e.g., video/audio playback).

</details>

<details>
<summary>3. Why do you get a linker "multiple definition" error if you include both CM4/OS_MP.c and AVR/OS_MP.c in your build?</summary>

Both porting files implement the same kernel porting function signatures (for different MCUs). Compiling both into object files and linking them together produces duplicate symbol definitions; you must exclude all non-target porting files from the build.

</details>

---

## Interview questions

<details>
<summary>1. How do you choose the OS Tick Time (configTICK_RATE_HZ)? What is the trade-off?</summary>

A **shorter tick period** (higher frequency, e.g., 1000 Hz = 1 ms) gives finer delay/timeout resolution and faster round-robin switching, but increases **CPU overhead** from frequent `SysTick` interrupts and scheduler checks. A **longer tick period** (e.g., 100 Hz = 10 ms) reduces overhead and saves power, but coarsens timing resolution. Most Cortex-M systems default to **1 ms (1000 Hz)** and use hardware timers for microsecond precision.

</details>

<details>
<summary>2. How can you measure CPU load in an RTOS at runtime?</summary>

Run a counter inside the lowest-priority **Idle Task** (which is always `Ready`). First calibrate the maximum idle count over a fixed window (e.g., 1 second) when no other tasks run (`Idle_max`), then periodically sample the actual idle count (`Idle_actual`):

$$\text{CPU\_load} = \frac{\text{Idle\_max} - \text{Idle\_actual}}{\text{Idle\_max}} \times 100\%$$

(Equivalently in tick units: `(TickTime − Idle_ticks) / TickTime`.)

</details>

<details>
<summary>3. Explain Rate Monotonic Scheduling and its 69% utilization rule.</summary>

**Rate Monotonic Scheduling (RMS)** is a static-priority policy for periodic tasks where the task with the **shortest period ($T_i$)** gets the **highest priority**. Liu & Layland proved that a set of $n$ independent periodic tasks is guaranteed to meet all deadlines if total utilization $U = \sum (C_i / T_i) \le n(2^{1/n} - 1)$, which converges to $\ln(2) \approx 69.3\%$ as $n \to \infty$. Above 69%, the task set *may* still be schedulable, but requires exact response-time analysis.

</details>

<details>
<summary>4. How is a portable RTOS structured so it can support ARM, AVR, and TriCore across GCC, Keil, and IAR?</summary>

It separates the codebase into **3 layers**:
1. **Core files**: Pure standard C implementing the scheduler, TCBs, queues, and timers—zero CPU-specific code.
2. **Cfg files** (`FreeRTOSConfig.h`): User compile-time macros (with `#error` for mandatory settings and `#ifndef` defaults for optional ones).
3. **Porting files**: MCU + compiler-specific assembly/C (context switch, `SysTick`/`PendSV`, interrupt masking, stack initialization). Only the active target's porting file is compiled into the build.

</details>

---

## Related

- [Section 09 Index](README.md)
- [03 - Task States, Scheduler, Kernel & Preemption](03-Task-States-Scheduler-Kernel-and-Preemption.md)
- [05 - IPC: Semaphore, Mutex, Mailbox, Queue & Deadlock](05-IPC-Semaphore-Mutex-Mailbox-Queue-and-Deadlock.md)
- [07 - Building a Simple OS & FreeRTOS Practical Map](07-Building-a-Simple-OS-and-FreeRTOS-Practical-Map.md)

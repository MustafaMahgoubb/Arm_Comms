---
tags: [embedded, interview, rtos, scheduling, synchronization, ipc, mutex, semaphore]
aliases: [OS Interview Questions, RTOS Interview Questions, Synchronization Interview Questions]
course: "11 - Interview Questions"
source: "Embedded_Systems_OS_FreeRTOS_ARM.pdf — Parts 7 & 8 (Q1–Q29)"
---

# OS, RTOS & Synchronization Questions

[← Section 11: Interview Questions](README.md)

> [!TIP]
> Answer each question out loud before opening `<details>` to verify your understanding.

---

## OS / RTOS Fundamentals (Q1–Q16)

### Q1. What is an operating system, and what is an RTOS? How do they differ?

<details>
<summary>Show answer</summary>

An **OS** manages hardware resources and provides services to applications. An **RTOS** (Real-Time Operating System) is a type of OS whose primary goal is **determinism**: every task must finish before its **deadline** (guaranteed bounded timing matters more than raw average speed).

**Key difference**: An RTOS has a small footprint, a priority-based scheduler, and bounded, predictable latency; a general-purpose OS (Linux, Windows) focuses on **throughput** and **fairness**.

</details>

### Q2. Bare-metal (super-loop) vs RTOS: pros and cons?

<details>
<summary>Show answer</summary>

- **Bare-metal**: Single codebase in a `while(1)` super-loop plus ISRs (foreground/background).
  - *Pros*: Simple, very low overhead.
  - *Cons*: Hard to scale, any long-running function delays everything else, and no true task priorities.
- **RTOS**: Each job runs as an independent task with priority-based preemption and built-in synchronization primitives (semaphores, queues, mutexes).
  - *Pros*: Much easier to structure and scale in large projects.
  - *Cons*: Extra RAM/Flash (a private stack + TCB per task), context-switch overhead, and concurrency complexity (race conditions, deadlocks).

</details>

### Q3. What is multitasking and how is it achieved on one CPU?

<details>
<summary>Show answer</summary>

**Multitasking** is the apparent concurrent execution of multiple tasks on a single CPU by rapidly switching between them (**context switching**). Each task has its own **private stack** and **TCB**, and the **scheduler** selects which task runs next (using priority-based scheduling and/or time-slicing).

</details>

### Q4. What is a task and what are the task states?

<details>
<summary>Show answer</summary>

A **task** is an infinite function (`while(1)`) with its own **stack** and **TCB**.

- **States**:
  - **Running**: Currently executing on the CPU.
  - **Ready**: Ready to run and waiting for the CPU.
  - **Blocked / Waiting**: Waiting for an event, delay, or semaphore/queue.
  - **Suspended**: Manually paused.
- **Transitions**:
  - `Ready → Running` (selected by scheduler)
  - `Running → Ready` (preempted or time-slice expired)
  - `Running → Waiting` (`Pend` / `Delay`)
  - `Waiting → Ready` (`Post` / timeout)

</details>

### Q5. What is a TCB and what does it contain?

<details>
<summary>Show answer</summary>

A **Task Control Block (TCB)** is the struct representing a task inside the OS. It stores the task's state across context switches, typically including:

- Top-of-Stack pointer (**TOS**)
- Stack base address and stack size
- Priority
- Entry function pointer and argument
- Task name and current state
- Links (pointers) for OS ready/waiting lists

</details>

### Q6. Explain context switching on Cortex-M step by step.

<details>
<summary>Show answer</summary>

1. `SysTick` (or an event/ISR) pends the **PendSV** exception.
2. On exception entry, **hardware stacking** automatically pushes `R0–R3, R12, LR, PC, xPSR` onto the current task's stack (`PSP`).
3. The **PendSV handler** (in assembly) manually saves `R4–R11` onto the same stack and stores the updated `SP` into the current task's **TCB**.
4. The **scheduler** selects the next task to run.
5. PendSV loads the next task's `SP` from its **TCB** and pops `R4–R11` from its stack.
6. Returning from the exception via `EXC_RETURN` triggers **hardware unstacking** of the remaining registers (`R0–R3, R12, LR, PC, xPSR`), resuming the new task exactly where it left off.

</details>

### Q7. Why does the OS need two stack pointers (MSP and PSP)?

<details>
<summary>Show answer</summary>

- **MSP** (Main Stack Pointer) is dedicated to the **kernel** and **ISRs** (isolated/protected).
- **PSP** (Process Stack Pointer) is used by each **task** (pointing to its own stack).

This prevents a task's stack overflow from corrupting the OS/kernel stack, and ensures ISRs do not consume space on every task's stack (saving RAM across all tasks).

</details>

### Q8. What is the tick, and how do you choose the tick period?

<details>
<summary>Show answer</summary>

The **tick** is a periodic timer interrupt (typically `SysTick`) that serves as the OS time base for delays, timeouts, and round-robin time-slicing.

- **Smaller tick period**: Higher timing resolution, but more interrupt/scheduler overhead.
- **Larger tick period**: Lower overhead, but coarser timing resolution.
- **Common default**: **1 ms**.

</details>

### Q9. Preemptive vs cooperative scheduling?

<details>
<summary>Show answer</summary>

- **Preemptive**: The scheduler immediately interrupts the running task whenever a higher-priority task becomes Ready → better response time, but requires protecting shared resources against race conditions.
- **Cooperative**: The running task voluntarily yields the CPU (via `Pend`, `Delay`, or yield) → simpler with fewer race conditions, but a long-running task delays all other tasks.

</details>

### Q10. What is round-robin and when does it apply in an RTOS?

<details>
<summary>Show answer</summary>

**Round-robin** (time-slicing) gives each task a fixed time **quantum** (one or more ticks) in turn. In a priority-based RTOS, it applies **only** when multiple Ready tasks share the **same priority** (and that priority is the highest ready priority).

</details>

### Q11. What is the idle task?

<details>
<summary>Show answer</summary>

The **idle task** is a lowest-priority task that is **always Ready** and runs whenever no other task is ready to execute. It is used to measure **CPU load**, enter **low-power modes** (e.g., `WFI`), and clean up resources of deleted tasks.

</details>

### Q12. How do you compute the CPU load?

<details>
<summary>Show answer</summary>

$$\text{CPU Load} = \frac{\text{Time spent executing tasks}}{\text{Total time}}$$

- *Example*: Runnables whose total execution time is `0.8 ms` inside a `1 ms` tick give `80%` CPU load.
- Using the idle task:

$$\text{CPU Load} = \frac{\text{Total ticks} - \text{Idle ticks}}{\text{Total ticks}}$$

</details>

### Q13. Hard vs firm vs soft real-time?

<details>
<summary>Show answer</summary>

- **Hard real-time**: Missing a deadline is a complete system failure (e.g., airbag deployment).
- **Firm real-time**: A missed deadline makes the result useless and discarded, but the system continues operating.
- **Soft real-time**: Missing a deadline only degrades output quality (e.g., video streaming).

</details>

### Q14. What are the three kinds of OS source files and why separate them?

<details>
<summary>Show answer</summary>

1. **Core**: Target-independent OS logic (scheduler, IPC, task management).
2. **Configuration (`Cfg`)**: User-defined build/runtime settings.
3. **Porting (`Port`)**: Processor- and compiler-specific code (context-switch assembly, stack initialization).

Separating them allows porting the OS to a new MCU or compiler by replacing only the **Port** layer.

</details>

### Q15. How do you size a task stack?

<details>
<summary>Show answer</summary>

Use **static analysis** of call depth and local variables, then add margin for the **worst-case interrupt path** (which static tools typically do not include) plus **context-switching** overhead.

- On **ARM Cortex-M**, ISRs run on `MSP`, so only one hardware stacking frame is pushed onto the task's `PSP` stack.
- On other MCUs where ISRs use the active task's stack, you must budget margin for **nested interrupts** as well.
- Always verify at runtime using **stack watermarks** and **stack overflow checks**.

</details>

### Q16. What is CPU starvation?

<details>
<summary>Show answer</summary>

**CPU starvation** happens when a high-priority task hogs the CPU without ever blocking, so lower-priority tasks never get to run.

**Fixes**: Include delays or blocking calls inside task loops, assign proper priorities, enable round-robin for equal-priority tasks, and use a watchdog timer.

</details>

---

## Synchronization / IPC (Q17–Q29)

### Q17. What is a shared resource and what is a race condition?

<details>
<summary>Show answer</summary>

- A **shared resource** is anything accessed by more than one task or ISR (global variable, UART peripheral, shared buffer).
- A **race condition** occurs when the outcome depends on the exact timing/interleaving of execution because one context preempted another mid-operation (for example, `counter++` is a non-atomic read-modify-write sequence).

</details>

### Q18. What is a re-entrant function? Give an example of a non-re-entrant one.

<details>
<summary>Show answer</summary>

A **re-entrant function** is safe to call concurrently from multiple contexts (tasks/ISRs) without extra protection because it uses only **local variables** (on the caller's stack) and does not modify shared state without synchronization.

**Non-re-entrant examples**: A `Swap` function using a global `Temp` variable, or standard library functions that rely on static/global state such as `strtok` or unprotected `malloc`.

</details>

### Q19. List the techniques to protect a shared resource.

<details>
<summary>Show answer</summary>

1. **Disable / enable interrupts** — protects Task↔Task and Task↔ISR, but increases interrupt latency.
2. **Test-And-Set flag** — atomic check-and-set instruction.
3. **Disable the scheduler** — protects Task↔Task only (ISRs still run).
4. **Semaphore / Mutex** — the standard RTOS synchronization mechanism.

</details>

### Q20. Semaphore vs mutex?

<details>
<summary>Show answer</summary>

- **Mutex**: Has **ownership** (only the task that took it can release it), supports **priority inheritance**, is used for **mutual exclusion**, and **cannot** be used from an ISR.
- **Semaphore**: A counter with **no ownership**; used for **signaling** (including from an ISR) and **resource counting**.

</details>

### Q21. Binary vs counting semaphore?

<details>
<summary>Show answer</summary>

- **Binary semaphore**: Takes values `0` or `1` (protects a single resource or signals a single event).
- **Counting semaphore**: Takes values `0..N` (tracks the count of available resources, such as a buffer pool, or counts multiple pending events).

</details>

### Q22. What is a mailbox and how is it different from a queue?

<details>
<summary>Show answer</summary>

- **Mailbox**: Shares a **single value** (the latest value) between tasks; the receiver blocks until the value is updated.
- **Queue**: A **FIFO** holding multiple items; the receiver blocks if the queue is empty, and the sender blocks if the queue is full.

</details>

### Q23. How do you synchronize a task with an ISR?

<details>
<summary>Show answer</summary>

Keep the **ISR very short**: it only performs a `Give` / `Post` on a **binary semaphore** (or sends a **task notification** / posts to a **queue**). A dedicated **task** blocks on `Take` / `Pend` and performs the heavy processing once signaled. This minimizes interrupt latency.

</details>

### Q24. What is priority inversion?

<details>
<summary>Show answer</summary>

A high-priority task (`TH`) is delayed because it needs a resource held by a low-priority task (`TL`), while a medium-priority task (`TM`) preempts `TL` — causing `TH` to be delayed indefinitely.

*Famous example*: **Mars Pathfinder (1997)**.

</details>

### Q25. How do you solve priority inversion?

<details>
<summary>Show answer</summary>

- **Priority inheritance**: `TL` temporarily inherits `TH`'s priority while holding the resource so `TM` cannot preempt it. (FreeRTOS mutexes support priority inheritance.)
- **Priority ceiling**: Each shared resource is assigned a ceiling equal to the highest priority of any task that can use it; any task acquiring the resource is immediately raised to that ceiling.

</details>

### Q26. What is a deadlock and what are its necessary conditions?

<details>
<summary>Show answer</summary>

A **deadlock** occurs when tasks each hold a resource and wait forever for a resource held by another task.

**Four necessary conditions**:
1. **Mutual exclusion**
2. **Hold and wait**
3. **No preemption**
4. **Circular wait**

</details>

### Q27. How to avoid deadlock?

<details>
<summary>Show answer</summary>

- Acquire shared resources in a **fixed global order** and release them in reverse order.
- Always use a **timeout** on `Pend` / `Take` calls.
- Acquire all needed resources at once, or minimize **nested locking**.
- Use a **watchdog / reset** as a last-resort recovery mechanism.

</details>

### Q28. Why can't you use a mutex in an ISR?

<details>
<summary>Show answer</summary>

Because a mutex has an **owner** (a task) and taking it can **block** — an ISR is not a task and **must never block**. Use a semaphore or queue with the `...FromISR` API instead.

</details>

### Q29. What is a critical section? How is it implemented?

<details>
<summary>Show answer</summary>

A **critical section** is a block of code that must execute without interruption. It is implemented by disabling interrupts (`taskENTER_CRITICAL`), disabling the scheduler, or acquiring a mutex. It must be kept **very short**.

</details>

---

[← Section 11: Interview Questions](README.md) | [Next: FreeRTOS & Zephyr Questions →](02-FreeRTOS-and-Zephyr-Questions.md)
